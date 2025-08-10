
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








## 개선안