## 📌 Login
#### **Spring Security & JWT 기반 인증/인가**

<br>

<img alt="LoginAPIReissue" src="https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/JWT.png">

<br>

- - - 

<br>

### ✔️ Spring Security
- JWT를 사용하기 때문에 session STATELESS 처리

<!-- <br>

### **🔎 구조**
<details>
<summary>Spring Security Architecture</summary>
<div markdown="1">
<img width="800" alt="Token Logic" src="">
</div>
</details> -->

<br>

- - -

<br>

### ✔️ JWT - Access Token, Refresh Token
- Access Token 만료 시, Refresh Token을 통해 재발급
- 짧은 주기의 Access Token 재발급으로 탈취 위험 보완
- Expire Time: Access Token <code>30분</code>, Refresh Token <code>7일</code>

<br>

### **💻 code**
<details>
<summary>AuthBasicService.java</summary>
<div markdown="1">

```java
@Transactional
    public ResponseDto login(AuthLoginReqeustDto authLoginReqeustDto, HttpServletResponse response) {
        // 0. Member 존재 여부 확인
        memberRepository.findByEmail(authLoginReqeustDto.getEmail()).orElseThrow(
                () -> new IllegalArgumentException("해당하는 사용자를 찾을 수 없습니다.")
        );

        // 1. Login 시 입력한 ID/PW를 기반으로 AuthenticationToken 생성
        UsernamePasswordAuthenticationToken authenticationToken =
                new UsernamePasswordAuthenticationToken(authLoginReqeustDto.getEmail(), authLoginReqeustDto.getPassword());

        // 2. 실제로 비밀번호 검증이 이루어지는 부분
        //    authenticate method가 실행될 때, CustomuserDetailService에서 만들었던 loadUserByUsername method 실행
        Authentication authentication = authenticationManagerBuilder.getObject().authenticate(authenticationToken);

        // 3. 인증 정보 authentication을 기반으로 JWT token 생성
        TokenDto tokenDto = tokenProvider.generateTokenDto(authentication);

        // 4. RefreshToken 저장
        RefreshToken refreshToken = RefreshToken.builder()
                .email(authentication.getName())
                .value(tokenDto.getRefreshToken())
                .build();

        refreshTokenRepository.save(refreshToken);

        // 5. header에 token 담고, memberInfo return
        return tokenToHeaders(authentication, tokenDto, response);
    }
```

</div>
</details>

<br>

- - -

<br>

### ✔️ OAuth2 - Kakao
- Login 로직에 맞추어 Access Token + Refresh Token 발급 및 강제 로그인 처리

<br>

### **💻 code**
<details>
<summary>AuthKakaoService.java</summary>
<div markdown="1">

```java
public ResponseDto kakaoLogin(String authorizedCode, HttpServletResponse response) {

        // Kakao OAuth2를 통해 Kako 사용자 정보 조회
        KakaoUserInfo userInfo = kakaoOAuth2.getUserInfo(authorizedCode);
        Long kakaoId = userInfo.getId();
        String kakaoEmail = userInfo.getEmail();
        String kakaoNickname = userInfo.getNickname();
        String kakaoProfileImgUrl = userInfo.getProfileImgUrl();

        // DB에 중복된 Kakao User가 있는지 확인
        Member kakaoUser = memberRepository.findByKakaoId(kakaoId)
                .orElse(null);

        if (kakaoUser == null) {
            Member sameMember = null;
            // kakaoEmail이 이미 가입된 Member인 경우, kakaoId만 업데이트 처리
            if (memberRepository.existsByEmail(kakaoEmail)) {
                sameMember = memberRepository.findByEmail(kakaoEmail).orElseThrow(
                        () -> new IllegalArgumentException("해당 Kakao email로 회원을 찾을 수 없습니다.")
                );
                kakaoUser = sameMember;
                kakaoUser.updateKakoId(kakaoId);
            } else { // kakaoEmail이 새로운 email일 경우, Kakao 정보로 회원가입 처리
                // Member password == kakaoId + kakaoKey
                String password = kakaoId + kakaoKey;
                kakaoUser = new Member().KakaoLoginMember(kakaoId, kakaoEmail, password, kakaoNickname, kakaoProfileImgUrl);
                memberRepository.save(kakaoUser);

                // grade 관리를 위해 가입과 동시에 grade up table에 추가
                MemberGradeUp memberGradeUp = new MemberGradeUp().newMemberGrade(kakaoUser);
                memberGradeUpRepository.save(memberGradeUp);

                // promotion Mail history 관리를 위해 가입과 동시에 member promotion history table에 추가
                MemberPromotion memberPromotion = new MemberPromotion().newMemberPromo(kakaoUser);
                memberPromotionRepository.save(memberPromotion);
            }
        }

        // 강제 로그인 처리
        GrantedAuthority grantedAuthority = new SimpleGrantedAuthority(kakaoUser.getAuthority().toString());
        UserDetails principal = new org.springframework.security.core.userdetails.User(
                String.valueOf(kakaoUser.getEmail()),
                kakaoUser.getPassword(),
                Collections.singleton(grantedAuthority));

        Authentication authentication = new UsernamePasswordAuthenticationToken(principal, "", principal.getAuthorities());
        SecurityContextHolder.getContext().setAuthentication(authentication);

        TokenDto tokenDto = tokenProvider.generateTokenDto(authentication);

        RefreshToken refreshToken = RefreshToken.builder()
                .email(authentication.getName())
                .value(tokenDto.getRefreshToken())
                .build();

        refreshTokenRepository.save(refreshToken);

        return authBasicService.tokenToHeaders(authentication, tokenDto, response);
    }
```

</div>
</details>

<br>

- - -

<br>

### ✔️ 비밀번호 찾기 - Mail
- 랜덤 영문자+숫자 생성하여 Mail 발송
- mail 내용과 발송 처리를 mailUtil 파일로 분리하고, <br> @Async 비동기 처리로 응답 속도 향상 <code>**10s -> 0.7s**</code> 

<br>

### **📷 적용**

<details>
<summary>이미지</summary>
<div markdown="1">
<img width="800" alt="Send TempPassword" src="https://github.com/iamzin/SpringBoot-Project-Triport/blob/main/triport/src/main/resources/gitwiki/TempPwdMail.png">
</div>
</details>

<br>

### **💻 code**
<details>
<summary>MemberMailService.java</summary>
<div markdown="1">

```java
@Transactional
    public ResponseDto sendTempPwd(MemberMailRequestDto memberMailRequestDto) throws IOException, MessagingException {
        boolean existsByEmail = memberRepository.existsByEmail(memberMailRequestDto.getEmail());
        if (!existsByEmail) {
            return new ResponseDto(false, "가입되지 않은 이메일 입니다.", 400);
        }

        Member member = memberRepository.findByEmail(memberMailRequestDto.getEmail()).orElseThrow(
                () -> new IllegalArgumentException("해당 이메일로 가입한 사용자를 찾을 수 없습니다.")
        );

        if (!(member.getKakaoId() == null)) {
            return new ResponseDto(false, "카카오 로그인 사용자는 비밀번호 찾기 이용이 불가합니다.🥲", 400);
        }

        String tmpPwd = generateTempPwd();
        member.updatePassword(passwordEncoder.encode(tmpPwd));
        mailUtil.TempPwdMail(member, tmpPwd);

        return new ResponseDto(true, "회원님의 이메일로 임시 비밀번호를 발송하였습니다.", 200);
    }
```

</div>
</details>

<details>
<summary>MailUtil.java</summary>
<div markdown="1">

```java
@Async
    public void TempPwdMail(Member member, String tmpPwd) throws IOException, MessagingException {

        MailHandler mailHandler = new MailHandler(mailSender);
        String nickname = member.getNickname();

        // 임시 비밀번호 Mail 내용
        // 받는 사람
        mailHandler.setTo(member.getEmail());
        // 보내는 사람
        mailHandler.setFrom(fromMail);
        // 제목
        mailHandler.setSubject("[TRIPORT] "+nickname+"님의 임시 비밀번호를 확인해 주세요.");
        // 내용 (HTML Layout)
        String htmlContent = "<img src='cid:tripper_with_logo' style='width:300px'> <br> <br>" +
                "<p style='font-size: medium; color: black'>" +
                "안녕하세요, 여행의 설레임 <span style='color: #1f70de; font-weight: bold'>TRIPORT✈️</span>️ 입니다! <br>" +
                "아래의 임시 비밀번호로 로그인하여 주시기 바랍니다. <br> <br>" +
                "임시 비밀번호: " + tmpPwd + "<br> <br>" +
                "<span style='color: #FD574A; font-weight: bold'>로그인 후, 반드시 비밀번호를 변경하여 주세요.😊</span> <br>" +
                "이용해주셔서 감사합니다~!💙️️<br><br>" +
                "<a href='https://triport.kr' style='font-weight: bold'>TRIPORT✈️  바로가기!</a>" +
                "<p> <br> <br>";
        mailHandler.setText(htmlContent, true);
        // 이미지 삽입
        mailHandler.setInline("tripper_with_logo", "static/tripper_with_logo.png");

        mailHandler.send();
    }
```

</div>
</details>

<br>

### 🗓 예정
~~2021.06.01~~ <code>~2021.06.06</code>
- OAuth2 - Kakao: Delete Account에서 Kakao 연결끊기 제공

<br>
<br>