
## 개선전
```java

 @Transactional
  @Override
  public FollowResult startFollowing(FollowCreateRequest followCreateRequest) {
    validateSelfFollow(followCreateRequest.followeeId(), followCreateRequest.followerId());
    validateFollowAlreadyExist(followCreateRequest.followeeId(), followCreateRequest.followerId());
    User follower = getUser(followCreateRequest.followerId());
    User followee = getUser(followCreateRequest.followeeId());

    Follow follow = followRepository.findSoftDeletedByFolloweeIdAndFollowerId(
        followCreateRequest.followeeId(),
        followCreateRequest.followerId()
    ).map(deletedFollow -> {
      deletedFollow.restore();
      return deletedFollow;
    }).orElseGet(() -> new Follow(followee, follower));
    Follow savedFollow = followRepository.save(follow);

    return followMapper.toResult(savedFollow);
  }

```


현재 Race 컨디션이 발생할 수 있다고 말하는 코드, 이유는 뭘까요? 
왜 raceCondition이 발생할 수 있다고 하는 걸까요?, compareAndSet과정이 묶여있지않고 분리되어있기떄문입니다.
validateFollowAlreadyExist → save 사이에 다른 트랜잭션이 끼어들 수 있음

- 문제 시나리오
1. 스레드 A가 validateFollowAlreadyExist()로 “없음”을 확인
2. 거의 동시에 스레드 B도 같은 팔로우 관계가 “없음”을 확인
3. 스레드 A가 save() 호출 → INSERT 실행
4. 스레드 B도 save() 호출 → INSERT 실행
→ 결국 중복 레코드가 DB에 생길 수 있음

---

테스트 코드를 통해 확인해보겠습니다. 
처음에는 트랜잭션을 통해서 막아줄수도 있지 않을까 생각했는데, 못막아 줄 수도 있었을것 같더라구요. 
물론 지금 DB에 (followee, follower)의 유니크 제약 조건이 걸려있지만, 뭐 어플리케이션에서 막을지, DB에서 막을지 어떤 상황에서는 뭘 써야막을 수 있을지 
한번 공부해보자는 마음에서 적어보았습니다. 

1. 유니크 제약조건과 UPSERT 문
2. MVCC
3. 비관적락
4. 트랜잭션만의 한계(트랜잭션 직렬화,  Serializable Isolation)

---

1. 테스트코드 [일단 세가지다 적어보자]
- CountDownLatch: 가장 재현성이 높고 제어가 쉬운 "정확한 동시 출발" 기본 패턴
- CyclicBarrier: "모두 모이면 함께 출발" + 여러 라운드 재사용, 라운드를 반복해 경합 강도를 높여보고 싶은 경우에 유리
- CompletableFuture + startGate: 비동기 합성의 장점 + 동시 출발 보장 결합

```java
package com.stylemycloset.follow.concurrency;

import static org.assertj.core.api.Assertions.assertThat;

import com.stylemycloset.IntegrationTestSupport;
import com.stylemycloset.follow.dto.request.FollowCreateRequest;
import com.stylemycloset.follow.entity.Follow;
import com.stylemycloset.follow.exception.FollowAlreadyExist;
import com.stylemycloset.follow.repository.FollowRepository;
import com.stylemycloset.follow.service.FollowService;
import com.stylemycloset.user.entity.User;
import com.stylemycloset.user.repository.UserRepository;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.dao.DataIntegrityViolationException;

/**
 * 하나의 파일에
 *  - CountDownLatch (ready/startGate/done)
 *  - CyclicBarrier (라운드 반복)
 *  - CompletableFuture + startGate
 *  테스트를 모두 담은 템플릿.
 *
 * 주의: @Test 메서드에 @Transactional 금지!
 */
class FollowConcurrencyTemplateTest extends IntegrationTestSupport {

  @Autowired FollowService followService;
  @Autowired FollowRepository followRepository;
  @Autowired UserRepository userRepository;

  private ExecutorService pool;
  private User follower;
  private User followee;

  @BeforeEach
  void setUp() {
    follower = userRepository.save(new User("팔로워", "f@test.com", "pw"));
    followee = userRepository.save(new User("팔로이", "e@test.com", "pw"));
    // 풀 크기는 시도 횟수 이상 권장
    pool = Executors.newFixedThreadPool(32);
  }

  @AfterEach
  void tearDown() {
    followRepository.deleteAll();
    userRepository.deleteAll();
    pool.shutdownNow();
  }

  private FollowCreateRequest req() {
    return new FollowCreateRequest(followee.getId(), follower.getId());
  }

  // ─────────────────────────────────────────────────────────────────────────────
  // 1) CountDownLatch: 가장 재현성이 높고 제어가 쉬운 "정확한 동시 출발" 기본 패턴
  // ─────────────────────────────────────────────────────────────────────────────
  @Test
  @DisplayName("Latch: 동시에 같은 팔로우 생성 → 결국 1개만 남아야 함")
  void concurrentCreate_withLatch() throws Exception {
    int attempts = 24;

    CountDownLatch ready = new CountDownLatch(attempts);  // 모두 대기선에 섰는지
    CountDownLatch startGate = new CountDownLatch(1);     // 동시에 출발 신호
    CountDownLatch done = new CountDownLatch(attempts);   // 종료 동기화

    AtomicInteger success = new AtomicInteger();
    AtomicInteger duplicates = new AtomicInteger();

    List<Future<?>> futures = new ArrayList<>(attempts);
    for (int i = 0; i < attempts; i++) {
      futures.add(pool.submit(() -> {
        try {
          ready.countDown();
          startGate.await();                // 출발 신호 기다림
          followService.startFollowing(req());
          success.incrementAndGet();
        } catch (FollowAlreadyExist | DataIntegrityViolationException e) {
          duplicates.incrementAndGet();
        } catch (InterruptedException ignored) {
        } finally {
          done.countDown();
        }
      }));
    }

    // 정확히 동시에 출발시키기
    ready.await();
    startGate.countDown();
    done.await();

    // 예외 전파(있으면 여기서 터짐)
    for (Future<?> f : futures) f.get();

    // 검증: 결국 DB에는 1행만
    List<Follow> rows = followRepository.findAll();
    assertThat(rows).hasSize(1);
    assertThat(success.get() + duplicates.get()).isEqualTo(attempts);
  }

  // ─────────────────────────────────────────────────────────────────────────────
  // 2) CyclicBarrier: "모두 모이면 함께 출발" + 여러 라운드 재사용
  //    라운드를 반복해 경합 강도를 높여보고 싶은 경우에 유리
  // ─────────────────────────────────────────────────────────────────────────────
  @Test
  @DisplayName("Barrier: 라운드를 반복하며 동시에 생성 시도 → 결국 1개만 남아야 함")
  void concurrentCreate_withBarrier_multiRounds() throws Exception {
    int parties = 20;      // 참가자 수
    int rounds = 3;        // 라운드 반복 횟수
    CyclicBarrier barrier = new CyclicBarrier(parties);
    AtomicInteger success = new AtomicInteger();
    AtomicInteger duplicates = new AtomicInteger();

    List<Future<?>> futures = new ArrayList<>(parties);
    for (int i = 0; i < parties; i++) {
      futures.add(pool.submit(() -> {
        for (int r = 1; r <= rounds; r++) {
          try {
            // 모든 참가자가 여기 도착할 때까지 대기 → 동시에 통과
            barrier.await();
            followService.startFollowing(req());
            success.incrementAndGet();
          } catch (FollowAlreadyExist | DataIntegrityViolationException e) {
            duplicates.incrementAndGet();
          } catch (InterruptedException | BrokenBarrierException ignored) {
          }
        }
      }));
    }

    for (Future<?> f : futures) f.get();

    List<Follow> rows = followRepository.findAll();
    assertThat(rows).hasSize(1);
    assertThat(success.get() + duplicates.get()).isEqualTo(parties * rounds);
  }

  // ─────────────────────────────────────────────────────────────────────────────
  // 3) CompletableFuture + startGate: 비동기 합성의 장점 + 동시 출발 보장 결합
  // ─────────────────────────────────────────────────────────────────────────────
  @Test
  @DisplayName("CompletableFuture + startGate: 동시에 생성 → 결국 1개만 남아야 함")
  void concurrentCreate_withCompletableFuture_startGate() {
    int attempts = 24;

    CountDownLatch ready = new CountDownLatch(attempts);
    CountDownLatch startGate = new CountDownLatch(1);

    AtomicInteger success = new AtomicInteger();
    AtomicInteger duplicates = new AtomicInteger();

    List<CompletableFuture<Void>> futures = new ArrayList<>(attempts);
    for (int i = 0; i < attempts; i++) {
      futures.add(CompletableFuture.runAsync(() -> {
        try {
          ready.countDown();
          startGate.await();                // 정확한 동시 출발
          followService.startFollowing(req());
          success.incrementAndGet();
        } catch (FollowAlreadyExist | DataIntegrityViolationException e) {
          duplicates.incrementAndGet();
        } catch (InterruptedException ignored) {
        }
      }, pool));
    }

    try {
      // 모두 준비될 때까지
      ready.await();
      // 동시에 출발!
      startGate.countDown();
      // 전부 끝날 때까지
      CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
    } catch (InterruptedException ignored) {
      Thread.currentThread().interrupt();
    }

    List<Follow> rows = followRepository.findAll();
    assertThat(rows).hasSize(1);
    assertThat(success.get() + duplicates.get()).isEqualTo(attempts);
  }
}

```




## 결론