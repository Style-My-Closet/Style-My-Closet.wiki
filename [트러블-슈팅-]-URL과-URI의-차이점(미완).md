
# 📅 발생 일시

날짜: 2025-08-02

관련 PR: N/A

# 🚨 문제 상황

> S3에 올라온 이미지를 Presigned URL로 내려주는 코드가 있고
> 테스트 코드에서 Presigned URL로 파일을 다운로드하려고 할 때 400 BAD REQUEST 발생

> RestTemplate restTemplate = new RestTemplate();
> restTemplate.getForObject(url.toString(), byte[].class);

> 에러:

> AuthorizationQueryParametersError: The Credential is mal-formed; expecting "<YOUR-AKID>/YYYYMMDD/REGION/SERVICE/aws4_request".

# 🔍 원인 분석

1. 당시 코드 작성 이유

> 실제 AWS S3 Presigned URL 반환 로직을 로컬 환경(LocalStack)에서도 동일하게 테스트하려고 함.

> binaryContentStorage.getUrl(id)를 호출해 URL을 받아오고, RestTemplate으로 바로 접근하는 방식 사용.

2. 초기 가설

> AWS 자격증명이 잘못되었거나, Region 설정 문제 -> 이 문제로 파악 

> 단순히 URL.toString()으로 호출 시 인코딩/디코딩 이슈 -> 이 부분은 생각을 못함

3. 디버깅 과정

> LocalStack의 Credential 형식을 프린트하여 AWS Presigned URL과 비교

> 테스트코드에서 나온 Presigned URL을 수동으로 브라우저에서 테스트 → 실패

> 테스트코드에서 나온 Presigned URL을 RestTemplate으로 직접 접근 → 실패

> Postman으로 반환된 Presigned URL을 수동으로 브라우저에서 테스트 - 성공

> ResponseEntity.getHeaders().getLocation()으로 리다이렉션 방식 테스트 → 성공

> url.toURI()로 접근 → 성공

4. 실제 원인

> LocalStack의 Presigned URL은 일부 검증이 엄격하여 URL로 접근 시 Credential 파싱에 실패함

> URL.toString() 사용 시 내부 인코딩된 %2F 등이 제대로 해석되지 않아 인증 에러 발생 [확인필요 인코딩이 어떻게 되길래 문제가 발생하지?]

> 반면 URI로 직접 접근하거나, 리다이렉션을 통해 요청하면 정상 작동

# 💡 해결 방법

1. 시도한 해결 방법들

> 방법 1: URL.toString() 그대로 사용

> 결과: 400 BAD REQUEST, Credential malformed

> 방법 2: 리다이렉트 방식으로 반환 후 요청[미션 방식]

> ResponseEntity<?> response = binaryContentStorage.download(id);
> URL redirectUrl = response.getHeaders().getLocation();
> restTemplate.getForObject(redirectUrl, byte[].class);

> 결과: 성공

> 방법 3: URL 대신 URI 사용

> restTemplate.getForObject(url.toURI(), byte[].class);

> 결과: 성공

2. 최종 해결 방법

> 테스트 코드에서는 반드시 url.toURI()로 접근하거나, 리다이렉트 경로로 테스트

> 프로덕션에서는 S3 Presigned URL 포맷을 그대로 사용해도 문제 없음

# 🤔 회고

1. 배운 점

> 테스트 환경(LocalStack)의 Presigned URL은 실제 S3와 완전히 동일하지 않음

> 테스트 코드에서 RestTemplate 등을 사용할 때 URL 인코딩 문제를 고려해야 함

---

2. URI vs URL 사용 방식에서 차이가 발생할 수 있음

> 항목 | URI (java.net.URI) | URL (java.net.URL)
> -- | -- | --
> 정의 | 식별자 (Identifier) | 위치 지정자 (Locator)
> 의미 | 자원의 경로/이름을 표현 | 자원의 위치 + 접근 방법까지 포함
> 검증 | 문법만 확인 (URISyntaxException) | 연결 확인 포함 (MalformedURLException)
> 호출 시점 | 네트워크 연결 없음 | 내부적으로 DNS 조회 등 발생 가능
> 인코딩 | 안전함 (정확한 인코딩 유지) | 일부 파라미터 깨질 수 있음

> 상황 | 추천 방식
> -- | --
> 간단한 파일 다운로드 | URL.openStream()
> 보안/인증/헤더 처리가 필요한 경우 | HttpClient + URI
> Spring 환경 테스트[String으로 URL을 만들면 직접 인코딩을 해야 함(추가 조사 필요)] | RestTemplate + URI
> Presigned URL 접근 | Redirect 또는 HttpClient



# 2. 향후 개선 계획 (To-Do)

> URL 반환 로직을 너무 S3에만 종속된 상태라고 생각함. 이유는 만약 로컬 스토리지나, 다른 스토리지 사용하면 그 방식도 똑같이 Presigned-Url을 준다는 보장이 없다고 생각하기 떄문

> 후에 개선을 한다면 "www.[도메인]/binaryContents/download/{binaryContentId}" 이런 형식으로 일관되게 받고, 서버에서 이 요청이 들어오면 S3, localStorage 둘다 상관없이 파일을 가져와서 프론트에서 랜더링 할 수 있게 고쳐주고 싶습니다. 

> 지금 이런 개선을 안하는 이유는, URL 반환시, www.[도메인] -> 이 부분을 내려줄떄 조금 환경변수로 넣어줘야 되는 방법 밖에 생각이 안나는데, 이게 관리에 좋은 방법일까? 하는게 있습니다. 서버가 각자의 IP주소가 아닌 도메인을 알아야될까라는 부분도 조금 걸리기도 합니다. 그래서 지금은 이렇게 두고, 기능 구현이 끝나면 다시 개선할 계획 입니다.


