# 🦴 Skeleton 컴포넌트

`Skeleton` 컴포넌트는 데이터를 불러오는 동안 화면의 레이아웃을 유지하면서, 사용자에게 로딩 중임을 시각적으로 알려주는 UI 요소입니다. 뷰가 갑작스럽게 등장하거나 깜빡이는 현상을 방지해서 부드러운 사용자 경험을 제공할 수 있습니다.

## 🏗️ 컴포넌트 구조
- `div` 요소에 `animate-pulse` 클래스를 적용해서 로딩 애니메이션 부여
- 테마에 맞는 배경색 제공
- `rounded`로 모서리 둥글게 처리
- `className`으로 높이, 너비, margin 등을 커스터마이징 가능

## 🔧 Props

Props 이름 | 타입 | 필수 | 설명
-- | -- | -- | --
`className` | `string` | 선택 | Tailwind 클래스를 추가로 전달하여 Skeleton의 크기나 스타일링을 지정합니다.

## 💡 주요 특징
- 로딩 중인 상태에 시각적 피드백 제공
- Tailwind 클래스 기반의 유연한 커스터마이징
- 기본 뼈대만 제공하고 레이아웃은 사용자가 결정할 수 있음

## 🧪 사용 예시
```tsx
<Skeleton className="w-40 h-10" />
<Skeleton className="w-full h-16 rounded-xl" />
```