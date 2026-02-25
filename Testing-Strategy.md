# Testing Strategy

## What
- 기능 안정성을 위한 테스트 전략을 정의한다.

## How
- 현재: 도메인 서비스/컨트롤러 단위 테스트 중심
- 현재: `http/*.http` 시나리오로 API 동작 검증
- 예정: Testcontainers로 MySQL/Redis 통합 테스트 확장

## Priority
- 결제 승인/취소 정합성
- 토큰 재발급/재사용 탐지
- 채팅 읽음/페이징 일관성

## Evidence
- [`GitHub/Peak-Time/src/test/java`](https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/src/test/java)
- [`GitHub/Peak-Time/http`](https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/http)
