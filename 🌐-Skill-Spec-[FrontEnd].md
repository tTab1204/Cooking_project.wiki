# Skill Spec
## Framework, Library 선정 이유

**1. React Framework: CRA(create-react-app) without eject**

- 처음 프로젝트를 시작 당시에는(21.04), 웹팩과 Next.js 대한 이해가 매우 부족했기 때문에 가장 익숙했던 CRA 방식을 채택했음. 
- 후에 웹팩 커스터마이징을 공부한 뒤 eject는 하지 않고 **웹팩 오버라이딩**을 일부 진행함.<br /> eject를 사용하지 않아 기존 설정들을 신경쓰지 않고도 원하는 설정만 적용할 수 있어서 <br />유지보수면이나 가독성 측면에서 좋다고 판단함.


**2. Ant-design (UI 라이브러리)**
- FE뿐만 아니라 BE까지 혼자 프로젝트를 진행해야 했기에 UI 구현보다는 주요 기능들을 <br />완성하는 것이 우선순위가 높다고 판단해 UI 라이브러리 사용을 결정함. <br />개인적으로 UI 라이브러리 중 가장 디자인이 깔끔하다고 생각한 Ant-design을 선택하게 되었음. 

**3. Redux (상태 관리 라이브러리)**

- redux와 recoil중 고민했는데 flux 패턴을 이해하는 것과 현재 가장 많이 사용되는 상태관리 라이브러리를 먼저 사용해보는게 좋다고 판단함.

**4. styled-components (스타일 도구)**
- javascript 파일 내에서 스타일을 관리할 수 있도록 해주는 라이브러리 (CSS-in-JS)
- React에서 props를 활용한 조건부 스타일링 가능
- CSS를 컴포넌트화 할 수 있어 스타일시트의 파일을 유지보수 할 필요가 없음.
- 상세 선정 이유 링크: [https://velog.io/@ken1204/styled-components-선정의-이유](https://velog.io/@ken1204/styled-components-%EC%84%A0%EC%A0%95%EC%9D%98-%EC%9D%B4%EC%9C%A0)

**5. prettier**
- prettier: 코드 컨벤션 및 스타일 설정