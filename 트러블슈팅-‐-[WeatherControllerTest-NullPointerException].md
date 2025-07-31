📅 발생 일시
날짜: 2024-XX-XX
관련 PR: #123
🚨 문제 상황
1. 문제 설명
특정 객체가 null로 반환되어 NullPointerException 발생

🔍 원인 분석
1. 당시 코드 작성 이유
그저 값을 주입하는 로직이라 간단히 생각했다

2. 초기 가설
jsonPath에 값을 넣을때 지원하지 않은 값을 넣었을까?

3. 디버깅 과정
에러코드를 확인하여 Null이 의심되는 부분 디버깅

4. 실제 원인
java.lang.NullPointerException
	at java.base/java.util.Objects.requireNonNull(Objects.java:233)
	at java.base/java.util.ImmutableCollections$List12.<init>(ImmutableCollections.java:563)
	at java.base/java.util.List.of(List.java:937)
	at com.stylemycloset.weather.controller.WeatherControllerTest.getWeathers_shouldReturnWeatherList(WeatherControllerTest.java:79)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)

List.of(...)는 내부적으로 null 요소가 있으면 NullPointerException을 던진다.
즉, List.of(weatherMapper.toDto(weather)) 같은 부분에서 weatherMapper.toDto(weather)가 null을 반환하거나 weatherMapper가 null인 상태이다.

💡 해결 방법
1. 시도한 해결 방법들
[여러 가지 시도한 방법들과 각각의 결과]

방법 1: weatherMapper가 null인지 확인

결과: 
<img width="455" height="393" alt="스크린샷 2025-07-31 144724" src="https://github.com/user-attachments/assets/803bb598-f14e-42e2-b378-b0441a1c3b0a" />

그건 아닌 듯 하다.

방법 2:
결과: 

2. 최종 해결 방법
[실제로 문제를 해결한 방법]

🤔 회고
1. 배운 점
[이 문제를 통해 배운 것들]