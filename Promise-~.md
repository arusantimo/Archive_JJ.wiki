## Promise? 비동기??

### 비동기

![image](https://user-images.githubusercontent.com/4675672/209281005-aa336464-5940-40d2-8e40-967392b0f966.png)
![image](https://user-images.githubusercontent.com/4675672/209281731-ceb7fba9-0ccd-4c1c-9e96-19351df278a9.png)

프로그래밍에서 '비동기'는 기본적인 코드의 흐름에서 독립적인 이벤트 발생과 이러한 이벤트를 처리하는 방법을 나타냅니다. 보통 데이터를 받아오거나, 사용자 이벤트(클릭, 스크롤등)을 처리하는 곳에서 주로 사용됩니다.



![image](https://user-images.githubusercontent.com/4675672/209281904-e823e454-7f2d-456b-8b9c-b2c902726ba9.png)

하지만 독립적인 이벤트가 현재 코드흐름에서 의존적인 것이라면, 우리는 이벤트를 제어하거나 결과를 통보 받아야 합니다.   [ (제어의 흐름 ) > 이부분은 동시성 글에 있음. ] [동시성](https://github.com/arusantimo/Archive_JJ/wiki/React-18%EB%A5%BC-%EC%A1%B0%EA%B8%88-deep~%ED%95%98%EA%B2%8C--%ED%8C%8C%ED%97%A4%EC%B9%98%EA%B8%B0-%5B1%5D#%EB%8F%99%EC%8B%9C%EC%84%B1)

예시로는 다음 페이지로 이동하는 동작이 있습니다. (다음 페이지로 이동하기 위한 독립 이벤트가 실행되고 준비가 되면 현재 흐름에서 변화를 감지하고 이동한다.) 

위 그림과 같은 것을 원할 수 있는 의미죠. 위와 같은 것을 해결 하고 싶어서 나온것이 callback, promise 등 입니다.

콜백은 현재 글에서 다루지 않을 예정. 콜백에 대해서 궁굼하다면 '콜백지옥'이란 키워드로 검색 추천드립니다. (솔로지옥 아닙니다. 👍 )


