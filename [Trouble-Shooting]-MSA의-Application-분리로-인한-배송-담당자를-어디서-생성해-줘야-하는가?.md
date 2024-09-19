1. 배송 담당자는 유저의 권한이 "DELIVERY_PERSON"일 경우에만 생성이 가능합니다.
2. 이 부분을 처음 구현할 때에는 배송 담당자 생성을 요청하는 곳이 User였습니다.
3. User를 생성할 때 입력 받은 권한이 배송 담당자일 경우 FeginClient를 통하여 Auth Application에서 Delivery Application으로 이동합니다.  
4. Delivery Application에서 배송 담당자를 생성 및 저장하고 다시 유저가 속한 Auth Application으로 돌아와 로직이 종료됩니다.

`문제 발생` : 이 경우 저장을 요청하는 곳과 실제로 저장되는 곳이 일치하지 않아 User가 DeliveryPerson에 의존하게 되는 문제가 발생합니다.

`해결방안` : 배송 담당자 생성을 DeliveryPerson에서 요청합니다. feginClient를 통하여 User에서 해당 유저가 존재하는지, 권한이 “DELIVERY_PERSON”인지 검증합니다. 인가 시 DeliveryPerson에서 저장을 완료해 줍니다.