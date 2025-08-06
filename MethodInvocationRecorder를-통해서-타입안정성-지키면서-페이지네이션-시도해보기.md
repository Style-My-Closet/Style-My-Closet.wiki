[작성 예정]  MethodInvocationRecorder vs 리플렉션 vs 하드코딩 vs SealedRecord
원하는 것, Pagable의 Order객체를 보고 그 필드명의 인스턴스의 값을 nextCursor에 넣습니다.


예시만 작성

## 1. MethodInvocationRecorder
1. MethodInvocationRecorder
2. PropertyPath
3. TypedSort
4. ExampleMatcher

```java
import org.springframework.data.util.MethodInvocationRecorder;
import java.util.function.Function;

public record FollowListResponse<T>(
    List<T> data,
    String nextCursor,
    String nextIdAfter,
    Boolean hasNext,
    Integer totalCount,
    String sortBy,
    String sortDirection
) {

    public static FollowListResponse<FollowResult> from(
        List<FollowResult> followResults,
        Slice<Follow> follows,
        Function<Follow, ? extends Comparable<?>> sortPropertyRef
    ) {
        // 정렬 정보 추출
        String sortBy = extractSortBy(sortPropertyRef);
        String sortDirection = extractSortDirection(follows);

        // 커서 생성
        String nextCursor = extractNextCursor(follows, sortPropertyRef);
        String nextIdAfter = extractNextIdAfter(follows);

        return new FollowListResponse<>(
            followResults,
            nextCursor,
            nextIdAfter,
            follows.hasNext(),
            null,
            sortBy,
            sortDirection
        );
    }

    private static String extractSortBy(Function<Follow, ?> sortPropertyRef) {
        return MethodInvocationRecorder.forProxyOf(Follow.class)
            .record(sortPropertyRef)
            .getPropertyPath()
            .orElse(null);
    }

    private static String extractSortDirection(Slice<Follow> follows) {
        return follows.getPageable().getSort().stream()
            .findFirst()
            .map(order -> order.getDirection().toString())
            .orElse(null);
    }

    private static String extractNextCursor(
        Slice<Follow> follows,
        Function<Follow, ? extends Comparable<?>> sortPropertyRef
    ) {
        if (!follows.hasNext() || follows.getContent().isEmpty()) {
            return null;
        }
        Follow lastFollow = follows.getContent().get(follows.getContent().size() - 1);
        return sortPropertyRef.apply(lastFollow).toString();
    }

    private static String extractNextIdAfter(Slice<Follow> follows) {
        if (!follows.hasNext() || follows.getContent().isEmpty()) {
            return null;
        }
        Follow lastFollow = follows.getContent().get(follows.getContent().size() - 1);
        return lastFollow.getId().toString();
    }
}
```

----

**타입 안정성(type safety)**은 보통 컴파일러가 잘못된 타입/참조를 잡아주는 능력

Order에서는 무조건 String이 들어가는데, String이면 타입안정성?, 
그니깐, Order에서 나온 필드명 == Follow에 있는 필드명이랑 일치를 해야되는, 이게 이름이 바뀌면 어쩔 수 없이 맞는 필드가 없어서 default 값에 들어가던가 해야되는데, 너무 안전하지 않다. enum으로 한다고해도 필드명이 바뀌는걸 반영해주진 않으니깐, 

Sort sort = Sort.by(QFollow.follow.createdAt.getMetadata().getName()); 이걸로 한다면? 
근데 DTO나 매퍼에서 QFollow이거 사용해도되나? -> 이게 가능좋은 해법인것 같은데? 

```java
public final class FollowFields {
    public static final String CREATED_AT = QFollow.follow.createdAt.getMetadata().getName();
    public static final String ID = QFollow.follow.id.getMetadata().getName();
}
```

추출해서 주는 것도 괜찮아보이긴하네요



