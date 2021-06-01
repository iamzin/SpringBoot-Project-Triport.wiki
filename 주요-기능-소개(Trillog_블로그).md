## 📌 Trilog (블로그)

### ✔️게시물, 댓글, 대댓글 CRUD
> - 게시물 검색 및 필터(좋아요, 최신순) 적용 기능
> - 조회 시 페이징 기능
> - 영속성 전이(CascadeType.REMOVE)를 통해 하위 항목 연쇄 삭제

### ✔️게시물, 댓글, 대댓글 좋아요

### ✔️TUI 에디터 이미지 업로드
> - 에디터 상 이미지 업로드 시 S3 CloudFront Url 응답
> ![](https://images.velog.io/images/cowlsdnr77/post/344bedeb-994d-46ec-b592-37d94212cc5a/%EC%BA%A1%EC%B2%98.PNG)


### 성능 개선 사항
> - Fetch Join으로 JPA N+1 문제 해결
![](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trillog/N+1.PNG)
> - 벌크성 수정 쿼리로 반복된 쿼리 제거
![](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trillog/bulk_query.PNG)
> - 사용하지 않는 이미지 비동기 삭제
![](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trillog/async_image_delete.PNG)
> - RestController 전사적으로 ExceptionHandler 도입
![](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trillog/exceptionHandler.PNG)
> - 요청에 대한 유효성 검증 추가
![](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trillog/validation_dto.PNG)
![](https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/trillog/validation_params.PNG)

### 사용자 피드백 반영 예정 사항
> - 게시글 목록 조회 시 이미지 원본 파일이 로드되면서 네트워크 사용량이 크다 
>> 🛠 AWS Lambda 또는 imgscalr 라이브러리를 사용하여 thumbNail 리사이징 작업을 진행할 예정
> - 게시글 작성 시 이미지 크기 조절이 어렵다는 의견
>> 🛠 TUI 에디터에서 이미지 업로드 시 입력 가능한 description을 통해 이미지 크기를 입력 받아 처리할 예정 