# 로그인
### 이메일 입력(loginId) 후 검증
- URL : [POST] /login/check
- 입력값 : 이메일(loginId)
- 반환값 : loginType (PASSWORD_LOGIN, CODE_LOGIN, JOIN_LOGIN 중 하나)
- 이메일 존재 여부 검증 후 '비밀번호 입력창', '로그인 코드 입력창', '회원가입 코드 입력창' 출력
![image](https://github.com/effourt/calenkit/assets/107570140/730a6def-88b8-479b-8975-66f8dbbe75d0)

### 비밀번호로 로그인
- URL : [POST] /login/password
- 입력값 : 비밀번호(memPw)
- 반환값 : (성공 시) OK
![image](https://github.com/effourt/calenkit/assets/107570140/ecaf251a-888e-4d01-a76b-8b3de6cb0e9c)

### 로그인 코드로 로그인
- URL : [POST] /login/login-code
- 입력값 : 로그인 코드(loginCode)
- 반환값 : (성공 시) OK
- 로그인 코드는 입력한 이메일로 전송
![image](https://github.com/effourt/calenkit/assets/107570140/13a3e22d-f3df-4c36-bede-3d56b1876c12)

### 회원가입 코드로 회원가입 후 로그인
- URL : [POST] /login/register-code
- 입력값 : 회원가입 코드(registerCode)
- 반환값 : (탈퇴회원의 재회원가입일 경우) RE_JOIN, (첫 회원가입인 경우) JOIN
- 재회원가입인 경우, 탈퇴회원 상태를 일반회원으로 변경하고 바로 로그인
- 첫 회원가입인 경우, 회원가입창으로 이동
![image](https://github.com/effourt/calenkit/assets/107570140/6909ec90-cf6b-41ac-bd08-1d38261831c7)

### 비밀번호 찾기
- URL : [POST] /login/initialize-code
- 입력값 : 비밀번호 초기화 코드(initializeCode)
- 반환값 : (성공 시) OK
- 비밀번호를 초기화하고 로그인
***
# 회원가입
- URL : [POST] /join
- 입력값 : 아이디(memId), 프로필 이미지(profileImage), 비밀번호(memPw), 닉네임(memName)
- 반환값 : (성공 시) OK
- 아이디는 정상적인 절차를 밟으면 자동 입력, 비밀번호는 필수 입력, 프로필 이미지와 닉네임은 선택 입력
![image](https://github.com/effourt/calenkit/assets/107570140/e4de6081-5200-4f98-9786-e7f911e34225)