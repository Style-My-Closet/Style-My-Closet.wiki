## 1. 상속 방지 (설계 의도 명확화)
```java
public final class BinaryContentNotFoundException extends RuntimeException {
}
```
- **final 클래스**는 더 이상 상속할 수 없습니다.
- 설계자가 **"이 클래스는 완성형이며, 확장하면 안 된다"**라는 의도를 명확히 표현.
- 다른 개발자가 상속을 통해 의도치 않게 동작을 변경하는 것을 방지.
- 주로 다음 경우에 사용:
  - **예외 클래스**
  - **유틸리티 클래스**
  - **불변 객체(Immutable Object)**

---

## 2. 성능 최적화
### 핵심 개념
- **동적 디스패치(Dynamic Dispatch)**  
  런타임에 실제 객체 타입을 확인해 호출할 메서드를 결정하는 방식.  
  → 오버라이딩된 메서드 호출 시 필수적으로 발생.
- **가상 호출(Virtual Call)**  
  메서드를 직접 호출하지 않고, **메서드 테이블(vtable)**을 통해 대상 메서드를 찾아 호출.
- **인라이닝(Inlining)**  
  메서드 호출을 해당 메서드의 본문 코드로 치환하여 호출 오버헤드를 제거하고 추가 최적화 가능.

### 성능상의 이점
- `final` 클래스/메서드는 **재정의 불가** → 호출 대상을 미리 확정 가능.
- 결과:
  - **가상 호출 제거**
  - **인라이닝 최적화** 가능
- 요즘 JVM JIT 컴파일러는 `final` 없이도 대부분 최적화하지만, `final`은 **명시적 힌트** 역할을 함.

---

## 3. 스레드 안전성 (간접적 효과)
```java
public final class ImmutableClass {
    private final String value;

    public ImmutableClass(String value) {
        this.value = value;
    }
}
```
- `final` 자체가 스레드 안전성을 직접 보장하지는 않음.
- 하지만 **불변 객체(Immutable Object)** 구현에서 중요한 역할:
  1. `final` 클래스 → 상속을 통한 상태 변경 메서드 추가 불가
  2. `final` 필드 → 생성자 이후 값 변경 불가
  3. setter 없음 → 외부 변경 불가
- 불변 객체는 상태 변경이 없으므로 **락(lock) 없이도 안전**하게 여러 스레드에서 사용 가능.

---

## 4. 예외 클래스에서 `final`을 권장하는 이유
```java
// ❌ 위험 예시
public class CustomNotFoundException extends BinaryContentNotFoundException {
    @Override
    public String getMessage() {
        return "해킹된 메시지"; // 보안상 위험
    }
}
```
- 예외는 **애플리케이션의 오류 처리 흐름**을 담당.
- 상속 허용 시:
  - 예외 메시지 변경 → **민감 정보 유출 위험**
  - 로깅/모니터링 왜곡 가능성
- 자바 표준 라이브러리 예시:
  - `NullPointerException`, `ArithmeticException` 등 대부분 `final` 선언.
- **안정성과 보안성**을 위해 단순 예외 클래스는 `final` 사용 권장.

---

## 5. 결론
- `final`은 단순히 "상속 금지" 이상의 의미를 가짐.
- 사용 시 기대 효과:
  1. **설계 의도 전달** – 변경 불가 클래스임을 명확히 함
  2. **성능 최적화 가능성** – 호출 대상 확정, 인라이닝 활성화
  3. **간접적 스레드 안전성** – 불변 객체 구현에 유리
  4. **보안 강화** – 예외 클래스 오용 방지
- **원칙**:  
  - 확장이 필요 없는 클래스 → `final` 기본 적용  
  - 재사용·확장이 필요한 경우에만 `final` 제거

