# 깊게 파볼 부분

왜 let const는 TDZ에 들어가게 되는것인가 ?

var와 let const의 선언 초기화 할당 과정에서의 차이를 v8 parse 처리 과정으로 알아본다.

---


일단 js 코드가 v8 parse를 통해서 추상 구문 트리로 변경되는 부분을 확인해 보면 호이스팅을 이해할수 있다.

컴퓨터가 분석하기 용이하게 해당 스콥에서 선언 표현을 분리하게 되는 과정이 있는데 이걸 이해해 본다면 

모든 선언은 한곳으로 모아 정리하게 되고, 이부분이 호이스팅으로 자연스럽게 연결 되는 이유로 해석할수 있다. 즉, 선언이란 것의 코드 해석 과정이 동일 하기때문에 어떤 키워드를 쓴

[AST 예시](https://esprima.org/demo/parse.html?code=%0A%2F%2F%20Function%20declaration%0Afunction%20addition%28x%2C%20y%29%7B%0A%20%20var%20answer%20%3D%20x%20%2B%20y%3B%0A%20%20console.log%28answer%29%3B%0A%7D%0A%0A%2F%2F%20Calling%20the%20function%0Aaddition%2810%2C20%29%3B#)

선언이든 호이스팅을 피해갈수는 없는것이였다. 자세한 부분은 나중에 parse 과정과 결과물 분석을 통해 더 파봐야 겠지만. 

[parser.cc](https://github.com/v8/v8/blob/main/src/parsing/parser.cc)

[variables.h](https://github.com/v8/v8/blob/main/src/ast/variables.h)
일단 넘어가서 이후 과정에선 간단하게 알수 있다. 

variables.h 코드를 리딩하다 보면 DefaultInitializationFlag 함수에서 반환하는것을 확인해 보면 VariableMode::kVar인 경우

kCreatedInitialized 초기화된값 kNeedsInitialization 값을 리턴한다. 즉, 선언 이후 과정에서 초기화 필요여부 키워드로 판단하는것이다.

코드에서 확인할수 있지만 Kvar는 바로 AllocateTo 메서드를 통해 메모리에 값이 할당 된다.

이렇게 var는 TDZ에서 제외될수 있다.

TDZ > 초기화 전까지 변수에 접근 할수 없는 단계로써 블럭 스콥 안에서 시작된다. 초기화 완료 되면 접근 가능함으로 TDZ 해지.