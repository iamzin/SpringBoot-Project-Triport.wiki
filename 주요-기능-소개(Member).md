## 📌 Member
#### Profile, Promotion Mail, Grade

<br>

 - - -

<br>

### **✔️ Profile - <code>image</code>, <code>nickname</code>, <code>password</code> 변경**
- 프로필 이미지 변경
- 프로필 닉네임 변경
- 비밀번호 변경

<br>

### **📷 적용**

<details>
<summary>이미지</summary>
<div markdown="1">
<img width="800" alt="MemberProfile" src="https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/MemberProfile.png">
</div>
</details>

<br>

- - -

<br>

### **✔️ Trilog 작성 유도 - Mail**
- Trils 보다 진입장벽이 높은 Trilog 작성 유도를 위한 promotion mail 발송 기능
- Trils 영상에 좋아요 클릭 시, 좋아요가 5개인 경우 해당 Trils의 작성자를 <code>member_promotion_history</code> table에 기록 및 mail 발송
- mail 내용과 발송 처리를 mailUtil 파일로 분리하고, <br> @Async 비동기 처리로 응답 속도 향상 <code>**10s -> 0.7s**</code> 

<br>

### **📷 적용**

<details>
<summary>이미지</summary>
<div markdown="1">
<img width="800" alt="TrilsPromotionMail" src="https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/TrilsPromotionMail.png">
</div>
</details>

<br>

### **💻 code**
<details>
<summary>MemberMailService.java</summary>
<div markdown="1">

```java
@Transactional
    public void sendPromotion(Long postId) throws IOException, MessagingException {
        Post post = postRepository.findById(postId).orElseThrow(
                () -> new IllegalArgumentException("해당하는 post가 존재하지 않습니다.")
        );

        Long likeNum = post.getLikeNum();
        Member author = post.getMember();
        MemberPromotion memberPromotion = memberPromotionRepository.findByMember(author);
        boolean isEnabled = memberPromotion.isTrilsFiveLikePromo();

        if (likeNum == 5 && !isEnabled) {
            mailUtil.trilsPromoMail(author);
            memberPromotion.updateTrilsPromo(author, true);
        }
    }
```

</div>
</details>


<details>
<summary>MailUtil.java</summary>
<div markdown="1">

```java
@Async
    public void trilsPromoMail(Member member) throws MessagingException, IOException {
        MailHandler mailHandler = new MailHandler(mailSender);
        String nickname = member.getNickname();

        // 받는 사람
        mailHandler.setTo(member.getEmail());
        // 보내는 사람
        mailHandler.setFrom(fromMail);
        // 제목
        mailHandler.setSubject("[TRIPORT] 회원님의 Trils 영상이 HOT 해요! 😍");
        // 내용 (HTML Layout)
        String htmlContent ="<p>" +
                "<img src='cid:trils_promo' style='height:480px' align='left' hspace='15'>" +
                "<span style='font-size: large'; color: black'>" +
                "<img src='cid:triport_logo' style='width:200px'> <br><br><br>" +
                "안녕하세요, 여행의 설레임 <span style='color: #1f70de; font-weight: bold'>TRIPORT✈️</span> 입니다! <br>" +
                nickname+"님의 <span style='color: #1f70de; font-weight: bold'>Trils</span> <span style='font-weight: bold'>영상 좋아요가 벌써 5개에요!😆🎉</span><br><br><br>" +
                "다른 <span style='font-weight: bold'>TRAVELER</span>분들이 영상 속 이야기를 궁금해 하시는 것 같아요~<br>" +
                "<span style='font-weight: bold'>특별했던 "+nickname+"님의 여행을 <span style='color: #1f70de; font-weight: bold'>Trilog</span>에 기록해 주세요!</span><br>" +
                "멋진 추억을 다른 분들과 공유하면서 좋은 에너지를 나누어주시기 바랍니다!🥰 <br><br><br>" +
                "<span style='font-weight: bold'>(속닥속닥) <span style='color: #1f70de; font-weight: bold'>Trilog</span>에 여행 이야기를 기록하면, " +
                "<span style='color: #FD574A; font-weight: bold'>TRAVEL Editor로 Level Up!</span> 해드려요..!🤫</span> <br><br><br>" +
                "<a href='https://triport.kr' style='font-weight: bold'>💙️"+nickname+"님의 Trils 반응 보고, Trilog 작성하러 가기!💙</a>" +
                "<br> <br>" +
                "</span>" +
                "<p>";
        mailHandler.setText(htmlContent, true);
        // 이미지 삽입
        mailHandler.setInline("triport_logo", "static/triport_logo.png");
        mailHandler.setInline("trils_promo", "static/trils_promo.png");

        mailHandler.send();
    }
```

</div>
</details>

<br>

- - -

<br>

### **✔️ Grade - Trilog 작성 개수에 따른 레벨업 제도**
- Trilog 작성 개수에 따라 TRAVEL Editor, TRAVEL Master로 레벨업하여 흥미 유발
- Trilog 작성 완료 시, Trilog 작성 개수가 1개인 경우, 3개인 경우 각각 Editor, Master로 레벨업 및 알럿으로 안내

<br>

### **💻 code**
<details>
<summary>MemberService.java</summary>
<div markdown="1">

```java
@Transactional
    public String GradeupMember(Member member) {
        List<Board> boardList = boardRepository.findByMember(member);
        Long boardNum = (long) boardList.size();

        MemberGradeUp memberGradeUp = memberGradeUpRepository.findByMember(member);

        final String subMsg = "no change";

        if (boardNum == 1) {
            memberGradeUp.gradeUpMember(member, TRAVEL_EDITOR);
            member.updateGrade(TRAVEL_EDITOR);
            return "TRAVEL Editor";
        } else if (boardNum == 3) {
            memberGradeUp.gradeUpMember(member, TRAVEL_MASTER);
            member.updateGrade(TRAVEL_MASTER);
            return "TRAVEL Master";
        }

        return subMsg; //board create 메소드 ResponseDto의 파라미터로 추가
    }
```

</div>
</details>

<br>

### **📷 적용**
<details>
<summary>이미지</summary>
<div markdown="1">
<img width="800" alt="MemberGrade" src="https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/MemberGradeUp.png">
</div>
</details>

<br>

- - -

<br>

### **✔️ 개선 사항**

<br>

### 🗓 예정
<code>완료</code> <code>2021.06.04</code> <br>
> <code>~2021.06.06</code> <br>
> - Trilog 작성 유도 - Mail: 스케줄러를 통해 <code>member_promotion_history</code> table에서 발송 완료(trils_promo == true)인 기록 삭제

※ 서버 반영 후 확인 필요

<br>

<code>완료</code> <code>2021.06.01</code> <br>
> <code>~2021.06.01</code> <br>
> - 프로필 이미지와 닉네임을 한 번의 API 요청으로 처리

<br>
<br>