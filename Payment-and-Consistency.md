Peak-Time 결제 도메인은 **외부 결제 호출(Toss)** 과 **로컬 상태 반영(DB/포인트/수강/알림)** 을 분리해 정합성을 관리합니다.

## 1) 결제/취소 흐름

```mermaid
flowchart TD
  A["POST /api/v1/payments/confirm"] --> B["Toss confirm 호출"]
  B -->|성공| C["로컬 트랜잭션 시작"]
  C --> D["포인트 차감"]
  D --> E["Payment(PAID) 저장"]
  E --> F["Order 상태 COMPLETED 전이"]
  F --> G["Outbox 이벤트 저장(Enrollment/Notice/Ranking)"]
  G --> H["커밋"]
  H --> I["OutboxWorker 비동기 후처리"]

  B -->|실패| X["결제 실패 응답"]

  C -->|로컬 반영 실패| Y["보상 로직: Toss cancel 호출"]
  Y --> Z["예외 전파 및 운영자 확인 로그"]

  J["POST /api/v1/payments/cancel"] --> K["Toss cancel 호출"]
  K -->|성공| L["로컬 트랜잭션 시작"]
  L --> M["포인트 환급"]
  M --> N["Payment 상태 REFUNDED 전이"]
  N --> O["Order 상태 CANCELLED 전이"]
  O --> P["Refund 생성"]
  P --> Q["Outbox 이벤트 저장(Enrollment 취소/Notice)"]
  Q --> R["커밋"]
```

## 2) 현재 관리 방식

### 외부 호출과 로컬 트랜잭션 분리
- `confirmPayment()`/`cancelPayment()`에서 먼저 Toss API를 호출합니다.
- 외부 호출 성공 후 로컬 반영 메서드(`confirmLocalAndWriteOutbox`, `cancelLocalAndWriteOutbox`)를 트랜잭션으로 처리합니다.
- 로컬 반영 실패 시 결제 승인 케이스는 즉시 보상 취소(Toss cancel)를 시도합니다.

### 상태 전이 규칙
- `Order`: `PENDING_PAYMENT -> COMPLETED -> CANCELLED`
- `Payment`: `PAID -> REFUNDED`
- 잘못된 상태 전이는 `CONFLICT` 계열 예외로 차단합니다.

### 포인트/환불 정합성
- 결제 승인 시 사용 포인트 차감
- 결제 취소 시 포인트 환급 + Refund 엔티티 생성
- Refund는 유니크 제약 기반으로 중복 환불을 방지합니다.

### Outbox 기반 후처리
- 로컬 반영이 성공한 경우에만 Outbox 이벤트를 저장합니다.
- 워커가 `PENDING` 이벤트를 10초 주기로 폴링해 비동기 후처리를 수행합니다.
- 실패 시 백오프 재시도, 최대 재시도 초과 시 `FAILED`로 전이합니다.

---

## 3) 왜 이렇게 설계했는가

### 정합성
- 외부 결제 성공과 내부 반영 실패를 같은 트랜잭션으로 묶을 수 없기 때문에, 보상 취소 + Outbox 패턴으로 정합성 리스크를 줄였습니다.

### 운영 안정성
- 후처리(수강 등록/알림/랭킹)를 비동기 분리해 결제 API 응답 지연과 장애 전파를 줄였습니다.
- 재시도/실패 상태를 Outbox에 남겨 운영 관측이 가능합니다.

### 확장성
- 결제 핵심 흐름과 후처리 흐름을 분리해, 기능 추가 시 기존 결제 로직 영향 범위를 최소화했습니다.

---

## 4) 정합성 규칙(문서용 명시)

- 결제 승인 성공 전에는 로컬 결제 완료 상태로 전이하지 않는다.
- 로컬 후처리 실패 시 보상 취소를 시도하고 실패 시 운영자 대응 로그를 남긴다.
- 결제 취소는 `COMPLETED` 주문에서만 허용한다.
- 환불 데이터는 중복 생성되지 않도록 보장한다.
- 후처리는 Outbox 이벤트 상태(`PENDING/DONE/FAILED`)로 추적한다.

---

## 5) 제약사항 및 개선 과제 (TODO)

- [ ] 보상 취소 실패 시 자동 재처리/운영 알림 체계 고도화
- [ ] Outbox 실패 이벤트 대시보드/알람 기준 정교화
- [ ] 결제/환불 멱등키 정책 명시(요청 재시도 안전성 강화)
- [ ] 읽기 트래픽 증가 대비 결제 조회 성능 튜닝(인덱스/리드 레플리카 검토)

---

## 6) Evidence

- 결제 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/payment/service/PaymentService.java
- 결제 컨트롤러  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/payment/controller/PaymentController.java
- 주문 상태 전이 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/order/service/OrderPaymentCommandService.java
- Order 엔티티/상태  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/order/entity/Order.java  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/order/entity/OrderStatus.java
- Payment 엔티티/상태  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/payment/entity/Payment.java  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/payment/entity/PaymentStatus.java
- Refund 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/refund/service/RefundService.java
- Toss 클라이언트  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/global/infra/payment/TossPaymentClient.java
- Outbox 퍼블리셔/이벤트/워커  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/global/infra/outbox/publisher/OutboxEventPublisher.java  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/global/infra/outbox/entity/OutboxEvent.java  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/develop/java/com/github/sleeplessspecialist/peaktime/global/infra/outbox/worker/OutboxWorker.java

