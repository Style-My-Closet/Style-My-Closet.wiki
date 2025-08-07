## 1. 언제 이 패턴을 활용하는 것이 좋은가?

- **조건 분기문이 많아지고 문자열 매핑이 불안정**하다고 느껴질 때  
  예: `"createdAt"`, `"id"` 등 문자열 기반 분기 → 실수로 오타 날 위험, IDE 지원이 불가능

- **enum 필드가 3개 이상이거나, 필드에 함수(Function 등)를 넣어야 할 필요가 생길 때**  
  예: 파싱 함수, 값 추출 함수, QueryDSL Path 등을 한꺼번에 관리할 경우

- **정렬 필드에 따라 QueryDSL 조건이나 표현식을 동적으로 구성해야 할 때**  
  단순히 정렬 기준만 바꾸는 것이 아니라, 커서 비교(`gt`, `lt`), 도메인 객체 값 추출, 파싱 방식 등이 함께 달라지는 경우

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

✅ 즉, enum은 “선택자(registry)[표현이 조금 별로긴한데...]” 역할에 집중하고,
세부 동작은 별도의 전략 객체에 위임하는 구조가 바람직합니다.


## 예시 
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

