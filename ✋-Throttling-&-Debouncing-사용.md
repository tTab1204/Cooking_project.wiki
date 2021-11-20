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

---


### Throttoling과 Debouncing이 뭘까?

#### Throttling
- 연이어 발생한 이벤트에 대해, 일정한 delay를 포함시켜 연속적으로 발생한 이벤트는 무시하는 방식을 뜻한다. 즉, delay 시간동안 호출된 함수는 무시하는 케이스입니다.

#### Debouncing
- 연이어 발생한 이벤트를 하나의 그룹으로 묶어서 처리하는 방식으로, 주로 그룹에서 마지막, 혹은 처음에 처리된 함수를 처리하는 방식으로 사용되곤 합니다. 

---

### 사용 이유

- 위의 정의를 보면, **연속적으로 발생하는 이벤트**를 제어하기 위해 사용된다고 보입니다. 실제로 제가 `resize, scroll` 이벤트를 콘솔로 찍었을 때, 굉장히 이벤트가 많이 발생하는 것을 확인할 수 있었습니다.

- 이런 이벤트가 발생할 때마다 의도한 동작을 하게 된다면 너무 많은 re-render가 발생합니다. (리렌더링은 성능에 크게 영향을 미치는 요소입니다)

> 결론: 그래서 이런 류의 이벤트 리스너는 throttle, debounce등으로 어느정도 텀을 줘서 이벤트 리스너가 동작하게끔 하여 성능적인 이점도 가져가게 됩니다!

---

### 프로젝트 적용

- 저는 다음과 같이 **키워드 검색**을 할 때, 디바운싱을 적용해 주었습니다.

- 키워드 검색 시에 음절마다 API 호출이 일어나는게 과도하다고 생각해서, `delayedApiCall`이라는 함수를 만들어 적용해줬습니다.

- 400ms 동안 입력(이벤트)이 없다면 입력이 끝난 것으로 치고 함수를 호출하게 됩니다.

```js
// lodash 라이브러리 사용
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
---

### ⚙ Throttling & Debouncing의 작동 코드

```js
// Throttling
let timer;
const throttle = (callback, delay) => {
  if(!timer) {
    timer = setTimeout(()=>{
      timer = null;
      callback();
    }, delay);
  }
}
```

1) 특정 함수가 실행되려고 할 때, timer가 존재하는지 확인합니다. (바로 실행되지는 않습니다)

2) timer가 없다면 callback 함수를 예약합니다.

3) delay시간 후 timer는 없어지고, 예약했던 함수를 실행합니다.

4) 그러므로 delay시간동안은 timer가 있으므로 아무리 많이 호출해도 callback함수는 특정 시간마다 한 번 실행됩니다.

5) delay만큼 시간이 지났다면 timer가 사라졌으므로 그 다음 동작이 setTimeout에 예약됩니다.

---

```js
// Debouncing
let timer;
const debounce = (callback, delay) => {
  if(timer){
    clearTimeout(timer);
  }
  timer = setTimeout(callback, delay);
}
```

1) 특정 함수가 실행되려고 할 때, timer가 존재하는지 확인합니다. (바로 실행되진 않습니다)

2) timer가 있다면? timer 예약을 취소합니다.

3) 그리고 timer가 있든 없든 callback함수가 delay시간 뒤 실행되도록 예약합니다.

4) delay시간만큼 흐르기 전에, 다시 해당 callback함수를 실행하고자 하면 이전 예약을 취소하고 다시 예약합니다.

5) 계속 callback 함수를 실행하고자 하면 최종 실행되는 시간이 계속 지연됩니다.

6) delay시간 안에 다시 함수를 실행시키지 않으면 원래 하려던 동작을 하게됩니다.

### 결론
- Throttling & Debouncing의 개념 자체는 크게 어렵지 않았습니다. 

- 그러나 라이브러리가 아닌 실제 코드를 봤을 때는?😂 이해하는데 시간이 오래 걸렸습니다.

- 두 개념을 알게 된 이후로 계속 이벤트 호출, 리렌더링에 신경쓰게 되는 저를 발견했습니다 :)

