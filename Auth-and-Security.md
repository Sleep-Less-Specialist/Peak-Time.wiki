Peak-Time은 stateless 인증 구조를 기반으로, 토큰 보안성과 운영 안정성을 함께 고려해 인증/인가 체계를 구성했습니다.

## 1) 인증/인가 흐름

```mermaid
flowchart TD
  A["POST /api/v2/auth/login"] --> B["잠금 키(login:lock:{email}) 확인"]
  B -->|잠김| X["A429 TOO_MANY_ATTEMPTS"]
  B -->|정상| C["이메일/비밀번호 검증"]
  C -->|실패| D["실패 카운트 증가(login:attempt)"]
  D -->|5회 이상| E["10분 잠금 설정 + A429"]
  D -->|미만| F["A401 INVALID_CREDENTIALS"]
  C -->|성공| G["Access + Refresh 발급(sid 포함)"]
  G --> H["Refresh 해시를 Redis 화이트리스트 저장"]
  H --> I["실패 카운트/잠금 해제"]
  I --> J["Access 반환 + Refresh(HttpOnly Cookie)"]

  K["POST /api/v2/auth/reissue"] --> L["Refresh 서명/만료 검증"]
  L -->|실패| M["A401 INVALID_REFRESH_TOKEN"]
  L -->|성공| N["jti 재사용 키(rt:used:{jti}) 확인"]
  N -->|재사용| O["화이트리스트 세션 폐기 + A401 REFRESH_REUSED"]
  N -->|정상| P["화이트리스트 해시 일치 검증"]
  P -->|불일치| M
  P -->|일치| Q["rotateIfMatch로 원자적 회전"]
  Q -->|실패| M
  Q -->|성공| R["old jti 사용완료 마킹(rt:used)"]
  R --> S["새 Access 반환 + 새 Refresh Cookie"]

```

### 요청 처리 순서(요약)
1. 클라이언트가 Access Token을 포함해 API 요청
2. Security Filter Chain에서 JWT 검증
3. 유효하면 인증 객체를 SecurityContext에 설정
4. 권한(ROLE) 검증 후 컨트롤러 진입
5. 만료/위조/권한 부족 시 표준 에러 응답 반환

---

## 2) 현재 관리 방식

### JWT 기반 인증 (Stateless)
- 서버 세션을 사용하지 않고 JWT로 인증 상태를 처리합니다.
- Access Token은 짧은 수명으로 운용하고, Refresh Token으로 재발급합니다.
- 인증 실패 시 예외 코드를 표준화해 클라이언트가 일관되게 처리할 수 있도록 했습니다.

### Refresh Token 관리 (Redis)
- Refresh Token은 Redis에 저장해 화이트리스트 기반으로 검증합니다.
- 토큰 Rotation 정책을 적용해 재사용 위험을 줄입니다.
- 재로그인/로그아웃 시 토큰 상태를 제어해 세션 관리 품질을 높였습니다.

### OAuth2 로그인
- Google/Kakao OAuth2 로그인을 지원합니다.
- 소셜 로그인 후 사용자 상태에 따라 온보딩 분기를 처리합니다.
- OAuth2 성공 핸들러에서 내부 토큰 발급 흐름으로 연결합니다.

### 로그인 시도 제한
- Redis 카운터 기반으로 로그인 실패 횟수를 관리합니다.
- 임계치 초과 시 일시 제한 정책을 적용해 브루트포스 공격을 완화합니다.

### 권한 모델
- 역할 기반 접근 제어(`STUDENT`, `LECTURER`, `ADMIN`)를 적용합니다.
- URL/핸들러 단위로 접근 정책을 분리해 관리합니다.

---

## 3) 왜 이렇게 설계했는가

### 보안성
- Stateful 세션보다 토큰 기반 검증으로 공격 표면을 줄이고, 토큰 저장소를 분리해 통제 지점을 명확히 했습니다.
- 토큰 재사용 탐지/로그인 시도 제한으로 계정 탈취 시나리오에 대응합니다.

### 확장성
- 서버를 수평 확장해도 세션 동기화가 필요 없는 구조라 확장 비용이 낮습니다.
- 인증 상태를 Redis/토큰으로 외부화해 인스턴스 간 일관성을 유지합니다.

### 운영성
- 예외/응답 형식을 표준화해 프론트와의 계약을 명확히 유지합니다.
- 인증 실패 원인(만료/위조/권한 부족)을 로그/코드로 분리해 장애 대응이 쉽습니다.

---

## 4) 보안 운영 원칙

- 민감정보(비밀번호, 토큰 원문)는 로그에 남기지 않습니다.
- 인증/인가 실패 응답은 내부 구현 정보 노출 없이 표준 메시지로 반환합니다.
- 토큰 만료/재발급 정책은 환경별 설정값으로 관리합니다.
- 보안 설정 변경 시 회귀 테스트(로그인/재발급/권한)를 필수 수행합니다.

---

## 5) 향후 개선 (TODO)

- [ ] Refresh Token 탈취 시나리오 대응 강화(디바이스/세션 단위 정책 고도화)
- [ ] 보안 이벤트 알림(비정상 로그인 시도) 자동화
- [ ] 운영 환경에서 인증 실패 로그 대시보드 정교화

---

## 6) Evidence

- Security 설정  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/main/src/develop/java/com/github/sleeplessspecialist/peaktime/global/common/security/config/SecurityConfig.java
- JWT 인증 필터  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/main/src/develop/java/com/github/sleeplessspecialist/peaktime/global/common/security/filter/JwtAuthenticationFilter.java
- OAuth2 사용자 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/main/src/develop/java/com/github/sleeplessspecialist/peaktime/global/common/security/oauth2/CustomOAuth2UserService.java
- OAuth2 성공 핸들러  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/main/src/develop/java/com/github/sleeplessspecialist/peaktime/global/common/security/handler/OAuth2SuccessHandler.java
- Refresh Token 저장소(Redis)  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/main/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/auth/token/RedisRefreshTokenStore.java
- 인증 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/main/src/develop/java/com/github/sleeplessspecialist/peaktime/domain/auth/service/AuthService.java