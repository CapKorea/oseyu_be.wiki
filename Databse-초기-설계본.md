## 🖼️ UML Diagram

<br>

<p align="center"><img src="https://user-images.githubusercontent.com/71310074/188597026-348fc9e5-4a42-468e-8723-b227c86bffe8.png" width="650"></p>

<br>


## 👤 User table ( 사용자 테이블 )

 **name**            | **property** | **description**             
---------------------|--------------|-----------------------------
 **id**              | int, pk      | 유저 고유id값                    
 **user\_id**        | string       | 유저 설정 ID                    
 **password**        | string       | 유저 비밀번호                     
 **phone**           | string       | 유저 전화번호                     
 **image**           | file         | 유저 프로필 사진                   
 **user\_created**   | date         | 가입 날짜                       
 **user\_updated**   | date         | 유저 정보 수정 날짜 \(로그기록\)        
 **recruitment\_id** | foreignkey   | 구인 내역 \(구인등록 tbl과 1:M연결\)   
 **application\_id** | foreignkey   | 구직 신청 기록 \(신청 tbl과 1:M 연결\) 
 **inquiry\_id**     | foreignkey   | 문의 내역 \(문의 tbl과 1:M 연결\)    
 **bookmark\_id**   | foreignkey   |  북마크 내역 \(상품 tbl과 연결\)      


<br>

## 📄 Recruitment table ( 구인글 테이블 )

<center>

 **name**                 | **property** | **description**                             
--------------------------|--------------|---------------------------------------------
 **post\-id**             | pk           | 구직 글 고유id값                                  
 **user\-id**             | foreignkey   | user tbl과 1:1 연결                            
 **work\_name**           | string       | 작업 내용 \(제목\)                                
 **image**                | file         | 이미지 파일 \(몇 개까지 등록 가능?\)                     
 **address**              | string       | 주소 → 주소api 연결                               
 **detailed\_address**    | string       | 상세주소 \(직접 작성\)                              
 **district**            | choice       |  지역구 \(address에서 첫번째 인덱스 따오기 → 도\)          
 **start\_date**          | date         | 작업 시작 일자                                    
 **end\_date**            | date         | 작업 종료 일자                                    
 **start\_time**         | time         | 작업 시작 시간                                    
 **end\_time**            | time         | 작업 종료 시간                                    
 **days\_of\_work**       | int          | 일하는 기간 \(end\_date \- start\_date 계산해도 될듯\) 
 **num\_of\_people**      | int          | 필요 인원 \(고용 인원\)                             
 **daily\_wage**          | int          | 일당 페이                                       
 **lodging\_offered**     | boolean      | 숙소 제공 여부                                    
 **recommended\_lodging** | string       | loding\_offered 가 false인 경우 인근 숙박시설 추천      
 **meal\_offered**        | boolean      | 식사 제공 여부                                    
 **trans\_offered**       | boolean      | 교통 지원 여부                                    
 **contents**             | string       | 상세 설명                                       
 **tags**                 | multiple     | 태그 목록                                       
 **is\_closed**           | boolean      | 마감 되었는지? \(기본으로는 무조건 false로 지정\)            

<br>

## ✋🏻 Application Table

 **name**              | **property** | **description**                                     
-----------------------|--------------|-----------------------------------------------------
 **application\-id**   | pk           | 구직 고유id값                                            
 **user\-id**          | foreignkey   | user tbl과 1:1 연결                                    
 **post\-id**          | foreignkey   | recruitment\-tbl과 1:M 연결                            
 **application\_date** | date         | 신청 날짜                                               
 **is\_paid**          | boolean      | 결제 완료 했는지 안했는지                                      
 **is\_canceled**      | boolean      | 신청 취소 \(기본으로는 false로 설정, 한번 true로 설정되면 결제 tbl도 취소\) 



