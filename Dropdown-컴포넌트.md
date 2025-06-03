# 🪂 DropDown 컴포넌트

`DropDown` 컴포넌트는 Coworkers 서비스에서 프로필 등 메뉴를 펼치기 위한 드롭다운 UI를 제공합니다.  
트리거(버튼), 메뉴, 메뉴 항목의 하위 컴포넌트로 분리되어 있으며,  
외부 클릭 시 자동으로 닫히는 UX를 지원합니다.

---

## 🏗️ 컴포넌트 구조

- **DropDown**  
  외부에서 감싸는 루트 컴포넌트.  
  `useClickOutside` 훅으로 바깥 클릭 시 닫힘 처리.
- **DropDown.Trigger**  
  드롭다운을 여는 버튼.  
  클릭/호버 애니메이션, 토글 아이콘 포함.
- **DropDown.Menu**  
  실제 펼쳐지는 메뉴 컨테이너.  
  열린 상태에서만 렌더링, 스타일/위치 지정.
- **DropDown.Item**  
  메뉴 내부 단일 항목.  
  클릭/호버 애니메이션 제공.

---

## 🔧 Props

### DropDown

| 이름      | 타입                | 필수 | 설명                                      |
| --------- | ------------------- | ---- | ----------------------------------------- |
| onClose   | `() => void`        | ✅   | 외부 클릭 등으로 드롭다운이 닫힐 때 호출  |
| children  | `ReactNode`         | ✅   | 트리거, 메뉴 등 하위 컴포넌트             |

### DropDown.Trigger

| 이름      | 타입                | 필수 | 설명                                      |
| --------- | ------------------- | ---- | ----------------------------------------- |
| children  | `ReactNode`         | ✅   | 버튼 내부 콘텐츠 (주로 프로필/닉네임 등)  |
| onClick   | `() => void`        | ✅   | 클릭 시 호출, 드롭다운 열기/닫기 토글     |
| isOpen    | `boolean`           | ✅   | 현재 드롭다운이 열렸는지 여부             |

### DropDown.Menu

| 이름      | 타입                | 필수 | 설명                                      |
| --------- | ------------------- | ---- | ----------------------------------------- |
| children  | `ReactNode`         | ✅   | 드롭다운 메뉴 항목                        |
| isOpen    | `boolean`           | ✅   | 메뉴가 열려 있을 때만 렌더링              |
| className | `string`            | ❌   | 추가 커스텀 스타일링용 클래스             |

### DropDown.Item

| 이름      | 타입                | 필수 | 설명                                      |
| --------- | ------------------- | ---- | ----------------------------------------- |
| children  | `ReactNode`         | ✅   | 메뉴 항목 내용                            |
| onClick   | `() => void`        | ❌   | 항목 클릭 핸들러                          |
| className | `string`            | ❌   | 추가 커스텀 클래스                        |

---

## 💡 주요 특징

- **외부 클릭 감지** : 메뉴 외부 클릭 시 자동 닫힘 (`useClickOutside`)
- **framer-motion 기반 애니메이션** :  
  - 메뉴 오픈/클로즈, 항목 hover/클릭 등 자연스러운 UI 효과  
- **조합형 구조** :  
  - `DropDown.Trigger`, `DropDown.Menu`, `DropDown.Item`을 자유롭게 조합  
- **Tailwind 스타일링** :  
  - 일관성 있는 z-index/배경/테두리

---

## 🧪 사용 예시 - trigger 있는 버전

```tsx
import DropDown from "@/components/DropDown";
import { useState } from "react";

function MyProfileMenu({ user, onLogout }) {
  const [open, setOpen] = useState(false);

  return (
    <DropDown onClose={() => setOpen(false)}>
      <DropDown.Trigger onClick={() => setOpen(!open)} isOpen={open}>
        {user.name}
      </DropDown.Trigger>
      <DropDown.Menu isOpen={open}>
        <DropDown.Item onClick={() => {/* 팀 참여 */}}>팀 참여하기</DropDown.Item>
        <DropDown.Item onClick={() => {/* 히스토리 이동 */}}>마이 히스토리</DropDown.Item>
        <DropDown.Item onClick={() => {/* 계정 설정 */}}>계정 설정</DropDown.Item>
        <DropDown.Item onClick={onLogout}>로그아웃</DropDown.Item>
      </DropDown.Menu>
    </DropDown>
  );
}

---

## 🧪 사용 예시 - trigger 없는 버전
```tsx
 <DropDownMenu
        isOpen={isOpen}
        className="w-[8.5rem] absolute mt-2 right-0 text-center"
      >
        <DropDownItem>
          <Link href="/myhistory">마이 히스토리</Link>
        </DropDownItem>
        <DropDownItem>
          <Link href="/join">팀 참여</Link>
        </DropDownItem>
        <DropDownItem>
          <Link href="/user-setting">계정 설정</Link>
        </DropDownItem>
        <DropDownItem>로그아웃</DropDownItem>
      </DropDownMenu>

