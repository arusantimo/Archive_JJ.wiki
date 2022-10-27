## 어떤것이 새로워 졌나 ?!


![](https://miro.medium.com/max/1400/1*S7ITepkEa1dI6NNGsgL5LA.jpeg)
**주의사항 createRoot 사용시 strict mode 사용하려면 5.x 리액트 라우터 호환성 문제가 있어서 라우터도 업데이트 해야함.**

제가 생각한 핵심 변경점 4가지

1. 자동 배치
2. 동시성
3. 서버 컴포넌트 지원
4. 새로운 Hook

여기서 1차적으로는 자동 배치와 동시성만 다루려고 함.. 3.4는 다음에...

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
const fun = (val) => {
  setValue(val);
  // fetch
  fetch().then((response) => {
    setValue3((prev) => response);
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

우선 리액트의 랜더링 과정에 대해서 알아보자. (가상돔까지 설명하면 너무 길어져서 생략: 중요하니 꼭 확인 요망) 18버전의 이해를 위해선 필수...  

가상돔의 핵심은 잠재적인 돔의 여러번의 랜더링 방지하고 이벤트 디바운싱과 같이 최후의 상태로 랜더링 하는 것이라고 대략적으로 설명할 수 있다.

### 랜더 전반적인 과정 살짝 딮하게 설명
최초의 랜더링 후 다시 리랜더링을 할수 있는 플로우는 다음과 같다.  


1. 트리거 >> dirty checking
2. 랜더 >> 재조정
3. 커밋 ~!! (마운트)

> 1. 트리거는 setState 호출, props 변경, 컴포넌트가 구독하는 context value 변경, 초기 랜더 함수를 강제로 다시 호출 하는 것등으로 할수 있다. 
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
![](https://velog.velcdn.com/images%2Fdev-mish-mash%2Fpost%2F56804715-f8f5-4742-a9f7-27d9f4702c1a%2F%EB%A6%AC%EC%95%A1%ED%8A%B8%20%EB%A0%8C%EB%8D%94%20%EA%B3%BC%EC%A0%95.gif). 
출처 @dev-mish-mash님 블로그


랜더링과 자동배칭에 대해서 연관지어  생각해 보자.  
가상돔을 쓰는 근본적이 이유에서 알수 있는 불필요한 랜더를 줄잀수 있는 것이다.
[[자동 배칭  토론]](https://github.com/reactwg/react-18/discussions/21)
[[사용 큐 소스코드]](https://github.com/facebook/react/blob/163e81c1f88a47749e092f2d5b31b7c919f07de8/packages/react/src/ReactCurrentActQueue.js)

[[리액트 소스코드 설명글]](https://holmeshe.me/understanding-react-js-source-code/)

---

## 동시성

돔이 랜더링 되는 동안 모든 작업이 차단 되는 것을 방지하기 위한 업데이트 헬퍼!!

사용자 이벤트가 실행되는 동안 동시성을 위해 우리는 여러가지 차선책으로 작업하고 있었음. (디바운스, 쓰로틀링, setTimer 등등)  
하지만 완벽하게 동시성 보장이 되지 않음!. (모든 우회 방법은 지연처리가 기반되어 있고, 이건 비확정적임..)  * API 사용법 예제 코드는 따로 다루진 않으려 한다

### 동시성이란?
![ 동시성](https://steemitimages.com/p/D5zH9SyxCKdBnJaFeHnL3svQi9ZN2XzXDbzH7Wc9r2LWh2GLrpbbYJibKUFTLpeTm13mhQ3o2XmxHZJQj7TdUxAc3K9pZuzHRFrLX5Mn6mDwnVTxSizJjDTm5w6eLUxfAmLBMY?format=match&mode=fit&width=640)  
실제 물리적으로 동시에 일어나는것이 아닌, 흐름을 돌아가며 실행시켜 동시에 일어나는것 처럼 보이게 한다.(병렬 처리와는 다름!)
자바스크립트는 기본적으로 싱글 스레드 언어이기 때문에. 동시성을 보장하기 위해서 이벤트 루프라는 시스템을 사용한다.

이벤트(액션)에 기반한 것이기 떄문에 우리는 이것을 이해 하기 위해 (동기,비동기) (블록, 논블록)이란 정의애 대해서 알아야한다.  
  
![](https://user-images.githubusercontent.com/43923432/131020865-c1204a48-5bc4-4672-b36b-8f00295c6deb.png)  

블록/논불록
> 함수 호출에서의 분기이다. 또한 제이어권의 분기로도 설명이 가능하다. 동시성과 함께 함수로써 생각해 본다면 A함수와 B함수 두개가 있다고 할때,  
A가 내부 정의된 로직을 모두 실행하고 완료 되기 전까지는 B가 호출되지 못할때 블록 / A가 실행하는 도중 내부에서 B를 호출할때 A가 B에 의해서 중단되지 않는다는 것일때는 논불록이라고 하며, 이때 제어권으로 넘어가 설명하면 블록은 A에서 B로 이동후 B완료후 이동하여 A가 진핼하는것 이고, 논블록은 A에서 B로 제어권이 넘어고 다사A로 넘어오는 것으로 A는 B의 완료 여부와는 다르게 제어권을 다시 회복한것으로 볼수 있다. 


동기/비동기
> 비동기은 결과(완료 여부)의 분기이다. 두개의 A,B 함수가 있다는 전재로 A와 B는 서로 결과물을 확인해야 하는 것이라면 동기, A와 B가 서로 언제 시작했는 지 언제 끝나 결과물을 확인하는지 체크하지 않는 경우라면 비동기로 판단할수 있다.

CPU binding, IO binding, observer, async await, generate, call back, file IO 등등을 이곳에 대입해 보면 이해하기 편해진다.

### 18에서의 동시성 업데이트 useTransition!

일반적으로 리액트 상태 업데이트 케이스를 2가지 전환 긴급으로 정의했지만 좀 더 정밀하게 말한다면 4가지 추상화된 정의 합성 케이스 4*4 를 들수 있다.  
block하거나 sync한 업데이트를 분기 위해서 이번에 18버전에서는 useTransition hook이 도입되었다. 바람직하지 않는 상태 업데이트를 방어 하고 대기 상태까지 알수 있다.  
같은 컨텍스트안에 있더라도 업데이트를 분리 할수 있게 된것이다. 기존에 이것을 위헤서 사용하던 timer를 통한 태스크 큐확장 처리는 문제가 있었다. 기존 상태 업데이트 감시 권한이
해당 컨텍스트 실행자가 가지고 있지 않기 때문에 ms조절을 잘해야한다...ㅠ 하지만 이제 우리는 이 문제를 sync하고 block 하게 처리할수 있게 된 것이다.!


### useDeferredValue은 ??

useDeferredValue의 경우는 필수 조건 설정(으로 업데이트를 지연 처리 할수 있다.  필수 값에 의해 block / sync해야 한다면 해당 값을 훅에 인자로 넘겨 deferredValue로 선언  
그렇게 하면 리액트에서는 해당 값을 필수 업데이트 조건 값으로 판단해 리액트 트렌지션 트리거에서 특정 업데이트를 방어 할수 있다. 업데이트 방어 기간 동안 사용자 경험을 차단하지 않는다.  


이렇게 동시성에서는 개발자에게 좀 더 업데이트에 대한 권한을 넘겨줌으로써 동기적이고 블럭한 업데이트를 구현할 때에도 사용자 경험을 방해하지 않게 개발 할수 있게 해줬다.

### tearing?!!

동시성 기능으로 인해 우리가 고려하게 된 추가 사항이 존재하게 된다.  
이문제는 아주 살짝만 고민해 보면 이해가 바로 간다. 우리는 이제 임의로 업데이트를 동기 비동기화 할수 있기 때문에 업데이트 중간  
외부 상태에 따라 업데이트 하는 경우 우리가 업데이트 지연 처리하는것과 통합되지 않는 플로우이기 때문에 이전의 강제 업데이트에 비해 시작적 불인치가 일어날 수 있을 것이다.  
[tearing 토론](https://github.com/reactwg/react-18/discussions/69)

![](https://user-images.githubusercontent.com/2440089/124805949-29edc180-df2a-11eb-9621-4cd9c5d0bc5c.png)

대부분의 규모가 있는 프로젝트의 경우 외부 상태관리 툴을 쓰기때문에 이런 경우 상태 불일치가 많이 일어날수 있다. 대부분의 상태관리 툴에서는 상태 변경에 대한 액션을 캡슐화 하여
새로운 상태를 반환하는 것으로 되어 있어서 이번에 새로 나온 훅을 사용하지 않고 랜더링 성능 향상을 기대할 수 있는데, 혼용하여 내부 상태와 통합 하여 사용한 경우라면 문제가 될것이다.  
[useMutableSource 이슈 토론](https://github.com/reactwg/react-18/discussions/84)
[useMutableSource → useSyncExternalStore 이슈 토론](https://github.com/reactwg/react-18/discussions/86)


해결 방법은 크게 두가지 정도
1. internal store만 사용해서 업데이트하는 것
2. useSyncExternalStore를 사용해서 외부 상태로 랜더링을 다시 실행

2번의 경우 랜더링 시간이 외부상태의 변경되기 까지로 지연 되는것이기 때문에 랜더링 시간이 지연되는 단점이 있으나, tearing발생을 막을 수 있다.




