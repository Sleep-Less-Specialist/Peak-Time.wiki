Peak-Time 커피챗은 WebSocket(STOMP) + REST API를 함께 사용해 **실시간 송수신**과 **영속 저장/조회**를 분리해 운영합니다.

## 1) 채팅 흐름

```mermaid
flowchart TD
  A["Client STOMP Connect (/connect, SockJS)"] --> B["Subscribe /topic/{roomId}"]
  C["Send /publish/{roomId}"] --> D["StompController @MessageMapping"]
  D --> E["ChatService.saveMessage(roomId, message)"]
  E --> F["DB(ChatMessage) 저장"]
  D --> G["/topic/{roomId}로 브로드캐스트"]

  H["GET /api/v1/chat/room/{roomId}/messages"] --> I["MessageService.findMessagePageByCursor"]
  I --> J["id DESC + Cursor(lastId) + Slice 응답"]

  K["POST /api/v1/chat/room/{roomId}/read"] --> L["MessageService.readAllMessages"]
  L --> M["bulk update (isRead=true)"]
```

## 2) 현재 관리 방식
STOMP + SockJS 실시간 전송
- WebSocket 엔드포인트: /connect
- 발행 prefix: /publish
- 구독 broker: /topic
- 클라이언트가 /publish/{roomId}로 보낸 메시지는 서버에서 저장 후 /topic/{roomId}로 전달됩니다.
채팅방 관리
- 채팅방 생성: `POST /api/v1/chat/room`
- 채팅방 참여: `POST /api/v1/chat/room/{roomId}/join`
- 채팅방 종료: `POST /api/v1/chat/room/{roomId}/close`
- 상태(OPEN, MATCHED, CLOSED)와 참여자 수(최대 2명) 기준으로 참여 가능 여부를 검증합니다.
동시성 제어
- 채팅방 참여 시 PESSIMISTIC_WRITE 락(findByIdForUpdate)을 사용해 동시 참여 경쟁 상황을 제어합니다.
- 이미 참여한 사용자 재참여는 차단합니다.
메시지 조회/읽음 처리
- 메시지 목록은 커서 기반(lastId) + Slice 페이징으로 조회합니다.
- 읽음 처리는 bulk update로 한 번에 반영합니다.
- 접근 권한(참여자 여부) 검증 후 조회/읽음 처리를 수행합니다.

## 3) 왜 이렇게 설계했는가
실시간성과 운영성 균형
- STOMP로 실시간 송수신을 처리하면서, 메시지는 DB에 저장해 이력 조회/재진입에 대응합니다.
확장성
- 실시간 전송과 조회 API를 분리해 향후 브로커/스토리지 구조 변경 시 영향 범위를 줄일 수 있습니다.
정합성/안정성
- 참여 동시성 충돌을 락으로 방지하고, 참여자 권한 검증으로 방 접근 제어를 일관되게 유지합니다.

## 4) 제약사항 및 개선 과제 (TODO)
- [ ] MessageController의 임시 userId=1L 하드코드를 @AuthenticationPrincipal 기반으로 전환
- [ ]  STOMP 연결 시 사용자 인증/인가 컨텍스트 연동 강화
- [ ]  메시지 전달 확인(ack) 및 재전송 정책 검토
- [ ]  대규모 트래픽 대비 broker 확장 전략(외부 메시지 브로커) 검토

## 5) Evidence
STOMP 설정
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/global/config/websocket/StompWebSocketConfig.java

STOMP 메시지 컨트롤러
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/controller/StompController.java

채팅방 API 컨트롤러
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/controller/ChatController.java

메시지 API 컨트롤러
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/controller/MessageController.java

채팅 서비스
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/service/ChatService.java

메시지 서비스
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/service/MessageService.java

채팅방 리포지토리(비관적 락)
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/repository/ChatRoomRepository.java

메시지 리포지토리(커서 조회/읽음 bulk update)
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/repository/ChatMessageRepository.java

채팅 에러코드
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/src/main/java/com/github/sleeplessspecialist/peaktime/domain/chat/exception/ChatErrorCode.java