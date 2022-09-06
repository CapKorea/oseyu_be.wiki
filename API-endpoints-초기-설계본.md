## 👤 User Authentication API

| name           | http method | url pattern                                                           | description        | Body (json)                                                   | Response |
|----------------|-------------|-----------------------------------------------------------------------|--------------------|---------------------------------------------------------------|----------|
| 회원가입           | POST        | / oseyou / signup                                                     | 새로운 유저 등록          | id, image, name, password, password_validated, phone, user_id |          |
| 로그인            | POST        | / oseyou / login                                                      | 로그인                | password, user_id                                             |          |
| 로그아웃           | POST        | / oseyou / logout                                                     | 로그아웃               |                                                               |          |

<br>

## 📎 User Management API

| name           | http method | url pattern                                                           | description        | Body (json)                                                   | Response |
|----------------|-------------|-----------------------------------------------------------------------|--------------------|---------------------------------------------------------------|----------|
| 마이페이지          | GET         | / oseyou / mypage                                                     | 마이페이지              | image, name, phone, user_id                                   |          |
| 마이 페이지 수정      | PATCH       | /oseyou / mypage / update                                             |                    |                                                               |          |
| 구인 신청 목록       | GET         | / oseyou / recruitment / recruitment-lists                            | 내 구인 신청 목록         |                                                               |          |
| 구인 신청 관리       | GET         | / oseyou / recruitment / { post-id } / manage                         | 구인 신청 관리 (마감 기능)   |                                                               |          |
| 구직자들 리스트 보기    | GET         | / oseyou / recruitment / { post-id } / manage / lists                 | 구직자들 리스트 보기        |                                                               |          |
| 구직 신청 관리       | GET         | / oseyou / recruitment / { post id } / { application - id } / manage  | 내 구직 신청 목록         |                                                               |          |
| 구직 신청 취소하기     | PATCH       | / oseyou / recruitment / { post id } / { application - id } / manage  | 내 구직 신청 목록         |                                                               |          |
| 북마크 목록         | GET         | / oseyou / bookmark-lists                                             | 내 구직 신청 목록         |                                                               |          |
| 신청내역           |             | / oseyou / application-lists                                          |                    |                                                               |          |



<br>

## 📄 Posts API

| name           | http method | url pattern                                                           | description        | Body (json)                                                   | Response |
|----------------|-------------|-----------------------------------------------------------------------|--------------------|---------------------------------------------------------------|----------|
| 메인페이지          | GET         | / oseyu                                                               | 메인 페이지 (로그인 페이지)   |                                                               |          |
| 검색             | GET         | / oseyu / search                                                      | 검색하기               |                                                               |          |
| 검색 결과          | GET         | / oseyou / search / ?=                                                | 검색하기               |                                                               |          |
| 구인글 목록 보기      | GET         | / oseyou / recruitment / recruitment-lists                            | 구인 글 전체 보기         |                                                               |          |
| 구인글 등록         | POST        | / oseyou / recruitment / new                                          | 구인 글 등록            |                                                               |          |
| 구인글 상세보기       | GET         | / oseyou / recruitment / { post-id }                                  | 구인 글 상세 보기         |                                                               |          |
| 구인글 수정         | PATCH       | / oseyou / recruitment / { post-id }                                  | 구인 글 수정            |                                                               |          |
| 구인글 삭제         | DELETE      | / oseyou / recruitment / { post-id }                                  | 구인 글 삭제            |                                                               |          |


<br>

## ❔ Inquiry API

| name           | http method | url pattern                                                           | description        | Body (json)                                                   | Response |
|----------------|-------------|-----------------------------------------------------------------------|--------------------|---------------------------------------------------------------|----------|
| 문의 목록 보기       | GET         | / oseyou / recruitment / { post-id } / inquiries                      | 구인 글에 대한 문의 목록     |                                                               |          |
| 질문 상세보기        | GET         | / oseyou / recruitment / { post-id } / { inquiry - id }               | 구인 글에 대한 문의 상세 보기  |                                                               |          |
| 질문 등록          | POST        | / oseyou / recruimtnet / { post-id } / inquiries / new                | 구인 글에 대한 질문 등록     |                                                               |          |
| 답변 등록          | POST        | / oseyou / recruitment / { post-id } / { inquiry - id } / answer      | 구인 글의 질문에 대한 답변 등록 |                                                               
| 구직 신청          | POST        | / oseyou / recruitment / { post-id } / apply                          | 구인 글에 대한 신청        |                                                               |          |
| 신청 결제          | GET         | / oseyou / recruitment / { post-id } / { application - id } / payment | 신청 후 결제 페이지        |                                                               |          |
| 구직 신청 상세보기     | GET         | / oseyou / recruitment / { post id } / { application - id }           | 구인 글에 대한 신청        |                                                               |          |






