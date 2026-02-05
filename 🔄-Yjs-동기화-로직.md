# 🧠 Yjs와 Zustand를 활용한 실시간 동기화 아키텍처

실시간 협업 환경에서 데이터 일관성(Consistency)을 유지하고 React의 렌더링 성능을 최적화하기 위해 **단방향 데이터 흐름(Yjs → Zustand → React)** 구조를 채택했습니다.

## 1. 아키텍처 설계 원칙

빈번한 데이터 업데이트가 발생하는 환경에 대응하기 위해 **데이터 원본 관리(Source of Truth)**와 **UI 렌더링(View)**의 역할을 분리했습니다.

### 데이터 흐름 3단계

1. **Yjs (Source of Truth)**: CRDT 알고리즘을 사용하여 동시 편집 시 데이터 충돌을 방지하고 정합성을 보장합니다.
    
2. **Zustand (Client Cache)**: Yjs 데이터를 React 상태 관리에 최적화된 일반 객체(JSON) 형태로 변환하여 캐싱합니다. 불필요한 리렌더링을 방지하는 성능 최적화 계층입니다.
    
3. **React (UI)**: Zustand Store를 구독하여 화면을 그립니다. **UI는 Yjs 데이터를 직접 수정하지 않고 Action을 통해서만 변경합니다.**
    

### 설계 이점

- **성능 최적화**: Yjs 객체의 미세한 변경이 전체 리렌더링으로 이어지지 않도록 Zustand에서 변경된 부분만 선별하여 UI에 반영합니다.
    
- **관심사 분리**: 동기화 로직(Yjs)과 상태 관리 로직(Zustand)을 분리하여 코드 유지보수성을 높였습니다.
    

## 2. 동기화 메커니즘 (Synchronization Flow)

### 2.1 Observe (감지)

Yjs의 `widgets`(Map)와 `widgetOrder`(Array)에 Observer를 등록하여 내부/외부(Hocuspocus)의 변경 사항을 실시간으로 감지합니다.

### 2.2 Transform (변환)

`Y.Map`, `Y.Array` 등 Yjs 전용 타입을 UI에서 다루기 쉬운 **Plain Object**로 변환합니다.

- `Y.Map` → JS Object `{ ... }`
    
- `Y.Text` → `string`
    
- `zIndex` → `widgetOrder` 배열의 인덱스를 기반으로 계산
    

### 2.3 Update & Optimize (갱신 및 최적화)

변환된 데이터를 Zustand Store(`useWorkspaceWidgetStore`)에 반영합니다. 이때 **참조 안정성(Reference Stability)**을 유지하는 것이 핵심입니다.

- `isWidgetDataEqual` 유틸리티로 실제 변경이 일어난 위젯만 새로운 객체 참조를 생성합니다.
    
- 변경되지 않은 위젯은 기존 참조를 유지하여 `React.memo` 등 메모이제이션 전략이 효과적으로 동작하게 합니다.
    

## 3. 데이터 모델 (Data Model)

Y.Doc의 Root는 위젯의 데이터와 렌더링 순서를 관리하는 두 구조로 나뉩니다.

### 3.1 Root 구조

|Key|Type|설명|
|---|---|---|
|`widgets`|`Y.Map<WidgetData>`|위젯 데이터를 저장하는 Key-Value 저장소 (Key: `widgetId`)|
|`widgetOrder`|`Y.Array<string>`|위젯의 렌더링 순서(Layer)를 관리하는 ID 배열|

### 3.2 Widget Data 인터페이스

```
interface WidgetData {
  widgetId: string;
  type: WidgetType;        // 예: 'TECH_STACK', 'COLLABORATION'
  createdAt: number;       // Unix timestamp (ms)

  layout: {
    x: number;
    y: number;
    width?: number;
    height?: number;
    // zIndex는 저장하지 않고 widgetOrder 순서로 계산합니다.
  };

  // 위젯별 커스텀 데이터 (Yjs 내부에서는 Y.Map으로 저장)
  content: WidgetContent;
}
```

> **레이어(Z-Index) 규칙**
> 
> - `widgetOrder` 배열의 뒷순서일수록 화면 앞쪽(Front)에 위치합니다.
>     
> - "맨 앞으로 가져오기" 실행 시 해당 ID를 `widgetOrder` 배열의 마지막 인덱스로 이동시킵니다.
>     

## 4. 데이터 조작 가이드 (Actions)

UI에서 발생하는 모든 상태 변경은 지정된 **Action 함수**를 통해서만 처리합니다. Zustand Store를 직접 수정하는 것은 금지됩니다.

### 데이터 수정 프로세스

1. **UI 이벤트 발생**: 사용자가 위젯 이동 등 액션 수행
    
2. **Action 호출**: `updateWidgetLayoutAction` 등 호출
    
3. **Yjs 수정**: `doc.transact()` 블록 내에서 Yjs 데이터를 직접 수정
    
4. **자동 동기화**: Observer 변경 감지 → Zustand 업데이트 → UI 반영
    

### 주요 Action 목록

- **프레임 조작**: `createWidgetAction` (생성), `deleteWidgetAction` (삭제), `updateWidgetLayoutAction` (이동/리사이즈)
    
- **콘텐츠 조작**: `updatePrimitiveFieldAction` (단순 값 변경)
    
    - `WIDGET_PATH_MAP`을 사용하여 UI 필드와 Yjs 저장 경로를 매핑해 추상화된 경로로 데이터를 수정합니다.
        

## 5. 아키텍처 요약

|구성 요소|역할|
|---|---|
|**Yjs Doc**|원본 데이터 관리, 동기화 및 충돌 병합|
|**Hocuspocus**|네트워크 통신 및 실시간 상태(Awareness) 전파|
|**Zustand**|뷰 모델(View Model), UI 렌더링 최적화 캐시|
|**React**|UI 렌더링 및 Store 구독|