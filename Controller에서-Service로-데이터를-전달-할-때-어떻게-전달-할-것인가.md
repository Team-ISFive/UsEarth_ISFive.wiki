## 고민 사항

Controller에서 Service 계층으로 데이터를 전달 할 때 어떻게 전달 하는게 좋을 것인지 프로젝트 초반 부터 고민이 있었다.

제시된 의견은 총 4가지가 있었다.

1. Contoller가 받은 Dto를 Service 계층에 바로 전달 허용
2. Contoller가 받은 Dto를 Contoller에서 Entity로 바꿔서 전달 허용
3. Contoller가 받은 Dto를 Contoller에서 Service용 Dto로 바꿔서 전달
4. Contoller가 받은 Dto를 Mapper를 통해 Service용 Dto로 바꿔서 전달

<br>

## Contoller가 받은 DTO를 Service 계층에 바로 전달 허용

해당 방식을 이용하면 Contoller에서 받은 데이터와 Service에서 전달할 데이터가 일치 한다면 추가적인 DTO를 구현하지 않고 전송 할수 있다.

하지만 컨트롤러와 서비스가 DTO를 통해 강한 결합을 가지게 된다는 것과

Validaion과 관련된 코드가 Service 계층에 존재하게 되어 Layer에 따른 역할이 분리 되지 않는 다는 의견(요청 데이터 검증코드는 Controller 계층에서 끝나야 함)이 나왔다.

<br>

## Contoller가 받은 Dto를 Contoller에서 Entity 바꿔서 전달 허용

해당 방식을 이용하면 1번 방법과 마찬가지로 추가적인 DTO를 구현하지 않고 전송 할수 있다.

하지만 OSIV를 실행시키지 않았을 때 Contoller에서 지연로딩이 동작하지 않기 때문에 위험을 발생시킬 수 있다. (OSIV: 영속성 컨텍스트의 생존 범위를 끝까지 유지)

추가)

OSIV를 사용한다면 View에서 지연로딩을 통해 편하게 데이터를 가져올 수 있는 장점도 있지만, 데이터베이스 커넥션을 오래 가지고 있기 때문에 성능상 단점도 있다.

<br>

## Contoller가 받은 Dto를 Contoller에서 Service용 Dto로 바꿔서 전달

해당방식을 이용하면 2번에서 언급한 Contoller에서 지연로딩를 할 일이 애초에 없애기 때문에 안전하다. 

단점은 Serivce에서 사용하는 DTO를 추가적으로 만들어야 하기 때문에 시간비용이 발생하고 코드의 복잡함을 발생 시킬 수 있다.

또한 Controller 계층 에서 Service DTO를 의존하기 때문에 의존성이 완전히 제거된 것도 아니다.

<br>

## Contoller가 받은 Dto를 Mapper를 통해 Service용 Dto로 바꿔서 전달

Controller계층과 Service 계층이 서로 Mapper에만 의존하여 서로를 의존하지 않도록 할 수 있다.

하지만 3번 방식에 비해서 더 많은 코드를 작성해야 한다.

<br>

## 결론

보통 실무에서 Service용 DTO를 만들어서 데이터를 전달 받는 경우가 많다고 한다.

학습의 단계이기 때문에 실무에서 많이 사용하는 방식을 경험해 보고자 Service용 DTO를 만들어 데이터를 받도록 규칙을 정하고 프로젝트를 진행하였다.

4번의 방식은 프로젝트 규모와 기간을 고려했을 때 오버엔지니어링이라고 생각되어 최종적으로 3번의 방식을 선택하였다.

<br>

실제로 업무 상 개발을 하게된다면 무조건 정답이 있다고 생각하기 보다는 이유와 근거를 가진 후 

프로젝트 상황에 맞춰 유연하게 방법을 선택하는 것이 중요한 것 같다.

<br>
<br>

### 추가

[Contoller -> Service 데이터 전달 방식에 대한 답변들](https://www.inflearn.com/questions/357907/dto-%EC%9D%98-entity-%EB%B3%80%EA%B2%BD%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9C%84%EC%B9%98%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C-%EB%AC%B8%EC%9D%98%EB%93%9C%EB%A0%A4%EC%9A%94)

[Contoller -> Service 데이터 전달 참고 블로그](https://kafcamus.tistory.com/12)

