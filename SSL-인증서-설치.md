## SSL 이란? 과거 명칭이지만 보통 이렇게 불린다.

전송 계층 보안 (영어: Transport Layer Security, TLS, 과거 명칭: 보안 소켓 레이어/Secure Sockets Layer, SSL)는 암호 규약이다. 그리고 '트랜스포트 레이어 보안'이라는 이름은 '보안 소켓 레이어'가 표준화 되면서 바뀐 이름이다. 이 규약은 인터넷 같이 TCP/IP 네트워크를 사용하는 통신에 적용되며, 통신 과정에서 전송계층 종단간 보안과 데이터 무결성을 확보해준다. 이 규약은 웹 브라우징, 전자 메일, 인스턴트 메신저, voice-over-IP (VoIP) 같은 응용 부분에 적용되고 있다. 국제 인터넷 표준화 기구(IETF)에 의해 현재 구식(deprecate)으로 간주되어 있다. 최종 갱신은 RFC 5246이고, 최종 갱신 버전은 넷스케이프에서 만든 SSL 표준을 바탕으로 했다. (in wiki)

### SSL 프로토콜 위에서 돌아가는 것이 HTTPS(Hypertext Transfer Protocol Over Secure Socket Layer)다.

## SSL 인증서란?

클라이언트(이하 클라)와 서버간의 통신을 인증해주는 전자문서. 클라가 처음 서버에 접속하면 서버는 이 인증서를 전달하고 이것을 통해 서버의 신뢰성, 클라가 보내는 데이터의 정확성 등을 체크할 수 있다.

## 알아야할 기초 암호화 방식

https://opentutorials.org/course/228/4894 생활코딩 SSL부분 참고

대표 무료 인증서 제공 CA 이스라엘 기업 StarCom의 무료 버전이 없어진듯하다.

letsencyrpt 이라는 곳에서 제공하는 무료 SSL로 진행

https://kr.minibrary.com/353/ 이 포스팅 따라함. 매우 쉬움 (nginx에 적용하는 방법까지 나와있음)




