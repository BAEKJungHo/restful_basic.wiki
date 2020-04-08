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