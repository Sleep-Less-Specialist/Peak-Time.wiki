# Realtime Chat

## What
- 커피챗 실시간 메시징 기능을 제공한다.

## How
- STOMP(WebSocket + SockJS)로 메시지 송수신
- 채팅방 생성/참여/종료 API 제공
- 메시지 조회는 Cursor + Slice 페이징
- 읽음 처리 API로 상태 업데이트

## Rules
- 메시지 순서/중복 처리 정책을 유지
- 재연결 시 서버 상태와 동기화
- 채팅방 참여 권한을 검증

## Evidence
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/global/config/websocket/StompWebSocketConfig.java`](https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/config/websocket/StompWebSocketConfig.java)
- [`GitHub/Peak-Time/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat`](https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat)
