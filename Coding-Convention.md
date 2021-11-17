# 코딩 컨벤션


### import 규칙
- 절대 경로를 사용하는 모듈과 상대 경로를 사용하는 모듈을 구분한다. 같은 디렉토리 내에 파일이 존재하는 경우를 제외하면 모두 절대 경로를 사용한다.
```javascript
import { color } from 'styles/Theme';
import { Container } from './GlobalStyles' // 스타일 컴포넌트인 Container
```

### 변수, 함수, 클래스 명명 규칙
- 파일네이밍
    - 컴포넌트 &rarr; `PascalCase`
    - 외 &rarr; `cammelCase`
- 상수 &rarr; `SNAKE_CASE`
- 함수 및 변수 &rarr; `cammelCase`
- 컴포넌트, 스타일 컴포넌트 &rarr; `PascalCase`
- 변수는 명사형으로 작성
- 함수는 서술형으로 작성

### prettier
- 기본적인 코드 컨벤션은 prettier를 이용한다.
