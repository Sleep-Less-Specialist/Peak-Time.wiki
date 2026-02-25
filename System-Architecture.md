# System Architecture

## What
- 서비스 전체 구성과 요청 흐름을 설명한다.

## How
- Client -> Nginx(HTTPS) -> Spring Boot
- Spring Boot -> MySQL(영속), Redis(토큰/제한), S3(파일), Toss(결제), OAuth2(소셜)
- 관측: Actuator -> Prometheus -> Grafana, 로그 -> Filebeat -> Elasticsearch -> Kibana

## Rules
- 외부 진입은 80/443만 허용
- 앱 포트는 리버스 프록시 내부 통신 기준으로 운영
- 로그/지표는 운영 관측의 단일 소스로 사용

## Evidence
- [`/Users/sjww03/Documents/GitHub/Peak-Time/images/architecture/system_architecture_after_monitoring.png`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/images/architecture/system_architecture_after_monitoring.png)
- [`/Users/sjww03/Documents/GitHub/Peak-Time/images/architecture/NginX_architecture.png`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/images/architecture/NginX_architecture.png)
- [`/Users/sjww03/Documents/GitHub/Peak-Time/docker-compose.yml`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docker-compose.yml)
