본 페이지는 프로젝트 진행 중 실제로 발생한 이슈를 **증상-원인-해결-재발방지** 형식으로 기록합니다.

## 1) 기록 템플릿

### [이슈 제목]
- 증상:
- 원인:
- 해결:
- 재발 방지:
- 관련 PR/커밋/이슈:
- 관련 로그/지표:

---

## 2) 주요 이슈 사례
### 이슈 1) JWT 필터 순서 문제로 인한 인증 실패
- 증상: JWT 토큰이 정상 전달되어도 인증이 실패하고 401 응답이 발생
- 원인: JWT 필터가 `UsernamePasswordAuthenticationFilter` 이후에 실행되어 SecurityContext가 비어 있는 상태로 인가 진행
- 해결: JWT 필터를 앞단에 배치 (`addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`)
- 재발 방지: 보안 설정 변경 시 필터 체인 순서 검증 체크리스트 추가
- 관련 PR/커밋/이슈: [#75](https://github.com/Sleep-Less-Specialist/Peak-Time/pull/75)
- 관련 코드/문서:
  - `SecurityConfig.java`
  - `JwtAuthenticationFilter.java`

### 이슈 2) Refresh Token 재발급 시 중복 유효 토큰 문제
- 증상: 재발급 후 기존 Refresh Token이 계속 유효하여 다중 유효 토큰이 존재
- 원인: 초기 설계에서 Rotation/Reuse Detection 정책이 명확히 적용되지 않음
- 해결:
  - Redis 화이트리스트 구조 적용
  - 재발급 시 기존 토큰 폐기 후 신규 토큰 저장
  - `session:{userId}:{deviceId}` 키 구조 적용
  - RTR(Refresh Token Rotation) + Reuse Detection 적용
- 재발 방지: 토큰 재발급/재사용 탐지 시나리오를 회귀 테스트 항목으로 고정
- 관련 PR/커밋/이슈: [#88](https://github.com/Sleep-Less-Specialist/Peak-Time/pull/88) / [#167](https://github.com/Sleep-Less-Specialist/Peak-Time/pull/167)
- 관련 코드/문서:
  - `AuthService.java`
  - `RedisRefreshTokenStore.java`

### 이슈 3) OAuth2 Redirect URI 배포 환경 불일치
- 증상: 로컬은 정상이나 배포 환경에서 `redirect_uri_mismatch` 발생
- 원인: OAuth2 설정이 localhost 중심으로 되어 있었고 운영 도메인 환경변수 반영 누락
- 해결:
  - `application.yml` profile 기반 설정 분리
  - `prod`에서 `base-url` 환경변수 주입
  - 카카오/구글 콘솔에 운영 Redirect URI 등록
- 재발 방지: 배포 전 OAuth2 redirect URI 체크리스트 운영
- 관련 PR/커밋/이슈: [#171](https://github.com/Sleep-Less-Specialist/Peak-Time/pull/171)
- 관련 코드/문서:
  - `application.yml`
  - OAuth2 provider console 설정
---

## 3) 운영 점검 체크리스트

아래 항목은 모니터링 스택(Prometheus/Grafana)과 로깅 스택(ELK)을 기반으로,
장애 징후를 사전에 탐지하고 재발 가능성을 줄이기 위한 운영 점검 기준입니다.

- [ ] 인증 실패율(401/429) 급증 여부 확인
- [ ] 재발급 실패/재사용 탐지 이벤트 비율 확인
- [ ] 결제 승인-취소-환불 상태 불일치 여부 확인
- [ ] Outbox `FAILED` 이벤트 누적 여부 확인
- [ ] 채팅 참여/메시지 조회 지연 및 에러율 확인
- [ ] Kibana/Grafana 대시보드 이상치 확인

---

## 4) 기술 블로그 / 참고 링크

- [AccessToken / RefreshToken 분리 설계와 Redis 화이트리스트](https://stark77.tistory.com/111)
- [JWT 인증에서 블랙리스트로도 충분한데, 왜 화이트리스트를 선택했을까?](https://stark77.tistory.com/112)
- [모니터링 시스템 구축은 왜 필요한가 ?](https://stark77.tistory.com/113)
- [Prometheus 모니터링 시스템 실제 적용기](https://stark77.tistory.com/114)
- [모니터링의 다음 단계: 로그 기반 관측 설계](https://stark77.tistory.com/115)

> 위 항목은 본인 작성 글로 교체해 프로젝트 회고/의사결정 근거를 연결합니다.

---

## 5) Evidence

- 인증 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/auth/service/AuthService.java
- 결제 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/payment/service/PaymentService.java
- Outbox 워커  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/infra/outbox/worker/OutboxWorker.java
- 채팅 서비스  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/service/ChatService.java
- 채팅방 락 리포지토리  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/repository/ChatRoomRepository.java
- 로깅/모니터링 설정  
  https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/logging  
  https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/monitoring
