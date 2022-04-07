## resource

1. MIME : 멀티미이더 콘텐츠를 기술하고 라벨을 붙이기 위해 채택됨 [주타입/부타입]
> ex) text/html : HTML로 작성된 텍스트문서

>  image/jpeg : jpeg이미지
***
2. URI : 통합 자원 식별자 ( 인터넷의 우편물 주소 같은 것으로, 정보 리소스를 고유하게 식별하고 위치 지정 가능)
> ex) http://www.joes-hardware.com/specials.saw-blade.gif  : 조의 컴퓨터 가게 웹서버에 있는 이미지 리소스에 대한 uri

> URI = URL + URN
***
3. URL : 통합 자원 지시자 (특정 서버의 한 리소스에 대한 구체적인 위치를 서술)
> 브라우저가 정보를 찾는데 필요한 리소스의 위치를 알려준다. 리소스가 어디있는지 설명하여 식별한다.

> URL은 scheme(프로토콜서술, 보통 http://) + 서버의 인터넷주소(www.joes-hardware.com) + 웹서버의 리소스(/specials/saw-blade.gif)

> > -scheme은 웹클라이언트가 리소스에 어떻게 접근하는지 알려준다. 이 경우에 URL 이 HTTP 프로토콜을 사용한다.

scheme의 종류에는 http 외에 mailto:(메일주소), ftp://(ftp서버파일), rtsp://(스트리밍제공을 위한 비디오 서버) 등등

>  [스킴://서버위치/경로]의 구조로 이루어져있다.

-www.joes-hardware.com 은 서버의 위치. 췝클라이언트가 리소스가 어디에 호스팅되어 있는지 알려준다

-/specials/saw-blade.gif 은 리소스의 경로. 서버에 존재하는 로컬 리소스들 중에서 요청 받은 리소스가 무엇인지 알려준다.

> <스킴>://<사용자이름>:<비밀번호>@<호스트>:<포트>/<경로>;<파라미터>?<질의>#<프래그먼트>
> > -TCP프로토콜을 사용하는 HTTP의 기본포트는 80이다

> > -호스트와 포트는 리소스를 호스팅하고 있는 장비와 그 장비 내에서 리소스에 접근 할 수 있는 서버를 알려준다.

> >  호스트는 host name이나 ip주소로 제공하며, 포트는 서버가 열어놓은 네트워크 포트를 뜻한다.

> > -<사용자이름>:<비밀번호> 는 주로 FTP서버에서 많이 사용한다.

ex) ftp://ftp.prep.ai.mit.edu/pub/gnu 에서 사용자이름과 비밀번호가 없으니, 기본사용자이름값으로 anonymous가 비밀번호는 브라우저마다 가지고 있는 기본값으로 사용된다

ex) ftp://anonymous@ftp.prep.ai.mit.edu/pub/gnu 에서 사용자 이름만 존재하며,

ex) ftp://anonymous:my_passwd@ftp.prep.ai.mit.edu/pub/gnu 에서는 사용자이름과 비밀번호를 모두 기술했다.
***
> [상대URL] : 모든정보가 없으며, base라고하는 다른 url을 사용해서 접근해야 한다. 

ex) a href="./hammers.html"

이 때 base url은 http://www.joes-hardward.com/tools.html 이 base url에서 스킴,호스트,포트 컴포넌트를 상속받아 상대url과 합쳐져서 새로운 절대url을 생성하는 것이다.

> [절대URL] : 리소스에 접근하는데 필요한 모든 정보를 가지고 있다
***
[안전한전송] : 정보가 유실될 위험 없이 URL을 전송할 수 있다. ex) SMTP 프로토콜은 특정 문자를 제거할 수도 있는 전송방식을 사용(7비트 인코딩)

Url인코딩체계) 안전하지않는 문자를 % 기호로 시작해 ASC2코드로 표현되는 두개의 16진수 숫자로 이루어진 이스케이프 문자로 바꾼다

> *HTTPS : HTTP의 커넥션의 양 끝단에서 암호화하기위해 보안소켓계층(SSL)을 사용한다. 기본 포트값은 443 이다
***
4) URN : 유니폼 리소스 이름 (독립적, 리소스 위치에 영향을 받지 않는 이름 역할로 여러 종류의 네트워크 접속 프로토콜로 접근해도 문제가 없다)
***

## 트랜잭션 : request - response

1. Method : 모든 http요청메시지는 한개의 메서드를 갖는다

종류) GET, PUT, DELETE, POST, HEAD

> -GET : 서버에서 어떤 문서를 가져온다. 주로 서버에게 리소스를 달라고 요청하기 위해 쓰인다.

> -POST : 서버에 입력 데이터를 전송한다.  

> -OPTIONS : 웹서버의 지원범위 or 웹서버의 특정 리소스에 대한 지원범위를 확인한다. 

> -HEAD : 서버는 응답으로 헤더만을 돌려준다.(body X) -> 리소스를 가져오지않고도 타입을 알수있다. 응답 상태 코드를 통해서 개체 존재 여부 확인 가능. 헤더를 확인해서 리소스 변경 여부 확인 가능. 헤더가 GET으로 얻는 것과 정확히 일치해야 함. 

> -PUT : 서버에 요청 메시지의 본문을 저장한다. 

> > 서버가 request의 body를 가지고 request url의 이름대로 새문서를 만들거나, 이미 Url 존재한다면 body를 교체하여 디스크에 저장.

> > 콘텐츠 변경할 수 있기 때문에 put수행 전에 사용자에게 비밀번호 인증요구함.

> -TRACE : 메시지가 프락시를 거쳐 서버에 도달하는 과정을 추적한다. 목적지서버에서 루프백 진단을 시작한다. 요청전송 마지막 단계에 있는 서버는 자신이 받은 요청 메시지를 본문에 넣어 trace응답 돌려준다. 요청이 의도한 요청/응답 연쇄를 거쳐가는지 검사 할 수 있다. body가 없다. TRACE response의 body에는 서버가 받은 요청이 그대로 있다. 

> -DELETE : 서버에서 문서를 제거한다

> *확장메서드: LOCK, MKCOL, COPY, MOVE

***
2. HTTP상태코드
ex) 200, 302, 404
> 100-199 : 정보

> 200-299 : 성공

> 300-399 : 리다이렉션

> 400-499 : 클라이언트 요청 에러

> 500-599 : 서버 에러
***
3. 웹 페이지는 여러 객체로 이루어 질 수 있다

: application은 보통 하나의 작업을 수행하기 위해 여러 http transaction을 수행한다
따라서 웹페이지는 하나의 리소스가 아닌 리소스의 모음이다.

***
## 메시지
*클라이언트 -메시지 인바운드(서버방향)->서버

*클라이언트 <-메시지 아웃바운드(사용자 에이전트 방향)-서버

*메시지는 다운스트림으로 흐른다(순차적)
***
메시지는 시작줄 + header + body 로 구성되어 있다.
> 시작줄) 이것이 어떤 메시지인지 서술

> header) 속성

> body) 데이터

-시작줄과 헤더는 줄 단위로 분리된 아스키 문자열. 각 줄은 캐리지 리턴과 개행문자로 구성된 두 글자의 줄바꿈 문자열(CRLF)로 끝남.
***
(1) request message

시작줄) GET/test/hi-there.text HTTP/1.0

HEADER) Accept: text/*

        Accept-Language: en, fr

> *test/hi-there.text. == 로컬 리소스

[request 형식]

<메서드><요청URL(절대경로)><버전(HTTP/메이저.마이너)>

<헤더>

<본문>
***
(2) response message

시작줄) HTTP/1.0 200 OK

HEADER) Content-type : text/plain

        Content-length : 19

BODY) Hi! I'm a message!


[response 형식] : 수행결과에 대한 상태정보와 결과 데이터를 클라이언트에게 돌려준다.

<버전><상태코드><사유 구절>

<헤더>

<본문>
***
(3) HEADER : 시작줄 다음에는 0개, 1개 혹은 여러개의 HTTP 헤더가 온다.

HTTP 헤더는 이름,쉼표,공백,필드값,CRLF 가 순서대로 온다

> ex) Date: Tue,3 Oct 1997 02:16:03 GMT == 서버가 응답을 만들어 낸 시간

> Content-length: 15040 == 15040byte의 데이터를 포함한 본문

> Content-type: image/gif == 본문은 gif 이미지다

> Accept: image/gif, image/jpeg, text/html == 클라이언트는 gif,jpeg이미지와 html 을 받아들일 수 있다
***
> a) 일반헤더 : 클라이언트와 서버 양쪽 모두가 사용. ex) date header

메시지에 대한 기본적인 정보 제공.

ex) Connection, Date, MIME-Version, Trailer chunked transfer, Transfer-Encoding, Upgrade, Via

> > > 일반 캐시 헤더 : 원 서버로부터 객체를 가져오는 대신 로컬 복사본으로 캐시할 수 있도록 해주는 헤더 ex) Cache-Control, Pragma

> b) 요청헤더 : request message를 위한 헤더. 서버에게 클라이언트가 받고자하는 데이터의 타입이 무엇인지와 같은 부가정보를 제공. ex) Accept:*/*

ex) Client-IP, From , Host, Referer, UA-Color, UA-CPU, UA-Disp, UA-OS, UA-Pixels, User-Agent

> >  클라이언트는 Accept 관련 헤더를 이용하여 서버에게 자신의 선호와 능력을 알려 줄 수 있다. ex) Accept, Accept-Charset 등등

> > > 조건부요청헤더 ex) Expect, If-Match, Range 등등

> > > 요청 보안 헤더 : 인증요구/응답 체계 ex) Authorization, Cookie

> > > 프락시 요청 헤더 ex) Max-Forwards, Proxy-Authorization, Proxy-Connection 

> c) 응답헤더 : 응답메시지의 헤더. ex) Server: Tiki-Hut/1.0

> > > 협상헤더 ex) Vary, Accept-Ranges

> > > 응답 보안 헤더 ex) Proxy-Authenticate, Set-Cookie, WWW-Authenticate

>  d) entity header : 본문에 대한 헤더. 본문에 들어있는 데이터의 타입이 무엇인지 알려준다. ex) Content-type: text/html; charset=etf-8

> > > contents header : 본문의 콘텐츠에 대한 구체적인 정보 제공 ex) Content-Encoding, Content-Length, Content-Type 등등

> > > 본문 캐싱 헤더 : 리소스에 대해 캐시된 사본이 아직 유효한지에 대한 정보와 캐시된 리소스가 더이상 유효하지않게되는 시점을 추정하기 위한 단서 ex) Last-Modified, Expires, ETag

> e) 확장헤더 : 비표준헤더. 
***

## TCP 커넥션

HTTP : application계층

(TLS or SSL : 보안계층)

TCP : 전송 계층

IP : 네트워크 계층

네트워크를 위한 링크 인터페이스 : 데이터 링크 계층

물리적인 네트워크 하드웨어 : 물리계층
***
TCP 는 (1)오류없는 데이터 전송 (2)순차적 전달 (3)조각나지 않는 데이터 스트림(어떤크기든 언제든 보낼수있음)

TCP스트림은 세그먼트로 나뉘어 IP 패킷을 통해 전송된다.

> 현재 연결되어 있는 TCP커넥션을 통해서 메시지 데이터 내용을 순서대로 보내고, TCP라는 세그먼트 단위로 데이터 스트림을 잘게 나누고, 세그먼트를 IP패킷이라고 불리는 봉투에 담아서 데이터를 전달한다. 

> 각 TCP 세그먼트는 하나의 IP주소에서 다른 IP주소로 IP패킷을 담아 전달한다. IP패킷>TCP세그먼트>TCP데이터조각

TCP/IP는 패킷교환네트워크 프로토콜의 집합, 각 네트워크와 하드웨어의 특성을 숨기고 서로 신뢰성 있는 의사소통을 하게 해줌

TCP 커넥션이 맺어지면 클라이언트와 서버 컴퓨터 간에 교환되는 메시지가 없어지거나, 손상되거나, 순서가 뒤바뀌어 수신되는 일이 없다

URL 에는 IP 주소와 포트번호를 확인 할 수 있다

> * 호스트명(host name) == ip주소에 대한 이해하기 쉬운 형태의 별명 ex) www.nescape.com

> * host name은 DNS(domain name service)를 통해 ip로 변환될 수 있다.
***
- 컴퓨터는 항상 TCP 커넥션을 여러개 가지고 있으며, TCP는 포트번호를 통해서 여러개 커넥션을 유지한다.

- TCP 커넥션은 네가지 값으로 식별한다 [<발신지IP주소, 발신지포트, 수신지IP주소, 수신지포트>]

- 따라서 서로다른 두개의 TCP커넥션은 네가지 주소 구성요소의 값이 모두 같을수는 없다.
***
*TCP소켓프로그래밍 : 소켓API를 사용하면 TCP endpoint데이터 구조를 생성하고, 원격서버의 TCP endpoint에 그 endpoint 데이터구조를 연결하여 데이터 스트림을 읽고 쓸 수 있다.

TCP API는 기본적은 네트워크 프로토콜의 핸드셰이킹, TCP 데이터스트림과 IP패킷 간의 분할 및 재조립에 대한 모든 세부사항을 외부로부터 숨긴다.

-커넥션 생성은 서버와의 거리, 서버의 부하, 인터넷혼잡도에 따라서 시간이 걸린다.
***
<통신 순서>
> 웹브라우저는 서버의 url에서 호스트 명을 추출

> 웹브라우저는 서버의 호스트 명은 ip로 변환

> 웹브라우저는 url에서 포트번호 추출

> 웹브라우저는 웹서버와 tcp connection을 맺는다

> 웹브라우저는 서버에 http request를 보낸다

> 서버는 웹브라우저에 http response 한다

> 커넥션이 닫히면 웹브라우저는 문서를 보여준다
***
<클라이언트와 서버가 TCP소켓 인터페이스를 사용하여 상호작용하는 방법>

server1) 새로운 소켓을 만든다(socket)

server2) 80포트로 소켓을 묶는다

server3) 소켓 커넥션을 허가한다(listen)

server4) 커넥션을 기다린다(accept)

client1) IP주소와 포트를 얻고, 새로운 소켓을 생성한다(socket)

client2) 서버의 IP:포트로 연결한다(connect)

server5) 애플리케이션 커넥션 통지

server6) 요청을 읽기 시작한다(read)

client4) 성공적으로 연결

client5) HTTP요청을 보낸다(write)

client6) HTTP응답을 기다린다(read)

server7) HTTP요청 메시지를 처리한다

server8) HTTP응답을 보낸다(write)

server9) 커넥션을 닫는다(close)

client7) HTTP응답을 처리한다

client8) 커넥션을 닫는다(close)
***
HTTP의 지연은 TCP네트워크 지연 때문에 발생한다.(HTTP 트랜잭션을 지연시키는 원인)

> TCP네트워크 지연은 하드웨어의 성능, 네트워크와 서버의 전송속도, 요청과 응답 메시지의 크기, 클라이언트와 서버간의 거리, TCP프로토콜의 기술적인 복잡성 에따라 달라진다. 
***
[TCP 지연]

- TCP connection handshake 지연
***
Telnet : 키보드를 목적지의 tcp포트로 연결해주고 출력 tcp포트를 화면으로 연결해준다. 주로 원격 터미널 세션을 위해 사용
***
<HTTP 커넥션 관리>

- HTTP connection header 필드는 커넥션 토큰을 쉼표로 구분하며, 그 값들을 다른 커넥션에 전달하지 않는다.

- 종료는 Connection:close 로 명시한다.

- 커넥션토큰이 HTTP 헤더 필드명을 가지고 있으면, 해당 필드들은 현재 커넥션만을 위한 정보이므로 다음 커넥션에 전달하지 않는다.

- 순차적인 트랜잭션 처리에 의한 지연은 이미지와 같은 부분에서 비효율적이다.

> 병렬 커넥션: HTTP는 클라이언트가 여러 개의 커넥션을 맺음으로서 트랜잭션을 병렬로 처리한다. 여러개의 TCP커넥션을 통한 동시 HTTP 요청.

> > 병렬커넥션은 빠르긴하지만, 클라이언트의 네트워크 대역폭이 좁을 때 성능상 장점이 없다. 또 다수의 커넥션은 메모리를 많이 소모하고 자체적인 성능 문제를 발생시킨다. 따라서 실제로 대부분 4개의 병렬커넥션만 허용한다. 서버는 특정 클라이언트로부터 과도한수의 커넥션이 맺어질 경우 임의로 끊어버릴 수 있다.

> 지속 커넥션: 커넥션을 맺고 끊는데서 발생하는 지연을 제거하기 위한 TCP커넥션의 재활용. 처리가 완료된 후에도 계속 연결된 상태로 있는 TCP커넥션.

> > 커넥션을 맺기위한 사전 작업과 지연을 줄여주고, 사전설정된 커넥션을 유지하며 커넥션 수를 줄여준다. 하지만 불필요한 리소스 소모를 발생 시킬 수 있다.

> > HTTP/1.0) keep-alive 커넥션 : 커넥션을 맺고 끊는데 필요한 작업이 없어서 시간이 단축되었다. 요청에 Connection:Keep-Alive 헤더를 포함시키면 된다.

> > proxy에는 Proxy-Connection이라는 헤더를 사용한다. 

> > HTTP/1.1) 지속커넥션 : 별도설정이 없으면 모든 커넥션을 지속 커넥션으로 취급한다. Connection:close 헤더가 있을 때만 종료된다. 단 Content-length와 같은 정보가 정확해야 한다. 

> 파이프라인 커넥션: 공유TCP커넥션을 통한 병렬 HTTP 요청. 

> 다중 커넥션:요청과 응답들에 대한 중재
***
## 웹 구성요소
1) proxy : 클라이어튼와 서버 사이에 위치한 HTTP 중개자

> client와 server 사이에 위치하여, 클라이언트의 모든 HTTP 요청을 받아 서버에 전달한다. (사용자를 대신하여 서버에 접근하는 격)

> 주로 보안을 위해 사용되며, 모든 웹 트래픽 흐름 속에서 신뢰할 만한 중개자 역할

> 프락시는 요청과 응답을 필터링한다.

***
2) 캐시 : 많이 찾는 웹페이지를 클라이언트 가까이에 보관하는 HTTP 창고

***
3) 게이트웨이:다른 서버들의 중개자로 동작하는 특별한 서버.

주로 HTTP 트래픽을 다른 프로토콜로 변환하기 위해 사용된다.

언제나 스스로가 리소스를 갖고 있는 진짜 서버인 것 처럼 요청을 다룬다.

***
4. 터널 : 두 커넥션 사이에서 raw데이터를 열어보지 않고 그대로 전달해주는 HTTP 애플리케이션.

HTTP터널은 주로 비 HTTP데이터를 하나 이상의 HTTP연결을 통해 그래도 전송해주기 위해 사용됨.

> ex) 암호화된 SSL 트래픽을 HTTP 커넥션으로 전송함으로써 웹 트래픽만 허용하는 사내 방화벽을 통과시키는 것.



