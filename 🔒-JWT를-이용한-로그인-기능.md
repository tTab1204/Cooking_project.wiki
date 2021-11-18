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
- 비밀 번호가 같다면 token을 생성해주는 함수다. (`userSchema`의 method로 생성하였음)
- `sign` 메서드를 통해(유저 id + secretToken) 토큰을 생성한다.
- user 스키마의 token 필드에 생성한 토큰 정보를 넣어준다.
- 마찬가지로 토큰 만료 기간 또한 설정해줘야 하기 때문에 `oneHour` 변수를 `tokenExp` 필드에 넣어준다.
- 이렇게 토큰을 생성하는 함수를 만들었다!

```js
// login API
router.post('/login', (req, res) => {
  User.findOne({ email: req.body.email }, (err, user) => {
    if (!user)
      return res.json({
        loginSuccess: false,
        message: 'Auth failed, email not found',
      });

    user.comparePassword(req.body.password, (err, isMatch) => {
      if (!isMatch)
        return res.json({ loginSuccess: false, message: 'Wrong password' });

      user.generateToken((err, user) => {
        if (err) return res.status(400).send(err);

        // (1)
        res.cookie('w_authExp', user.tokenExp);
        res.cookie('w_auth', user.token).status(200).json({
          loginSuccess: true,
          userId: user._id,
        });
      });
    });
  });
});
```

- 1번 부분을 보면, 생성한 토큰 정보를 클라이언트에 보관해야 하는데, localStorage, sessionStorage, cookie 등 여러 방법이 있지만 난 cookie에 보관하는 방식을 택했다.

- cookie에 보관하게 된 이유는 [이 링크](https://velog.io/@yaytomato/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%90%EC%84%9C-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0#%F0%9F%A7%9E%E2%99%82%EF%B8%8Ftldr)를 참고한 결과, localSotrage 방식보다 cookie를 사용한 방식이 보안상 더 뛰어나다고 생각했기 때문이다.

```js
// 토큰 인증 함수
userSchema.statics.findByToken = function (token, cb) {
  const user = this;

  jwt.verify(token, "secret", function (err, decode) {
    user.findOne({ _id: decode, token: token }, function (err, user) {
      if (err) return cb(err);
      cb(null, user);
    });
  });
};
```

### 참조 링크
- [npm jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken)
- [인프런 강의 - 토큰 생성](https://www.inflearn.com/course/%EB%94%B0%EB%9D%BC%ED%95%98%EB%A9%B0-%EB%B0%B0%EC%9A%B0%EB%8A%94-%EB%85%B8%EB%93%9C-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EA%B8%B0%EB%B3%B8/lecture/37074?tab=note)
- [🍪 프론트에서 안전하게 로그인 처리하기](https://velog.io/@yaytomato/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%90%EC%84%9C-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0#%F0%9F%A7%9E%E2%99%82%EF%B8%8Ftldr)