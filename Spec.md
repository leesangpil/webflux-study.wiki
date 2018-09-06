# spec
## user
- 회원 가입
- 로그인
- 회원 정보 수정
- 회원 탈퇴
- 관리자 권한 / 유저 권한

## post
- 글 작성, 수정, 삭제
- 페이징
- 검색
- my 페이지


## flow chart

최초 가입되지 않은 유저 접근시
1. 피드(공개게시물)
2. 로그인 / my / 글작성 클릭시 -> login페이지 -> sign-up 페이지
가입된 유저 접근시
1. 피드(공개게시물)
2. 로그인 / my / 글작성 클릭시 -> login페이지


## model

### user
- username (notnull)
(4~12, 영소만, 업데이트 불가)
- password (notnull)
(4~12, 영 대,소,숫자, 특문 모두 가능)
- email (notnull, defalt = "webflux@study.com")
(있으면, email 형식 valid, 없으면 default)
- active (notnull)
(default = true, 탈퇴시 false)
- role (notnull)
(default = user, 관리툴로 admin 조정 가능)



### post
- title (notnull)
(1~20)
- content (notnull)
(1~300)
- creator
(위의 username과 동일)
- open
(default = true)
- delete
(default = false)

