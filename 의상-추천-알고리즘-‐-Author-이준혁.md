# INPUT
### 1. 날씨 데이터(정형) 
Weather (today) -> 1차 고려 tmp

### 2. 사용자가 등록한 의상(비정형)
 Closet -> Cloth -> ClothingAttributeValue

 Ex. 
 ClothingAttribute : "Color"  
 AttributeOption : "Red", "Blue", "Green"  
 ClothingAttributeValue : 특정 Cloth 객체가 "Color" 속성에 "Red" 옵션을 선택함  

### 3. 프로필 정보(비정형) 
Gender

# 추천 알고리즘 설계 후보
### (1) 룰 기반 필터 + 점수화
먼저 날씨, 사용자 선호도 등과 연관된 속성 필터링

예: 비오는 날엔 방수 소재 우선 추천

이후, 속성-옵션 벡터 간 유사도 또는 점수를 계산해 추천

### (2) 코사인 유사도 기반 추천
각 의상을 벡터로 변환 후, 사용자 선호 속성 벡터(또는 최근 선호한 의상 벡터)와 코사인 유사도를 계산

유사도가 높은 순서로 추천

### (3) 콘텐츠 기반 필터링 + ML
사용자별 과거 선택 이력, 선호 패턴을 학습

의상 벡터와 사용자 프로필 벡터를 결합해 추천 모델 학습 (예: LightGBM, XGBoost, 신경망)

추천 결과에 속성별 가중치 조정 가능

