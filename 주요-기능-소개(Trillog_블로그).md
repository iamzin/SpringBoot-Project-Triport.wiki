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
<details>
<summary>Fetch Join으로 JPA N+1 문제 해결</summary>
<div markdown="1">

```java
    @EntityGraph(attributePaths = ("member"))
    Slice<Board> findByTitleContainingOrDescriptionContaining(String title, String description, Pageable pageable);
```

</div>
</details>

<br>

<details>
<summary>벌크성 수정 쿼리로 반복된 쿼리 제거</summary>
<div markdown="1">

```java
    @Modifying
    @Query("delete from BoardImageInfo i where i.member = :member and i.board = :board and i.shouldBeDeleted = true")
    void bulkDeleteImageInfoFromUpdate(@Param("member") Member member, @Param("board") Board board);
```

</div>
</details>

<br>

<details>
<summary>사용하지 않는 이미지 비동기 삭제</summary>
<div markdown="1">

```java
    @Async
    public void deleteImg(String currentFilePath) throws IOException {
        if (!"".equals(currentFilePath) && currentFilePath != null) {
            boolean isExistObject = s3Client.doesObjectExist(bucket, "image/"+currentFilePath);

            if (isExistObject) {
                s3Client.deleteObject(bucket, "image/"+currentFilePath);
            } else {
                throw new IOException("해당 이미지 파일이 존재하지 않습니다.");
            }

        } else {
            throw new IOException("해당 이미지 파일이 존재하지 않습니다.");
        }
    }
```

</div>
</details>

<br>

<details>
<summary>RestController 전사적으로 ExceptionHandler 도입</summary>
<div markdown="1">

```java
    @RestControllerAdvice
    public class CustomExceptionHandler {

     @ExceptionHandler(MethodArgumentNotValidException.class)
     public ResponseDto handleValidationExceptions(MethodArgumentNotValidException exception) {
         String errorMessage = exception.getBindingResult()
                 .getAllErrors()
                 .get(0)
                 .getDefaultMessage();

         return new ResponseDto(false, errorMessage, 400);
     }

     @ExceptionHandler(ConstraintViolationException.class)
     public ResponseDto handleConstraintViolation(ConstraintViolationException exception) {
         exception.printStackTrace();
         return new ResponseDto(false, exception.getMessage(), 400);
     }

     @ExceptionHandler(value = { IllegalArgumentException.class })
     public ResponseDto handleApiRequestException(IllegalArgumentException exception) {
         exception.printStackTrace();
         return new ResponseDto(false, exception.getMessage(), 400);
     }

     @ExceptionHandler(value = { IOException.class })
     public ResponseDto handleApiRequestException(IOException exception) {
         exception.printStackTrace();
         return new ResponseDto(false, exception.getMessage(), 500);
     }

     @ExceptionHandler(value = { MessagingException.class })
     public ResponseDto handleApiRequestException(MessagingException exception) {
         exception.printStackTrace();
         return new ResponseDto(false, exception.getMessage(), 400);
     }
}
```

</div>
</details>

<br>

<details>
<summary>요청에 대한 유효성 검증 추가</summary>
<div markdown="1">

```java
    @GetMapping("/api/all/boards")
    public ResponseDto getBoardList(@Min(value=1, message = "페이지는 1보다 커야합니다.") @RequestParam int page,
                                    @Pattern (regexp = "likeNum|createdAt", message = "likeNum 또는 createdAt과 일치해야 합니다") @RequestParam String filter,
                                    @RequestParam String keyword) {
        return boardService.getBoardList(page, filter, keyword);
    }
```
```java
@Getter
@Setter
public class BoardRequestDto {
    @NotBlank(message = "제목을 입력해 주세요.")
    private String title;
    @NotBlank(message = "내용을 입력해 주세요.")
    private String description;
    @NotBlank(message = "주소를 입력해 주세요.")
    private String address;
    private List<ImageResponseDto> imageUrlList;
}
```

</div>
</details>

<br>

### 사용자 피드백 반영 예정 사항
> - 게시글 목록 조회 시 이미지 원본 파일이 로드되면서 네트워크 사용량이 크다 
>> 🛠 AWS Lambda 또는 imgscalr 라이브러리를 사용하여 thumbNail 리사이징 작업을 진행할 예정
> - 게시글 작성 시 이미지 크기 조절이 어렵다는 의견
>> 🛠 TUI 에디터에서 이미지 업로드 시 입력 가능한 description을 통해 이미지 크기를 입력 받아 처리할 예정 