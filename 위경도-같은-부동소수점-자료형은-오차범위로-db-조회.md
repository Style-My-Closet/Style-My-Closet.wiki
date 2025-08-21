#### DB Locations 테이블에 같은 위경도 값의 location이 중복되어 저장되는 문제 발생     
임시 방편으로 위경도 값을 유니크 키로 사용하여 중복되는 location이 저장되지 않게 방지하였다.     
하지만 locationRepository에서 특정 위경도 값에 해당하는 location을 불러오지 못하는 문제는 여전했다.   
#### 문제 원인은 경도에 실제로 들어오는 값은 128.86016 인데, 128.85268233257582 db에는 이런식으로 저장된다.   
부동소수점 오차가 위경도를 제대로 인식하지 못하도록 하고 있었다.   
고로 입력값과 db 데이터를 직접 비교하기 보다는, 입력값과 db 데이터의 오차 범위를 통해 location을 조회하도록 하였다.   
@Query(value = """
    SELECT *
    FROM locations l
    WHERE ABS(l.latitude - :lat) < 0.1
      AND ABS(l.longitude - :lon) < 0.1
    LIMIT 1
""", nativeQuery = true)   
널널하게 ±0.001 정도 오차 허용하였다. 