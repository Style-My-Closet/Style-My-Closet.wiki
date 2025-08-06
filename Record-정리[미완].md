# Java Record 생성자 종류와 존재 이유 + 사용 예시

## 1. 생성자 명칭의 유래

Java에서 `record` 생성자 관련 용어는 **JLS(Java Language Specification)**에서 정의된 공식 명칭입니다.

### 1. Canonical constructor
- **뜻**: "정식(official) 생성자"
- record 컴포넌트(필드) 전부를 파라미터로 받는 생성자
- 레코드의 “표준” 초기화 경로라서 canonical(표준, 정식)이라는 이름이 붙음

### 2. Compact constructor
- **뜻**: "압축된"
- canonical constructor의 파라미터 선언을 생략한 축약 버전
- 중복(필드 선언 + 파라미터 선언) 없이 더 간단하게 쓰는 방식이라 compact라고 부름

### 3. Custom constructor
- **뜻**: "맞춤형"
- canonical과 달리 필드 일부만 받아서 초기화하거나, 오버로딩 형태로 다른 생성자를 호출하는 경우
- 사용자가 원하는 방식으로 맞춤 제작 가능해서 custom

---

## 2. 왜 3가지 형태를 지원하는가?

Java의 record는 기본적으로 **자동 생성**된 생성자와 메서드만으로 충분하지만, 실무에서는 다음과 같은 상황이 존재합니다.

### Compact 필요
- "필드 전부 받아서 저장"은 유지하되, **검증·전처리만** 하고 싶음
- canonical보다 짧게 쓰기 위해 compact 제공

### Canonical 필요
- 필드 값을 그냥 저장하지 않고 **변환·계산해서 다른 값**을 저장하고 싶음
- 자동 초기화를 완전히 덮어쓰기 위해 canonical 제공

### Custom 필요
- API 사용자가 더 간단히 객체를 만들 수 있도록 **오버로딩, 디폴트 값** 제공
- record도 편의 생성자가 가능해야 해서 custom 제공

---

## 3. 생성자 사용 예시

### Compact constructor 예시
```java
public record UserPageRequest(Integer page, Integer size) {
    public UserPageRequest {
        if (page == null) page = 0;
        if (size == null) size = 10;
    }
}

// 사용 예
var req = new UserPageRequest(null, 20);
// page = 0, size = 20
```

### Canonical constructor 예시
```java
public record UserPageRequest(Integer page, Integer size) {
    public UserPageRequest(Integer page, Integer size) {
        this.page = (page == null) ? 0 : page;
        this.size = Math.min((size == null) ? 10 : size, 100); // 최대 100 제한
    }
}

// 사용 예
var req = new UserPageRequest(5, 150);
// page = 5, size = 100
```

### Custom constructor 예시
```java
public record UserPageRequest(Integer page, Integer size) {
    public UserPageRequest(Integer page) {
        this(page, 10); // 기본 size = 10
    }
}

// 사용 예
var req = new UserPageRequest(3);
// page = 3, size = 10
```

---

## 4. 생성자 선택 가이드

| 생성자 종류 | 특징 | 장점 | 단점 | 추천 상황 |
|-------------|------|------|------|-----------|
| **Compact** | 파라미터 선언 없이 필드명 직접 사용 | 간결, 중복 없음, 검증/가공만 | 초기화 완전 제어 불가 | 기본값 저장 + 간단 검증 |
| **Canonical** | 모든 필드 파라미터 명시, 직접 초기화 | 완전한 초기화 제어 | 중복 코드, 장황함 | 변환/계산 기반 초기화 |
| **Custom** | 일부 필드만 받고 다른 생성자 호출 | 오버로딩/디폴트 값 가능 | 생성자 관리 복잡 | 편의 생성자 제공 |

---

## 5. 설계 철학
- record는 원래 **불변 데이터 홀더**로 설계되었음
- 이상적으로는 생성자 선택지가 필요 없지만, 실무에서는 데이터 검증, 변환, 기본값 제공 등의 요구 존재
- 따라서 **Compact → Canonical → Custom** 순으로 확장 가능한 설계 자유도 제공
