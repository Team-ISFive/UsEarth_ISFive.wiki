## 문제 상황

Postman으로 API 테스트를 하는 도중 문제가 발생하였다.

몇 가지 API 요청을 보냈는데 기대한 값이 반환되지 않고 로그인 페이지 HTML이 반환 되는 것이다.

문제를 계속 살펴 보는 보니 Exception이 발생 했을 때 로그인 페이지가 반환 되는 것으로 보여졌다.

만약 처음부터 예외 메세지가 JSON 형식으로 반환되었다면 문제를 빨리 파악할 수 있었는데 로그인 페이지가 보여지니 원인을 찾는 것에도 시간이 소요되었다.

그래서 로그인 페이지가 보여지는 이유를 알아내고 이 부분을 수정 하기로 하였다.

<br>

## 문제 원인, 해결 과정

일단 시스템은 요청이 발생하면 **Jwt 인증을 하는 Filter → Spring Security 관련 Filter** 의 순서로 진행된다.

일부러 예외를 발생시키는 요청을 보내고 로그를 확인 하니 예외와 관련된 로그가 출력이 되고 JwtFilter에 `/login` 경로로 요청을 보낸다는 로그가 출력되는 것을 확인 할 수 있었다.

기존에 알고 있던 방식은 RestController에서 Exception이 발생하면 WAS 까지 전달이 되고 사용자에게 메세지를 JSON 데이터를 보여주는 것으로 알고 있었다. 

좀 더 정보를 찾아보니 Exception이 발생하면 WAS는 아무런 설정이 되지 않았을 때 `BasicErrorController` 의 /error 경로를 호출 한다고 한다.

<br>

**BasicErrorController**

BasicErrorController 를 확인해 보았다.

![스크린샷 2023-09-12 오후 5 32 16](https://github.com/Team-ISFive/UsEarth_ISFive/assets/63856928/64128ba9-02da-4932-84da-25d934c84d9c)


/error 경로가 설정 된 모습

<br>

![스크린샷 2023-09-12 오후 5 33 56](https://github.com/Team-ISFive/UsEarth_ISFive/assets/63856928/a7cccf9c-f4df-4acf-97f2-393d5d362114)


그리고 "text/html" 타입의 요청이 온다면 error 페이지를 보여주고 그게 아니라면 ResponseEntity를 반환하는 것을 BasicErrorController 코드에서 확인 할 수 있었다.

<br>

그럼 여기서 왜 JSON 타입의 예외 메시지가 아닌 로그인 페이지를 반환하는지 곰곰이 생각해 보았다.

그 이유는 /error 를 요청 할 때도 스프링 시큐리티가 적용이 되는데 해당 경로에 대한 인가를 허용해 주지 않아서

Spring Security Filter에 걸리게 되었던 것이다.

그래서 /error/** 경로는 Spring Security 에서 무시하도록 하니 로그인 페이지를 반환하지 않고 JSON 타입의 예외를 확인 할 수 있게 되었다.

```java
@Bean
public WebSecurityCustomizer webSecurityCustomizer() {
	return web -> web.ignoring()
			.requestMatchers(
					new AntPathRequestMatcher("/favicon.ico"),
					new AntPathRequestMatcher("/error/**")
			)
			.requestMatchers(toH2Console());
}
```