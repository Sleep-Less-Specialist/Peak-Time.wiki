<img width="2321" height="2288" alt="project_erd" src="https://github.com/user-attachments/assets/86bf4982-9ec9-4f04-b6d9-85569895f290" />


## 페이지 목적
- Peak-Time의 핵심 도메인 데이터 구조와 관계를 설명합니다.
- 주문-결제-환불-수강으로 이어지는 상태 전이의 데이터 근거를 보여줍니다.

## 핵심 엔티티 구성
- **User**: 사용자 기본 정보, 역할, 상태를 관리
- **Course**: 강의 메타 정보와 판매 단위
- **Lecture**: 강의 상세 콘텐츠(코스 하위 단위)
- **Order**: 결제 전 구매 의사와 금액(총액/포인트 사용량) 저장
- **Payment**: 외부 결제 승인 결과와 결제 상태 저장
- **Refund**: 결제 취소/환불 이력 저장
- **Enrollment**: 결제 완료 후 수강 상태 관리
- **Review**: 수강 기반 후기 데이터
- **ChatRoom / ChatMessage / ChatParticipant**: 커피챗 실시간 메시징 데이터

## 관계 설계 의도
- `User 1:N Order`, `User 1:N Review`, `User 1:N ChatParticipant`
- `Course 1:N Lecture`, `Course 1:N Enrollment`
- `Order 1:1 Payment`
- `Payment 1:1 Refund` (정책상 중복 환불 방지)
- `Enrollment`은 `User-Course` 관계를 수강 상태 관점으로 분리한 연결 엔티티
- `ChatRoom`과 `User`는 `ChatParticipant`로 연결해 역할(HOST/GUEST)과 참여 상태를 관리

## 정합성 관점 핵심 포인트
- `Order` 상태는 `PENDING_PAYMENT -> COMPLETED -> CANCELLED` 순서로만 전이
- `Payment` 상태는 `PAID -> REFUNDED` 전이를 강제
- `Refund`는 중복 생성되지 않도록 유니크 제약/예외 처리로 방어
- 결제 승인 성공 후에만 Enrollment 후처리가 진행되도록 Outbox 이벤트로 분리

## 컬럼/타입 설계 근거
- 금액은 `BigDecimal(precision/scale)`을 사용해 부동소수 오차를 방지
- 상태값은 `Enum` 문자열 저장으로 가독성과 운영 추적성을 확보
- `BaseTimeEntity(createdAt, updatedAt)`로 감사 추적 가능
- 메시지 조회/결제 조회 등 빈번한 조회 경로는 인덱스 후보로 관리

## 한계 및 개선 TODO
- [ ] 트래픽 증가 시 읽기 분리를 위한 인덱스/리드 레플리카 전략 구체화
- [ ] 채팅 메시지 대용량 구간 파티셔닝/아카이빙 정책 검토
- [ ] 결제/환불 이력 운영 조회 최적화 인덱스 문서화

## Evidence
- User  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/user/entity/User.java
- Course  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/course/entity/Course.java
- Lecture  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/lecture/entity/Lecture.java
- Order  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/order/entity/Order.java
- Payment  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/payment/entity/Payment.java
- Refund  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/refund/entity/Refund.java
- Enrollment  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/enrollment/entity/Enrollment.java
- Review  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/review/entity/Review.java
- ChatRoom  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/entity/ChatRoom.java
- ChatMessage  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/entity/ChatMessage.java
- ChatParticipant  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/entity/ChatParticipant.java
