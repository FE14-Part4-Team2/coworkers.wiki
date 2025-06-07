# ✅ Toast
> 토스트 팝업 컴포넌트 입니다. Info, success, error 3가지 스타일을 지원하며 직관적인 피드백으로 UX 향상에 도움됩니다.

***
## 🔧 Props

Props 이름 | 타입 | 필수 | 설명
-- | -- | -- | --
message | string | ✅ | 토스트 팝업에 노출될 메세지 입니다.
type | 'success' \| 'error' \| 'info' | default = 'info' | 타입에 따라 아이콘, 스타일이 변경됩니다.

***
## 💡 컴포넌트 구조
- 기본적으로 화면 기준 중앙 하단에 위치합니다.
- info, success, error 타입에 따라 아이콘 및 텍스트 컬러가 변경됩니다.
- Toast Store의 showToast 함수를 호출하여 사용합니다.
- 토스트 팝업 노출 2초 후 hide 됩니다.

***
## 🧪 사용 예시

```jsx
const { showToast } = useToastStore();

showToast("성공 예시입니다.", "success");

showToast("에러 예시입니다.", "error");

showToast("기본 스타일입니다.", "info");
```
