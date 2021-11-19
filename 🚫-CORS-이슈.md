### 왜 API 요청하는데 에러가..?

- 개발 초기, 클라이언트에서 API 요청을 하던 도중 다음과 같은 에러가 발생했었습니다.

> 🚨 Access to fetch at ‘https://api.lubycon.com/me’ from origin ‘http://localhost:3000’ has been blocked by CORS policy: No ‘Access-Control-Allow-Origin’ header is present on the requested resource. If an opaque response serves your needs, set the request’s mode to ‘no-cors’ to fetch the resource with CORS disabled.

- 처음에는 CORS에 대한 개념도 없었기 때문에, 서버 측 문제인가? 하면서 서버 측 코드를 뒤져봤던 기억이 있습니다. 후에 이슈에 관련하여 추가로 검색한 결과, CORS 정책을 위반했기 때문에 저런 에러가 발생했다는걸 알 수 있었습니다!

### CORS 정책이란?
> HTTP 헤더를 사용하여 브라우저가 한 출처에서 실행중인 웹 애플리케이션에 선택된 액세스 권한을 부여하도록하는 메커니즘 (출처: MDN)

- 브라우저에서 기본적으로 API를 요청 할 때에는 브라우저의 현재 주소와 API 의 주소의 도메인이 일치해야만 데이터를 접근 할 수 있게 되어 있습니다. 만약 다른 도메인에서 API를 요청해서 사용 할 수 있게 해주려면 CORS 설정이 필요합니다. 

- CORS라는 방어막이 존재하기 때문에 이 곳 저 곳에서 가져오는 리소스가 안전하다는 최소한의 보장을 받을 수 있는 것입니다.

- 따라서, 제 프로젝트에서 생겼던 이슈는 localhost:3000에서 localhost:5000으로, 즉 서로 다른 도메인으로 요청했기 때문이라고 이해하였습니다.

### 해결 과정

#### 1. 서버 측 해결방식

👉 **이후 저는 "그럼, 서버 쪽에서 현재 요청하는 도메인(localhost:3000)을 허용해주면 되는거 아닌가?" 라는 생각을 했습니다.**

- HTTP 응답헤더에 `Access-Control-Allow-Origin : *(=all) 혹은 Access-Control-Allow-Origin: localhost:3000` 이렇게 설정한다면 해결이 될 거라 생각했습니다.

- 검색 결과 express에서는 이를 쉽게 해결해주는 미들웨어인 `cors`가 있었습니다.

```js
const express = require('express')
const cors = require('cors')
const app = express()
 
app.use(cors())
// 기본적으로 origin : *이 설정됩니다.
```

- 하지만, 최종적으로 선택한 방법은 서버측에서 해결하는 것이 아닌 클라이언트 측에서 해결하는 방식이었습니다. 먼저 제가 해결한 방식은 다음과 같습니다.

#### 2. 클라이언트 측 해결방식

👉 추가로 검색한 결과, 서버가 아닌 프론트단에서도 **프록시 설정**을 통해 이 문제를 해결할 수 있는 방법이 있다는 걸 알게 되었습니다. 

> 프록시 서버: 브라우저와 서버를 통신하는 과정 중간에서 정보교환을 도와주는 중간 서버 ( 브라우저 - 프록시 서버 - 서버 )

- 프록시 서버는 '헤더를 추가하거나 요청을 허용/거부하는 역할을 중간에서 해주기 때문에 `Access-Control-Allow-Origin : *`의 헤더를 담아 응답해준다' 라고 이해했습니다. 

- 따라서 프론트에서 `http-proxy-middleware`라는 패키지를 설치한 뒤, `setUpProxy.js` 파일을 생성해

```js
const { createProxyMiddleware } = require('http-proxy-middleware');

module.exports = function(app) {
  app.use(
    '/api',
    createProxyMiddleware({
      target: 'http://localhost:5000',
      changeOrigin: true,
    })
  );
};
```
- 위와 같이 작성해 에러를 해결했습니다!

### 결론
- 저는 최종적으로 👌 **프록시 설정을 통해 클라이언트 측에서 에러를 해결했습니다.**

- 저는 FE 개발자를 목표로 공부하고 있기 때문에, 추후 실제 업무에서는 서버 헤더를 설정할 수 있는 상황이 없을 것이라 생각해서 클라이언트 쪽에서 해결하는 방식이 맞다고 생각했습니다. 

- 인증, JWT와 더불어 어려웠던 기능이었습니다.😂 CORS 정책이라는 개념에 대한 이해를 먼저 해야 했기에 해결하는데 시간이 오래 걸렸기 때문이지 않을까 싶습니다!

### 참조 링크
- [http-proxy-middleware](https://www.npmjs.com/package/http-proxy-middleware)
- [CORS는 왜 이렇게 우리를 힘들게 할까?](https://evan-moon.github.io/2020/05/21/about-cors/)
- [CORS와 Webpack DevServer Proxy](https://react.vlpt.us/redux-middleware/09-cors-and-proxy.html)