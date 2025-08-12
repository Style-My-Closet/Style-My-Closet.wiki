# 전략 레지스트리 구조 비교 및 선택 가이드

## A) 수동 Map 레지스트리 (최소/초기)
**언제**: 빠르게 붙여서 동작만 확인할 때, 전략 종류/개수가 거의 안 늘어날 때  
**아이디어**: 코드 안에서 직접 `Map.of(...)`로 키→전략을 등록

```java
enum SortField { CREATED_AT, ID }

interface CursorStrategy<T> { /* parse, extract, predicate */ }

final class CursorStrategyRegistry {
  private final Map<SortField, CursorStrategy<?>> byKey =
      Map.of(CREATED_AT, new TimeCursorStrategy(),
             ID,         new IdCursorStrategy());
  @SuppressWarnings("unchecked")
  <T> CursorStrategy<T> get(SortField k) { return (CursorStrategy<T>) byKey.get(k); }
}
```

**장점**
- 가장 단순, 의존성 없음, 바로 동작

**단점**
- 전략 추가/변경 시 **레지스트리 코드도 수정** (수정 포인트 2곳)
- 테스트/DI 유연성 낮음

**언제 졸업?**
- 전략 수가 3~4개 넘어가거나, 팀원이 늘어 전략이 자주 추가될 때 → B/C로 이동

---

## B) Spring 자동 레지스트리 (권장: 확장/팀 개발)
**언제**: Spring 사용 중이고, 전략이 늘거나 교체/테스트/모듈화가 필요한 프로젝트  
**아이디어**: 전략을 `@Component`로 등록 → `List<CursorStrategy<?>>` 주입받아 **자동으로 Map 구성**

```java
interface CursorStrategy<T> {
  SortField key();
}

@Component
class TimeCursorStrategy implements CursorStrategy<Instant> {
  public SortField key() { return CREATED_AT; }
}

@Component
class IdCursorStrategy implements CursorStrategy<Long> {
  public SortField key() { return ID; }
}

@Component
class CursorStrategyRegistry {
  private final Map<SortField, CursorStrategy<?>> byKey;
  CursorStrategyRegistry(List<CursorStrategy<?>> strategies) {
    this.byKey = strategies.stream()
      .collect(Collectors.toMap(CursorStrategy::key, s -> s, (a,b)->b, () -> new EnumMap<>(SortField.class)));
  }
  @SuppressWarnings("unchecked")
  <T> CursorStrategy<T> get(SortField k) { return (CursorStrategy<T>) byKey.get(k); }
}
```

**장점**
- **새 전략 = 새 클래스 추가**로 끝 (레지스트리/enum 수정 불필요)
- DI/테스트/교체 용이, 모듈 분리 쉬움
- `EnumMap`으로 성능/메모리 효율

**단점**
- Spring에 의존 (비Spring 환경에선 사용 어려움)

---

## C) ServiceLoader(SPI) 플러그인 (프레임워크 없이)
**언제**: 순수 Java로 플러그인처럼 전략을 **JAR 추가만으로** 확장하고 싶을 때  
**아이디어**: `ServiceLoader`로 클래스패스의 구현체를 동적으로 로드

```java
public final class CursorStrategyRegistry {
  private final Map<SortField, CursorStrategy<?>> byKey = new EnumMap<>(SortField.class);
  public CursorStrategyRegistry() {
    ServiceLoader.load(CursorStrategy.class).forEach(s -> byKey.put(s.key(), s));
  }
  @SuppressWarnings("unchecked")
  public <T> CursorStrategy<T> get(SortField k) { return (CursorStrategy<T>) byKey.get(k); }
}
```

`META-INF/services/your.pkg.CursorStrategy` 파일에 구현체 FQCN 나열:
```
your.pkg.TimeCursorStrategy
your.pkg.IdCursorStrategy
```

**장점**
- 프레임워크 불필요
- 플러그인/JAR 투입만으로 확장

**단점**
- 클래스패스/리소스 관리 필요
- 조건부 로딩/프로파일링 등 섬세한 제어는 Spring보다 번거로움

---

## 선택 가이드
- **개발 초기/프로토타입** → **A**  
- **Spring 사용 + 팀 개발/확장성/테스트** → **B** ✅  
- **프레임워크 없이 플러그인 아키텍처** → **C**

---

## 마이그레이션 경로
- **A → B**: `Map.of(...)` 제거, 전략들에 `@Component` 부여, 레지스트리 생성자를 `List<CursorStrategy<?>>` 주입 방식으로 교체  
- **A/B → C**: `@Component` 제거(또는 병행 불가 시 분리), `ServiceLoader` 레지스트리로 교체, `META-INF/services` 파일 추가

---

## 실전 체크리스트
- 키는 **enum “상수(식별자)”**로만 → 전략 로직은 **독립 구현체**로  
- 레지스트리는 **EnumMap** 사용  
- **키 충돌 정책** 명확히(중복 시 예외/덮어쓰기)  
- 실패시 **전략 누락 감지**를 위해 `get()` null 대응(명시적 예외/디폴트 전략)  
- 테스트에선 **가짜 전략** 쉽게 주입 가능해야 함 (B가 특히 유리)