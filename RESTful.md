# RESTful 

## RESTful 이란?

REST(Representational State Transfer) 는 HTTP 프로토콜을 이용한 웹의 장점을 최대한 살릴 수 있는 아키텍처 입니다. REST 는 HTTP 로 부터 탄생했기 때문에 HTTP 가 가능한곳이면 어디든 사용할 수 있습니다.
REST 는 HTTP 메서드(GET, POST, PUT, DELETE) 와 URI 사용 등의 웹 표준을 준수하는 아키텍처 스타일(architectural style) 입니다.

### REST 의 구성요소

- 자원(Resource) : URI
- 행위(Verb) : HTTP Method
- 표현(Presentational)

### REST 의 철학

- 모든 리소스를 URI 로 구분할 수 있다.
- 모든 리소스는 복수의 형태로 나타낼 수 있다.
- 모든 리소스는 HTTP 표준 메서드를 이용하여 접근/수정/생성/삭제할 수 있다.
- 서버에는 어떠한 상태 정보도 갖고 있지 않다.

### REST 와 무상태성(statelessness)

REST 는 무상태성(statelessness) 을 기본으로 합니다. 클라이언트에서 서버로 전달되는 요청에 가능한 모든 정보가 포함되어 있어야 하며, 이 덕분에 요청에 대한 가시성(visibility), 가독성(reliability), 확장성(scalability)이 향상됩니다.

### REST 용어를 처음 사용한 로이 필딩 박사의 논문

> https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

## 리차드슨 성숙 모델(RMM, Richardson Maturity Model)

리차드슨 성숙 모델은, REST 를 리소스, 메서드, 하이퍼미디어 등의 용어를 사용해 알기 쉽게 설명한 모델로서 HTTP 를 전송 계층의 관점에서 
바라보는 것으로 시작한다.

![RESTFUL](https://github.com/BAEKJungHo/RESTFul/blob/master/images/RESTF.JPG)

### 레벨 0 : 원격 프로시저 호출

일반 XML 데이터를 SOAP 나 XML-RPC 등으로 전송한다. POST 메서드만 사용하며, 서비스 간에 단일 POST 메서드로 XML 데이터를 교환한다.
초창기 SOA 애플리케이션 제작 시 흔히 사용된 방식이다.

### 레벨 1 : REST 리소스

함수에 파라미터를 넘기는 대신 REST URI 를 이용한다. 레벨 0 처럼 POST 메서드 하나만 사용하지만, POST 메서드로 서비스 간 통신을 하면서 복잡한 기능을 여러 리소스로 분산시킨다는 점에서 한 단계 발전된 형태라고 볼 수 있다.

### 레벨 2 : 추가 HTTP 메서드

레벨 2는 POST 이외에 GET, HEAD, DELETE, PUT 메서드를 추가적으로 사용한다. HTTP 요청 시 여러 메서드를 사용하여 다양한 리소스를
제공할 수 있다는 점에서 REST 의 진정# RESTful 

## RESTful 이란?

REST(Representational State Transfer) 는 HTTP 프로토콜을 이용한 웹의 장점을 최대한 살릴 수 있는 아키텍처 입니다. REST 는 HTTP 로 부터 탄생했기 때문에 HTTP 가 가능한곳이면 어디든 사용할 수 있습니다.
REST 는 HTTP 메서드(GET, POST, PUT, DELETE) 와 URI 사용 등의 웹 표준을 준수하는 아키텍처 스타일(architectural style) 입니다.

### REST 의 구성요소

- 자원(Resource) : URI
- 행위(Verb) : HTTP Method
- 표현(Presentational) : Client가 자원의 상태(정보)에 대한 조작을 요청하면 Server는 이에 적절한 응답(Representation)을 보낸다.

### REST 의 철학

- 모든 리소스를 URI 로 구분할 수 있다.
- 모든 리소스는 복수의 형태로 나타낼 수 있다.
- 모든 리소스는 HTTP 표준 메서드를 이용하여 접근/수정/생성/삭제할 수 있다.
- 서버에는 어떠한 상태 정보도 갖고 있지 않다.

### 장점

- 서버와 클라이언트의 역할이 명확
- HTTP 프로토콜을 사용하므로 별도의 인프라 구축이 필요 없음
- HTTP 프로토콜을 사용하는 모든 플랫폼에서 사용가능

### 단점

- HTTP 메서드가 제한적이다. (GET, POST, HEAD, DELETE, PUT)
- 구형 브라우저에서는 (PUT, DELETE 를 지원하지 않는다.)
- 표준이 존재하지 않는다.

### REST 와 무상태성(statelessness)

REST 는 무상태성(statelessness) 을 기본으로 합니다. 클라이언트에서 서버로 전달되는 요청에 가능한 모든 정보가 포함되어 있어야 하며, 이 덕분에 요청에 대한 가시성(visibility), 가독성(reliability), 확장성(scalability)이 향상됩니다.

### REST 용어를 처음 사용한 로이 필딩 박사의 논문

> https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

## 리차드슨 성숙 모델(RMM, Richardson Maturity Model)

리차드슨 성숙 모델은, REST 를 리소스, 메서드, 하이퍼미디어 등의 용어를 사용해 알기 쉽게 설명한 모델로서 HTTP 를 전송 계층의 관점에서 
바라보는 것으로 시작한다.

![RESTFUL](https://github.com/BAEKJungHo/RESTFul/blob/master/images/RESTF.JPG)

### 레벨 0 : 원격 프로시저 호출

일반 XML 데이터를 SOAP 나 XML-RPC 등으로 전송한다. POST 메서드만 사용하며, 서비스 간에 단일 POST 메서드로 XML 데이터를 교환한다.
초창기 SOA 애플리케이션 제작 시 흔히 사용된 방식이다.

### 레벨 1 : REST 리소스

함수에 파라미터를 넘기는 대신 REST URI 를 이용한다. 레벨 0 처럼 POST 메서드 하나만 사용하지만, POST 메서드로 서비스 간 통신을 하면서 복잡한 기능을 여러 리소스로 분산시킨다는 점에서 한 단계 발전된 형태라고 볼 수 있다.

### 레벨 2 : 추가 HTTP 메서드

레벨 2는 POST 이외에 GET, HEAD, DELETE, PUT 메서드를 추가적으로 사용한다. HTTP 요청 시 여러 메서드를 사용하여 다양한 리소스를
제공할 수 있다는 점에서 `REST 의 진정한 유스케이스` 이다.

### 레벨 3 : HATEOAS

애플리케이션 상태 엔진으로서 하이퍼미디어(HATEOAS, Hypermedia as the Engine of Application State)는 리차드슨 성숙도 모델의 가장 성숙한 단계로서, 요청에 대한 하이퍼미디어 응답 속에 클라이언트가 다음에 취해야할 액션에 관한 상태 정보가 담겨 있다. 레벨3은 발견 가능성(discoverability)이 가장 높고, 응답 자체에 필요한 내용이 고스란히 담겨 있다. 리소스뿐만 아니라 그 이상의 부가적인 정보까지 나타낸다는 점에서 HATEOAS 가 진정한 REST 냐 하는 문제는 아직도 논라의 여지가 있다.

## 안전성과 멱등성

### 안전한 메서드

안전한 메서드(safe method) 란 서버 측의 상태 정보를 변경하지 않는 메서드를 가리키다. ex) GET v1/coffees/orders/1234

GET, HEAD 와 같은 안전한 메서드는 `캐시가 가능` 하다. POST, PUT, DELETE 는 서버 리소스를 변경하므로 안전한 메서드가 아니다.

### 멱등한 메서드

멱등한 메서드(idempotent method) 란 몇번을 호출되더라도 동일한 결과를 리턴하는 메서드를 의미한다.

GET 메서드는 여러 번 호출되더라도 동일한 리소스를 반환하므로 멱등한 메서드이며, PUT 은 동일한 리소르를 업데이트 하므로 멱등한 메서드이다. DELETE 는 한 번 삭제하고 나면 더이상 리소스가 존재하지 않으므로 여러번 호출되더라도 결과가 같으므로 멱등한 메서드이다.
POST 는 복수 호출 시 각기 다른 결과가 리턴되거나 새로운 리소스가 생성되므로 멱등하지 않다.

## RESTful 설계 원칙

- 리소스 URI 결정
 - 어떤 명사로 리소스를 나타낼지 정한다.
- 리소스 메서드 결정
 - CRUD 에 해당하는 여러가지 HTTP 메서드를 사용한다.
- 리소스 표현형 결정
 - JSON, XML, HTML, 일반 텍스트 중 어떻게 리소스를 표현할지 정한다.
- JAX-RS API 기반 RESTful 서비스 구현
 - API 구현은 JAX-RS 명세에 따라야한다.
- RESTful 서비스 배포
 - 톰캣, 글래스피시, 와일드플라이 같은 서블릿 컨테이너에 서비스를 배포한다.
- RESTful 서비스 테스팅
 - 클라이언트 API 를 작성하여 서비스를 테스트 또는 CURL 및 브라우저 기반의 툴로 REST 요청을 테스트한다.

### 리소스 URI 결정

모든 RESTful 리소스는 URI 로 식별된다. REST 가 확장성이 좋다고하는것은 이 때문이다.

- /v1/library/books : 도서관 장서 전체
- /v1/library/books/isbn/12345678 : ISBN 이 12345678 인 도서
- /v1/coffees : 커피숍에서 판매한 커피
- /v1/coffees/orders : 커피숍에서 고객이 주문한 커피

### 리소스 메서드 결정

HTTP 메서드는 단일 인터페이스(uniform interface) 제약 조건을 구성하는 중요한 요소이며, 동사(verbs) 기반의 액션과 명사(noun) 기반의 리소스간 연관 관계를 정의한다.

|HTTP 메서드|리소스 URI|설명|
|----------|----------|---|
|GET|/library/books|장서목록을 조회한다.|
|GET|/library/books/isbn/12345678|ISBN 이 12345678 인 도서정보를 조회한다.|
|POST|/library/books|새로 도서 주문을 한다.|
|DELETE|/library/books/isbn/12345678|ISBN 이 12345678 인 도서 정보를 삭제한다.|

