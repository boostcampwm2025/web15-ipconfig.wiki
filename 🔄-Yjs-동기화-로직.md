# 🧠 Yjs 실시간 동기화 아키텍처 (Yjs + Hocuspocus + Zustand)

> **목표:** 실시간 협업에서 데이터 일관성(Conflict-free)을 보장하면서, React 렌더링 비용을 최소화하기 위해 **Yjs(Doc) → Zustand(Store) → React(UI)** 단방향 데이터 흐름을 채택합니다. Yjs는 **Source of Truth**, Zustand는 **UI 최적화용 Client State Cache** 역할을 수행합니다.

## 1. 개요 (Overview)

본 프로젝트는 다음 조합으로 실시간 협업을 구현합니다.

- **Yjs (CRDT)**
    
    - 클라이언트 간 동시 편집에서도 충돌 없이 병합되는 데이터 구조 제공
        
    - Doc 단위로 상태를 영구 동기화할 수 있는 기반 (Widgets, Order, Content 등)
        
- **Hocuspocus (WebSocket Provider)**
    
    - Yjs 업데이트를 WebSocket으로 브로드캐스트/수신
        
    - 연결/재연결/동기화 흐름을 Provider가 담당
        
    - **Awareness**로 “임시 상태(커서, 드래그/리사이즈)” 공유
        
- **Zustand (Client Store)**
    
    - Yjs의 변경을 관찰(Observer)해서 **UI 렌더링에 적합한 형태(JSON 객체)** 로 변환/캐싱
        
    - **참조 안정성(reference stability)** 을 유지해 React 컴포넌트의 불필요한 리렌더링을 억제
        

## 2. 데이터 구조 (Data Model)

### 2.1 Root 구조

Y.Doc의 Root는 “위젯 데이터”와 “위젯 순서”로 구성됩니다.

|Key|Type|설명|
|---|---|---|
|widgets|`Y.Map<WidgetData>`|모든 위젯 데이터 저장 Map (Key: widgetId)|
|widgetOrder|`Y.Array<string>`|위젯 렌더 순서(레이어)를 관리하는 ID 배열|

### 2.2 Widget Data 구조 (`WidgetData`)

각 위젯은 공통 레이아웃 + 위젯별 커스텀 콘텐츠로 구성됩니다.

```
interface WidgetData {
  widgetId: string;
  type: WidgetType;        // 예: 'TECH_STACK', 'COLLABORATION'
  createdAt: number;       // unix ms

  layout: {
    x: number;
    y: number;
    width?: number;
    height?: number;

    // 영구 저장이 아니라, widgetOrder 인덱스로 동적 계산하는 값(권장)
    zIndex: number;
  };

  // 위젯별 커스텀 데이터 (실제 Yjs에서는 Y.Map 구조)
  content: WidgetContent;
}
```

#### 레이어 규칙(권장)

- `widgetOrder`의 **뒤에 있을수록 더 위**(front)
    
- `zIndex = widgetOrder.indexOf(widgetId)` 또는 반대로 팀 규칙에 맞게 통일
    
- “맨 앞으로 가져오기”는 `widgetOrder`에서 해당 id를 **맨 뒤로 이동**
    

## 3. 동기화 메커니즘 (Synchronization Flow)

### 3.1 전체 흐름 요약

본 시스템은 **Yjs → Zustand → React** 단방향 흐름을 따릅니다.

1. **Observe (관찰)**
    
    - `widgets`(Map), `widgetOrder`(Array)에 Observer를 등록
        
    - (예: `sync.ts`) 변경 이벤트를 수신
        
2. **Transform (변환)**
    
    - Yjs 내부 타입(`Y.Map`, `Y.Array`, `Y.Text`)은 React에서 바로 쓰기 불편하므로
        
    - `yWidgetToWidgetData` 같은 유틸로 **Plain JS Object(JSON)** 로 변환
        
3. **Update (갱신)**
    
    - 변환된 결과를 `useWorkspaceWidgetStore`(Zustand)에 반영
        
    - Store 업데이트가 React 렌더링의 트리거가 됨
        
4. **Optimization (최적화)**
    
    - `isWidgetDataEqual`로 변경이 없는 위젯은 **기존 객체 참조 유지**
        
    - 결과적으로 “바뀐 위젯만” 리렌더링되도록 유도
        

### 3.2 왜 Yjs → Zustand 캐시가 필요한가?

- Yjs는 CRDT로서 **동기화/병합**에는 최적이지만,
    
- React UI는 **selector 기반 구독 + 참조 안정성**이 매우 중요합니다.
    

따라서:

- Yjs는 “정확한 원본”
    
- Zustand는 “렌더링 최적화를 위한 읽기 모델(read model)”로 동작합니다.
    

### 3.3 Observe 설계 포인트

- 관찰 대상:
    
    - `widgets.observe(...)` 또는 `widgets.observeDeep(...)`
        
    - `widgetOrder.observe(...)`
        
- 이벤트 단위가 너무 세밀하면 렌더링이 과도해질 수 있으므로, “필요한 범위만 observeDeep”하거나 “변환을 최소화”하는 전략을 사용합니다.
    

### 3.4 Transform 설계 포인트

- `Y.Map` → `{ ... }`
    
- `Y.Array` → `[ ... ]`
    
- `Y.Text` → `string` (UI 출력용)
    
- **레이어(zIndex)** 는 `widgetOrder`를 기준으로 계산
    

> `yWidgetToWidgetData`는 “Yjs 내부 구조를 UI 친화적인 객체로 만드는 표준 변환기”로 취급합니다.

### 3.5 Update + 최적화 설계 포인트

- Store 반영 시 위젯별로:
    
    - 변경된 위젯만 새 객체 생성
        
    - 변경되지 않은 위젯은 이전 참조를 그대로 유지
        

`isWidgetDataEqual`의 역할:

- 의미 있는 변경인지 판별하여 **렌더링 폭발 방지**
    
- 드래그/리사이즈처럼 초당 이벤트가 많은 작업에서 효과가 큼
    

## 4. 데이터 조작 (Actions)

### 4.1 원칙

UI 이벤트로 인한 모든 변경은:

- **Zustand를 직접 수정하지 않고**
    
- 반드시 **Yjs Action**을 호출하여
    
- `doc.transact(() => { ... })` 내부에서 원자적으로 처리합니다.
    

> UI는 “명령(Action)을 Yjs에 요청”하고, 반영은 “Observer를 통해 Store/UI로 전달”됩니다.

### 4.2 위젯 프레임(Frame) 액션

|액션|함수|동작|
|---|---|---|
|생성|createWidgetAction|widgets.set(widgetId, ...) + widgetOrder.push([widgetId])|
|삭제|deleteWidgetAction|widgets.delete(widgetId) + widgetOrder에서 id 제거|
|이동/리사이즈|updateWidgetLayoutAction|layout.x/y/width/height만 부분 업데이트|
|맨 앞으로|bringToFrontAction|widgetOrder에서 id를 맨 뒤로 이동|

### 4.3 위젯 콘텐츠(Content) 액션

콘텐츠 구조는 위젯마다 다르므로, 내부 수정은 **경로 매핑 기반 추상화**를 사용합니다.

#### 경로 매핑: `WIDGET_PATH_MAP`

- UI 필드 Key와 실제 Yjs 저장 경로(Path)를 매핑
    
- 예: `GIT_CONVENTION.useGitmoji` → `['commitConvention', 'useGitmoji']`
    

#### 주요 함수

- `updatePrimitiveFieldAction`: string/number/boolean 값 변경
    
- `updateSelectorPickAction`: 단일 선택 `selectedId` 변경
    
- `updateMultiSelectorPickAction`: 다중 선택 `selectedIds` 변경
    
- `upsertOptionAction` / `removeOptionAction`: 옵션 항목 추가/삭제
    

## 5. 아키텍처 요약

- **Yjs Doc**: 진짜 데이터(동기화/일관성/병합의 근원)
    
- **Hocuspocus**: 네트워크 전파 + Awareness
    
- **Zustand**: UI를 위한 캐시/읽기 모델 + 렌더 최적화
    
- **React UI**: Store 구독 후 렌더링 (직접 Doc 수정 금지)
    

**데이터 흐름**

- Write: UI → Action → `doc.transact()` → Yjs 업데이트
    
- Read: Yjs Observer → Transform(JSON) → Zustand → React 렌더