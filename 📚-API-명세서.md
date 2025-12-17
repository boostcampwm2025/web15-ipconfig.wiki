---

# 웹 소켓

## Workspace (접속, 상태, 커서)

**핵심 변경 사항:**

- **Room 개념 도입:** `projectId`는 매 요청마다 보내기보다, 처음에 `join` 할 때 방(Room) 개념으로 입장시키면 이후 페이로드를 줄일 수 있습니다.
- **사용자 정보:** 입장 시 `userId`뿐만 아니라, 다른 사람에게 보여줄 `nickname`, `color` 등의 정보도 함께 보내야 합니다.

### 프로젝트 입장/퇴장

| **이벤트명** | **방향** | **설명** | **Payload 예시** |
| --- | --- | --- | --- |
| **`user:join`** | C → S | 특정 프로젝트 방 입장 (소켓 Room Join) | `{"projectId": "pj-1", "user": {"id": "u1", "nickname": "James", "color": "#FF5733"}}` |
| **`user:joined`** | S → C | (Broadcast) 다른 클라이언트에게 새 멤버 알림 | `{"userId": "u1", "nickname": "James", "color": "#FF5733"}` |
| **`user:leave`** | C → S | 프로젝트 방 퇴장 | `{"projectId": "pj-1", "userId": "u1"}` |
| **`user:left`** | S → C | (Broadcast) 멤버 퇴장 알림 | `{"userId": "u1"}` |
| **`user:status`** | S → C | 상태 변경 | `{"status": "ONLINE"}`  |

### 커서 이동 (High Frequency)

*서버 부하를 줄이기 위해 프론트엔드에서 50~100ms 정도 Throttle 처리 후 전송하는 것을 권장합니다.*

| **이벤트명** | **방향** | **설명** | **Payload 예시** |
| --- | --- | --- | --- |
| **`cursor:move`** | C → S | 내 커서 위치 전송 | `{"userId": "u1", "x": 120, "y": 300}` (projectId는 룸으로 처리되므로 생략 가능) |
| **`cursor:moved`** | S → C | (Broadcast) 타인에게 커서 위치 전파 | `{"userId": "u1", "x": 120, "y": 300}` |

---

## Widget (화이트보드 아이템 & 기술 스택)

**핵심 변경 사항:**

- **기술 스택 선택/해제:** 새로운 이벤트를 만들지 않고 **`widget:update`*를 사용합니다. 위젯의 `data.content` 내부 값을 변경하면 됩니다.
- **부분 업데이트 (Partial Update):** 변경된 필드만 보내 대역폭을 절약합니다.

### 위젯 생성 (Create)

| **이벤트명** | **방향** | **설명** | **Payload 예시** |
| --- | --- | --- | --- |
| **`widget:create`** | C → S | 위젯 생성 요청 | *(아래 JSON 참고)* |
| **`widget:created`** | S → C | (Broadcast) 위젯 생성 전파 | *(생성된 위젯 전체 데이터)* |

```json
// Payload: widget:create
{
  "widgetId": "wid-234", // 클라이언트에서 UUID 생성 혹은 서버 응답 대기
  "type": "TECH_STACK", // 또는 "POST_IT", "SHAPE"
  "data": {
    "x": 100,
    "y": 200,
    "w": 300,
    "h": 150,
    "zIndex": 1,
    "content": {
      "title": "Backend Stacks",
      "selectedItems": [] // 초기엔 빈 배열
    }
  }
}
```

### 위젯 수정 (Update) - 이동 및 기술 스택 선택

- **케이스 A: 위젯 이동 시**
- **케이스 B: 기술 스택 선택 시** (이걸로 통합 처리)

| **이벤트명** | **방향** | **설명** | **Payload 예시** |
| --- | --- | --- | --- |
| **`widget:update`** | C → S | 위젯 데이터 수정 요청 | *(아래 JSON 참고)* |
| **`widget:updated`** | S → C | (Broadcast) 수정 사항 전파 | `{"userId": "u1", ...수정된데이터}` |

**[Case A] 위젯 좌표 이동 시 Payload:**

```json
{
  "widgetId": "wid-234",
  "data": {
    "x": 350, // 변경된 좌표만 전송
    "y": 400
  }
}
```

**[Case B] 기술 스택 위젯에서 'React'를 선택했을 때 Payload:**

- 기술 선택/해제 로직은 클라이언트가 계산하고 결과 배열만 보냅니다.

```json
{
  "widgetId": "wid-234",
  "data": {
    "content": {
      // 기존 content 구조를 유지하며 변경된 필드만
      "selectedItems": ["React", "TypeScript"] 
    }
  }
}
```

### 위젯 삭제 (Delete)

| **이벤트명** | **방향** | **설명** | **Payload 예시** |
| --- | --- | --- | --- |
| **`widget:delete`** | C → S | 위젯 삭제 요청 | `{"widgetId": "wid-234"}` |
| **`widget:deleted`** | S → C | (Broadcast) 삭제 전파 | `{"widgetId": "wid-234"}` |