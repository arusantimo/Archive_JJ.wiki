# Promise? 비동기??
![image](https://user-images.githubusercontent.com/4675672/209745375-b0935396-58ed-47db-83c7-eea516d6691c.png)


## Promise
Promise는 현재에는 당장 얻을 수는 없지만 언젠가는 얻을수 있다고 여겨지는 데이터를 처리하기 위해서 존재합니다. (그것이 약속..!)   하지만 그것이 언제 해결될지 장담을 할수 없는 경우에 주로 사용되죠. I/O나 Network를 통해서 데이터를 얻는 경우가 대표적인데, CPU에 의해서 실행되는 코드 입장에서는 엄청나게 긴 지연 시간으로 여겨지기 때문에 Non-blocking 코드를 지향하는 자바스크립트에서는 이런 비동기처리가 매우 중요합니다. (프론트엔드 개발자는 비동기무세, 동시성무세)

> 좀더 범용적으로 풀이하면 병행 프로그래밍에서 실행을 동기화 하기위한 수단이 필요하고 그것의 프록시 역할을 하는 구현체입니다.



## 비동기

![image](https://user-images.githubusercontent.com/4675672/209281005-aa336464-5940-40d2-8e40-967392b0f966.png)
![image](https://user-images.githubusercontent.com/4675672/209281731-ceb7fba9-0ccd-4c1c-9e96-19351df278a9.png)

프로그래밍에서 '비동기'는 기본적인 코드의 흐름에서 독립적인 이벤트 발생과 이러한 이벤트를 처리하는 방법을 나타냅니다. 보통 데이터를 받아오거나, 사용자 이벤트(클릭, 스크롤등)을 처리하는 곳에서 주로 사용됩니다.


하지만 독립적인 이벤트가 현재 코드흐름에서 의존적인 것이라면, 우리는 이벤트를 제어하거나 결과를 통보 받아야 합니다.  
[ (제어의 흐름 ) > 이부분은 동시성 글에 있음. ] [동시성](https://github.com/arusantimo/Archive_JJ/wiki/React-18%EB%A5%BC-%EC%A1%B0%EA%B8%88-deep~%ED%95%98%EA%B2%8C--%ED%8C%8C%ED%97%A4%EC%B9%98%EA%B8%B0-%5B1%5D#%EB%8F%99%EC%8B%9C%EC%84%B1)

독립이벤트가 실행되고 그 이벤트 흐름이 메인 이벤트로 전환되는 것이 독립이벤트와 이벤트처리 예라고 할수 있습니다.
예시로는 다음 페이지로 이동하는 동작이 있습니다. (다음 페이지로 이동하기 위한 독립 이벤트가 실행되고 준비가 되면 현재 흐름에서 변화를 감지하고 이동한다.)  
![image](https://user-images.githubusercontent.com/4675672/209281904-e823e454-7f2d-456b-8b9c-b2c902726ba9.png)
위 그림과 같은 것을 원할 수 있는 의미죠.

비동기 처리를 위해서 크게 2개가 사용되는데 콜백과 프로미스입니다.

--- 

## but, 콜백 === 프로미스?

해결하고자 하는 것이 비동기 처리인 점에서는 같은 것으로 볼수도 있지만, 

근본적으로 해결하는 방법의 차이입니다. 

### 믿음이 충만한가?

독립적인 이벤트 결과를 감지하고 그에 따른 다른 결과를 이용한 처리를 한다는 같지만,

결과값의 흐름을 다시 독립 이벤트 흐름에서 원래 코드 흐름으로 가져와서 이용하기에는

프로미스의 방법이 더 맞습니다. 이런 제어권은 비동기프로그래밍에서는 매우 중요합니다.


![image](https://user-images.githubusercontent.com/4675672/209625097-996948a6-7326-454e-9ab3-1e38b2471f09.png)

(콜백 패턴으론 한번 보낸 제어권은 돌아오지 않는다..)

```js

f1();
const request = new XMLHttpRequest();
request.onreadystatechange = () => {
  // f1 보단 빨리 완료되면 안되지만... 제어권은 이미 
  // fetch 콜백 컨텍스트에 있기 때문에 언제 이 콜백 함수가 언제 실행될지 장담 할수 없다 ㅠ  
}

request.open("/endpoint", url);

// 그리고 더욱 이렇게 f2를 가장 뒷순위로 실행하고자 할때도 제어할수 없다.ㅠ

f2();

```

위 코드 처럼 메인 코드 흐름과 별개의 콜백 컨텍스트는 메인 코드흐름에서 결과를 제어 되고 통재하기 어렵습니다.


```js

const prInstance = fetch("/endpoint"); // 프로미스객체를 반환한다.

prInstance.then((res) => {
 // res 프로미스 객체에 담긴 결과값이다. resolve함수의 인자가 값으로 전달된다.
 f6();
})

f2();
f3();
f4();
f5();

```
![image](https://user-images.githubusercontent.com/4675672/209627885-5e1aea66-72c7-4877-88ab-6519eaae474c.png)


제어권이 결과를 감지할수 있는 프로미스객체로 다시 넘어온것을 알수 있습니다. 제어권이 넘어왔기 때문에 본 흐름에 프로미스를 통해 제어하기 편해졌습니다.  
또 콜백에 비해서 코드가 깔끔해지고, 실행순서를 예측하기 수월해졌습니다.

![image](https://user-images.githubusercontent.com/4675672/209658734-7a0aa433-464a-4c7a-8747-aa3c8f244648.png)
![image](https://user-images.githubusercontent.com/4675672/209658796-ef50acaa-79f7-4c3b-99dd-5e597f7746a8.png)

깔끔~!  
앞서 말씀드린 부분처럼 콜백패턴에 비해 프로미스를 사용하면 코드의 흐름 예측이 편해 집니다.  
우리가 큐의 이벤트루프 진입순서 정보를 알고 있고,  
이를 통해서 어떤 경우에도 순서상 콜 스택을 완료되기 전까지는 프로미스 콜백은 실행 되지 않는 다는 최종 정보를 통해  
코드상의 시인성 플러스 순서 제어가 쉬워지는 것입니다.

하지만 이것으로는 완벽하게 코드가 순서상으로 보장된 느낌이 없기 때문에 async await 문법으로 교정하면 좋습니다.  

깨알 Tip
- async 함수만으로는 비동기작동 X await 필수!!! (의외로 모르는 사람 많음..)
- 모든 프라미스 동작은 마이크로태스크 큐라 불리는 내부 프라미스 잡큐 에 들어가서 처리되기 때문에 프라미스는 항상 비동기로 처리. [마이크로태스크 MDN](https://developer.mozilla.org/ko/docs/Web/API/HTML_DOM_API/Microtask_guide)
- setTime아웃등은 매크로태스크로 순서상 마이크로태스크 이후 처리
![ddd](https://uploads.disquscdn.com/images/9466d8aa53fc5b3e63a92858a94bb429df02bbd20012b738f0461343beaa6f90.gif?w=800&h=409)



(매크로)태스크 | setTimeout\| setInterval\|setImmediate
-- | --
마이크로태스크 | process.nextTick\| Promise callback\|queueMicrotask



### 다른것도 많이 준비되어 있잖아~!

![image](https://user-images.githubusercontent.com/4675672/209628522-de96a680-f4de-4eca-ad35-9acc5c8eacef.png)

1. Promise는 제어권이 넘어오면서 비동기 상태를 우리가 파악할수 있습니다.

![image](https://user-images.githubusercontent.com/4675672/209628787-7b847d7d-31cc-49b3-a0d8-df31a4d9a19b.png)

2. 메소드 체인으로 흐름상 동기적으로 결과값 처리 / 에러 처리를 할수 있습니다.
> 프로미스 에러 처리는 catch를 통해 하시는것이 좋습니다. then의 두번째 인자로 에러 케칭을 하는경우 then의 첫번째 인자에서의 에러는 핸들링 하지 못합니다.

![image](https://user-images.githubusercontent.com/4675672/209628977-00f02727-dcc8-4f60-9a0f-06983bcbfc54.png)

3. Promise는 추상화된 많은 메소드가 있어서, 구현상에 편의성이 있습니다. [MDN API 문서 ](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Promise)




--- 

![image](https://user-images.githubusercontent.com/4675672/209745267-6ccf00a9-7f41-4813-b269-78ac1ba7121c.png)

약속은 중요합니다.







