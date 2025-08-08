# SSE 전송 서비스 설계 리뷰 (동시성·CAP·CAS 확장판)

## 1. 문제 상황
SSE 연결 및 이벤트 전송을 위해 사용자별 Emitter/Event 목록을 관리해야 함.  
목표는 **MAX 개수(cap) 제한**을 지키면서 **동시성 안전**하게 추가·삭제하는 것.

### 잠재 문제
- **레이스 컨디션**: 다중 스레드 환경에서 동시에 `add`/`remove` 시 cap 규칙 깨짐
- **데이터 구조 손상**: 스레드 세이프하지 않은 컬렉션 사용 시 내부 배열/링크 깨짐

---

## 2. 자료구조 비교

### ConcurrentLinkedDeque
- **타입**: 락프리(Non-blocking) 양방향 큐
- **원리**: **CAS(Compare-And-Swap)** 기반의 노드 링크 변경
- **성질**:
  - `addLast()`, `pollFirst()` 등 **단일 연산은 원자적(선형화 가능)** → 동시에 호출돼도 **컨테이너는 안전**
  - 단, `size 확인 → 삭제 → 추가` 같은 **복합 규칙은 원자 아님** → cap 인바리언트는 별도 임계구역 필요
- **적합도**: 쓰기(추가/삭제)가 빈번한 환경에서 성능 안정적

### CopyOnWriteArrayList
- **타입**: 내부 **락 기반** 스레드 세이프 리스트
- **원리**: **수정 시 전체 배열 복사**
- **성질**:
  - `add()`, `remove()` 같은 **각 호출은 스레드 세이프**(ReentrantLock)
  - 하지만 **복합 규칙**(size→remove→add)은 원자 아님 → cap 깨질 수 있음
  - 쓰기 빈번 시 **복사 오버헤드**로 성능 저하 심각
- **적합도**: **읽기 많고 쓰기 드문** 경우에만 적합

---

## 3. Cap 인바리언트
**정의**: `size <= MAX` 조건이 **항상** 유지되는 불변식(Invariant)

### 왜 깨지나 (예시)
```java
// T1, T2 두 스레드가 동시에 진입
if (list.size() >= MAX) {   // 둘 다 MAX 관측
    list.remove(0);         // T1 remove → size=MAX-1
}                           // T2 remove → size=MAX-2
list.add(x);                // 둘 다 add → size가 MAX+0 또는 MAX+1 (깨질 수 있음)
```
- **원인**: `size 확인 → 제거 → 추가` 사이에 **다른 스레드**가 개입할 수 있음(TOCTOU 레이스)
- **해결**: 해당 로직을 **하나의 임계구역**으로 묶거나, **카운터+CAS**로 원자화

---

## 4. “`addLast()`와 `pollFirst()`를 동시에 호출해도 안전한가?”
- **ConcurrentLinkedDeque**에서는 **예**.  
  두 연산 모두 CAS로 **각자 원자적**이기 때문에, 동시에 호출되어도 **컨테이너의 구조는 깨지지 않음**(선형화 가능).
- 하지만 **비즈니스 규칙(예: cap ≤ MAX)** 까지 자동으로 지켜주진 않음.  
  → cap 보장은 별도의 임계구역/원자 API로 설계해야 함.

반면 **스레드 세이프가 아닌** `ArrayList`/`LinkedList`에서 `add/remove`를 동시에 수행하면:
- `size++ / --size` 같은 **원자 아닌 RMW**(Read-Modify-Write) 중간 상태가 노출
- 포인터/배열 밀기(copy) 중간에 다른 수정이 끼어들어 **구조 파손**(NPE, AIOOBE, 무한 루프 등)

---

## 5. 왜 CAS(Compare-And-Swap)가 필요했나?
### 문제 배경
- 전통적인 락(`synchronized`/`ReentrantLock`)은 **경합 시 블로킹** + **컨텍스트 스위칭 비용** + **우선순위 역전** 문제가 있음.
- 고성능 서버에서 **짧고 빈번한 수정 연산**을 위해 락 없이도 **원자성**을 보장할 방법이 요구됨.

### CAS 아이디어
- **한 번 읽은 값이 아직 그대로면** 새로운 값으로 **원자적으로 교체**(compare-and-swap)
- 실패하면 **짧게 재시도** → 락 없이도 **선형화 가능한 단일 연산** 구현 가능
- JVM은 `Unsafe`/`VarHandle` 등을 통해 CAS를 노출, JDK 동시성 컬렉션들이 이를 활용

### CAS의 한계
- **ABA 문제**(중간에 A→B→A로 바뀌면 동일로 인식) → 태그/스탬프(예: `AtomicStampedReference`)로 보완
- **스핀/재시도 비용** → 경합 심하면 비용 증가(그래도 락 경합보단 나은 경우 多)
- **복합 규칙은 직접 해결 못 함** → 여전히 고수준 설계(임계구역/트랜잭션/STM 등)가 필요

---

## 6. 어떤 JDK 자료구조가 CAS를 쓰나?
- **CAS 사용(락프리/낮은 락)**  
  - `ConcurrentLinkedQueue` / `ConcurrentLinkedDeque` ✅  
  - `ConcurrentHashMap` (버킷 삽입, resize 일부 경로에 CAS/striped locking 혼합) ✅  
  - `AtomicInteger/Long/Reference` 계열 ✅  
  - `ConcurrentSkipListMap/Set` (레벨/인덱스 노드 CAS 기반, 일부 구간 락 없이 동작) ✅  
  - `StampedLock` 자체는 CAS라기보다 낙관적 읽기/버전 기반
- **락 기반**  
  - `CopyOnWriteArrayList` / `CopyOnWriteArraySet` → 내부 **ReentrantLock** 사용  
  - `Collections.synchronized*` 래퍼 → 전역 모니터 락  
  - `Vector`, `Hashtable` → 메서드 전체 `synchronized`

**요점**: CAS 컬렉션은 **단일 연산의 원자성**을 락 없이 보장하지만, **복합 인바리언트**(cap 등)는 여전히 별도 설계가 필요.

---

## 7. 락 설계(하드캡 vs 소프트캡)

### A. Per-User Lock (하드캡: 절대 MAX 초과 금지)
```java
private final Map<Long, Object> userLocks = new ConcurrentHashMap<>();
private final Map<Long, ConcurrentLinkedDeque<SseInfo>> userEvents = new ConcurrentHashMap<>();
private static final int MAX = 30;

public void appendWithCapHard(Long userId, SseInfo info) {
    var q = userEvents.computeIfAbsent(userId, k -> new ConcurrentLinkedDeque<>());
    var lock = userLocks.computeIfAbsent(userId, k -> new Object());
    synchronized (lock) {
        while (q.size() >= MAX) q.pollFirst(); // 먼저 잘라내고
        q.addLast(info);                       // 그 다음 추가
    }
}
```
- 같은 userId만 직렬화 → **항상 size ≤ MAX 보장**
- 다른 userId는 병렬 처리

### B. 락프리 소프트캡 (잠깐 초과 허용, 최종 수렴)
```java
public void appendWithCapSoft(Long userId, SseInfo info) {
    var q = userEvents.computeIfAbsent(userId, k -> new ConcurrentLinkedDeque<>());
    q.addLast(info);                   // 단일 연산 원자적
    while (q.size() > MAX) q.pollFirst(); // 초과분 제거 → 최종적으로는 ≤ MAX
}
```
- 빠르고 간단, 대부분의 실무 시나리오에 충분
- “절대 초과 금지” 요구가 있으면 A를 선택

### C. (고급) 카운터 + CAS (락 없이 “거의 하드캡”)
```java
private final Map<Long, AtomicInteger> counts = new ConcurrentHashMap<>();

public void appendWithCapCAS(Long userId, SseInfo info) {
    var q = userEvents.computeIfAbsent(userId, k -> new ConcurrentLinkedDeque<>());
    var c = counts.computeIfAbsent(userId, k -> new AtomicInteger());
    for (;;) {
        int cur = c.get();
        if (cur >= MAX) {
            if (q.pollFirst() != null) { c.decrementAndGet(); continue; }
        }
        if (c.compareAndSet(cur, cur + 1)) { // 슬롯 확보
            q.addLast(info);
            break;
        }
    }
}
```
- 완전한 하드캡과 거의 유사, 락 없음
- 구현 복잡, 드물게 count/실제 size 불일치 가능 → 주기적 reconcile로 보완 가능

---

## 8. 실전 규칙 (SSE 서비스)
1. **컬렉션 노출 금지**: 내부 컬렉션 참조를 외부에 주지 말고,  
   `appendEventWithCap(userId, info)` 같은 **원자 API**로만 수정 허용
2. **전송 경로 통일**: 전송은 **하나의 Sender**가 담당(`@Retryable/@Recover`), connect/replay/notify 모두 동일 경로
3. **멱등성**: 전송 키(idempotencyKey)로 중복 전송 차단, DB 저장은 UNIQUE+UPSERT
4. **cap 방식 선택**: 메모리 보호면 소프트캡, 절대 규칙이면 per-user 락

---

## 9. 결론 (면접 답변 포인트)
- “**단일 연산의 스레드 세이프**와 **복합 인바리언트 보장**은 별개다.”
- “저는 **CAS 기반 컬렉션(ConcurrentLinkedDeque)**로 구조적 안전을 확보하고,  
  **cap 인바리언트는 per-user 임계구역(또는 카운터+CAS)**로 보장했습니다.”
- “복잡도/성능/요구 수준에 따라 **하드캡 vs 소프트캡**을 선택 가능하게 구성했습니다.”
"""