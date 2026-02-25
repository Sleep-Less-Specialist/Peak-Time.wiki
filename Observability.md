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
