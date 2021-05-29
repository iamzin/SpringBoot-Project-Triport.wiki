## 📌 Trilog (블로그)
> Trills와 다르게 맛집이나 명소의 자세한 정보를 적어 다른 유저들과 공유할 수 있습니다.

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
> - 벌크성 수정 쿼리로 반복된 쿼리 제거
> - 사용하지 않는 이미지 비동기 삭제