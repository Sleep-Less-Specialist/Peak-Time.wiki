Peak-Time은 기능 구현 속도뿐 아니라, 변경 이력의 추적 가능성과 협업 일관성을 중요하게 두고 개발 프로세스를 운영했습니다.

## 1) 협업 방식 요약

## Daily Scrum ( AM 10:30 ~ )
- 당일 목표, 진행 상황, 블로커를 짧게 공유합니다.
- 전일 대비 변경사항과 오늘 완료 기준(Definition of Done)을 명확히 맞춥니다.
- 이슈 단위 진행률을 기준으로 리스크를 조기 식별합니다.

## Kanban Board
- 작업 상태를 `Backlog / Ready / hotfix(긴급처리 시) / In progress / In review / Done` 으로 관리합니다.
- 작업 우선순위와 병목 구간을 시각적으로 확인합니다.
- In progress 제한(WIP)을 두어 동시 작업 과부하를 방지합니다.

## Slack 알림/커뮤니케이션
- Slack 에 GitHub 앱을 연동하여 PR 생성/리뷰 요청에 관한 주요 이벤트를 빠르게 공유합니다.
- 해당 PR의 승인상태와 요약정보를 통해 어떤 긴급성 여부를 파악하고 리뷰를 진행했습니다. 

## 코드 리뷰 프로세스
- 모든 변경은 PR 단위로 병합합니다.
- 리뷰 시 확인 기준:
  - 요구사항 충족 여부
  - 영향 범위(회귀 위험)
  - 예외/보안/정합성
  - 테스트 및 문서 반영 여부
- 리뷰 코멘트 반영 후 재검토를 통해 품질 기준을 맞춥니다.
- CodeRabbit AI 자동화 리뷰를 겸하여 리뷰어가 놓칠 수 있는 크리티컬한 누락사항을 더블체크하고, 리뷰어도 AI가 필터링한 내용을 기반으로 학습을 하는 과정을 거쳤습니다. 

---

## 2) Git Convention

## 브랜치 전략
- 작업 유형별 브랜치 분리(예: `feat/*`, `fix/*`, `refactor/*`, `docs/*`)
- 하나의 브랜치는 하나의 목적(단일 책임)을 갖도록 운영
- 병합 전 최신 base 브랜치 동기화로 충돌 최소화

## 커밋 메시지 규칙
- 변경 의도를 제목에서 식별 가능하도록 작성
- 권장 예시:
  - `feat: 결제 승인 후 수강 등록 로직 추가`
  - `fix: refresh token 재사용 검증 누락 수정`
  - `docs: README 실행 가이드 보완`

## PR 템플릿 운영
- 변경 목적
- 주요 변경사항
- 테스트 결과
- 영향 범위/주의사항
- 리뷰 포인트
https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/.github/pull_request_template.md

## 이슈 템플릿 운영
- 배경/문제 정의
- 작업 범위
- 완료 조건(Acceptance Criteria)
- 비고/참고자료
https://github.com/Sleep-Less-Specialist/Peak-Time/tree/develop/.github/ISSUE_TEMPLATE

---

## 3) 코드 컨벤션

## 설계/구조 기준
- 계층 책임 분리(Controller / Service / Repository / Infra)
- 공통 응답/예외 처리 규격 일관 적용
- 도메인별 ErrorCode 운영으로 예외 의도 명확화

## 참고 컨벤션 및 문서화 기준
- **네이버 Java 코딩 컨벤션**을 참고해 네이밍, 포맷, 주석 스타일 기준을 정리했습니다.
- **Javadoc 작성 원칙**을 적용해 주요 클래스/메서드의 목적, 파라미터, 반환값, 예외를 문서화했습니다.

## 코드 품질 근거
- 공통 모듈/핵심 로직에 Javadoc을 작성해 유지보수성과 협업 이해도를 높였습니다.
- 신규 기능 추가 시 컨벤션 준수 + Javadoc 보강을 리뷰 체크 항목으로 운영했습니다.
- 자바독의 적용 범위는 클래스, public 및 보호 protected API 요소(클래스, 인터페이스, 메소드, 필드, 생성자)에는 Javadoc을 작성
  - **private 요소는 별도 JavaDoc 미작성으로 통일**, 단 설명이 필요한 경우는 자바독 추가하여 설명 진행

---

## 4) 운영하면서 얻은 효과

- 작업 단위와 책임 범위가 명확해져 충돌/재작업이 감소했습니다.
- PR 기반 검증으로 회귀 위험을 조기에 식별할 수 있었습니다.
- 이슈/커밋/PR 연결로 의사결정과 변경 이력을 빠르게 추적할 수 있었습니다.
- 자바독을 통한 관련 의도와 설계, 적절한 메서드의 사용 여부를 빠르게 확인할 수 있었습니다.

---

## 5) 개선 예정 (TODO)

- [ ] PR 리뷰 체크리스트를 보안/성능 항목까지 확장
- [ ] 이슈 템플릿에 재현 절차/로그 첨부 항목 추가
- [ ] 컨벤션 위반 자동 검출(포맷/정적 분석) 단계적 도입

---

## 6) Evidence

- 코드 컨벤션  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docs/convention/code-convention.md
  - 네이버 코드 컨벤션
  https://naver.github.io/hackday-conventions-java/
- JavaDoc 참고 글
  [https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html)
- 그라운드 룰  
  https://github.com/Sleep-Less-Specialist/Peak-Time/blob/develop/docs/convention/ground-rules.md
- Repository  
  https://github.com/Sleep-Less-Specialist/Peak-Time