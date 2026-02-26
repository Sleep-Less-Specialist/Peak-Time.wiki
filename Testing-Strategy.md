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


# API and Docs Plan

## What
- API 사용성과 문서 신뢰도를 높이는 계획을 정의한다.

## How
- 현재: `http` 시나리오 파일로 엔드포인트 검증
- 예정: Spring REST Docs + Asciidoctor 도입
- 테스트 통과 결과 기반으로 문서 자동 생성

## Scope
- 1순위: Auth, Payment, Chat, Admin
- 2순위: Course/Lecture/Review

## Evidence
- [`GitHub/Peak-Time/http`](https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/http)
- [`GitHub/Peak-Time/build.gradle`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/build.gradle)

