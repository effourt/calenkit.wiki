# 개요
### 회원의 비밀번호
- 회원가입 시 MEMBER 테이블에 회원객체가 저장됩니다.
- 회원가입의 종류는 이메일로 회원가입 혹은 소셜(카카오) 인증 후 회원가입 2가지가 있습니다.
- 이메일로 회원가입 : 비밀번호가 필수입력값입니다.
- 소셜로 회원가입 : 비밀번호가 필수입력값이 아닙니다. 즉, 비밀번호 컬럼에 NULL 이 저장됩니다.
- 어떠한 경로든 회원가입을 완료한 회원은 향후 회원의 비밀번호 변경이 가능해야합니다.

# API
### [GET] /mypage
- 마이 페이지로 이동

### [POST] /mypage/modify-image
- 마이 페이지에서 이미지 변경
- 입력값
  - 회원 이미지(memImage)

### [GET] /mypage/check-name
- 닉네임 유효성 검사
- 입력값
  - 회원 이름(memName)

### [POST] /mypage/modify-name
- 닉네임 변경
- 입력값
  - 회원 이름(memName)

---
### [GET] /mypage/modify-pw
- 패스워드 변경 페이지로 이동 (팝업창)

### [GET] /mypage/check-pw
- 기존 비밀번호 일치 검사
- 입력값
  - 회원 비밀번호(memPw)

### [GET] /mypage/check-password2
- 새 비밀번호 형식 유효성 검사
- 입력값
  - 회원의 새로운 비밀번호(password1)

### [GET] /mypage/check-password
- 새 비밀번호 재입력 확인
- 입력값
  - 회원의 기존 비밀번호(memPw)
  - 회원의 새로운 비밀번호(password1)
  - 회원의 재입력한 비밀번호(password2)


### [POST] /mypage/modify-pw
- 새 비밀번호 변경
- 소셜로 회원가입한 회원은 현재 비밀번호가 null일 수 있습니다. 즉, 현재 비밀번호가 null일 경우 검증없이 비밀번호 등록 가능합니다.
- 반면 현재 비밀번호가 존재 할 경우는 passwordEncoder 검증 후 비밀번호 등록 가능합니다.
- 입력값
  - 회원의 기존 비밀번호(memPw)
  - 회원의 새로운 비밀번호(password1)
---

### [GET] /mypage/delete
- 계정 삭제 페이지로 이동 (팝업창)

### [GET] /mypage/check-id
- 기존 아이디 일치 검사
- 입력값
  - 회원 아이디(memId)

### [POST] /mypage/delete
- 탈퇴 회원으로 상태 변경(0)
- 입력값
  - 회원 아이디(memId)
