# Modal 컴포넌트 Props



| Prop 이름 | 타입 | 설명 | 기본값 |
|-----------|------|------|--------|
| `title` | `string` | 모달 제목 | - |
| `description` | `string?` | 본문 설명 | `undefined` |
| `children` | `ReactNode?` | 본문 외 삽입할 컴포넌트 | `undefined` |
| `headerImage` | `ReactNode?` | 상단 이미지나 아이콘 | `undefined` |
| `showCloseIcon` | `boolean` | 닫기 아이콘 표시 여부 | `true` |
| `buttonType` | `"single-green" \| "double-white-green" \| "double-white-red"` | 버튼 구성 유형 | `"single-green"` |
| `onConfirm` | `() => void` | 확인 버튼 클릭 시 실행 | `undefined` |
| `confirmText` | `string` | 확인 버튼 텍스트 | `"확인"` |
| `cancelText` | `string` | 취소 버튼 텍스트 | `"취소"` |
| `confirmButtonType` | `"button" \| "submit"` | 확인 버튼의 타입 | `"button"` |
| `onSubmit` | `(e: React.FormEvent) => void` | form 제출 시 실행 함수 | `undefined` |


## ✅ Modal 컴포넌트 사용 예시 모음

> ✨ 위의 예시는 Modal 컴포넌트 사용 방식 중 일부입니다.  
> **상황에 맞게 `title`, `description`, 버튼 구성 및 내부 콘텐츠를 자유롭게 변경하여 사용하셔도 됩니다.**  
> 프로젝트의 목적과 사용자 흐름에 맞는 형태로 유연하게 커스터마이징해주세요!

### 📌 멤버 초대
```tsx
<Modal
  title="멤버 초대"
  description="그룹에 참여할 수 있는 링크를 복사합니다."
  buttonType="single-green"
  confirmText="링크복사"
  onConfirm={onCopy}
/>
```

### 📌 로그아웃 확인
```tsx
<Modal
  title="로그아웃 하시겠어요?"
  buttonType="double-white-red"
  confirmText="로그아웃"
  cancelText="닫기"
  onConfirm={onConfirm}
/>
```


### 📌 비밀번호 변경 (폼 포함)
```tsx
<Modal
  title="비밀번호 변경"
  buttonType="double-white-green"
  confirmText="변경하기"
  cancelText="닫기"
  confirmButtonType="submit"
  onSubmit={onSubmit}
>
  {/* 새 비밀번호 입력 */}
  {/* 비밀번호 확인 입력 */}
</Modal>
```


### 📌 비밀번호 재설정 (닫기 아이콘 없음)
```tsx
<Modal
  title="비밀번호 재설정"
  description="비밀번호 재설정 링크를 보내드립니다."
  buttonType="double-white-green"
  confirmText="링크 보내기"
  cancelText="닫기"
  showCloseIcon={false}
  confirmButtonType="submit"
  onSubmit={onSubmit}
>
  {/* 이메일 입력 */}
</Modal>
```


### 📌 새로운 할 일 목록 추가
```tsx
<Modal
  title="새로운 목록 추가"
  description={`할 일에 대한 목록을 추가하고\n목록별 할 일을 만들 수 있습니다.`}
  buttonType="single-green"
  confirmText="만들기"
  confirmButtonType="submit"
  onSubmit={onSubmit}
>
  {/* 제목, 메모 입력 */}
</Modal>
```


### 📌 회원 탈퇴 확인 (아이콘 포함)
```tsx
<Modal
  title="회원 탈퇴를 진행하시겠어요?"
  description={`그룹장으로 있는 그룹은 자동으로 삭제되고,\n모든 그룹에서 나가집니다.`}
  buttonType="double-white-red"
  cancelText="닫기"
  confirmText="회원 탈퇴"
  onConfirm={onConfirm}
  headerImage={
    <Image
      src="/icons/icon-alert.svg"
      alt="경고 아이콘"
      width={24}
      height={24}
    />
  }
/>
```


### 📌 간단한 목록명 입력용 모달
```tsx
<Modal
  title="할 일 목록"
  buttonType="single-green"
  confirmText="만들기"
  confirmButtonType="submit"
  onSubmit={onSubmit}
>
  {/* 목록명 입력 */}
</Modal>
```


### 📌 사용자 정보 확인 & 이메일 복사 (프로필 이미지 포함)
```tsx
<Modal
  title={name}
  description={email}
  buttonType="single-green"
  confirmText="이메일 복사하기"
  onConfirm={onCopy}
  headerImage={
    <Image
      src={profileImageUrl || "/icons/icon-profile-default.svg"}
      alt="프로필 이미지"
      width={50}
      height={50}
      className="rounded-full object-cover"
    />
  }
/>
```
## ✅ useModalStore (Zustand 상태 관리)

> Zustand를 사용하여 전역에서 모달 상태를 관리하는 store입니다.

### State & Actions

| 이름 | 타입 | 설명 | 기본값 |
|------|------|------|--------|
| `modalType` | `"invite" \| "todo" \| "todo-create" \| "password-reset" \| "profile" \| "delete-account" \| "logout" \| "password-change" \| null` | 현재 열린 모달의 타입 | `null` |
| `isOpen` | `boolean` | 모달이 열려 있는지 여부 | `false` |
| `openModal` | `(type: ModalType) => void` | 지정한 타입의 모달을 여는 함수 | - |
| `closeModal` | `() => void` | 모달을 닫는 함수 | - |

---

### 📌 모달 타입 (`ModalType`)

```ts
type ModalType =
  | "invite"
  | "todo"
  | "todo-create"
  | "password-reset"
  | "profile"
  | "delete-account"
  | "logout"
  | "password-change"
  | null;
```

---

### 🧠 사용 예시

```ts
import { useModalStore } from "@/stores/modalStore";

const { openModal, closeModal, modalType, isOpen } = useModalStore();

// 모달 열기
openModal("logout");

// 모달 닫기
closeModal();
```
