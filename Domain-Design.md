# Domain Design

## What
- 핵심 도메인과 책임 경계를 정의한다.

## How
- Auth/User: 인증, 사용자 프로필/상태
- Course/Lecture/Enrollment: 강의 등록, 수강 상태
- Order/Payment/Refund/Point: 결제 흐름과 금액 정합성
- Chat: 채팅방, 메시지, 읽음 처리
- Admin: 사용자 관리/권한 운영

## Rules
- 도메인별 ErrorCode를 사용하고 공통 ErrorResponse로 반환
- 상태 전이는 명시적으로 관리
- 도메인 간 후처리는 이벤트 기반으로 분리

## Evidence
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/domain`](https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/error/GlobalExceptionHandler.java`
](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/error/GlobalExceptionHandler.java)