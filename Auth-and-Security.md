# Auth and Security

## What
- 인증/인가와 계정 보호 정책을 정의한다.

## How
- JWT Access/Refresh 기반 Stateless 인증
- Refresh Token은 Redis 저장, Rotation/재사용 탐지
- OAuth2 로그인(Google, Kakao) + 온보딩 분기
- 로그인 시도 제한(브루트포스 방어)

## Rules
- 인증 실패/인가 실패는 표준 에러 응답 사용
- 민감정보(토큰/비밀번호)는 로그에 남기지 않음
- 역할 기반 접근제어를 일관되게 적용

## Evidence
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/security/config/SecurityConfig.java`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/security/config/SecurityConfig.java)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/security/filter/JwtAuthenticationFilter.java`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/security/filter/JwtAuthenticationFilter.java)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/domain/auth/token/RedisRefreshTokenStore.java`
](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/auth/token/RedisRefreshTokenStore.java)