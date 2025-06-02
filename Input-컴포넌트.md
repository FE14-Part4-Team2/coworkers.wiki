# ✅ Input
> 공통 `Input` 컴포넌트입니다. error 여부와 label, suffix 등을 속성으로 받으며, 동적인 스타일링으로 확장성에 유리합니다.

***
## 🔧 Props

Props 이름 | 타입 | 필수 | 설명
-- | -- | -- | --
label | string | ❌ | input과 연결될 label (제목)
error | boolean | ❌ | true : error style 적용
suffix | ReactElement \| null | ❌ | input 영역 내부 button 등 요소 동적 추가
hasTopMargin | boolean | ❌ | 2개 이상 input 사용 시 true로 상단 간격 추가

***
## 💡 컴포넌트 스타일 구조
- prop으로 넘기는 id는 input 태그의 id임과 동시에 label이 있을 경우 htmlFor로 연결됩니다.
- suffix 요소의 크기를 동적으로 받기 위해 input 스타일이 input이 아닌 바깥 div에 적용되어 있습니다.
- input 너비의 경우 부모 요소를 채우도록 설계되어 있으니 바깥 요소로 제어해주세요.
- hasTopMargin은 디자인 시안 상의 기본 고정 간격으로 설정되어 있습니다.
- Error message의 경우 input 컴포넌트 내부가 아닌 ErrorMsg의 별도 컴포넌트가 존재하며 아래 사용 예시를 참고해주세요.

***
## 🧪 사용 예시

```jsx
<Input id="email" label="이메일" placeholder="label만 있는 경우입니다." />

<Input id="email" label="이메일" placeholder="비활성화 상태입니다." disabled />

<Input id="email" label="error" placeholder="error 스타일 적용됩니다." error />
```

<br>

***
## ⚒️ ErrorMsg, PasswordToggle 컴포넌트
> 에러 메시지와 비밀번호 노출 토글 버튼을 컴포넌트로 구현하여 재사용성을 높였으며, Input 컴포넌트 바깥으로 분리하여 단일 책임 원칙을 지킬 수 있도록 하였습니다.

## 💡 컴포넌트 설명
🔹ErrorMsg
* `message` (string) : 표시할 에러 메시지입니다.
* `className` (string) : 커스텀 스타일을 위한 클래스 이름입니다. 기본 간격이 설정되어 있으며, 필요시 수정 가능합니다.

🔹PasswordToggle
* `onToggle` (function) : 버튼 클릭 시 실행될 콜백 함수입니다.
* `isShow` (boolean) : 비밀번호가 현재 보이는 상태인지 여부에 따라 아이콘이 변경됩니다.

## 🧪 사용 예시
```jsx
<Input
  id="password"
  label="비밀번호"
  type={showPassword ? "text" : "password"}
  placeholder="비밀번호를 입력해주세요."
  suffix={
    <PasswordToggle
      onToggle={handlePasswordToggle}
      isShow={showPassword}
    />
  }
/>

<Input
  id="error"
  label="error"
  placeholder="에러입니다."
  error
/>
<ErrorMsg message="기본 에러 메시지입니다." />
```
