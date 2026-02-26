Peak-Time은 CI/CD 자동화와 컨테이너 기반 런타임을 중심으로, 배포 일관성과 운영 안정성을 확보하는 구조로 운영합니다.

## 1) 배포 아키텍처
<img width="1017" alt="system_architecture_after_monitoring" src="https://github.com/user-attachments/assets/31c37090-00f9-41b6-9b25-7ce022bc29d3" />

### 구성 요약
- 개발자가 GitHub에 코드를 푸시하면 GitHub Actions에서 빌드/테스트를 수행합니다.
- Docker 이미지를 레지스트리에 업로드한 뒤, 서버에서 최신 이미지를 pull하여 반영합니다.
- 런타임은 Load Balancer 뒤 다중 애플리케이션 인스턴스로 구성합니다.
- 데이터 계층(MySQL/Redis)은 애플리케이션과 분리된 공용 계층으로 운영합니다.
- 모니터링/로깅 스택은 중앙화해 인스턴스 증가에도 동일하게 관측합니다.

---

## 2) CI/CD 파이프라인

### 배포 흐름
1. `git push`
2. GitHub Actions에서 Build & Test
3. Docker 이미지 생성
4. Docker Registry 업로드
5. 서버에서 이미지 pull
6. 컨테이너 재기동(무중단/점진 배포 전략은 단계적 고도화 예정)

### 운영 포인트
- 이미지 태깅 규칙을 통일해 롤백 시점을 명확히 추적합니다.
- 배포 실패 시 이전 안정 버전으로 즉시 되돌릴 수 있도록 이미지 보관 정책을 유지합니다.
- 배포 전후 헬스체크(`/actuator/health`)로 상태를 검증합니다.

---

## 3) 런타임 구성

### 네트워크/진입
- 외부 요청은 HTTPS로 Load Balancer에 유입됩니다.
- LB -> App 구간은 내부망 통신으로 처리합니다.

### 애플리케이션 계층
- 애플리케이션은 무상태(Stateless)로 구성해 수평 확장에 대응합니다.
- 인스턴스별 Nginx는 리버스 프록시/버퍼링/트래픽 제어 역할을 수행합니다(구성 선택).

### 데이터 계층
- MySQL: 트랜잭션 무결성이 필요한 핵심 도메인 데이터 저장
- Redis: 인증 토큰/로그인 시도 제한/임시성 데이터 저장
- 확장 단계에서는 관리형 서비스(RDS/ElastiCache) 기반 HA 구성을 목표로 합니다.

### 외부 연동
- AWS S3(파일 저장), Toss Payments(결제), SMTP(메일)와 연동합니다.

---

## 4) 모니터링 / 로깅 운영

### 메트릭
- Prometheus가 `/actuator/prometheus`를 수집합니다.
- Grafana에서 애플리케이션 상태를 시각화합니다.

### 로그
- 애플리케이션 구조화 로그를 Filebeat가 수집합니다.
- Elasticsearch에 저장하고 Kibana에서 검색/분석합니다.

### 운영 원칙
- 앱 인스턴스가 증가해도 관측 경로는 중앙 스택으로 통일합니다.
- 장애 분석 시 메트릭과 로그를 함께 확인하는 절차를 유지합니다.

---

## 5) 실행/배포 가이드(요약)

### 로컬 기본 스택 실행
```bash
docker compose up -d
```

### 모니터링 스택 실행 
```bash
docker compose -f monitoring/docker-compose.monitoring.yml up -d
```

### ELK 스택 실행
```bash
docker compose -f logging/docker-compose.elk.yml up -d
```

> monitoring / logging compose는 peak-time_default 외부 네트워크를 사용하므로 먼저 루트에서 기본 compose를 실행해야 합니다. 

## 6) 운영 시 주의사항
- 운영 환경에서는 HTTPS 강제 및 보안그룹 최소 포트만 노출합니다.
- 민감정보는 환경변수로 주입하고 저장소에 커밋하지 않습니다.
- 개발용 설정(예: ELK 보안 비활성)은 운영 환경에서 분리/강화합니다.
- 배포 전후 API/인증/결제 핵심 시나리오를 최소 검증합니다.

## 7) 개선 과제 (TODO)
- 롤링/블루그린 배포 전략 고도화
- 자동 롤백 조건(헬스체크 실패, 오류율 임계치) 수립
- 데이터 계층 HA(리드 레플리카/Failover) 운영 가이드 문서화
- 인프라 비용/성능 모니터링 지표 체계화

## 8) Evidence
- 앱/DB/Redis 기본 compose
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docker-compose.yml
- 모니터링 compose
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/monitoring/docker-compose.monitoring.yml
- ELK compose
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/logging/docker-compose.elk.yml
- Filebeat 설정
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/logging/filebeat.yml
- Prometheus 설정
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/monitoring/prometheus.yml
- Nginx + HTTPS 운영 문서
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docs/infra/nginx-https.md
- 애플리케이션 설정
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/resources/application.yml