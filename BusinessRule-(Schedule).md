# API
## 개요
- 리턴값 중 String은 "", 객체(Map, List ...)는 ''로 표현

## [GET]/, /main 
![1](https://github.com/effourt/calenkit/assets/122263555/dcdcb3d2-0237-4a5f-85a7-c36a507e4396)
- 메인 페이지
  - 권한 있는 일정을 캘린더에 출력
  - 사이드바 버튼 클릭 시 일정, 즐겨찾기, 휴지통 리스트 출력
  - 로그인 ID값을 받아 알람, 일정, 즐겨찾기, 휴지통 리스트 main.html(VIEW)에게 전달
- 입력값 : none
- 리턴값 : "calendar/main.html"

## [GET]/list
![1](https://github.com/effourt/calenkit/assets/122263555/24b08a92-7492-4f9e-838a-b8ba2515e1af)
- 메인 페이지 데이터
  - 권한 있는 일정 모두를 AJAX로 받아 main.html(VIEW)로 전달
  - FullCalendar 라이브러리 형태(시작일, 종료일, 제목, url)로 map값 전달
- 입력값 : none
- 리턴값 : 'mapList'

## [GET]/schedules
![1](https://github.com/effourt/calenkit/assets/122263555/4a012c10-a93c-4e8f-a180-b9ba97800710)
- 일정 상세 페이지
  - queryString으로 현재 일정 번호를 받아와 일정 및 동행 정보 출력
- 입력값 : none
- 리턴값 : "calendar/detail.html"

## [PATCH]/schedules/write
- 일정 상세 페이지 수정
  - 제목, 날짜, 상태, 내용을 전달 받아 UPDATE 처리
  - 최소 1개 이상의 항목에서 변경 감지 시 Controller로 값(Schedule 객체) 전달
- 입력값 : 제목(SC_TITLE), 시작일(SC_SDATE), 종료일(SC_EDATE), 상태(SC_PROGRESS), 내용(SC_CONTENT) 중 최소 1개 이상의 값
- 리턴값 : "success"

## [GET]/schedules/load
![1](https://github.com/effourt/calenkit/assets/122263555/601ed6ef-b04f-4f9e-bceb-a82b6558efac)
- 일정 상세 페이지 중 내용(SC_CONTENT)에 DB 값을 AJAX로 전달
- 입력값 : none
- 리턴값 : 'SC_CONTENT'

## [GET]/schedules/add
![1](https://github.com/effourt/calenkit/assets/122263555/499a219c-fbf3-44c9-9401-1de21537677d)
- 일정 생성
  - 캘린더의 원하는 날짜 칸 클릭 시 일정 생성, 해당 일정으로 이동
- 입력값 : none
- 리턴값 : "redirect:/schedules?scNo="+'scNo'

## [GET]/schedules/recyclebin
![1](https://github.com/effourt/calenkit/assets/122263555/f4eaf5b0-88b1-4490-aa61-2b7926e07da4)
- 일정 휴지통으로 이동
  - 해당 일정 휴지통으로 이동 후 메인 페이지 캘린더에 미출력 처리, 메인 페이지로 이동
- 입력값 : 휴지통 아이콘 클릭
- 리턴값 : "redirect:/"

## [GET]/schedules/delet
![1](https://github.com/effourt/calenkit/assets/122263555/0a146537-104a-48c3-baba-ab151253242b)
- 휴지통에서 해당 일정 영구적으로 삭제 후 메인 페이지로 이동
- 입력값 : 삭제 버튼 클릭
- 리턴값 : "redirect:/"

## [GET]/schedules/restore
![2](https://github.com/effourt/calenkit/assets/122263555/5b047e20-87c2-480a-8969-72a2bc449095)
- 휴지통에서 해당 일정 휴지통에서 복원 후 메인 페이지로 이동
- 입력값 : 복원 버튼 클릭
- 리턴값 : "redirect:/"

## [GET]/schedules/bookmark
![2](https://github.com/effourt/calenkit/assets/122263555/16be3c54-1b9e-4e23-bd48-7b4e995536ca)
- 일정 즐겨찾기 등록/해제
  - 즐겨찾기 등록/해제 여부에 따라 즐겨찾기 아이콘이 변경(노란색별/회색별)
- 입력값 : 즐겨찾기 버튼 클릭
- 리턴값 : "redirect:/schedules?scNo="+'scNo'

## [GET]/schedules/scroll-bookmark
![1](https://github.com/effourt/calenkit/assets/122263555/b3c93075-9463-49e7-9e4f-5e308c687176)
- 즐겨찾기 일정 리스트(무한 스크롤)에서 페이지 요청
  - 한 페이지에 최대 10개의 일정 값만 전달
  - 즐겨찾기 일정 총 페이지 수(bookmarkTotalPageCount), 즐겨찾기 일정 객체 리스트(bookmarkList) 전달
  - 현재 페이지가 마지막 페이지일 경우 페이지 요청 미실행
- 입력값 : 스크롤이 바닥에 닿을 때 이벤트 감지
- 리턴값 : 'map'

## [GET]/schedules/scroll-schedule
![image](https://github.com/effourt/calenkit/assets/122263555/3d7817c2-0bc6-4c23-ad3c-05ca19f7bd21)

. . .

![image](https://github.com/effourt/calenkit/assets/122263555/7d26b8ed-2f56-4e9c-a74a-4303f8b477a6)
- 일정 리스트(무한 스크롤)에서 페이지 요청
  - 한 페이지에 최대 10개의 일정 값만 전달
  - 일정 총 페이지 수(totalPageCount), 일정 객체 리스트(scheduleList) 전달
  - 현재 페이지가 마지막 페이지일 경우 페이지 요청 미실행
- 입력값 : 스크롤 바가 바닥에 닿을 때 이벤트 감지
- 리턴값 : 'map'

## [POST]/schedules/search-schedule
- 키워드와 필터로 일정 검색
  - 한 페이지에 최대 10개의 일정 값만 전달 
  - 검색 일정 총 페이지 수(searchTotalPageCount), 검색 일정 객체 리스트(searchList) 전달
  - 현재 페이지가 마지막 페이지일 경우 페이지 요청 미실행
- 입력값 : 스크롤 바가 바닥에 닿을 때 이벤트 감지
- 리턴값 : 'map'

## [POST]/schedules/search-recyclebin
- 키워드로 휴지통에서 일정 검색
  - 한 페이지에 최대 10개의 일정 값만 전달
  - 휴지통 일정 총 페이지 수(recyclebinTotalPageCount), 휴지통 일정 객체 리스트(recyclebinList) 전달
  - 현재 페이지가 마지막 페이지일 경우 페이지 요청 미실행
- 입력값 : 스크롤 바가 바닥에 닿을 때 이벤트 감지
- 리턴값 : 'map'