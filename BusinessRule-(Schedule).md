# API
## [GET]/, /main 
![1](https://github.com/effourt/calenkit/assets/122263555/dcdcb3d2-0237-4a5f-85a7-c36a507e4396)
- 메인 페이지
  - 권한 있는 일정을 캘린더에 출력
  - 사이드바 버튼 클릭 시 일정, 즐겨찾기, 휴지통 리스트 출력
  - 로그인 ID값을 받아 알람, 일정, 즐겨찾기, 휴지통 리스트 main.html(VIEW)에게 전달
- 입력값 : none
- 리턴값 : calendar/main.html

## [GET]/list
![1](https://github.com/effourt/calenkit/assets/122263555/24b08a92-7492-4f9e-838a-b8ba2515e1af)
- 메인 페이지 데이터
  - 권한 있는 일정 모두를 AJAX로 받아 main.html(VIEW)로 전달
  - FullCalendar 라이브러리 형태(시작일, 종료일, 제목, url)로 map값 전달
- 입력값 : none
- 리턴값 : mapList(List<Map>)

## [GET]/schedules
- 일정 상세 페이지
- 입력값
- 출력값

## [PATCH]/schedules/write
- 일정 수정
- 입력값
- 출력값

## [GET]/schedules/load
- 일정 상세 페이지에 DB 값을 AJAX 형태로 전달
- 입력값
- 출력값

## [GET]/schedules/add
- 일정 추가
- 입력값
- 출력값

## [GET]/schedules/recyclebin
- 일정 휴지통으로 이동
- 입력값
- 출력값

## [GET]/schedules/delete
- 일정 영구적으로 삭제
- 입력값
- 출력값

## [GET]/schedules/restore
- 일정 휴지통에서 복원
- 입력값
- 출력값

## [GET]/schedules/bookmark
- 일정 즐겨찾기 등록/해제
- 입력값
- 출력값

## [GET]/schedules/scroll-bookmark
- 즐겨찾기 일정 리스트(무한 스크롤)에서 페이지 요청
- 입력값
- 출력값

## [GET]/schedules/scroll-schedule
- 일정 리스트(무한 스크롤)에서 페이지 요청
- 입력값
- 출력값

## [POST]/schedules/search-schedule
- 키워드와 필터로 일정 검색
- 입력값
- 출력값

## [POST]/schedules/search-recyclebin
- 키워드로 휴지통에서 일정 검색
- 입력값
- 출력값