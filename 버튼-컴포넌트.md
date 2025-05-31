# Button

버튼 공통 컴포넌트입니다. 크기(size), 색상(variant), 상태(disabled) 등의 속성을 지원합니다.  
Tailwind 기반으로 사이즈와 스타일을 동적으로 적용하며, 재사용성과 확장성을 고려해 설계되었습니다.

---

## Props


| Props 이름     | 타입                                   | 기본값      | 설명                             |
|----------------|----------------------------------------|-------------|----------------------------------|
| `label`        | `string`                               | (필수)      | 버튼 내부에 표시할 텍스트        |
| `variant`      | `"primary"` \| `"secondary"` \| `"danger"` \| `"ghost"`    | (필수)      | 버튼의 색상 스타일 |
| `tone`         | `"default"` \| `"dark"` \| `"darker"`  | `"default"` | 색상 계열 (톤)                   |
| `state`        | `"default"` \| `"disabled"`            | `"default"` | 버튼 활성화 여부 구분           |
| `size`         | `"sm"` \| `"md"` \| `"floating-sm"` \| `"floating-md"`     | `"md"`      | 버튼 크기                        |
| `icon`         | `ReactNode`                            | `Optional`         | 버튼 내부 좌/우에 표시할 아이콘   |
| `iconPosition` | `"left"` \| `"right"`                  | `"left"`    | 아이콘 위치                      |
| `className`    | `string`                               | `Optional`         | Tailwind 클래스 커스터마이징     |
| 기타           | `...HTMLButtonElement` 기본 속성       |      `Optional`       | `onClick`, `type`, `disabled` 등 |
---

## 스타일 시스템

- 버튼 스타일은 내부적으로 `SizeMap`, `StyleMap`을 통해 관리됩니다.
- 컬러는 `tailwind.config.ts`에 정의된 색상 토큰을 기반으로 적용됩니다.
- 반응형 너비는 사용하는 쪽에서 직접 제어합니다.

---

## 사용 예시

```tsx
<Button size="md" variant="primary">
  생성하기
</Button>

<Button size="sm" variant="white" fullWidth disabled>
  완료
</Button>

<Button size="floating-md" icon={<CheckIcon />} iconPosition="left">
  완료 취소하기
</Button>
```