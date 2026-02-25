# Payment and Consistency

## What
- 주문/결제/환불/포인트의 데이터 정합성을 유지한다.

## How
- 주문 생성 -> Toss 승인 -> 결제 완료 반영 -> 수강 생성
- 결제 취소 -> 환불 반영 -> 수강 취소
- 후처리는 Outbox 이벤트 기반으로 분리

## Rules
- 외부 결제 호출과 로컬 트랜잭션 경계를 분리
- 실패 시 보상 로직 기준을 명확히 유지
- 상태 전이와 금액 변화는 감사 가능한 형태로 기록

## Evidence
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/domain/payment/service/PaymentService.java`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/payment/service/PaymentService.java)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/domain/order/service/OrderPaymentCommandService.java`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/order/service/OrderPaymentCommandService.java)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/global/infra/outbox`](https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/infra/outbox)
