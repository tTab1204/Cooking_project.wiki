저는 로그인을 위해 토큰 인증 방식(JWT)을 사용했습니다. 토큰 인증 방식에 대한 설명은 [여기에서!](https://github.com/tTab1204/Cooking_project/wiki/JWT(JSON-Web-Token)%EB%8A%94-%EC%99%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B1%B8%EA%B9%8C%3F)

### 개념적인 이해는 했지만, 어떻게 적용하는 거죠?

```js
const jwt = require("jsonwebtoken");

// 토큰 생성 함수
userSchema.methods.generateToken = function (cb) {
  const user = this;
  const token = jwt.sign(user._id.toHexString(), "secret");
  const oneHour = moment().add(1, "hour").valueOf();

  user.tokenExp = oneHour;
  user.token = token;
  user.save(function (err, user) {
    if (err) return cb(err);
    cb(null, user);
  });
};
```
- 비밀 번호가 같다면 token을 생성해주는 함수입니다. (`userSchema`의 method로 생성하였음)
- `sign` 메서드를 통해(유저 id + secretToken) 토큰을 생성합니다.
- **user 스키마의 token 필드에 생성한 토큰 정보를 넣어줍니다.** << 현재 해결 방안을 적용 중인 부분입니다. 
- 마찬가지로 토큰 만료 기간 또한 설정해줘야 하기 때문에 `oneHour` 변수를 `tokenExp` 필드에 넣어줍니다.
- 이렇게 토큰을 생성하는 함수를 만들었습니다.

### 추가적인 이슈(크리티컬한 이슈)
- 토큰 인증방식은 **'확장성'**에 큰 장점이 있습니다. 그러나 저는 현재 인증 기능 동작을 위해 DB에 직접 토큰 정보를 저장하는 방식을 사용(클라이언트의 토큰 정보와 서버의 토큰 정보가 일치하는지 확인)하기 때문에, 토큰 인증 방식을 사용한다고는 하지만, 서버 인증 방식과 차이점이 없는 상황입니다. '확장성'이라는 토큰 인증 방식의 장점을 활용하지 못하는 상태입니다.

#### 해결 방안

1. 로그인 시, 서버에서 발급한 JWT를 클라이언트에서는 쿠키에 담아 보관한다. 

2. 클라이언트에서 인증 요청을 보낼 때, 서버로 토큰 정보를 보냅니다.

3. 토큰은 헤더, 페이로드, 시그니처 코드로 이루어져 있는데, 그 중 시그니처 코드는 헤더+페이로드+서버에 저장된 암호화 키로 만들어집니다.

4. 서버에서는 클라이언트에서 받은 토큰(헤더+페이로드)을 복호화 하여, 서버에 저장된 암호화 키와 조합하여 새로 시그니처 코드를 만들어봅니다.

5. 이 새로 만들어낸 시그니처 코드와, 클라이언트에서 받은 토큰의 시그니처 키가 같다면, 인증된 사용자라는 것이 증명됩니다. 

### 주의할 부분!
- `jwt.sign(payload, secretKey)`에서 `payload`는 `string`형식이어야 합니다.
- 그러나 mongodb 에서 생성된 id (user._id)는 `string` 타입이 아니므로, `toHexString` 메서드를 사용해 형변환을 시켜줬습니다.

### 토큰을 생성하면 그 정보를 클라이언트에 저장해야 한다고 했잖아요. <br /> 클라이언트 어디에 저장해야 하는거죠?

```js
// login API
router.post('/login', (req, res) => {
        // ...
        // (1)
        res.cookie('w_authExp', user.tokenExp);
        res.cookie('w_auth', user.token).status(200).json({
          loginSuccess: true,
          userId: user._id,
});
```

- 1번 부분을 보면, 생성한 토큰 정보를 클라이언트에 보관해야 하는데, localStorage, sessionStorage, cookie 등 여러 방법이 있지만 저는 **🍪cookie**에 보관하는 방식을 택했습니다.

- cookie에 보관하게 된 이유는 [이 링크](https://velog.io/@yaytomato/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%90%EC%84%9C-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0#%F0%9F%A7%9E%E2%99%82%EF%B8%8Ftldr)를 참고한 결과, localSotrage 방식보다 cookie를 사용한 방식이 보안상 더 뛰어나다고 생각했기 때문입니다. localStorage에 토큰을 저장한다면 XSS 공격(해커가 클라이언트 브라우저에 Javascript를 삽입해 실행하는 공격)에 취약해지기 때문입니다.

- 그러나 쿠키에 저장하는 방식 또한, 쿠키에 세션 id나 accessToken을 저장해 인증에 이용하는 구조에 CSRF 취약점이 있다면 인증 정보가 쿠키에 담겨 서버로 보내집니다. 해커는 유저 권한으로 정보를 가져오거나 액션을 수행할 수 있습니다.

### 그럼 쿠키에 저장해도 문제잖아요?
- 이는 AccessToken과 RefreshToken을 활용하는 방안으로 개선해야할 부분입니다. 개선 방안은 다음 링크를 참고해주세요!([개선 방안](https://github.com/tTab1204/Cooking_project/wiki/AccessToken%EA%B3%BC-RefreshToken%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0))


### 참조 링크
- [npm jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)
- [인프런 강의 - 토큰 생성](https://www.inflearn.com/course/%EB%94%B0%EB%9D%BC%ED%95%98%EB%A9%B0-%EB%B0%B0%EC%9A%B0%EB%8A%94-%EB%85%B8%EB%93%9C-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EA%B8%B0%EB%B3%B8/lecture/37074?tab=note)
- [🍪 프론트에서 안전하게 로그인 처리하기](https://velog.io/@yaytomato/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%90%EC%84%9C-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0#%F0%9F%A7%9E%E2%99%82%EF%B8%8Ftldr)