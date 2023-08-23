# 문제 상황
Entity 간의 상속 관계가 있는 상황에서 부모 Enity를 ID 값으로 조회 할 때 자식 Entity들을 모두 조인을 해서 관련 데이터들을 가져온다.

## Entity 구조

Maker 

Indiviual : Maker

PersonalBussiness : Maker

CorporateBussiness : Maker

## Query
select * from maker m1_0

left join corporate_business m1_0 on m1_0.id = m1_1.id

left join individual m1_2 on m1_0.id = m1_2.id

left join personal_business m1_3 on m1_0.id = m1_3.id

where m.id = ?

<br>

# 의문점
여기서 성능에 대한 의문점이 2가지 발생하였다.

1. 자식이 3개라면 조인 문이 3개가 나가니 성능에 영향을 미칠 수 있다. (조인이 많을수록 좋지 않을 것이다.)
2. 부모를 ID값으로 조회를 하여도 조인을 진행한 후 where로 필터링을 하기 때문에 조인해야할 데이터가 많다면 성능에 영향을 미칠 수 있다.

<br>

# 검증

쿼리의 실행계획을 분석해 보기로 하였다. <br>
참고로 maker테이블의 레코드는 현재 2개 존재하고 있다.

<br>

![image1](https://github.com/Team-ISFive/UsEarth_ISFive/assets/63856928/b67eef12-1b0a-4766-a081-f3609836043f)

## type
type이 모두 const로 되어있다. 이것은 고유 인덱스나 기본 키를 사용해 단 1건의 데이터를 접근하기 때문에 성능 상 매우 유리한 방식이다. <br>
위의 쿼리는 모두 기본 키를 사용하여 조인을 수행 하기 때문에 조인 성능이 매우 빠른 것을 알 수 있다. <br>
또한 레코드가 증가하는 일도 없다.

## filtered
filtered에 대해 설명 하기전 데이터 조회 과정에 대해 알아보자. <br>
데이터를 가져오는 방식은 `엑세스 조건, 필터 조건`을 이용해 데이터를 가져온다. <br>
데이터를 가져올 때는 **스토리지 엔진 -> MySql 엔진 -> 사용자**에게 전달이 되는데 <br> 
`스토리지 엔진 -> MySql 엔진`으로 데이터 이동 시 `엑세스 조건`으로 가져오고 <br>
`MySql 엔진 -> 사용자` 에게 전달 시 `필터 조건`이 적용 된다. <br>
참고로 조인은 MySql 엔진에서 수행된다. <br>

<br>

위에 `filtered` 는 MySql 엔진 -> 사용자 에게 데이터 전달 시 데이터가 필터링 되는 비율이다.<br>
현재 maker 테이블에 레코드가 2개 존재 하고 있고 ID 값으로 1개를 조회하고 있는데 filtered가 100 인 것으로 보아 <br>
where문이 스토리지 엔진 -> MySql 엔진 으로 데이터를 가져올 때 `엑세스 조건`으로 적용 된 것 을 볼 수 있다. <br>
만약 where문이 필터 조건으로 사용 된다면 filtered가 50이 될 것이다. <br>

참고로 filtered가 100에 가까울 수록 매우 훌륭한 SQL문이다.

# 결론
- where 조건문이 엑세스 조건으로 사용 되어 조인 보다 먼저 수행
- 조인이 기본 키를 사용하여 단건 데이터만 조회
- maker 테이블을 기준으로 조인 되는 레코드가 몇 만개가 아닌 단 3건

위와 같은 이유로 부모 Entity를 Id를 통해 조회 하는 것은 성능 상 크게 문제가 되지 않을 것 같다. <br>
조인을 한 번만 수행해서 더욱 최적화를 할 수는 있을 것이다. <br>
하지만 성능 차이는 굉장히 미미하며, 비지니스상 Maker를 조회 하는 일은 많이 없을 듯 싶다. <br>
기존의 방식을 사용하고 추가적인 조회 메소드 코드를 작성을 피하는 것이 좋다고 생각한다. <br>
