## 어떤것이 새로워 졌나 ?!

**주의사항 createRoot 사용시 strict mode 사용하려면 5.x 리액트 라우터 호환성 문제가 있어서 라우터도 업데이트 해야합니다.**

제가 생각한 핵심 변경점 4가지

1. 자동 배치
2. 동시성
3. 서버 컴포넌트 지원
4. 새로운 Hook

## 자동 배치 (automatic batching)

자동 배치에 대해서 간략하게 알아보면. 예전에는 콜스택 안에서만 지원되던 자동 배치를 태스크 큐까지 확장된 것이다.
코드로 풀어서 설명하면,
```js
// 자동 배치 됨
const fun = (val, val2) => {
  setValue((prev) => val);
  setValue2((prev) => val2);
};

// 자동 배치 안됨
const fun = () => {
  // fetch
  fetch().then((response) => {
    setValue((prev) => response);
    setValue2((prev) => response);
  });
};

```
위 함수는 자동 배치가 되고 아래는 안된다.

### 주는 장점은 ??

성능 성능 성능 !!
자동 배치는 과도한 리랜더링 혹은 의미없는 리랜더링을 막아준다.!!

간단한 설명
> 리액트는 업데이트된 돔을 가상돔으로 메모리에 저장한다. 저장된 가상돔과 실제돔을 비교하고 바뀐 부분을 업데이트 한다.

우선 리액트의 랜더링 과정에 대해서 알아보자. (가상돔까지 설명하면 너무 길어져서 생략: 중요하니 꼭 확인 요망)  
가상돔의 핵심은 잠재적인 돔의 여러번의 랜더링 방지하고 이벤트 디바운싱과 같이 최후의 상태로 랜더링 하는 것이라고 대략적으로 설명할 수 있다.

### 랜더 전반적인 과정 살짝 딮하게 설명
최초의 랜더링 후 다시 리랜더링을 할수 있는 플로우는 다음과 같다.  


1. 트리거 >> dirty checking
2. 랜더 >> 재조정
3. 커밋 ~!! (마운트)

> 1. 트리거는 setState 호출, props 변경, 컴포넌트가 구족하는 context value 변경, React DOM render 함수를 강제로 다시 호출 하는 것등으로 할수 있다. 
보틍의 경우를 만 설명한다면 컴포넌트에서 state와 props에 변화감지를 하게 되어 해당 컴포넌트는 Dirty check 수행 한다. 

> 2. render 함수는 상태 갱신에 의해 새로운 엘리먼트를 반환한다. 트리구조 비교는 복잡도 문제가 있기때문에, 리액트는 key, props를 통해 변경되어야 할 놈 아닌놈을 구별한다.  
비교할땐 root부터 시작해서 엘리먼트 타입 > 새로운 트리, 속성 > 속성 교체,  >> 자식 노드를 재귀적으로 처리한다.!! (중요!! 부모니에 자식으로 제귀)  
재귀적 처리 과정에 key를 통해 모든 트리를 다 갱신하는게 아닌 새로 생성된 추가 key의 자식만 갱신하는것으로 최적화를 노렸다.  
(이것을 알게되면 여태까지 해왔던 습관중 map > key > index의 습관은 버리는게 좋다. 데이터 unique key로 하는 좋다. 하지만 귀찮다..ㅎㅎㅎ)

> 3. 커밋 단계에서는 돔 업데이트가 진행된다. 조정 단계에서 전달된 새로운 정보(alternate tree, Effect list)를 통해 실제 돔에 반영한다.
alternate tree를 통해 업데이트 될 돔 정보를 얻고 Effect list를 통해 변경할 엘리먼트 정보를 담고 있는 리스트로써 리스트에 없는 것은 새로운 업데이트 요소가 아니므로 리랜더링시  
업데이트 되지 않는다. 리스트에 있는 요소로 리랜더링 되면서 useEffect가 이때 실행 된다. 
[설명](https://blog.logrocket.com/deep-dive-react-fiber/#commit-phase)
![콜스텍](https://blog.logrocket.com/wp-content/uploads/2019/11/function-call-stack-1.png)
![](https://velog.velcdn.com/images%2Fdev-mish-mash%2Fpost%2F56804715-f8f5-4742-a9f7-27d9f4702c1a%2F%EB%A6%AC%EC%95%A1%ED%8A%B8%20%EB%A0%8C%EB%8D%94%20%EA%B3%BC%EC%A0%95.gif)

랜더링과 자동배칭에 대해서 연관지어  생각해 보자.  
가상돔을 쓰는 근본적이 이유에서 알수 있는 불필요한 랜더를 줄잀수 있는 것이다.
[[자동 배칭  토론]](https://github.com/reactwg/react-18/discussions/21)
[[사용 큐 소스코드]](https://github.com/facebook/react/blob/163e81c1f88a47749e092f2d5b31b7c919f07de8/packages/react/src/ReactCurrentActQueue.js)

[[리액트 소스코드 설명글]](https://holmeshe.me/understanding-react-js-source-code/)

## 동시성 모드

돔이 랜더링 되는 동안 모든 작업이 차단 되는 것을 방지하기 위한 업데이트!!

사용자 이벤트가 실행되는 동안 동시성을 위해 우리는 여러가지 차선책으로 작업하고 있었음. (디바운스, 쓰로틀링, setTimer 등등)  
하지만 완벽하게 동시성 보장이 되지 않음!. (모든 우회 방법은 지연처리가 기반되어 있고, 이건 비확정적임..)


