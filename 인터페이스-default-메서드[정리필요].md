	•	default 키워드는 **“인터페이스에서 구현을 제공한다”**는 의미의 키워드일 뿐입니다.
	•	접근 제한자는 **public**이고, 생략해도 자동으로 public으로 간주됩니다.


## ✅ default 메서드란?
Java 8부터 인터페이스에 구현된 메서드를 정의할 수 있도록 한 기능입니다.  
즉, 추상 메서드만 가질 수 있었던 인터페이스에 **공통 동작을 정의**할 수 있게 되었습니다.

```java
public interface MyStrategy {
  default Direction resolveDirection(String raw) {
    return Direction.fromOptionalString(raw)
      .orElse(Direction.DESC);
  }
}
```

---

## ✅ 언제 사용하는 것이 적절한가?

| 조건 | 설명 |
|------|------|
| **공통성** | 모든 구현체에서 동일하게 반복되는 로직이 있을 때 |
| **선택적 재정의** | 기본 동작을 제공하지만, 필요시 오버라이드할 수 있도록 허용 |
| **Stateless** | 내부 상태 없이 순수하게 파라미터 기반으로 동작 |
| **경량 처리** | 무거운 비즈니스 로직이 아닌 간단한 전처리, 파싱, 변환 등에 적합 |
| **책임 분리** | 해당 로직이 인터페이스의 역할 범위 안에 있을 때만 포함해야 함 |

예시:
- Direction 파싱 (e.g. resolveDirection)
- 공통적으로 사용하는 isActive, isBlank 같은 기본 동작

---

## ❌ 피해야 하는 경우

| 예시 | 이유 |
|------|------|
| `default void saveToDb() { ... }` | DB 접근은 구현체마다 달라질 수 있음 |
| `default List<User> findUsers()` | 핵심 Repository 로직은 구현체에서 정의해야 명확 |
| `default void doBusinessLogic()` | 도메인 핵심 로직은 인터페이스에서 숨겨야 유지보수에 유리 |

---

## ✅ 지금 같은 상황에서 써도 될까?

예: `resolveDirection(String rawDirection)`
- 모든 CursorStrategy 구현체에서 동일하게 사용
- 정렬 방향 정책은 고정되어 있음 (빈 값이면 DESC)
- 오버라이드할 필요 없음

→ ✅ default 메서드로 정의하기 적절

---

## 🧠 결론

- `default`는 **유틸성 헬퍼 함수**만을 위한 기능이 아님
- 다만 **공통 정책, 경량 처리, 순수 로직**을 인터페이스에 담을 수 있게 해주는 전략적 기능
- 오용하지 않도록 책임 범위와 구현 무게를 반드시 고려할 것

"""