## 👩🏻‍💻 예시 폴더 구조 👨🏻‍💻

```
📦client
 ┣ 📂public              # 정적 파일
 ┣ 📂src
 ┃ ┣ 📂components       # 리액트 컴포넌트
 ┃ ┣ 📂hoc              # 고차 컴포넌트 (이용자 권한 설정 파일)
 ┃ ┣ 📂assets           # svg 이미지
 ┃ ┣ 📂_actions         # redux 타입, 액션 파일
 ┃ ┣ 📂_reducers        # redux 리듀서 파일
 ┃ ┣ 📂routes           # 페이지 라우트 파일
 ┃ ┣ 📂styles           # 프로젝트 스타일 관련
 ┃ ┣ 📂utils            # 유틸 함수
 ┃ ┣ 📂constants        # 상수 파일
 ┃ ┣ 📜App.js           # 기본 페이지 (라우팅)
 ┃ ┣ 📜index.js         # 리액트 렌더링 파일
 ┣ 📜package.json         
 ┣ 📜jsconfig.json        # 자바스크립트 설정 파일
 ┣ 📜setupProxy.js        # 프록시 설정을 위한 파일
 ┣ 📜.config-overrides.js # 웹팩 설정 오버라이딩 파일
 
 📦server
 ┃ ┣ 📂__test__          # 테스트 코드
 ┃ ┣ 📂seeders           # db seeder 설정 및 실행
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂api            # graphql resolvers
 ┃ ┃ ┣ 📂config         # server 설정
 ┃ ┃ ┣ 📂models         # mongoose models
 ┃ ┃ ┣ 📂passport       # auth 및 passport 인증 설정
 ┃ ┃ ┣ 📂services       # db에 접근하는 서비스 로직
 ┃ ┃ ┣ 📂types          # 타입스크립트 타입
 ┃ ┃ ┣ 📂util           # 유틸 함수
 ┃ ┃ ┣ 📜app.ts         # 서버 설정 파일
 ┃ ┃ ┣ 📜index.ts       # db, 서버 실행 파일 
 ┃ ┣ 📜.babelrc          # babel 설정 파일
 ┃ ┣ 📜.eslintrc.js      # eslint 설정 파일
 ┃ ┣ 📜.prettierrc       # prettier 설정 파일
 ┃ ┣ 📜jest.config.js    # jest 설정 파일
 ┃ ┣ 📜package.json     
 ┃ ┣ 📜tsconfig.json     #타입스크립트 설정 파일
```
