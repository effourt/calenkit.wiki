# 개요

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

### [GET] /mypage/check-password2
- 새 비밀번호 형식 유효성 검사

### [GET] /mypage/check-password
- 새 비밀번호 재입력 확인

### [POST] /mypage/modify-pw
- 새 비밀번호 변경
---

### [GET] /mypage/delete
- 계정 삭제 페이지로 이동 (팝업창)

### [GET] /mypage/check-id
- 기존 아이디 일치 검사

### [POST] /mypage/delete
- 탈퇴 회원으로 상태 변경(0)

