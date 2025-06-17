# ✨ AsyncBoundary 사용 가이드

공통적으로 사용할 수 있는 Suspense + ErrorBoundary 통합 컴포넌트입니다.  
React Query와 함께 사용 가능한 `QueryErrorResetBoundary`도 포함되어 있어, 비동기 컴포넌트 렌더링과 에러 핸들링을 한 번에 처리할 수 있습니다.

---

## ✅ 기본 사용법

```tsx
<AsyncBoundary
  fallback={<SkeletonComponent />}
  errorFallback={({ error, resetErrorBoundary }) => (
    <ErrorFallback
      error={error}
      onRetry={resetErrorBoundary}
      title="데이터를 불러오는 중 오류가 발생했어요"
    />
  )}
>
  <SuspenseComponent />
</AsyncBoundary>
```

- fallback: Suspense 로딩 중 보여줄 컴포넌트 (ReactNode)
- errorFallback: 에러 발생 시 보여줄 컴포넌트
- ReactNode 혹은 ({ error, resetErrorBoundary }) => ReactNode 형태의 함수
- onError (optional): 에러 발생 시 호출할 콜백

# 🧵 React Query useSuspenseQuery와 함께 사용하기

React Query v5 이상에서는 useSuspenseQuery를 활용하면 Suspense 기반 데이터 로딩이 가능합니다. 
AsyncBoundary와 함께 사용하면 로딩/에러 처리가 깔끔해집니다.

```tsx
export const useArticleList = (params?: { ... }) => {
  const query = useSuspenseQuery({
    queryKey: ["articles", params],
    queryFn: () => articleService.getArticleList(params),
    staleTime: STALE_TIME_5_MIN,
    gcTime: GC_TIME_10_MIN,
  });

  return {
    ...query,
    data: query.data?.list ?? [],
    totalCount: query.data?.totalCount ?? 0,
  };
};
```

## 📝 주의사항
- useSuspenseQuery를 사용한 컴포넌트는 반드시 <Suspense>로 감싸야 하며, AsyncBoundary를 통해 함께 처리하는 것이 좋습니다.
- resetErrorBoundary를 활용하면 버튼 등을 통해 재시도 기능 구현이 가능합니다.
- 공통 에러 컴포넌트는 ErrorFallback 등의 이름으로 분리하여 관리하는 것이 좋습니다.