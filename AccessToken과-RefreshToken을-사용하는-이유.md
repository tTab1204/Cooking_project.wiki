[앞선 글](https://github.com/tTab1204/Cooking_project/wiki/%F0%9F%94%92-JWT%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5)에서, 토큰에 대한 보안을 강화하기 위해 AccessToken과 RefreshToken을 활용해야 한다고 작성했습니다. 두 토큰의 정의에 대해 간단히 살펴보면 다음과 같습니다.

#### AccessToken
- 기본적으로 발급해서 사용하고 있는 토큰입니다. 현재 제 프로젝트에는 AccessToken만 있는 상태입니다.
- 실질적인 인증 정보는 accessToken인데 일정 시간이 지나면 만료하는 구조를 가지고 있습니다.
- 로그인 후 며칠 뒤 로그인이 만료돼서 다시 로그인해야 했던 경험이 있다면, 바로 이 때문입니다!
- 일반적으로, 1시간 정도의 짧은 만료기간을 가지고 있습니다.

#### RefreshToken
- RefreshToken은 AccessToken과 똑같은 형태의 JWT입니다. 
- 처음에 로그인을 완료했을 때 Access Token과 **동시에 발급되는 RefreshToken**은 긴 유효기간을 가지면서, AccessToken이 만료됐을 때 새로 발급해주는 토큰이 됩니다.

### AccessToken의 만료기간을 설정하지 않고 계속 사용하면 되는거 아닌가요?
- AccessToken은 데이터 요청마다 HTTP 통신을 하기 때문에 탈취 될 위험이 높습니다. 그래서 AccessToken만 사용하는 방식은 토큰이 탈취되어 악용될 위험이 높기 때문에 안전한 방법이 아닙니다.
- AccessToken의 유효기간을 짧게 설정한다면, 토큰이 만료됐을 경우에 해당 토큰으로 API요청을 보낼 수 없게 됩니다.
- 하지만 유효기간이 짧다면 매번 사용자는 로그인을 다시 해야합니다. 이러한 문제를 해결하기 위해 위에서 언급했던 **유효기간이 긴!** RefreshToken을 발급해서 사용자에게 편의를 제공하는 것입니다. (영어로 silent refresh라고 합니다)

> AccessToken과 RefreshToken을 모두 사용하는 것이 AccessToken만을 사용했을 때보다 더 안전합니다.

### 구체적으로 어떻게 AccessToekn이 만료됐을 때 RefreshToken이 토큰을 새로 발급해준다는 건가요?

- `POST /login:` 이메일, 비밀번호를 보내면 refreshToken과 accessToken을 리턴합니다.

- `POST /silent-refresh:` 쿠키에 담긴 refreshToken이 자동으로 보내지면 새로운 refreshToken과 accessToken을 리턴합니다.

- `slient-refresh`라는 API가 추가되었습니다.

```js
onLogin = (email, password) => {
    const data = {
        email,
        password,
    };
    axios.post('/login', data)
        .then(onLoginSuccess)
        .catch(error => {
            // ... 에러 처리
        });
}

onSilentRefresh = () => {
    axios.post('/silent-refresh', data)
        .then(onLoginSuccess)
        .catch(error => {
            // ... 로그인 실패 처리
        });
}

onLoginSuccess = response => {
    const { accessToken } = response.data;

    // accessToken 설정
    axios.defaults.headers.common['Authorization'] = `Bearer ${accessToken}`;

    // accessToken 만료하기 1분 전에 로그인 연장
    setTimeout(onSilentRefresh, JWT_EXPIRRY_TIME - 60000);
}
```




### 참조 링크
- [프론트에서 안전하게 로그인 처리하기](https://velog.io/@yaytomato/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%90%EC%84%9C-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0#%F0%9F%A7%9E%E2%99%82%EF%B8%8Ftldr)
- [쉽게 알아보는 서버 인증 2편](https://tansfil.tistory.com/59)