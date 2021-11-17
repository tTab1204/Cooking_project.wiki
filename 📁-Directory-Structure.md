## 👩🏻‍💻 Cooking! 폴더 구조 👨🏻‍💻

```
📦client
 ┣ 📂public              # 정적 파일
 ┣ 📂src
 ┃ ┣ 📂pages            # 페이지
 ┃ ┣ 📂components       # 리액트 컴포넌트
 ┃ ┣ 📂hoc              # 고차 컴포넌트 (이용자 권한 설정 파일)
 ┃ ┣ 📂assets           # 이미지, 아이콘
 ┃ ┣ 📂_actions         # redux 타입, 액션 파일
 ┃ ┣ 📂_reducers        # redux 리듀서 파일
 ┃ ┣ 📂routes           # 페이지 라우트 파일
 ┃ ┣ 📂styles           # 프로젝트 스타일 관련
 ┃ ┣ 📂utils            # 유틸 함수
 ┃ ┣ 📂constants        # 상수 파일
 ┃ ┣ 📜App.js           # 기본 페이지 (라우팅)
 ┃ ┣ 📜index.js         # 리액트 렌더링 파일
 ┣ 📜jsconfig.json        # 자바스크립트 설정 파일
 ┣ 📜setupProxy.js        # 프록시 설정을 위한 파일
 ┣ 📜.config-overrides.js # 웹팩 설정 오버라이딩 파일
 
 📦server
 ┃ ┣ 📂routes         # api 파일
 ┃ ┣ 📂config         # server 설정
 ┃ ┣ 📂models         # mongoose models
 ┃ ┣ 📂middleware     # 관리자 인증 설정 (auth)
 ┃ ┣ 📜index.js       # db, 서버 실행 파일   

📦uploads 사용자가 업로드한 이미지, 비디오 파일 등을 보관하기 위한 폴더
```

