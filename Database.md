## Database Design

Member-Service DB 구조는 다음과 같다.
<p align="center"><img width="600" height="300" alt="스크린샷 2021-06-22 오후 3 04 29" src="https://user-images.githubusercontent.com/54574014/122872348-4d7e0d00-d36b-11eb-8701-fb8008f1c461.png">
</p>

## MEMBER DB

``member_id``: 42meet Service를 사용하는 회원 id를 의미하고, 42 Oauth를 통해 인증된 사용자만 DB에 저장된다. 

``username``: 회원의 이름, 42Seoul 내에서 username(login)이 중복되는 일이 없으므로 unique한 값을 가진다.

``role``: 회원의 권한, USER_ROLE, ADMIN_ROLE이 존재하고 해당 column을 이용해서 지금 요청을 보낸 사용자의 권한 정보를 얻을 수 있다.

``image_url``: 회원의 사진 url로 42 API를 통해 받아온 img_url을 저장한다.

``email``: 회원의 email 정보, 42 API를 통해 받아온 email을 저장한다.

``refresh_token``: 처음 로그인했을 때 발급되는 refresh_token을 저장하고, access_token을 재발급 받을 때 사용한다.

## 개선할 점

지금의 Member Table은 현재 42meet service만을 위한 것이다.

추후 Micro Service Architecture에 따라 추가적인 Service를 붙이게 된다면, 한 멤버가 다른 Service도 이용할 수 있는지 없는지에 대한 Status를 관리할 예정이다.