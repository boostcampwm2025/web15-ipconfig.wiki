## 🌐 Web15 IPConfig API 명세서

### 1. 기본 정보

* **Base URL**: `http://localhost:3000/api` (로컬 실행 기준)
* **Global Prefix**: `api`
* **문서화 도구**:
* **Swagger (REST)**: `http://localhost:3000/api`
* **AsyncAPI (WebSocket)**: `http://localhost:3000/asyncapi`



---

### 2. REST API (HTTP)

코드 내 정의된 주요 모듈들을 바탕으로 구성된 엔드포인트 예시입니다. 구체적인 Controller 파일 내용에 따라 상세 파라미터는 달라질 수 있습니다.

| 기능 분류 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| **Workspace** | `POST` | `/workspace` | 새로운 워크스페이스 생성 |
|  | `GET` | `/workspace/:id` | 특정 워크스페이스 정보 조회 |
| **Widget** | `GET` | `/widget` | 워크스페이스 내 위젯 목록 조회 |
|  | `POST` | `/widget` | 신규 위젯 추가 |
| **Markdown** | `GET` | `/markdown/:id` | 마크다운 콘텐츠 조회 |
|  | `PUT` | `/markdown/:id` | 마크다운 콘텐츠 수정 |

> **참고**: 모든 요청에는 `ValidationPipe`가 적용되어 있어, DTO에 정의되지 않은 속성이 포함되면 에러가 발생합니다.

---

### 3. 실시간 협업 API (WebSocket)

프로젝트의 핵심인 실시간 협업 기능은 두 가지 방식으로 나뉩니다.

#### A. Hocuspocus (Yjs 협업)

문서 동기화 및 위젯 데이터 공유를 위해 사용됩니다.

* **Endpoint**: `ws://localhost:3000/collaboration`
* **특징**: `collaborationService.handleUpgrade`를 통해 업그레이드 요청이 처리되며, Redis를 스토리지로 사용하여 데이터를 영속화합니다.

#### B. Socket.io (일반 소켓 요청)

커서 위치 공유(`CursorModule`)나 실시간 상태 알림 등에 사용됩니다.

* **Endpoint**: `ws://localhost:3000` (기본 경로)
* **주요 이벤트**:
* `move-cursor`: 사용자의 마우스 커서 위치 전송.
* `update-cursor`: 타 사용자의 커서 위치 수신.



---

### 4. 에러 응답 형식

공통적으로 다음과 같은 JSON 형식을 반환합니다.

```json
{
  "statusCode": 400,
  "message": ["property X should not be empty"],
  "error": "Bad Request"
}

```

---

### 💡 추가 제안

현재 소스 코드 상에 `SwaggerModule`이 설정되어 있으므로, 서버를 실행한 후 브라우저에서 **`http://localhost:3000/api`**에 접속하시면 코드와 100% 동기화된 대화형 API 문서를 직접 확인하고 테스트하실 수 있습니다.

**혹시 특정 Controller(예: WorkspaceController)의 상세한 파라미터나 응답 값까지 포함하여 작성해 드릴까요?**