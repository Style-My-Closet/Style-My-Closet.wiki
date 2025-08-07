## 1. 언제 이 패턴을 활용하는 것이 좋은가?

- **조건 분기문이 많아지고 문자열 매핑이 불안정**하다고 느껴질 때  
  예: `"createdAt"`, `"id"` 등 문자열 기반 분기 → 실수로 오타 날 위험, IDE 지원이 불가능

- **enum 필드가 3개 이상이거나, 필드에 함수(Function 등)를 넣어야 할 필요가 생길 때**  
  예: 파싱 함수, 값 추출 함수, QueryDSL Path 등을 한꺼번에 관리할 경우

- **정렬 필드에 따라 QueryDSL 조건이나 표현식을 동적으로 구성해야 할 때**  
  단순히 정렬 기준만 바꾸는 것이 아니라, 커서 비교(`gt`, `lt`), 도메인 객체 값 추출, 파싱 방식 등이 함께 달라지는 경우

- 근데 너무 타입을 두루뭉실하게 주기는 또 힘들긴함 

---

## 2. enum에 어떤 책임까지 넣어야 할까?

- enum 내부에 로직(비교 조건 생성, 파싱, 추출 등)을 모두 넣는 방식은 **편리하지만 책임이 무거워질 수 있음**
- 따라서 enum은 **전략을 선택해주는 역할까지만 맡고**,  
  **실제 계산과 로직은 전략 객체(`CursorFieldStrategy`)가 담당**하도록 분리하는 것이 더 유지보수에 유리함

```java
// 바람직한 구조 예시
enum FollowCursorField {
    CREATED_AT(new DefaultCursorFieldStrategy(...)),
    ID(new DefaultCursorFieldStrategy(...));
}
```
- 이렇게 하면 **SOLID 원칙 중 SRP(단일 책임 원칙)**을 지킬 수 있음

✅ 즉, enum은 “선택자(registry)[좀 더 나은 표현은 아마 저장소?]” 역할에 집중하고,
세부 동작은 별도의 전략 객체에 위임하는 구조가 바람직합니다.


## 예시 

[바로 익명클래스 만들어줄 수 있었는데, 왜 기본구현체를 거쳐서 구현했는지 한번 설명이 필요하긴함]
```java
// Strategy interface
public interface CursorFieldStrategy<T extends Comparable<T>> {
    Path<T> path();
    T parse(String rawCursor);
    T extract(Follow instance);
    BooleanExpression buildPredicate(Direction direction, String cursor);
}

// Strategy record
public record DefaultCursorFieldStrategy<T extends Comparable<T>>(
    ComparableExpressionBase<T> path,
    Function<String, T> parser,
    Function<Follow, T> extractor
) implements CursorFieldStrategy<T> {
    public T parse(String rawCursor) { return parser.apply(rawCursor); }
    public T extract(Follow instance) { return extractor.apply(instance); }
    public BooleanExpression buildPredicate(Direction direction, String cursor) {
        T parsed = parse(cursor);
        return direction == Direction.ASC ? path.gt(parsed) : path.lt(parsed);
    }
}

// Enum registry
public enum FollowCursorField {
    CREATED_AT(new DefaultCursorFieldStrategy<>(
        QFollow.follow.createdAt,
        Instant::parse,
        Follow::getCreatedAt
    )),
    ID(new DefaultCursorFieldStrategy<>(
        QFollow.follow.id,
        Long::parseLong,
        Follow::getId
    ));

    private final CursorFieldStrategy<?> strategy;
    public CursorFieldStrategy<?> strategy() { return strategy; }

    public static FollowCursorField from(String sortBy) {
        return Arrays.stream(values())
            .filter(f -> f.strategy.path().getMetadata().getName().equals(sortBy))
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException("지원하지 않는 정렬 필드: " + sortBy));
    }
}
```


# CursorFieldStrategy 구현 방식 비교

## 📌 목적

커서 기반 페이지네이션에서 정렬 필드별로:

- 파싱 (`String -> T`)
- 인스턴스 값 추출 (`Follow -> T`)
- QueryDSL 조건 생성 (`.gt()`, `.lt()`)

을 동적으로 구성하기 위한 `CursorFieldStrategy<T>`의 구현 방식을 비교합니다.

---

## ✅ 공통 인터페이스

```java
public interface CursorFieldStrategy<T extends Comparable<T>> {
    Path<T> path();
    T parse(String rawCursor);
    T extract(Follow instance);
    BooleanExpression buildPredicate(Direction direction, String cursor);
}
```

---

## ⚖️ 구현 방식 비교

| 방식                                | 장점                                                                 | 단점                                                               | 추천 상황                              |
|-------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------|----------------------------------------|
| **익명 클래스 직접 구현**           | 자유도 높음<br>복잡한 전략 가능                                     | verbose, 재사용 어려움                                             | 필드 1~2개, 전략이 매우 특이할 때      |
| **인터페이스 + default 메서드**     | 간단한 공통 구현 공유 가능<br>람다/클래스로 빠르게 구성 가능        | 타입 안정성 낮음<br>캐스팅 필요<br>역할 분리 부족                 | 로직이 거의 동일하고 단순할 때         |
| **record 기반 구현**<br>`DefaultCursorFieldStrategy` | 불변성, 타입 안전<br>가독성 뛰어남<br>전략을 값으로 재사용 가능    | 다형성엔 한계<br>추가 로직은 별도 구현 필요                      | 대부분의 단순/공통 전략 처리에 적합     |
| **별도 class 구현체**               | 복잡한 전략 처리 가능<br>기능별 분리 용이                           | 코드 양 많음, 선언 복잡                                             | 커스텀 전략, 복합 정렬 처리 등         |

---

## ✅ 예시 코드

### 1. 익명 클래스 직접 구현

```java
CursorFieldStrategy<Instant> strategy = new CursorFieldStrategy<>() {
    public Path<Instant> path() { return QFollow.follow.createdAt; }
    public Instant parse(String raw) { return Instant.parse(raw); }
    public Instant extract(Follow f) { return f.getCreatedAt(); }
    public BooleanExpression buildPredicate(Direction d, String cursor) {
        Instant parsed = parse(cursor);
        return d == Direction.ASC ? QFollow.follow.createdAt.gt(parsed)
                                  : QFollow.follow.createdAt.lt(parsed);
    }
};
```

---

### 2. default method 사용

```java
public interface CursorFieldStrategy<T extends Comparable<T>> {
    Path<T> path();
    Function<String, T> parser();
    Function<Follow, T> extractor();

    default T parse(String rawCursor) {
        return parser().apply(rawCursor);
    }

    default T extract(Follow follow) {
        return extractor().apply(follow);
    }

    default BooleanExpression buildPredicate(Direction direction, String cursor) {
        T parsed = parse(cursor);
        ComparableExpressionBase<T> expr = (ComparableExpressionBase<T>) path(); // ⚠️ Unsafe cast
        return direction == Direction.ASC ? expr.gt(parsed) : expr.lt(parsed);
    }
}
```

---

### 3. record 기반 Default 구현

```java
public record DefaultCursorFieldStrategy<T extends Comparable<T>>(
    ComparableExpressionBase<T> path,
    Function<String, T> parser,
    Function<Follow, T> extractor
) implements CursorFieldStrategy<T> {

    public T parse(String rawCursor) {
        return parser.apply(rawCursor);
    }

    public T extract(Follow instance) {
        return extractor.apply(instance);
    }

    public BooleanExpression buildPredicate(Direction direction, String cursor) {
        T parsed = parse(cursor);
        return direction == Direction.ASC ? path.gt(parsed) : path.lt(parsed);
    }
}
```

---

### 4. 별도 커스텀 class 구현체 예시

```java
public class LoggingCursorStrategy<T extends Comparable<T>> implements CursorFieldStrategy<T> {
    private final ComparableExpressionBase<T> path;
    private final Function<String, T> parser;
    private final Function<Follow, T> extractor;

    public LoggingCursorStrategy(...) { ... }

    public T parse(String rawCursor) {
        log.debug("Parsing cursor: {}", rawCursor);
        return parser.apply(rawCursor);
    }

    public T extract(Follow follow) { return extractor.apply(follow); }

    public BooleanExpression buildPredicate(Direction direction, String cursor) {
        ...
    }
}
```

---

## 🔚 결론

- 단순하고 반복적인 전략 → `record`로 깔끔하게 추상화 (`DefaultCursorFieldStrategy`)
- 복잡하거나 비즈니스 로직이 섞인 전략 → 직접 구현체 생성
- `interface + default`는 편리하지만 안전성과 역할 분리에 유의해야 함
"""


[기본적인 것이지만, 커서가 null이면 정렬조건을 null로 밖으면 그냥 통과합니다.]
