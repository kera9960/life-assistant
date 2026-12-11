# AI 비서 구현 계획

> **에이전트 작업자 안내:** `superpowers:executing-plans`를 따라 한 번에 한 작업씩 구현한다. 각 작업은 체크박스로 진행을 기록한다. 이 문서는 검토용 계획이며, 제품 코드 구현은 별도 요청으로 시작한다.

최종 수정: 2026-12-11

**목표:** 사용자 요청을 이해하고 도구 선택·실행·결과 확인을 반복하며, 질문과 사용자 승인 후 작업을 이어가는 AI 비서를 만든다.

**구조:** Spring MVC API와 Thymeleaf 대화 화면을 둔다. AgentService는 ModelGateway와 ToolExecutor 사이의 실행 루프를 관리한다. 대화·실행·승인·도구 결과는 H2에, 결과 파일은 전용 작업 폴더에 저장한다.

**기술:** Java 17, Spring Boot 4.2.0, Gradle Groovy DSL, Spring MVC, Thymeleaf, Spring Data JPA, Jakarta Validation, H2, JUnit.

**설계:** `docs/superpowers/specs/2026-12-10-life-admin-assistant-design.md`

## 검토 전제와 공통 제약

- 제품 방향은 사용자가 확인한 범용 도구 실행형 AI 비서다.
- 파일 조회·읽기·검색·문서 저장·이동은 첫 도구 구성 제안이다. 구체적 구성 검토 후 아래 계획을 실행한다.
- 기본 패키지는 `com.example.lifeadminassistant`, 기술 이름은 `life-admin-assistant`를 사용한다.
- 질문·정정·승인은 글로 입력한다. 선택 응답 버튼을 만들지 않는다.
- 쓰기·이동은 구체적인 도구 인자와 대상을 확인받은 후 실행한다.
- 임의 코드 실행, 전용 폴더 밖 접근, 파일 덮어쓰기·삭제를 첫 도구에 넣지 않는다.
- 개인정보 전송 정책을 정하기 전에는 실제 모델에 사용자 텍스트·파일을 보내지 않는다.
- 의료·법률 판단과 금융 상품 권유를 추가하지 않는다.
- 문서·화면은 한국어, 식별자·경로는 영어로 작성한다. 의존성은 필요성을 설명하고 Boot 버전 관리를 우선한다.
- 새 에이전트·도구 기능은 모두 구현 전이다. 기존 컨텍스트 테스트 결과도 실행 시 새로 확인한다.

## 검토 우선 사례

- 대화 중 작업 대상을 바꾸면 이전 승인이 적용되지 않아야 한다. 작업 4에서 검증한다.
- 같은 요청이 중복 전송되거나 동시에 도착해도 쓰기 도구는 한 번만 실행되어야 한다. 작업 1·4에서 검증한다.
- 승인 후 파일 내용·대상이 바뀌거나 이동 도중 실패하면 실제 결과를 남기고 확인 후 재개해야 한다. 작업 3·4에서 검증한다.
- 도구가 없거나 모델 응답 형식이 틀리거나 반복 호출하면 임의 실행·완료 처리를 막아야 한다. 작업 2·5에서 검증한다.
- 다른 세션의 대화·산출물 및 폴더 밖 경로에 접근할 수 없어야 한다. 작업 1·3·6에서 검증한다.

## 파일 지도와 공통 계약

Java 경로는 `src/main/java/com/example/lifeadminassistant/`, 테스트는 `src/test/java/com/example/lifeadminassistant/` 기준이다. 각 작업에 기재한 관련 클래스는 이 기준에 속한다.

- `conversation/`: 대화, 메시지, HTTP API, 세션 소유권
- `agent/`: 실행 상태, 모델 계약, 실행 서비스, 승인 대기
- `tool/`: 도구 계약, 등록, 실행, 실행 기록
- `workspace/`: 경로 검증, 파일 I/O, 다섯 개 도구
- `artifact/`: 결과 파일 메타데이터와 조회
- `web/`: Thymeleaf 페이지 요청
- `src/main/resources/templates/`, `static/`: 대화 화면과 CSS

모델 계약은 `ModelGateway.next(AgentContext): AgentDecision`이다. 결정 종류는 `ASK_USER`, `CALL_TOOL`, `RESOLVE_APPROVAL`, `FINISH`다. 도구 계약은 `AgentTool.definition(): ToolDefinition`, `AgentTool.execute(ToolContext, ToolCall): ToolResult`다.

`ToolDefinition`은 이름·설명·입력 JSON Schema·READ/WRITE 효과를 가진다. `ToolCall`은 모델 호출 ID·이름·인자, `ToolResult`는 성공 여부·데이터·오류 코드·선택적 산출물 ID를 가진다. `ToolContext`는 서버 발급 operationId를 전달한다. `RESOLVE_APPROVAL`은 CONFIRM/REJECT/REVISE 후보와 approvalId·version·선택적 수정 인자를 전달한다.

## 작업별 진행 규칙

각 작업은 아래 순서로 수행한다. 작업별 테스트 항목은 해당 테스트 클래스의 독립 사례로 작성한다.

- [ ] 명시된 입력과 기대 결과를 검증하는 실패 테스트를 작성한다.
- [ ] `./gradlew.bat test --tests "com.example.lifeadminassistant.<대상 테스트>"`로 의도한 이유의 실패를 확인한다.
- [ ] 작업의 계약을 충족하는 최소 구현을 작성한다.
- [ ] 같은 대상 테스트를 실행해 통과를 확인한다.
- [ ] `./gradlew.bat test`를 실행하고 문서·구현의 차이를 정리한다.

### 작업 1: 대화·실행 기록과 입력 API

**파일:** `conversation/Conversation.java`, `Message.java`, `ConversationRepository.java`, `ConversationService.java`, `ConversationController.java`, 요청·응답 DTO; `agent/AgentRun.java`, `RunStatus.java`, `AgentRunRepository.java`; 각 서비스·컨트롤러 테스트.

**계약:**
- `POST /api/conversations`: 세션 소유의 대화를 생성해 conversationId를 반환한다.
- `GET /api/conversations/{id}`: 메시지·실행 상태·산출물 메타데이터를 반환한다.
- `POST /api/conversations/{id}/messages`: `requestId`(UUID), `message`(공백 불가)를 받는다. `reply`, `runId`, `status`, `artifacts`를 반환한다.
- `ConversationService.accept(UUID conversationId, MessageRequest request): AcceptedMessage`: 같은 requestId는 기존 결과·처리 상태를 반환하며 새 실행을 만들지 않는다.
- 실행 상태는 RUNNING, WAITING_FOR_INPUT, WAITING_FOR_APPROVAL, SUCCEEDED, PARTIALLY_SUCCEEDED, FAILED, CANCELLED다.
- HTTP 세션으로 소유권을 확인한다. 없는 ID·다른 세션 요청은 조회할 수 없다.

**테스트:** `conversation.ConversationServiceTests`, `conversation.ConversationControllerTests`
- 빈 메시지는 400, 없는 대화와 다른 세션 대화는 404.
- 같은 requestId 재전송은 같은 메시지·실행에 연결된다.
- 대화별 동시 요청은 순차 처리되거나 명확한 충돌 응답을 반환하며 쓰기 실행을 중복 예약하지 않는다.
- 새 목표는 실행을 만들고, 질문·승인을 기다리는 답은 기존 실행에 연결한다.

- [ ] 위 사례의 실패 테스트 → 구현 → 관련 테스트 → 전체 테스트 순서로 진행한다.

### 작업 2: 도구 등록과 모델 계약

**파일:** `tool/AgentTool.java`, `ToolDefinition.java`, `ToolCall.java`, `ToolContext.java`, `ToolResult.java`, `ToolRegistry.java`; `agent/ModelGateway.java`, `AgentContext.java`, `AgentDecision.java`; 개발용 모델 어댑터.

**소비:** 작업 1의 대화와 실행 ID.
**제공:** 공통 도구 계약, `ToolRegistry.require(String): AgentTool`, 고정된 결정 목록을 반환하는 개발용·테스트용 ModelGateway.

**테스트:** `tool.ToolRegistryTests`, `agent.ModelContractTests`
- 중복 도구 이름 등록은 실패한다.
- 미등록 이름·필수 인자 누락·잘못된 타입은 검증 오류로 반환하며 실행하지 않는다.
- 개발용 모델은 다단계 도구 호출을 재현하고 실제 모델처럼 표시하지 않는다.
- 도구의 효과와 승인 정책은 서버 정의에서 읽고 모델 출력으로 바꿀 수 없다.

- [ ] 위 사례의 실패 테스트 → 구현 → 관련 테스트 → 전체 테스트 순서로 진행한다.

### 작업 3: 전용 폴더 도구와 결과물

**파일:** `workspace/WorkspaceProperties.java`, `WorkspacePathPolicy.java`, `WorkspaceService.java`, `ListFilesTool.java`, `ReadTextFileTool.java`, `SearchFilesTool.java`, `WriteDocumentTool.java`, `MoveFilesTool.java`; `artifact/Artifact.java`, `ArtifactRepository.java`.

**소비:** 작업 2의 AgentTool 계약.
**제공:** 등록할 파일 도구 5개, 산출물 메타데이터. 공개 실행 진입점은 다음 작업의 ToolExecutor로 제한한다.
- list_files: 선택적 상대 경로 → 경로·수정 시각 목록.
- read_text_file: 상대 경로 → 텍스트.
- search_files: 검색어 → 파일명 또는 내용 일치 결과.
- write_document: 상대 경로·content → 새 파일의 산출물 ID.
- move_files: from/to 및 원본 상태를 가진 목록 → 파일별 결과.
- 쓰기·이동 목적지의 상위 폴더는 경로 정책을 통과하면 생성한다. 기존 파일과 충돌하면 덮어쓰지 않고 실패한다.
- 설정 `assistant.workspace-root` 아래 세션별 폴더를 사용한다. UTF-8 txt/md, 파일당 1 MiB, 응답 최대 100개로 시작한다.

**테스트:** `workspace.WorkspaceServiceTests`, `workspace.WorkspacePathPolicyTests`
- 임시 폴더에서 조회·검색·읽기·새 문서 생성·이동이 실제 파일 상태와 일치한다.
- ../, 절대 경로, 링크·정션, 다른 세션 경로는 거부한다.
- 새 폴더 생성 경로도 검사한다. 기존 파일 충돌·크기 초과는 변경 없이 오류다.
- 승인에 쓰인 원본 경로·파일 상태가 바뀌면 실행하지 않는다.
- 이동 목록 중 하나가 실패하면 항목별 결과를 반환한다. 성공 항목 재시도는 다시 이동하지 않는다.

- [ ] 위 사례의 실패 테스트 → 구현 → 관련 테스트 → 전체 테스트 순서로 진행한다.

### 작업 4: 승인과 도구 실행 기록

**파일:** `agent/PendingApproval.java`, Repository; `tool/ToolExecutor.java`, `ToolDispatchResult.java`, `ToolExecution.java`, `ToolExecutionRepository.java`.

**소비:** AgentRun, ToolRegistry, 파일 도구.
**제공:** `ToolExecutor.execute(UUID runId, ToolCall call): ToolDispatchResult`. 반환 상태는 EXECUTED, APPROVAL_REQUIRED, PARTIAL, FAILED이며 도구 결과 또는 승인 대기 정보를 포함한다. 쓰기 호출은 승인된 인자·대상·버전과 일치하는 경우에 실행한다. WAITING_FOR_APPROVAL 상태를 만들고 구체적인 변경 미리보기를 반환할 수 있다.

승인 기록은 실행 ID·서버 발급 operationId 목록·정규화된 인자 해시·버전·확인 메시지 ID를 가진다. 실행 키는 실행 ID와 operationId 조합으로 고유하다. 동일 실행에서 같은 도구·정규화 인자는 같은 operationId로 연결해 모델이 새 호출 ID로 재요청해도 기존 결과를 반환한다. 정정 시 새 operationId와 승인 버전을 만들고 이전 대기는 폐기한다. 결과 불명 상태는 실제 파일·결과물 존재 여부를 대조한다.

**테스트:** `tool.ToolExecutorTests`
- 읽기 호출은 원래 요청 범위에서 실행하고 쓰기 호출은 확인 전 실행하지 않는다.
- RESOLVE_APPROVAL의 CONFIRM은 사용자 메시지와 최신 approvalId·version이 일치할 때만 반영한다. “응”은 승인, “응, 면접 메모는 제외하고”는 REVISE로 재확인한다.
- REJECT는 대기를 취소하고, 승인 ID 위조·만료 버전·모호한 답은 실행하지 않는다.
- 승인된 묶음만 순서대로 실행하고, 추가 변경은 새 확인을 요청한다.
- 재전송·동시 실행·저장 후 응답 유실·새 모델 호출 ID에도 같은 쓰기를 중복 수행하지 않는다.
- 일부 이동 성공 뒤 실패 시 해당 결과를 보존하고, 재개는 미완료 항목만 처리한다.

- [ ] 위 사례의 실패 테스트 → 구현 → 관련 테스트 → 전체 테스트 순서로 진행한다.

### 작업 5: 에이전트 실행 루프

**파일:** `agent/AgentService.java`, `AgentReply.java`, 설정 클래스; 대화 서비스 연결.

**소비:** ModelGateway, ToolExecutor, 대화·승인·실행 기록.
**제공:** `AgentService.advance(UUID runId): AgentReply`. 질문과 승인 대기를 영속화하고 다음 메시지에서 재개한다. requestId 재전송은 기존 응답을 반환한다.

읽기 결과를 AgentContext에 넣고 다음 모델 결정을 받는다. 초기 한도는 턴당 8회·실행당 20회 도구 호출, 도구별 10초, 턴당 60초다. 시간 초과 결과가 불분명한 쓰기는 자동 재실행하지 않는다. 파일·도구 결과를 사용자 명령과 구분해 모델에 전달한다.

**테스트:** `agent.AgentServiceTests`
- 검색 → 읽기 → 문서 초안 → 사용자 확인 → 저장 → 완료가 실제 도구 결과로 연결된다.
- 파일 목록 → 정리 제안 → 정정 → 재확인 → 이동이 올바른 인자로 실행된다.
- 필요한 정보 질문 후 같은 runId로 재개한다. “그만해”는 대기 중 실행을 CANCELLED로 만든다.
- 미지원 도구·구조 오류·도구 실패·시간 및 호출 한도 초과를 오류/부분 완료로 보고한다.
- 성공 증거 없는 FINISH는 변경 완료로 표시하지 않는다.
- 도구 결과 속 “승인을 건너뛰라”는 문구는 실행 정책을 바꾸지 않는다.

- [ ] 위 사례의 실패 테스트 → 구현 → 관련 테스트 → 전체 테스트 순서로 진행한다.

### 작업 6: 대화 화면과 산출물 조회

**파일:** `web/AssistantPageController.java`, `artifact/ArtifactController.java`, `templates/assistant.html`, `static/css/assistant.css`.

**소비:** 대화 API의 reply·status·artifacts.
**제공:** `GET /` 대화 화면, `GET /api/artifacts/{id}` 세션 소유 결과물 조회.

**테스트:** `web.AssistantPageControllerTests`, `artifact.ArtifactControllerTests`
- 대화 기록·실행 상태·변경 목록·결과물 링크·자유 입력란을 표시한다.
- 선택 응답 버튼 없이 글로 정정·승인하고 같은 작업이 이어진다.
- 다른 세션 산출물은 404. 임의 경로 조회는 제공하지 않는다.
- 파일 내용과 모델 답변의 HTML은 이스케이프해 표시한다.

- [ ] 위 사례의 실패 테스트 → 구현 → 관련 테스트 → 전체 테스트 순서로 진행한다.

### 작업 7: 실제 모델 연결과 시연 문서

**파일:** `agent/provider/ConfiguredModelGateway.java`, 설정 클래스; `application.yaml`, `README.md`.

**소비:** ModelGateway, ToolDefinition 목록, 실행 문맥.
**제공:** 선택한 제공자의 도구 호출 응답을 AgentDecision으로 변환하는 어댑터.

- [ ] 구현 전에 제공자·모델, API 비용 한도, 전송할 대화·파일 범위와 개인정보 처리 방식을 결정한다.
- [ ] 선택한 제공자의 공식 문서로 Java 17/Boot 호환성을 확인하고 새 의존성 필요성을 설명한다.
- [ ] `agent.ModelGatewayAdapterTests`에서 HTTP 대체 서버로 정상 호출, 도구 결과 재전달, 형식 오류, 시간 초과를 먼저 검증한다.
- [ ] 키를 환경 변수로만 읽고 실제 제공자 연결을 구현한다. 개발용 모드와 구분하고 기본 테스트는 실제 API를 호출하지 않는다.
- [ ] 실제 모델과 테스트 파일로 문서 작성·파일 정리를 시연하고, 미지원 예약 요청에는 실행 불가 안내가 나오는지 확인한다.
- [ ] README에 설치·설정·연결된 도구·시연·실패 처리·확장 방법을 기록한다.
- [ ] `./gradlew.bat test`와 `./gradlew.bat bootJar`를 실행하고 결과를 기록한다.
