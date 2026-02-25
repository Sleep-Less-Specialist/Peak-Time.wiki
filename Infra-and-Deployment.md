# Infra and Deployment

## What
- 로컬/운영 실행 구조와 배포 방식을 정의한다.

## How
- 앱/DB/Redis는 기본 compose로 실행
- 모니터링 compose와 ELK compose는 분리 운영
- Nginx + Certbot으로 HTTPS 구성

## Rules
- 환경변수로 민감 설정 주입
- 네트워크/포트 노출 최소화
- 모니터링/로깅 스택은 앱과 독립적으로 관리

## Evidence
- [`GitHub/Peak-Time/docker-compose.yml`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docker-compose.yml)
- [`GitHub/Peak-Time/monitoring/docker-compose.monitoring.yml`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/monitoring/docker-compose.monitoring.yml)
- [`GitHub/Peak-Time/docs/infra/nginx-https.md`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docs/infra/nginx-https.md)
