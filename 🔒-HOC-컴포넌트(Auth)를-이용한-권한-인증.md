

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