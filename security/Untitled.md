인증 (Authentication) : ID, Passwd 를 확인
인가, 허가 (Authorizagion) : 인증된 사용자에게 권한을 부여한다.

-> 인증. 인기 - Security 프레임워크에서 처리.

```java
.formLogin((formLogin) -> formLogin
	.usernameParameter("username")
	.passwordParameter("password")
```
- .usernameParamter와 .passwordParameter 가 위와 같은 경우, 생략 가능.
	-> 만약 다른 값인 경우, 선언을 통해 재정의.


### Jwt vs Session
- Session : 서버가 세션 관리. 서버 메모리 과부하 위험, 보안이 강하다.
- jwt : 클라이언트가 인증정보 관리. 보안 약하다
	- 보완 : Refresh Token 
	-> csrf 비활성화, Spring security Form login 비활성화.
	- permitAll : 
	- @request


### Jwt Token
- Header
- Payload
- Signature