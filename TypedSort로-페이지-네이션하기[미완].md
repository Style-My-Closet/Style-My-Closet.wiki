[추가 작성예정]

## 1. TypedSort<T>란?
`TypedSort<T>`는 Spring Data 2.2부터 추가된 기능으로, **타입 안전하게 정렬 필드를 지정**할 수 있도록 해주는 API입니다.

기존에는 다음과 같이 문자열 기반으로 정렬 조건을 지정했습니다.
```java
Sort sort = Sort.by("createdAt"); // 문자열 기반 → 오타 가능
```
문자열 기반 방식은 필드명 오타가 나더라도 **컴파일 시점에 잡히지 않는** 문제가 있습니다.

---

## 2. TypedSort 사용 예시
```java
Sort sort = Sort.sort(Follow.class)
                .by(Follow::getCreatedAt)
                .descending();
```
- `Follow.class` → 정렬 대상 엔티티 타입 지정
- `.by(Follow::getCreatedAt)` → 메서드 레퍼런스로 필드 지정 (타입 안전)
- `.descending()` 또는 `.ascending()` → 정렬 방향 지정

### 장점
- **컴파일 시점**에 필드 참조 오류를 잡아줌
- IDE 자동 완성 지원
- 리팩토링 시 안전

---

## 3. TypedSort 동작 원리
`TypedSort`는 내부적으로 `MethodInvocationRecorder`를 사용하여,  
람다(`Follow::getCreatedAt`)가 호출한 필드 경로를 **리플렉션으로 추적**합니다.

동작 과정:
1. `Sort.sort(Follow.class)` 호출 → `TypedSort<Follow>` 생성
2. `.by(Follow::getCreatedAt)` 호출 → getter 호출 경로 기록
3. `.descending()` 호출 → 정렬 방향 설정
4. `.iterator()` → 실제 `Sort.Order` 리스트로 변환

---

### 4. MethodInvocationRecorder란?
`MethodInvocationRecorder`는 Spring Data의 유틸리티 클래스로,  
**프록시 객체를 생성하여 메서드 호출 경로를 기록**하는 역할을 합니다.

TypedSort에서는 이 기능을 이용하여:
- 람다(`Follow::getCreatedAt`)로 어떤 getter가 호출되었는지 기록
- 해당 호출 경로를 분석하여 `"createdAt"`이라는 필드명을 추출
- 이를 기반으로 `Sort.Order` 객체를 생성

즉, `MethodInvocationRecorder`는 **람다에서 필드명을 안전하게 추출하는 핵심 도구**입니다.

간단한 예시:
```java
Recorded<Follow> recorded = MethodInvocationRecorder.forProxyOf(Follow.class);
recorded.record(Follow::getCreatedAt); // createdAt 호출 경로 기록
String propertyPath = recorded.getPropertyPath().orElse(null); // "createdAt"
```

### 4-1. MethodInvocationRecorder란?
`MethodInvocationRecorder`는 Spring Data Commons에서 제공하는 유틸리티 클래스로,
**프록시 객체를 생성하여 메서드 호출 경로를 기록**하고, 이를 **필드명(property name)**으로 변환해 주는 기능을 합니다.

주요 특징:
- AOP `ProxyFactory`를 사용하여 메서드 호출 가로채기
- 호출된 메서드에서 getter/setter 이름을 분석해 프로퍼티명 추출
- 중첩 경로(`user.name`)까지 안전하게 추출 가능
- TypedSort, ExampleMatcher 등 다양한 API에서 사용

---

### 4-2. 사용처 표

| 모듈 / 기능 | 예시 코드 | 설명 | 비고 |
|-------------|-----------|------|------|
| **Spring Data JPA**<br>`TypedSort<T>` | `Sort.sort(User.class).by(User::getName).ascending()` | 람다로 정렬 필드 지정 시 안전하게 필드명 추출 | 문자열 기반 `"name"` 오타 방지 |
| **Spring Data MongoDB**<br>Aggregation Sort | `Aggregation.sort(Sort.sort(Product.class).by(Product::getPrice))` | Aggregation Pipeline 정렬 필드 지정 시 타입 안전성 제공 | MongoDB 쿼리 빌더 |
| **Spring Data Elasticsearch**<br>SortBuilder | `.withSort(Sort.sort(Article.class).by(Article::getScore))` | Elasticsearch 검색 결과 정렬 필드 지정 | REST/Native Query 양쪽 지원 |
| **ExampleMatcher**<br>Spring Data JPA | `ExampleMatcher.matching().withIgnorePaths(User::getPassword)` | Example 쿼리에서 특정 필드 무시 설정 | 프로퍼티 경로 자동 추출 |
| **PropertyPath 기반 API** | `QueryMappingConfiguration.registerRowMapper(User::getName, rowMapper)` | 메서드 참조로 매핑 필드명 결정 | JDBC, R2DBC 지원 |
| **중첩 속성 추출** | `Sort.sort(Order.class).by(o -> o.getCustomer().getName())` | `customer.name` 형태 경로 자동 생성 | 깊은 필드 경로 추출 가능 |

---

### 4-3. TypedSort<T> 사용 예시
```java
Sort sort = Sort.sort(Follow.class)
                .by(Follow::getCreatedAt)
                .descending();
```
장점:
- 컴파일 타임에 필드명 오류 감지
- IDE 자동 완성 지원
- 리팩토링 시 안전성 높음

---

### 4-4. ExampleMatcher.withIgnorePaths 사용 예시
```java
ExampleMatcher matcher = ExampleMatcher.matching()
    .withIgnorePaths(User::getPassword, User::getEmail);
```
설명:
- `withIgnorePaths(...)`: 쿼리 비교에서 지정한 필드를 제외
- `User::getPassword`, `User::getEmail` → 안전하게 필드명 추출 후 제외 처리

---

### 4-5. 동작 원리
1. `TypedSort` 또는 `ExampleMatcher`가 메서드 참조(`User::getName`)를 받음
2. `MethodInvocationRecorder`가 해당 객체의 프록시를 생성
3. 프록시 호출 시 `RecordingMethodInterceptor`가 메서드 호출 정보 기록
4. `DefaultPropertyNameDetectionStrategy`로 getter/setter → 프로퍼티명 변환
5. 추출된 프로퍼티명을 `Sort.Order` 또는 IgnorePaths 리스트에 전달

---

## 5. Sort와 Order 관계
- `Sort`는 내부적으로 **여러 개의 정렬 조건(Order)**을 가질 수 있음
- 각 `Order`는 다음 정보를 가짐:
  - `property`: 정렬할 필드명
  - `direction`: ASC / DESC
  - `nullHandling`: NULL 처리 방식

예시:
```java
Sort sort = Sort.by(
    Sort.Order.desc("createdAt"),
    Sort.Order.desc("id")
);
```
위 경우 `orders` 리스트에 두 개의 `Order`가 들어가고,
SQL로는 `ORDER BY createdAt DESC, id DESC`가 생성됩니다.

---

## 6. API 응답에서 여러 정렬 조건 반환하기
다중 정렬 조건을 클라이언트에 명확히 전달하기 위해, 보통 다음과 같이 변환해서 반환합니다.

```java
public record SortInfo(String property, String direction) {}

List<SortInfo> sortInfos = slice.getPageable().getSort().stream()
    .map(order -> new SortInfo(order.getProperty(), order.getDirection().name()))
    .toList();
```

응답 예시(JSON):
```json
"sort": [
    { "property": "createdAt", "direction": "DESC" },
    { "property": "id", "direction": "DESC" }
]
```

---

## 📌 정리
- **TypedSort**: 람다 기반 타입 안전 정렬 지정 API
- **장점**: 오타 방지, IDE 자동완성, 리팩토링 안전성
- **MethodInvocationRecorder**: 람다에서 호출한 메서드 경로를 기록하여 필드명 추출
- **Sort**는 여러 개의 `Order`를 가질 수 있으며, 각 Order는 필드명·방향·null 처리 정보를 포함
- 응답에서는 여러 정렬 조건을 배열(List) 형태로 변환해 전달하는 것이 일반적
"""