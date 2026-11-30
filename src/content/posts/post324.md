---
title: "[Spring] @Transactional 속성을 잘못 사용하고 있지는 않을까?"
excerpt: "잘못된 패턴으로 인한 사이드 이펙트를 알아보고 정적 분석으로 차단하기"
category: Project
date: 2026-11-30
toc: true
author:
  name: Yooniversal
  role: 개발
---

## 작성 동기

최근 새 프로젝트를 시작하면서 실패 이력이 DB에 저장되는지 확인하려고 서비스 메서드를 몇 개씩 열어본 적이 있다. 부모 메서드에는 `noRollbackFor = Exception.class`가 붙어 있었고, 안에서 호출하는 메서드마다 트랜잭션에 참여하는 방식도 확인해야 했다. 코드를 다 읽고 나서도 이 설정을 왜 여기에 뒀는지 이해하기 어려웠다.

AI로 코드를 작성하면서 같은 패턴이 다른 로직에도 퍼져있었다. 기존 코드를 참고해 비슷한 로직을 생성하는건 쉬운데, 나중에 발견하고 걷어내려니 호출부마다 **실패했을 때 어디까지 되돌려야 하는지** 영향범위를 다시 확인해야 했다. 전파 속성과 예외 처리 방식이 맞물리면 왜 롤백 범위를 한눈에 파악하기 어려운지 예시와 함께 정리해봤다.

## REQUIRED에서 예외를 잡으면 어떻게 될까?

한 트랜잭션에서 상태변경 > 재고 차감을 처리한다고 하자.

```java
@Transactional
public void reserve(long orderId) {
    orderService.markProcessing(orderId);
    stockService.reserve(orderId);
}
```

호출되는 두 메서드도 기본 `@Transactional`을 사용한다.

기본 전파 속성인 `REQUIRED`를 사용중이므로 부모 트랜잭션에 참여하는 상황이다.

```java
@Transactional
public void markProcessing(long orderId) { /* 주문 상태 변경 */ }

@Transactional
public void reserve(long orderId) { /* 재고 차감 */ }
```

재고가 부족해서 `stockService.reserve()`가 `OutOfStockException`(런타임 예외)을 던지면 어떻게 될까? 런타임 예외가 발생했으므로 rollback-only가 표시되면서 먼저 실행했던 주문 상태 변경까지 롤백된다.

여기에 **실패 이력을 남기는 요건이 생겨서** 부모 메서드를 아래처럼 바꿨다고 하자.

```java
@Transactional(noRollbackFor = Exception.class) // noRollbackFor 설정을 변경했고
public void reserve(long orderId) {
    orderService.markProcessing(orderId);
    try {
        stockService.reserve(orderId);
    } catch (OutOfStockException e) {
        // 실패 로그를 저장 후 예외는 그대로 던진다.
        failureRepository.save(new OrderFailure(orderId, e.getMessage()));
        throw e;
    }
}
```

### `catch`에서 `failureRepository.save()`를 호출했지만, 실패 이력은 남지 않는다. 왜 그럴까?

이것 역시 **rollback-only** 표시 때문이다. catch를 했음에도 rollback-only 표시는 지워지지 않는다. `stockService.reserve()`의 트랜잭션에 rollback-only 표시가 부모 메서드 `reserve()` 트랜잭션으로 전파됐기 때문에, 아직 커밋하지 못한 주문 상태 변경 건도 롤백된다. (noRollbackFor가 의도대로 동작하지 않는 상황이다)

Controller는 커밋 시도에서 발생한 `UnexpectedRollbackException`을 받게된다.

### 그렇다면 재고 차감 로직에 트랜잭션이 없다면 어떻게 될까?

적용된 트랜잭션이 `stockService.reserve()`에 없으므로 rollback-only 표시는 되지 않는다. 부모 메서드 `reserve()`가 끝날 때는 `noRollbackFor = Exception.class` 때문에 rollback-only 표시가 되지 않아 롤백되지 않는다. (noRollbackFor가 의도대로 동작하는 상황이다)

이때는 실패 로그 저장도 가능하다.

### 재고 차감 로직에 noRollbackFor을 붙인다면 어떻게 될까?

```java
@Transactional(noRollbackFor = OutOfStockException.class)
public void reserve(long orderId) { /* 재고 차감 */ }
```

주문 상태를 변경한 직후 재고 차감 로직에서 `OutOfStockException`이 발생한다면, 재고 차감 로직의 noRollbackFor는 rollback-only 표시가 없게된다. 부모로 예외가 올라와도 부모의 트랜잭션도 `noRollbackFor = Exception.class`이므로 트랜잭션은 정상적으로 커밋되며, **주문 상태 변경은 롤백되지 않는다.** (주문 상태 변경과 재고 차감이 한 트랜잭션으로 동작하지 못한 상황이다)

그치만 재고 차감에서 올라온 예외가 catch되면서 실패 로그는 잘 저장된다.

뭔가 트랜잭션이 의도와 다르게 원자적으로 처리되지 못하고 있다. 실패하긴 했는데 실패 로그만 저장된게 아니라 주문 상태 변경도 돼버렸다.

## 재고 차감만 REQUIRES_NEW로 바꾸면?

이전 예시로 돌아가 부모의 `noRollbackFor = Exception.class`와 `catch`는 그대로 두고, 재고 서비스에는 `@Transactional(propagation = REQUIRES_NEW)`만 붙여보자.

재고 차감은 별도 트랜잭션에서 롤백되므로 부모 트랜잭션으로 rollback-only 표시가 전파되지 않는다. 부모가 실패 이력을 저장하고 예외를 다시 던지면 `noRollbackFor`에 따라 커밋하고, Controller에는 재고 부족 예외가 전달된다. **문제는 재고 차감 전에 성공한 주문 상태 변경도 같이 커밋된다는 점이다.** 재고를 확보하지 못한 주문이 처리 중으로 남는다.

게다가 트랜잭션을 나누면 어떤 행을 먼저 수정했는지도 중요해진다. 예를 들어 한 개를 예약할 때 주문 행에도 예약 수량을 반영한다고 해보자.

```java
// OrderService
@Transactional
public void markProcessing(long orderId) {
    // 부모 트랜잭션에서 UPDATE가 즉시 실행돼 이 주문 행의 lock을 잡는다.
    jdbcTemplate.update("UPDATE orders SET status = 'PROCESSING' WHERE id = ?", orderId);
}

// StockService
@Transactional(propagation = REQUIRES_NEW)
public void reserve(long orderId) {
    // 재고 차감 후 같은 주문 행의 예약 수량을 갱신한다. -> markProcessing의 lock을 대기 -> deadlock
    jdbcTemplate.update("UPDATE orders SET reserved_qty = reserved_qty + 1 WHERE id = ?", orderId);
}
```

부모가 `markProcessing()`에서 돌아와 `stockService.reserve()`를 호출해도 첫 UPDATE가 잡은 락은 유지되어서, 두 번째 UPDATE는 lock을 얻으려고 대기한다.

부모는 `stockService.reserve()`가 끝나야 커밋할 수 있는데 안끝나니까 deadlock이 발생한다.

![부모 트랜잭션은 주문 행의 락을 보유한 채 재고 메서드의 반환을 기다린다. 별도 트랜잭션에서 실행된 재고 메서드는 같은 행을 수정하려고 부모의 락 해제를 기다린다.](/images/324/lock-wait.svg)

물론 이런 경우를 잘 고려할 수 있다면 REQUIRES_NEW를 사용해도 괜찮다. 다만 의식적으로 서로 같은 데이터를 접근하지 않도록 제어가 필요하다.

## 실패 이력만 남기고 싶다면 어떤 방법이 좋을까?

간단하게 2가지 정도가 있을 것 같다.

- 부모 메서드 `reserve()`를 try-catch로 묶어서 catch에서 실패 이력을 저장하는 방법도 있고
- 부모 메서드 `reserve()`에서 트랜잭션을 없애고, 주문 상태 변경과 재고 차감을 서로 다른 트랜잭션으로 처리하고 재조정 후처리 프로세스를 태우는 방법이 있을 수 있다. (느슨한 일관성)

예상했겠지만 `noRollbackFor`에 Exception.class 처럼 넓은 예외를 커버하는 클래스를 적용하면서 사이드 이펙트가 걷잡을 수 없이 커졌다. (noRollbackFor를 이렇게 쓰면 안된다고 생각한다)

트랜잭션 범위, 전파 속성, noRollbackFor 등의 설정은 단기적인 목표를 달성하기 위해 쉽게 수정될 수 있지만 이로 인한 사이드 이펙트는 나중에 추적하기 어려워질 수 있다는걸 정리하고 싶었다. **원자적인 작업 범위를 쉽게 지정하려고 사용한 트랜잭션이 오히려 복잡도를 증가시키는 방향으로 활용되지 않도록 잘 제어해야 한다고 생각한다.**
- 개인적으로 noRollbackFor를 사용하는 경우는 트랜잭션을 최대한 간단하게 가져가고 pass할 예외도 구체적으로 명시해야 한다고 생각한다.
- 특히 AI가 제안하는 방법을 바로 사용하면 이런 경우가 곧잘 생기는 듯하다. 다음 세션에서는 context가 없으니 덧대는 방식으로 진행하는 경향이 있다.

## ArchUnit으로 noRollbackFor = Exception.class 패턴 막기

프로젝트에서는 메서드에 `@Transactional(noRollbackFor = Exception.class)`를 붙이면 테스트가 실패하도록 ArchUnit 규칙 추가가 가능하다. (아래는 예시 코드)

```java
@AnalyzeClasses(packages = "com.example.order")
class TransactionRulesTest {
    @ArchTest
    static void checkNoRollbackFor(JavaClasses classes) {
        for (JavaClass type : classes) {
            for (JavaMethod method : type.getMethods()) {
                if (method.isAnnotatedWith(Transactional.class)) {
                    var tx = method.getAnnotationOfType(Transactional.class);
                    assertThat(tx.noRollbackFor())
                            .as(method.getFullName())
                            .doesNotContain(Exception.class);
                }
            }
        }
    }
}
```

이렇게 관리하면 테스트 과정에서 잡아낼 수 있으므로 정적 분석으로 해결이 가능하다.

코드 작성을 AI가 하든, 사람이 하든 차단 가능한 구조가 된다.
