### 왜 API 요청하는데 에러가..?

- 개발 초기, 클라이언트에서 API 요청을 하던 도중 다음과 같은 에러가 발생했었습니다.

> 🚨 Access to fetch at ‘https://api.lubycon.com/me’ from origin ‘http://localhost:3000’ has been blocked by CORS policy: No ‘Access-Control-Allow-Origin’ header is present on the requested resource. If an opaque response serves your needs, set the request’s mode to ‘no-cors’ to fetch the resource with CORS disabled.

- 처음에는 CORS에 대한 개념도 없었기 때문에, 서버 측 문제인가? 하면서 서버 측 코드를 뒤져봤던 기억이 있습니다. 후에 이슈에 관련하여 추가로 검색한 결과, CORS 정책을 위반했기 때문에 저런 에러가 발생했다는걸 알 수 있었습니다!

### CORS 정책이란?
