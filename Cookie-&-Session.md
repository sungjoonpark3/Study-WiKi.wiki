
***
### Cookie & Session
***
### Cookie 단점 
- 사용자 환경(사용자 컴퓨터) 에서 로그인을 쿠키로 가지고 할 경우 정보가 남아 보안상에 취약하다.
- 민감한 사용자 정보는 Server에 저장 되는 것이 안전

***

### Session 
- 서버에 데이터를 저장하는 수단
- 사용자를 식별하고 서버에 저장하는 역할을 수행 ( Cookie와 다르게 정보가 서버에 저장)-보안상 유리 

***

### Cookie vs Session

- 속도적인 측면에서는 쿠키가 세션보다 유리하다.
- 보안적인 측면에서는 세션이 쿠키보다 유리하다.

이 둘의 **가장 큰 차이점**은 **사용자의 정보를 저장하는 위치**가 가장 큰 차이점이다. 
JWT(JSON Web Token)
- JWT(JSON Web Token) 세션을 사용하는 이유 : 세션의 경우에는 사용자가 증가하면 차지하는 메모리의 비율이 증가한다. 따라서 JWT를 사용
- 토큰 기반의 인증방식
- [JWT 기반 설명참고] : https://victorydntmd.tistory.com/115
- [읽어보기용 참고URL] : https://bcho.tistory.com/999
- [참고 RFC7519 설명] : https://tools.ietf.org/html/rfc7519
