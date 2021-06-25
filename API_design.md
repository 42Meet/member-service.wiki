### Member
|Description|Method|URL|Request|Response|
|------------|--------|---------------|------|------------|
|멤버 list 조회|GET|/member/list||List\<MemberDTO\>
|멤버 조회|GET|/member/{username}|String username|MemberDTO
|역할 조회|GET|/member/{username}/role|String username|ResponseEntity: String
|멤버 등록|POST|/member|MemberDTO|ResponseEntity: String
|관리자 등록|POST|/member/admin|MemberDTO|ResponseEntity: String
|토큰 refresh|POST|/member/refresh|TokenDTO|TokenDTO

### MemberDTO Details

    {
        Long id: 회원 번호
        String username: 회원 아이디(Login)
        String image_url: 회원 사진 이미지 url
        String email: 회원 이메일
        String role: 관리자 여부 구분
        String refreshToken: refresh_token 저장
    }

### TokenDTO Details

    {
        String accessToken: access_token 저장
        String refreshToken: refresh_token 저장
    }

### Swagger
<img width="1420" alt="스크린샷 2021-06-22 오후 3 49 23" src="https://user-images.githubusercontent.com/54574014/122877345-7903f600-d371-11eb-82d0-4e39fdd8c604.png">

### 기능 설계

``멤버 관련 조회``: 현재 42meet 서비스를 이용하는 회원들의 정보(List\<Member\> / Member)

``역할 조회``: 회원의 권한정보

``멤버(관리자) 등록``: 회원이나 관리자를 등록(Role을 구분하기 위해서)

``Token Refresh``: Access_token이 만료되었다면 refresh_token을 이용해서 새로운 access_token을 발급하는 기능
