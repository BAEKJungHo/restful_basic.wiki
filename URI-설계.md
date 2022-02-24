# URI 설계

> URI(Uniform Resource Identifier) 는 인터넷에서 특정 자원을 나타내는 주소 값. 해당 값은 유일.

## URI 설계 원칙(RFC-3986)

- __슬래시 구분자(`/`)는 계층 관계를 나타낸다.__
  - https://foo.co.kr/vehicles/suv/q6
- __URI 마지막 문자로 구분자(`/`)는 포함하지 않는다.__
  - https://foo.co.kr/vehicles/suv/q6/
- __하이픈(`-`)은 URI 가독성을 높이는데 사용한다.__
  - https://foo.co.kr/vehicles/suv/q-series/6
- __밑줄(`_`)은 사용하지 않는다.__
  - https://foo.co.kr/vehicles/suv/q_series/6
- __URI 경로에는 소문자가 적합하다.__
  - https://foo.co.kr/vehicles/suv/q6
- __파일 확장자는 URI에 포함하지 않는다.__
  - https://foo.co.kr/vehicles/suv/q6.`jsp`
- __프로그래밍 언어에 의존적인 확장자를 사용하지 않는다.__
  - https://foo.co.kr/vehicles/suv/q6.`do`
- __구현에 의존적인 경로를 사용하지 않는다.__
  - https://foo.co.kr/`servlet`/vehicles/suv/q6
- __세션 ID를 포함하지 않는다.__
  - https://foo.co.kr/vehicles/suv/q6?`session-id=abcdef`
- __프로그래밍 언어의 Method명을 이용하지 않는다.__
  - https://foo.co.kr/vehicles/suv/q6?`action=intro`
- __명사에 단수형 보다는 복수형을 사용해야 한다. 컬렉션에 대한 표현은 복수로 사용__
  - https://foo.co.kr/`vehicles`/suv/q6
- __컨트롤러 이름으로는 동사나 동사구를 사용한다.__
  - https://foo.co.kr/vehicles/suv/q6/`re-order`
- __경로 부분 중 변하는 부분은 유일한 값으로 대체 한다.__
  - https://foo.co.kr/vehicles/suv/q7/`{car-id}`/users/`{user-id}`/release
  - https://foo.co.kr/vehicles/suv/q7/`117`/users/`steve`/release
- __CRUD 기능을 나타내는것은 URI에 사용하지 않는다.__
  - GET : https://foo.co.kr/vehicles/q7/delete/{car-id} (X)
  - DELETE : https://foo.co.kr/vehicles/q7/{car-id} (O)
- __URI Query Parameter 디자인__
  - URI 쿼리 부분으로 컬렉션 결과에 대해서 필터링 할 수 있다.
    - https://foo.co.kr/vehicles/suv?`model=q7`
  - URI 쿼리는 컬렉션의 결과를 페이지로 구분하여 나타내는데 사용한다.
    - https://foo.co.kr/vehicles/suv?`page=0&size=10&sort=asc`
- __API에 있어서 서브 도메인은 일관성 있게 사용해야 한다.__
  - https://foo.co.kr
  - https://api.foo.co.kr
- __클라이언트 개발자 포탈 서브 도메인은 일관성 있게 만든다.__
  - https://dev-api.foo.co.kr/vehicles/suv/q6
  - https://developer-api.foo.co.kr/vehicles/suv/q6


