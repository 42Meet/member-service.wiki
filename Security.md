
> 기본적으로 42meet Project에서는 Security에 대해 ``3A 전략``을 채택하였습니다.


## Authentication

42 Ouath를 사용하여 구현

<img width="800" alt="스크린샷 2021-06-25 오전 8 33 25" src="https://user-images.githubusercontent.com/54574014/123385244-4c99e500-d5d0-11eb-9bec-db855eb5a4a4.png">

OAuth 2.0 표준에 따라 위와 같이 설계하였습니다.

1. ``Client``가 ``member-service``에 login request를 보냅니다.
2. ``42 OAuth``로 redirect 시킨 뒤 Client가 ``42 OAuth``에서 로그인하게 합니다.
3. 인증 되었으면 Authentication code를 ``member-service``로 보내줍니다.
4. ``member-service``는 해당 code를 이용하여 42 OAuth Token을 요청합니다.
5. 받은 OAuth token을 이용하여 현재 요청한 사용자의 login 정보를 가져옵니다.
6. user-info를 토대로 요청에 사용할 access-token과 refresh-token을 쿠키에 담아서 ``client``에게 전달합니다.  

### 👀 Trouble Shooting
**Q. 그런데 실무에서 사용하는 방법은 조금 다른데?**

**A.** 위 방법에서 over-engineering이라고 볼 수 있는 점이 member-service에서 사용하는 jwt를 "추가적으로" 만들었다는 점입니다.

실무에서 사용하는 방법은 OAuth Token 자체를 DB에 저장 해놓고 인증하는 방식을 택한다고 하는데, 

그렇게 될 경우 현재 MSA를 따르기 때문에 member-service를 반드시 거쳐야하는(MemberRepository가 member-service에 존재하기 때문에) 상황이 발생하게 됩니다. 

즉, OAuth Session같이 동작할 수도 있게 됩니다.

따라서 프로젝트의 아키텍쳐를 고려했을 때 member-service 내에서 사용하는 jwt를 새로 발급하는 방법을 채택하게 되었습니다.


## Authorization

각 페이지에 대한 권한정보가 논의되면 추가합니다.

## Accounting

Accounting은 현재 프로젝트에서 사용되지 않은 전략입니다.