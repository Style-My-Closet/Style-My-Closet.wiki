@Scheduled는 원본 객체를 리플렉션으로 직접 호출하므로 private 메서드도 실행 가능.
하지만 @Async, @Transactional 같은 프록시 기반 기능이 함께 적용되면,
스케줄러가 호출하는 대상이 원본 객체 → 프록시 객체로 변경됨.
이때 프록시 제약(JDK: 인터페이스 외 메서드 불가 / CGLIB: private·final 오버라이드 불가)을 받게 됨.
결론: 프록시 제약으로 인한 호출 실패를 피하려면 public + non-final 메서드로 작성하는 것이 안전.