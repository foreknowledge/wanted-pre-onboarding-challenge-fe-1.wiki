# Redux

Redux는 Flux 패턴을 이용한 하는 "전역" 상태 관리 라이브러리 입니다.

## Flux 패턴

Flux는 앱이 커지며 MVC 모델에서 View와 Model의 양방향 결합으로 인해 발생하는 복잡성 문제를 해결하기 위해서 도입이 되었습니다.

<img width="700" alt="Screen Shot" src="https://user-images.githubusercontent.com/29790944/212474909-59155473-b603-4c81-b8f8-de3f84af69df.png">

Flux 패턴은 MVC와는 다르게 데이터가 한 뱡향으로 흐릅니다. 그렇기 때문에 업데이트가 발생할 수 있는 방법과 시기를 제한하여 상태 변경을 **예측 가능하게** 만듭니다.

<img src="https://user-images.githubusercontent.com/29790944/212473295-a1996352-5c3c-47a2-bec8-0c5c30a0099f.png" alter="Flux data flow" width="700"/>

각 단계 별로 일어나는 일을 간단하게 요약하면 다음과 같습니다.

1. action을 dispatch로 보낸다. (action은 type과 payload를 담고 있다.)

2. dispatch에 action이 들어오면, 자신에게 등록된 모든 store의 콜백을 호출해서 액션을 전달한다.

3. store는 `action.type`에 따라 로직을 처리한 뒤 데이터의 변경이 일어났음을 알리기 위해 이벤트를 발생시킨다.

4. controller view에서 이벤트를 감지해 관련 View를 리렌더링 한다.


## Redux 패턴

위의 Flux 패턴을 차용해서 만들어진 Redux도 마찬가지로 데이터가 아래와 같이 한 방향으로 흐릅니다.

<img src="https://user-images.githubusercontent.com/29790944/212475597-a0045532-188f-4eed-a096-a9fb43d83179.png" alter="Redux data flow" width="700"/>

Flux에서의 Dispatcher가 Redux에서 Reducers로 대체된 것일 뿐 큰 흐름은 동일합니다.

1. action이 reducers를 거쳐서 새로운 상태를 생성합니다.
2. 새로운 상태가 store에 업데이트 되면서 데이터 변경 이벤트를 발생시킵니다.
3. View/UI에서는 store의 이벤트를 받아서 자신의 UI를 업데이트 합니다.

## createStore.js의 최소 기능 구현

Redux에서의 핵심은 `createStore` 입니다. 

`createStore`는 reducer를 인자로 넣으면, {dispatch, subscribe, getState}로 구성된 객체를 리턴합니다.

`createStore()` 함수의 예외처리, enhancer, observable 등 고급 기술을 모두 뺀 scratch를 아래와 같이 작성 해 보았습니다.

```javascript
function createStore(reducer) {
  let state = {};
  let listeners = [];

  // action을 수행해서 state를 업데이트 하고, 모든 리스너를 호출한다.
  function dispatch(action) {
    state = reducer(state, action);
    listeners.forEach((listener) => listener());
  }

  // 리스너를 받아 추가한다.
  function subscribe(listener) {
    listeners.push(listener);
    return function unsubscribe() {
      listeners = listeners.filter((item) => item != listener);
    };
  }

  // 현재 state 리턴
  function getState() {
    return state;
  }

  // reducer에서 받은 initialState 적용
  dispatch({})

  return { dispatch, subscribe, getState };
}
```

