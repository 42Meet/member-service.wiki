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

