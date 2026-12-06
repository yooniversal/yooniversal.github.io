---
title: "[Spring] FeignHttpMessageConverters 지연 초기화로 인한 동시성 문제"
excerpt: "서버 기동 직후 Feign 호출 시 HttpMessageConverter를 찾지 못하는 이유"
category: Project
date: 2026-12-06
toc: true
author:
  name: Yooniversal
  role: 개발
---

## 작성 동기

> Could not write request: no suitable HttpMessageConverter found for request type [...]

서버 기동 직후 Feign으로 API를 호출할 때 적절한 `HttpMessageConverter`를 찾지 못해 예외가 발생했었다.

별도 Feign Configuration을 설정하지 않았었고 늘 발생하는게 아닌 서버 기동 직후에만 발생하는걸로 보아서 스프링 빈 초기화에 이슈가 있다고 생각했었고, 확인해보니 5.0.3에서 해결된 이슈였다.

어떤 이유로 해당 에러가 발생하는지와 5.0.3에서는 어떻게 해결되었는지 간단히 기록했다.


## FeignHttpMessageConverters

`SpringEncoder`에서 요청 본문을 작성할 때 `FeignHttpMessageConverters.getConverters()`를 호출해 사용할 수 있는 `HttpMessageConverter`를 찾는다.

아래는 Spring Cloud OpenFeign 5.0.2 기준 코드다.

```java
// FeignHttpMessageConverters.java
private List<HttpMessageConverter<?>> converters;

public List<HttpMessageConverter<?>> getConverters() {
    initConvertersIfRequired();
    return converters;
}

private void initConvertersIfRequired() {
    if (this.converters == null) {
        this.converters = new ArrayList<>();
        // ...
        hmc.forEach(converter -> converters.add(converter));
        cloudCustomizers.forEach(customizer -> customizer.accept(this.converters));
    }
}
```
- `FeignHttpMessageConverters`는 스프링 빈으로 등록돼 있다. - [FeignClientsConfiguration.java](https://github.com/spring-cloud/spring-cloud-openfeign/blob/v5.0.2/spring-cloud-openfeign-core/src/main/java/org/springframework/cloud/openfeign/FeignClientsConfiguration.java#L103)
    - 하지만 `SpringEncoder`에서 접근하는 `converters`는 **스프링 빈 초기화 시점이 아닌 호출 시점에 초기화된다.**

최초 호출 시 `converters`가 null이므로 초기화하고 이후부터는 그대로 반환한다. (지연 초기화)

여기서 Thread A가 `this.converters = new ArrayList<>();`까지만 실행한 상태에서 Thread B가 `getConverters()`를 호출하면 어떻게 될까?

![Thread A가 converter를 등록하기 전에 Thread B가 빈 리스트를 반환받아 요청 본문을 작성하지 못하는 과정](/images/feign-converters.svg)

Thread B 입장에서는 `converters`가 not null이므로 초기화 로직을 타지 않고 **빈 리스트를 받는다.** 이어서 `HttpMessageConverter`를 찾지 못해 예외가 발생한다.

Thread A가 초기화를 마치고 나면 동일한 요청도 정상적으로 처리된다. -- 이래서 서버 기동 직후에만 발생했었다 (feign call은 수시로 발생하는 환경이어서)

## 어떻게 수정됐을까?

Spring Cloud OpenFeign 5.0.0~5.0.2에서 발생할 수 있는 문제로, 5.0.3에서 **Double-Checked Locking**을 적용해 수정됐다.

```java
private volatile List<HttpMessageConverter<?>> converters; // volatile 추가

private void initConvertersIfRequired() {
    if (this.converters == null) {
        synchronized (this) { // synchronized 추가
            if (this.converters == null) {
                List<HttpMessageConverter<?>> converters = new ArrayList<>();
                // ...
                hmc.forEach(converter -> converters.add(converter));
                cloudCustomizers.forEach(customizer -> customizer.accept(converters));

                this.converters = converters;
            }
        }
    }
}
```

기존과 달리 **지역변수** `converters`에 `HttpMessageConverter`를 모두 등록하고 나서야 `this.converters`에 할당한다.

### 그럼 null 체크는 왜 2번 할까?

Thread A가 초기화하는 동안 Thread B도 첫 번째 null 체크를 통과할 수 있다. 다만 `synchronized` 블록에는 한 번에 한 스레드만 진입할 수 있어 Thread B는 대기하게 된다.

Thread B가 락을 획득했을 땐 **이미 Thread A가 초기화를 마친 상태다.** 여기서 null 체크를 한 번 더 해주지 않으면 Thread B도 초기화를 하게 된다.

이후에는 첫 번째 null 체크에서 걸러져 락을 획득할 필요가 없다. 이때는 `converters`의 가시성을 보장하기 위해 `volatile`을 사용한다.

- `volatile`이 없다면 초기화가 완료됐음에도 다른 스레드가 첫 번째 null 체크에서 `null`을 읽을 수 있다.

## References

- [Fix concurrent initialization race in FeignHttpMessageConverters #1384](https://github.com/spring-cloud/spring-cloud-openfeign/pull/1384)
- [Spring Cloud OpenFeign 5.0.3 Release Notes](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.0.3)
