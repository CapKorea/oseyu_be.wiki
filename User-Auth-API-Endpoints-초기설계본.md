## 👤 User Authentication API

| name           | http method | url pattern                                                           | description        | Body (json)                                                   | Response |
|----------------|-------------|-----------------------------------------------------------------------|--------------------|---------------------------------------------------------------|----------|
| 회원가입           | POST        | / signup                                                     | 새로운 유저 등록          | id, image, name, password, password_validated, phone, user_id |          |
| 로그인            | POST        | / login                                                      | 로그인                | password, user_id                                             |          |
| 로그아웃           | POST        | / logout                                                     | 로그아웃               |                                                               |          |