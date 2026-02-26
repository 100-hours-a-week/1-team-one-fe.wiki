# **좋아요 기능을 위한 Optimistic Updates**

이 기능은 moments 좋아요 버튼에 React Query의 Optimistic Update 패턴을 구현하여, 서버 응답을 기다리지 않고 사용자에게 즉각적인 UI 피드백을 제공한다. 

### 후보 - useOptimistic / react query optimistic update guide (캐시를 직접 설정 후 정합성 검사)

- useOptimistic 은 뭐고 tanstack query 의 optimistic guide는 어떤 차이가 날까?

: tanstack query optimistic 가이드는 tanstack query 가 주력으로 하는 서버 상태 중심의 데이터 정합성을 중점적으로 활용하는 optimistic update 에 대한 가이드이다. 

반면 리액트 19 에서 제공하는 useOptimistic 은 ui 상태 중심의 유틸성 훅이었다. 

⇒ 데이터 정합성이 중요하지 않다면 (ex. 한 부분에서만 상태가 바뀌어서 정합성이 그렇게 중요치 않다면) 간단한 UseOptimistic 을 사용해도 될 것 같았다. 

### **왜 Optimistic Updates인가?**

**이전**: 클릭과 UI 업데이트 사이 200-500ms 지연 (API 응답 대기) 

**이후**: 0-10ms 즉각적인 UI 피드백 (optimistic 캐시 업데이트 방식을 사용)

이는 체감 성능과 사용자 경험을 크게 향상시켜 앱이 훨씬 반응적으로 느껴지게 한다. 

### **데이터 흐름**

```
사용자 클릭
    ↓
onMutate (Optimistic Update)
    ├─ 진행 중인 쿼리 취소
    ├─ 현재 상태 저장 (스냅샷)
    ├─ 즉시 캐시 업데이트
    └─ 스냅샷과 함께 context 반환
    ↓
API 호출 (백그라운드)
    ↓
성공 경로:
    onSuccess → 서버 응답과 동기화
    onSettled → 일관성을 위한 invalidate

에러 경로:
    onError → 스냅샷으로 롤백
    onSettled → 일관성을 위한 invalidate
```

invalidate 처리는 현재 프로젝트에서 과도하여 제거하고 그냥 ui 업데이트만 하는 상태이다. 

⇒ 더 나아가 추후 useOptimistic 방식을 조합하여 ui - useOptimistic 
/ 서버 정합성 또는 에러 핸들링 측면에서는 react query 사용하고자 한다. 이를 통해 cache 만 사용했을 때보다 즉각적 반응을 기대하고 있다. 

## 공용 훅/헬퍼로 분리

좋아요 외에도 form 에 적용하여 즉각적 반응을 이끌어내고자 하기 때문에 공용으로 분리했다. 

### **Shared**

**위치**: `src/shared/lib/react-query/`

### **Feature Layer (도메인 로직)**

**위치**: `src/features/moments-like/model/`

moments 특정 비즈니스 로직:

- `optimistic-update-helpers.ts`: InfiniteData 구조 헬퍼
- `useLikePostMutationOptions.ts`: moments-list용 mutation 옵션

**왜 like-updater는 Shared에?**

- 좋아요는 여러 feature에서 재사용되는 공통 패턴
- 게시물, 댓글, 북마크 등 모두 같은 로직 사용
- Feature간 의존성 방지를 위해

### **사용 흐름**

1. Shared에서 공통 패턴 가져오기 (`createSingleOptimisticHandlers`, `createLikeUpdater`)
2. Feature에서 도메인별 헬퍼 구현 (InfiniteData 조작 등)
3. API hook에서 조합하여 사용

### **공용 Helper 라이브러리**

코드 중복을 제거하고 재사용성을 높이기 위해 optimistic update 패턴을 공용 helper로 추상화했습니다.

### **핵심 API**

**단일 객체용** (PostDetailDataType, CommentDataType 등):

```tsx
import { createSingleOptimisticHandlers, createLikeUpdater } from '@/src/shared/lib/react-query';

const optimisticHandlers = createSingleOptimisticHandlers({
  queryClient,
  queryKey: ['post', postId],
  updater: createLikeUpdater<PostDetailDataType>(),
  onSuccessCallback: (responseData, variables) => {
    // 선택적: 서버 응답으로 추가 동기화
  },
});

const { mutate } = useLikePostMutation(optimisticHandlers);
```

**InfiniteData용** (목록, 피드 등):

```tsx
import {
  createInfiniteOptimisticHandlers,
  createInfiniteItemUpdater,
} from '@/src/shared/lib/react-query';

const updater = createInfiniteItemUpdater(
  (page) => page.posts, // 페이지에서 아이템 배열 추출
  (post) => post.postId, // 아이템 ID 추출
  (post) => ({
    // 아이템 업데이트
    ...post,
    isLiked: !post.isLiked,
    likeCount: post.isLiked ? post.likeCount - 1 : post.likeCount + 1,
  }),
);

const handlers = createInfiniteOptimisticHandlers({
  queryClient,
  queryKeys: [['moments-list']],
  updater: (data, variables) => updater(data, variables.postId),
});
```

### **핵심 파일**

### **`optimistic-update-helpers.ts`**

InfiniteData 구조를 안전하게 업데이트하기 위한 헬퍼 함수:

- `updatePostLikeInInfiniteData()`: 페이지네이션된 데이터에서 좋아요 상태를 불변하게 업데이트
- `findPostInInfiniteData()`: 모든 페이지에서 특정 게시물을 찾음

### **`useLikePostMutationOptions.ts`**

React Query mutation 라이프사이클 핸들러:

mutationOptions 를 미리 정의해둬서 optimistic update 사용 시 option 으로 넣어주면 되도록 개발했다. 

- `onMutate`: optimistic update를 적용하고 스냅샷 저장
- `onError`: 실패 시 스냅샷으로 롤백
- `onSuccess`: 서버 응답과 캐시 동기화
- `onSettled`: invalidation으로 최종 일관성 보장

## **동작 방식**

### **1. 사용자가 좋아요 버튼 클릭**

컴포넌트에서 `useLikePostMutation` 호출:

```tsx
const { mutate } = useLikePostMutation();
mutate({ postId: 123, isLiked: false });
```

### **2. onMutate - Optimistic Update**

```tsx
// race condition 방지를 위해 진행 중인 쿼리 취소
await queryClient.cancelQueries({
  queryKey: MOMENTS_LIST_QUERY_KEYS.root(),
});

// 모든 moments-list 쿼리 가져오기 (모든 필터/페이지)
const queryCache = queryClient.getQueriesData({
  queryKey: MOMENTS_LIST_QUERY_KEYS.root(),
});

// 롤백을 위한 스냅샷 저장
const previousQueries = queryCache.map(([queryKey, data]) => ({
  queryKey,
  data,
}));

// 각 쿼리를 optimistic하게 업데이트
queryCache.forEach(([queryKey, data]) => {
  const post = findPostInInfiniteData(data, postId);
  if (!post) return;

  const newIsLiked = !isLiked;
  const newLikeCount = newIsLiked ? post.likeCount + 1 : Math.max(0, post.likeCount - 1);

  const updatedData = updatePostLikeInInfiniteData(data, postId, {
    isLiked: newIsLiked,
    likeCount: newLikeCount,
  });

  queryClient.setQueryData(queryKey, updatedData);
});

return { previousQueries }; // 롤백을 위한 Context
```

### **3. API 호출 (백그라운드)**

Mutation 함수 실행:

```tsx
mutationFn: async ({ postId, isLiked }) => {
  const liked = !isLiked;
  return togglePostLikeFn(postId, { liked });
};
```

### **4. Success - 서버와 동기화**

```tsx
onSuccess: (data, variables) => {
  const queryCache = queryClient.getQueriesData({
    queryKey: MOMENTS_LIST_QUERY_KEYS.root()
  });

  queryCache.forEach(([queryKey, cachedData]) => {
    const updatedData = updatePostLikeInInfiniteData(
      cachedData,
      postId,
      { isLiked: data.isLiked, likeCount: ... }
    );
    queryClient.setQueryData(queryKey, updatedData);
  });
}
```

### **5. Error - 롤백**

```tsx
onError: (error, variables, context) => {
  context?.previousQueries.forEach(({ queryKey, data }) => {
    queryClient.setQueryData(queryKey, data);
  });
};
```

### **6. Settled - 최종 일관성**

```tsx
onSettled: () => {
  void queryClient.invalidateQueries({
    queryKey: MOMENTS_LIST_QUERY_KEYS.root(),
  });
};
```

### **해당 방식의 단점**

1. **증가된 복잡도**: 단순한 invalidation 대비 더 많은 코드 유지보수
2. **일시적 불일치**: UI가 서버와 잠시 다를 수 있는 기간
    - `onSettled` invalidation으로 완화
3. **캐시 업데이트 오버헤드**: InfiniteData 구조 순회
    - 네트워크 지연 시간 절약에 비하면 무시할 수 있음
4. **상태 동기화**: optimistic update가 서버 로직과 일치하도록 보장 필요
    - 현재 구현: toggle 로직은 간단함 (증가/감소)