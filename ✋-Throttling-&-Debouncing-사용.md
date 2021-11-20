### 작성 이유
- 먼저, Throttling & Debouncing과 디바운싱은 어려웠던 기능이라기 보다는 당시에는 처음 보는 개념임과 동시에 성능에 대한 인식을 처음으로 하게 된 계기였기에 위키를 작성하게 되었습니다!

- 이 Cooking! 프로젝트가 아니라 현업자 분들과 함께 진행하는 프로젝트가 있는데, 거기서 처음 보는 코드를 발견했습니다.🤔

```js
const cal = useRef<any>(null);

useEffect(() => {
   const onResize = throttle(() => {
   cal.current.calendarInst.render();
}, 30);

```

- 이 때 처음으로 `throttle & debounce`의 존재를 알게 되었습니다.


### Throttoling과 Debouncing이 뭘까?

#### Throttling
- 연이어 발생한 이벤트에 대해, 일정한 delay를 포함시켜 연속적으로 발생한 이벤트는 무시하는 방식을 뜻한다. 즉, delay 시간동안 호출된 함수는 무시하는 케이스입니다.

#### Debouncing
- 연이어 발생한 이벤트를 하나의 그룹으로 묶어서 처리하는 방식으로, 주로 그룹에서 마지막, 혹은 처음에 처리된 함수를 처리하는 방식으로 사용되곤 합니다. 

### 사용 이유

- 위의 정의를 보면, **연속적으로 발생하는 이벤트**를 제어하기 위해 사용된다고 보입니다. 실제로 제가 `resize, scroll` 이벤트를 콘솔로 찍었을 때, 굉장히 이벤트가 많이 발생하는 것을 확인할 수 있었습니다.

- 이런 이벤트가 발생할 때마다 의도한 동작을 하게 된다면 너무 많은 re-render가 발생합니다. (리렌더링은 성능에 크게 영향을 미치는 요소입니다)

> 결론: 그래서 이런 류의 이벤트 리스너는 throttle, debounce등으로 어느정도 텀을 줘서 이벤트 리스너가 동작하게끔 하여 성능적인 이점도 가져가게 됩니다!

### 프로젝트 적용

- 저는 

```js
import _ from 'lodash';

const inputRef = useRef(null);

const delayedApiCall = useRef(
    _.debounce(value => refreshFunction(value), 400),
).current;

const searchHandler = e => {
   setSearchTerm(e.target.value);
   delayedApiCall(e.target.value);
};
```