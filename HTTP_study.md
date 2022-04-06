### resource

1) MIME : 멀티미이더 콘텐츠를 기술하고 라벨을 붙이기 위해 채택됨 [주타입/부타입]
ex) text/html : HTML로 작성된 텍스트문서
image/jpeg : jpeg이미지


2) URI : 통합 자원 식별자 ( 인터넷의 우편물 주소 같은 것으로, 정보 리소스를 고유하게 식별하고 위치 지정 가능)
ex) http://www.joes-hardware.com/specials.saw-blade.gif  : 조의 컴퓨터 가게 웹서버에 있는 이미지 리소스에 대한 uri

URI = URL + URN


3) URL : 통합 자원 지시자 (특정 서버의 한 리소스에 대한 구체적인 위치를 서술)
브라우저가 정보를 찾는데 필요한 리소스의 위치를 알려준다. 리소스가 어디있는지 설명하여 식별한다.

URL은 scheme(프로토콜서술, 보통 http://) + 서버의 인터넷주소(www.joes-hardware.com) + 웹서버의 리소스(/specials/saw-blade.gif)

-scheme은 웹클라이언트가 리소스에 어떻게 접근하는지 알려준다. 이 경우에 URL 이 HTTP 프로토콜을 사용한다.
 scheme의 종류에는 http 외에 mailto:(메일주소), ftp://(ftp서버파일), rtsp://(스트리밍제공을 위한 비디오 서버) 등등
 [스킴://서버위치/경로]의 구조로 이루어져있다.
-www.joes-hardware.com 은 서버의 위치. 췝클라이언트가 리소스가 어디에 호스팅되어 있는지 알려준다
-/specials/saw-blade.gif 은 리소스의 경로. 서버에 존재하는 로컬 리소스들 중에서 요청 받은 리소스가 무엇인지 알려준다.

<스킴>://<사용자이름>:<비밀번호>@<호스트>:<포트>/<경로>;<파라미터>?<질의>#<프래그먼트>
-TCP프로토콜을 사용하는 HTTP의 기본포트는 80이다
-호스트와 포트는 리소스를 호스팅하고 있는 장비와 그 장비 내에서 리소스에 접근 할 수 있는 서버를 알려준다.
 호스트는 host name이나 ip주소로 제공하며, 포트는 서버가 열어놓은 네트워크 포트를 뜻한다.
-<사용자이름>:<비밀번호> 는 주로 FTP서버에서 많이 사용한다.
ex) ftp://ftp.prep.ai.mit.edu/pub/gnu 에서 사용자이름과 비밀번호가 없으니, 기본사용자이름값으로 anonymous가 비밀번호는 브라우저마다 가지고 있는 기본값으로 사용된다
ex) ftp://anonymous@ftp.prep.ai.mit.edu/pub/gnu 에서 사용자 이름만 존재하며,
ex) ftp://anonymous:my_passwd@ftp.prep.ai.mit.edu/pub/gnu 에서는 사용자이름과 비밀번호를 모두 기술했다.

[상대URL] : 모든정보가 없으며, base라고하는 다른 url을 사용해서 접근해야 한다. 
ex) a href="./hammers.html"
이 때 base url은 http://www.joes-hardward.com/tools.html 이 base url에서 스킴,호스트,포트 컴포넌트를 상속받아 상대url과 합쳐져서 새로운 절대url을 생성하는 것이다.
[절대URL] : 리소스에 접근하는데 필요한 모든 정보를 가지고 있다

[안전한전송] : 정보가 유실될 위험 없이 URL을 전송할 수 있다. ex) SMTP 프로토콜은 특정 문자를 제거할 수도 있는 전송방식을 사용(7비트 인코딩)
Url인코딩체계) 안전하지않는 문자를 % 기호로 시작해 ASC2코드로 표현되는 두개의 16진수 숫자로 이루어진 이스케이프 문자로 바꾼다

*HTTPS
HTTP의 커넥션의 양 끝단에서 암호화하기위해 보안소켓계층(SSL)을 사용한다. 기본 포트값은 443 이다


4) URN : 유니폼 리소스 이름 (독립적, 리소스 위치에 영향을 받지 않는 이름 역할로 여러 종류의 네트워크 접속 프로토콜로 접근해도 문제가 없다)



### 트랜잭션 : request - response
1) Method : 모든 http요청메시지는 한개의 메서드를 갖는다
종류) GET, PUT, DELETE, POST, HEAD


2) HTTP상태코드
ex) 200, 302, 404


3)웹 페이지는 여러 객체로 이루어 질 수 있다
: application은 보통 하나의 작업을 수행하기 위해 여러 http transaction을 수행한다
따라서 웹페이지는 하나의 리소스가 아닌 리소스의 모음이다.



### 메시지
시작줄 + header + body 로 구성되어 있다.

(1) request message
시작줄) GET/test/hi-there.text HTTP/1.0
HEADER) Accept: text/*
        Accept-Language: en, fr

test/hi-there.text. == 로컬 리소스

(2) response message
시작줄) HTTP/1.0 200 OK
HEADER) Content-type : text/plain
        Content-length : 19
BODY) Hi! I'm a message!



### TCP 커넥션
HTTP : application계층
TCP : 전송 계층
IP : 네트워크 계층
네트워크를 위한 링크 인터페이스 : 데이터 링크 계층
물리적인 네트워크 하드웨어 : 물리계층

TCP 는 (1)오류없는 데이터 전송 (2)순차적 전달 (3)조각나지 않는 데이터 스트림(어떤크기든 언제든 보낼수있음)
TCP/IP는 패킷교환네트워크 프로토콜의 집합, 각 네트워크와 하드웨어의 특성을 숨기고 서로 신뢰성 있는 의사소통을 하게 해줌
TCP 커넥션이 맺어지면 클라이언트와 서버 컴퓨터 간에 교환되는 메시지가 없어지거나, 손상되거나, 순서가 뒤바뀌어 수신되는 일이 없다

URL 에는 IP 주소와 포트번호를 확인 할 수 있다
* 호스트명(host name) == ip주소에 대한 이해하기 쉬운 형태의 별명 ex) www.nescape.com
* host name은 DNS(domain name service)를 통해 ip로 변환될 수 있다.

<통신 순서>
웹브라우저는 서버의 url에서 호스트 명을 추출
웹브라우저는 서버의 호스트 명은 ip로 변환
웹브라우저는 url에서 포트번호 추출
웹브라우저는 웹서버와 tcp connectiondmf aowsmsek
웹브라우저는 서버에 http request를 보낸다
서버는 웹브라우저에 http response 한다
커넥션이 닫히면 웹브라우저는 문서를 보여준다

Telnet : 키보드를 목적지의 tcp포트로 연결해주고 출력 tcp포트를 화면으로 연결해준다 
주로 원격 터미널 세션을 위해 사용



### 웹 구성요소
1) proxy : 클라이어튼와 서버 사이에 위치한 HTTP 중개자
client와 server 사이에 위치하여, 클라이언트의 모든 HTTP 요청을 받아 서버에 전달한다. (사용자를 대신하여 서버에 접근하는 격)
주로 보안을 위해 사용되며, 모든 웹 트래픽 흐름 속에서 신뢰할 만한 중개자 역할
프락시는 요청과 응답을 필터링한다.


2) 캐시 : 많이 찾는 웹페이지를 클라이언트 가까이에 보관하는 HTTP 창고


3) 게이트웨이:다른 서버들의 중개자로 동작하는 특별한 서버.
주로 HTTP 트래픽을 다른 프로토콜로 변환하기 위해 사용된다.
언제나 스스로가 리소스를 갖고 있는 진짜 서버인 것 처럼 요청을 다룬다.


4) 터널 : 두 커넥션 사이에서 raw데이터를 열어보지 않고 그대로 전달해주는 HTTP 애플리케이션.
HTTP터널은 주로 비 HTTP데이터를 하나 이상의 HTTP연결을 통해 그래도 전송해주기 위해 사용됨.
ex) 암호화된 SSL 트래픽을 HTTP 커넥션으로 전송함으로써 웹 트래픽만 허용하는 사내 방화벽을 통과시키는 것.



