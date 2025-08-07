## ✅ `@Slf4j`가 하는 일

```java
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class MyService {
    public void doSomething() {
        log.info("Hello, world!");
    }
}
```

### 👉 위 코드는 컴파일 타임에 다음과 같이 변환됨:

```java
public class MyService {
    private static final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger(MyService.class);

    public void doSomething() {
        log.info("Hello, world!");
    }
}
```

즉, Lombok은 다음 두 가지를 **자동 생성**합니다:

1. `private static final Logger log = LoggerFactory.getLogger(클래스명.class);`
2. `log` 변수 사용을 가능하게 해줌

---

## ❌ 인터페이스에서는 왜 안 되나?

```java
@Slf4j
public interface MyInterface {
    default void hello() {
        log.info("Hi"); // ❌ 컴파일 에러: Cannot find symbol 'log'
    }
}
```

### 이유:
- 인터페이스에 `private static final` 필드는 둘 수 있지만, Lombok은 **인터페이스에는 `log` 필드를 자동 생성하지 않음**
- → `log`가 없으므로 `log.info()` 호출 불가능

---

## ✅ 인터페이스에서 쓰고 싶다면?

직접 선언하세요:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public interface MyInterface {
    Logger log = LoggerFactory.getLogger(MyInterface.class);

    default void hello() {
        log.info("인터페이스에서도 가능!");
    }
}
```

---

## 🔬 Lombok 생성 코드 확인 방법

IntelliJ에서 Lombok이 어떻게 코드를 생성하는지 확인하려면:

1. `@Slf4j` 붙은 클래스에 커서를 둔 상태에서 `⌘ + F12` (mac) / `Ctrl + F12` (win)
2. 또는 "Show Bytecode / Decompile" 기능 (`⇧ + ⌘ + A` → `Show bytecode`)
3. `log` 필드가 자동으로 생긴 걸 볼 수 있음

---

## 💡 다른 로깅 어노테이션도 있다

| 어노테이션 | 로깅 API |
|------------|----------|
| `@Slf4j` | SLF4J |
| `@Log4j2` | Log4j2 |
| `@CommonsLog` | Apache Commons |
| `@Log` | Java Util Logging |

Lombok이 제공하는 여러 로깅 어노테이션 중에서 가장 많이 쓰는 건 `@Slf4j`입니다.
"""