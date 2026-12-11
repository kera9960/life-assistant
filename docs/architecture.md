# AI 비서 구조와 데이터 흐름

## 구성

Spring Boot 앱 안에 대화 API, 에이전트 실행 서비스, 도구 실행 계층을 둔다. 모델은 다음 동작을 제안하고, Java 코드가 입력 검증·권한·승인 상태를 확인한 뒤 실제 도구를 실행한다. 도구 결과를 모델에 전달하고 목표가 충족될 때까지 이어간다.

```text
Thymeleaf 대화 화면
  → ConversationController → ConversationService → H2
  → AgentService ↔ ModelGateway
      → 질문 또는 승인 요청 → 글 응답 후 재개
      → ToolRegistry → ToolExecutor → WorkspaceService / 외부 어댑터
                              → 실행 기록 → H2
      ← 도구 결과
  → 실제 결과·산출물 링크·작업 상태
```

## 파일과 책임

아래 경로는 `src/main/java/com/example/lifeadminassistant/` 기준이며 구현 예정 구조다.

| 경로 | 책임 |
| --- | --- |
| conversation/ConversationController.java | 대화 생성·조회·메시지 요청 처리 |
| conversation/ConversationService.java | 메시지 저장, 대화 소유권, 요청 중복·순서 제어 |
| agent/AgentService.java | 다음 동작 결정, 도구 결과 반영, 질문·승인 후 재개 |
| agent/ModelGateway.java | 모델 요청·구조화 응답 경계 |
| agent/AgentRun.java | 사용자 목표, 상태, 현재 단계, 실행 한도 |
| agent/PendingApproval.java | 사용자가 확인할 구체적 도구 호출 묶음과 버전 |
| tool/ToolRegistry.java | 서버가 허용한 도구 정의 등록 |
| tool/ToolExecutor.java | 도구 인자·승인·중복 실행 검사와 결과 기록 |
| tool/AgentTool.java | 도구 공통 계약 |
| tool/ToolExecution.java | 호출 인자, 실행 키, 상태, 결과·오류 |
| workspace/WorkspaceService.java | 실제 파일 조회·읽기·작성·이동과 경로 검증 |
| workspace/*Tool.java | 파일 기능을 도구 계약에 연결 |
| artifact/ArtifactController.java | 생성 파일 조회, 경로·소유권 검사 |
| agent/provider/ | 실제 모델 및 개발용 대체 모델 어댑터 |

Controller는 업무 규칙이나 파일 I/O를 직접 수행하지 않는다. 도구는 관련 Service를 호출하고, Service가 필요한 저장소와 파일 시스템을 사용한다.

## 공통 도구 계약

- `ToolDefinition`: 이름, 한국어 설명, 입력 JSON Schema, `READ` 또는 `WRITE` 효과
- `ToolCall`: 호출 ID, 도구 이름, 인자
- `ToolResult`: 성공 여부, 구조화된 데이터, 오류 코드, 선택적 산출물 ID
- `AgentTool.definition(): ToolDefinition`
- `AgentTool.execute(ToolContext context, ToolCall call): ToolResult`
- `ToolContext`: 실행 ID, 작업 폴더 ID, 서버 발급 operationId
- `ToolRegistry.require(String name): AgentTool`
- `ToolExecutor.execute(UUID runId, ToolCall call): ToolDispatchResult`
- `ToolDispatchResult`: EXECUTED, APPROVAL_REQUIRED, PARTIAL, FAILED 중 하나와 도구 결과 또는 승인 대기 정보

이름과 인자는 모델 출력만 믿지 않고 서버에서 다시 검증한다. 쓰기 도구는 실행할 인자의 해시와 현재 승인 버전이 일치할 때만 실행한다. 승인된 호출 묶음의 순서를 유지하고, 추가 쓰기 호출은 새 확인을 받는다.

## 모델과 실행 서비스 계약

- `ModelGateway.next(AgentContext context): AgentDecision`
- `AgentDecision`: `ASK_USER`, `CALL_TOOL`, `RESOLVE_APPROVAL`, `FINISH` 중 하나
- `AgentService.advance(UUID runId): AgentReply`
- `AgentReply`: 답변, 실행 상태, 산출물 ID 목록

`ASK_USER`는 부족한 정보를 질문한다. `CALL_TOOL`은 등록된 도구 실행을 요청한다. 승인 여부는 모델이 아닌 ToolExecutor가 결정한다. `FINISH`는 도구 기록과 목표 충족 여부를 확인해 완료 또는 부분 완료로 종료한다. 일반 질문은 도구 호출 없이 답할 수 있다.

`RESOLVE_APPROVAL`은 사용자 답변을 CONFIRM, REJECT, REVISE 중 하나로 해석한 후보와 approvalId·version을 반환한다. 서버는 답변 메시지가 실제 최신 승인 대기에 속하는지 검사한 뒤 상태를 바꾼다. REVISE는 수정 인자를 검증하고 새 미리보기와 승인 버전을 만든다. 모호한 답변은 ASK_USER로 다시 묻는다. 모델 출력만으로 승인 기록을 생성하거나 승인 대기를 건너뛰지 않는다.

대체 모델은 테스트에서 고정된 결정 순서를 반환한다. 실제 모델 어댑터는 제공자 선택과 개인정보 처리 방식 결정 후 구현한다. 대체 응답 사용 여부는 개발 화면에 표시한다.

## 실행 상태와 저장

`Conversation` 1개에 `Message` 여러 개와 `AgentRun` 여러 개가 연결된다. 실행에는 `ToolExecution`, `PendingApproval`, 산출물 메타데이터 `Artifact`가 연결된다.

- 상태: `RUNNING`, `WAITING_FOR_INPUT`, `WAITING_FOR_APPROVAL`, `SUCCEEDED`, `PARTIALLY_SUCCEEDED`, `FAILED`, `CANCELLED`
- 사용자 입력이 오면 기다리던 실행에 연결한다. 새 요청으로 전환하면 이전 승인 대기를 취소한다.
- 승인 대기는 도구·인자·작업 목록과 버전을 저장한다. 정정 시 새 버전으로 교체하고 다시 확인한다.
- API 요청의 `requestId`와 도구의 실행 키에 고유 제약을 둔다. 모델의 호출 ID는 응답 연결용이며, 쓰기 작업에는 서버가 별도 operationId를 발급한다. 승인과 실행 기록은 이 ID에 연결한다.
- 동일 실행에서 정규화된 도구 이름·인자가 같은 변경 요청은 기존 operationId로 연결한다. 모델이 새 호출 ID로 다시 요청해도 완료된 결과를 반환한다. 정정된 작업은 새 operationId와 승인을 만들고 이전 대기는 폐기한다.
- 대화별 동시 실행은 잠금 또는 버전 검사로 순서를 보장한다.
- 파일 변경은 DB 트랜잭션과 함께 롤백되지 않으므로, 단계별 실제 결과를 기록하고 재개 시 확인한다. 이동 대상이 달라졌으면 실행을 멈추고 재검토한다.
- 이동은 승인된 파일 목록으로 제한하고 원본·대상·파일 상태를 함께 기록한다. 중간 실패는 부분 완료로 남기며 성공한 항목을 반복 실행하지 않는다.

첫 버전은 사용자 메시지 요청 안에서 제한된 실행 루프를 진행한다. 질문·승인 시 상태를 저장해 다음 메시지에서 재개한다. 별도 백그라운드 작업·예약 실행은 후속 범위다.

## 파일 도구와 결과물

설정 키 `assistant.workspace-root`로 전용 작업 폴더를 지정하고, 브라우저 세션별 하위 폴더로 데이터 접근을 분리한다. 각 대화와 실행은 생성 세션에 귀속된다. 첫 버전은 로컬 단일 사용자 시연용이며 인증 전 인터넷 공개 배포는 범위 밖이다.

상대 경로를 정규화하고 실제 경로가 루트 안인지 검사한다. 심볼릭 링크·정션은 거부한다. 새 파일의 부모 경로도 같은 규칙으로 검사한다. 도구는 루트 밖 탐색, 덮어쓰기, 삭제, 임의 코드 실행을 제공하지 않는다.

초기 제안값은 UTF-8 txt/md 파일, 파일당 1 MiB, 검색·목록 응답 최대 100개, 턴당 도구 호출 8회, 실행당 총 20회, 도구별 10초, 턴당 60초다. 값은 설정으로 주입하고 테스트에서 한도 초과를 검증한다. 같은 실행의 후속 턴에도 누적 호출 한도를 유지한다.

생성 파일은 추측 가능한 원시 경로 대신 산출물 ID로 조회한다. 파일 내용은 다운로드 또는 이스케이프된 텍스트로 제공한다. 외부 모델에 보내는 정보는 대화와 필요한 도구 결과로 제한하고 전송 정책을 먼저 정한다.
