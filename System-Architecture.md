Peak-Time의 시스템 아키텍처는 단일 서버 기반 운영에서 시작해, 트래픽 증가에 대응 가능한 확장 구조를 목표로 설계했습니다.

## 1) 현재 전체 인프라 구조

<img width="1000" height="800" alt="system_architecture_after_monitoring" src="https://github.com/user-attachments/assets/fad05643-43cd-400e-8aa0-38f7985d4315" />

### 구성 요약
- 클라이언트 요청은 HTTPS로 유입되고, Nginx를 통해 Spring Boot 애플리케이션으로 전달됩니다.
- 애플리케이션은 비즈니스 처리 과정에서 MySQL, Redis, AWS S3, Toss Payments, SMTP와 연동합니다.
- 메트릭은 Prometheus가 `/actuator/prometheus`를 수집하고 Grafana에서 시각화합니다.
- 로그는 Filebeat를 통해 Elasticsearch로 수집하고 Kibana에서 조회합니다.

### 현재 구조의 장점
- 구조가 단순해 개발/운영 진입 장벽이 낮습니다.
- 모니터링/로깅 스택을 분리해 장애 분석이 가능합니다.
- JWT + Redis 기반으로 상태를 외부화해 향후 수평 확장 기반을 일부 확보했습니다.

### 현재 구조의 한계
- 단일 인스턴스 의존성이 높아 장애 시 영향 범위가 큽니다.
- 트래픽 급증 시 즉시 수평 확장하기 어렵습니다.
- DB/캐시의 고가용성(HA) 구성이 제한적입니다.

---

## 2) 미래 전체 인프라 구조(확장 목표)

<img width="1300" height="1000" alt="system_architecture_final" src="https://github.com/user-attachments/assets/8acab85a-e464-4c75-a3dd-5386af2fe77b" />

### 구성 요약
- Load Balancer 뒤에 다수의 애플리케이션 인스턴스를 두고 요청을 분산합니다.
- 애플리케이션은 무상태(Stateless)로 운영하고, 상태 데이터는 MySQL/Redis에 공용으로 저장합니다.
- Data Layer는 관리형 서비스(RDS, ElastiCache) 중심으로 운영해 가용성을 높입니다.
- 관측 스택(메트릭/로그)은 중앙 수집 구조를 유지해 인스턴스 증가 시에도 동일한 방식으로 운영합니다.

### 이렇게 구성해야 하는 이유
- **확장성**: 인스턴스 증설로 트래픽 증가에 탄력 대응 가능
- **가용성**: 특정 인스턴스 장애가 전체 서비스 중단으로 직결되지 않음
- **운영성**: 배포/롤백/모니터링 표준화를 통해 운영 부담 감소
- **복구성**: 장애 발생 시 원인 추적 및 복구 절차를 단순화 가능

---

## 3) DB 아키텍처 (MySQL / Redis)

## MySQL
### 현재
- 사용자/강의/주문/결제/환불/리뷰/채팅 등 핵심 영속 데이터를 저장합니다.
- 트랜잭션 무결성이 필요한 도메인 데이터의 단일 소스로 사용합니다.

### 확장 고려
- 읽기 부하 분산을 위해 Read Replica 도입을 고려합니다.
- 장애 대응을 위해 Multi-AZ/백업 정책을 적용합니다.

## Redis
### 현재
- Refresh Token 저장소
- 로그인 시도 제한 카운터
- 단기성/고속 접근이 필요한 인증 보조 데이터 처리

### 확장 고려
- 세션/토큰/카운터 데이터의 가용성을 위해 ElastiCache(복제/Failover) 구성을 검토합니다.
- TTL 정책으로 메모리 사용량을 제어합니다.

## Replication 고려 사항 (TODO)
- [ ] MySQL Read Replica 분리 및 read/write 라우팅 정책 정리
- [ ] 장애 조치(failover) 기준 및 복구 절차 문서화
- [ ] Redis 복제/Failover 구성 시 운영 비용 및 복잡도 평가
- [ ] 애플리케이션 레벨에서 데이터 일관성 영향 분석

---

## 4) 운영 시 유의 사항

- 모니터링/로깅 스택은 앱과 분리 운영하되, 동일 네트워크/접근 정책을 명확히 유지합니다.
- 보안 설정 없는 개발용 구성을 운영에 그대로 반영하지 않도록 환경별 설정을 분리합니다.
- 확장 구조 도입 시 먼저 병목 지점(인증, 결제, 채팅, DB read)을 측정한 뒤 단계적으로 적용합니다.

---

## 5) Evidence

- 시스템 아키텍처 이미지  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/images/architecture/system_architecture_after_monitoring.png
- Nginx/HTTPS 운영 문서  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docs/infra/nginx-https.md
- 앱/DB/Redis 기본 compose  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docker-compose.yml
- 모니터링 compose  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/monitoring/docker-compose.monitoring.yml
- ELK compose  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/logging/docker-compose.elk.yml
- Filebeat 설정  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/logging/filebeat.yml

# Observability

## What
- 운영 상태를 지표와 로그로 추적 가능하게 만든다.

## How
- 메트릭: Actuator + Prometheus + Grafana
- 로그: JSON 로그 + Filebeat + Elasticsearch + Kibana
- AOP 요청 로그 필드로 검색/필터링 지원

## Rules
- 핵심 로그 필드: method, endpoint, status, userId, traceId, latencyMs
- 민감 키는 마스킹 처리
- 지표/로그는 장애 원인 분석에 재현 가능해야 함

## Evidence
- [`GitHub/Peak-Time/src/main/resources/logback-spring.xml`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/resources/logback-spring.xml)
- [`GitHub/Peak-Time/logging/filebeat.yml`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/logging/filebeat.yml)
- [`GitHub/Peak-Time/logging/docker-compose.elk.yml`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/logging/docker-compose.elk.yml)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/aop/RequestLoggingAspect.java`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/common/aop/RequestLoggingAspect.java)
