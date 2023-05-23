# 개요
### 관리자의 전제조건
- 관리자는 MEMBER 테이블의 MEM_STATUS 값이 9 입니다.
- 관리자는 로그인이 완료되면 관리자 페이지로 이동합니다.
- 관리자는 회원의 상태만 관리합니다.
- 즉, 관리자는 회원들의 일정상세 내용은 확인할 수는 없습니다.
# API

### [GET] /admin
- 관리자 페이지로 이동

### [GET] /admin/list
- keyword에 해당하는 아이디 검색 
- 입력값
  - 키워드(keyword)

### [PATCH] /admin/update
- 해당 아이디의 권한 변경 
- 입력값
  - 회원 아이디(memId)
  - 변경할 회원의 상태(memStatus)

### [DELETE] /admin/delete
- 입력값
  - 삭제할 회원 아이디 리스트(memIdList)

