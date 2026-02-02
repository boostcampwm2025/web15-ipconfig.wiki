## Workspace Doc 데이터 구조 (Yjs) 설계

이 문서는 **워크스페이스마다 하나 존재하는 Yjs Doc**이 **캔버스 위젯들의 레이아웃 + 위젯별 컨텐츠**를 어떻게 저장/동기화하는지 설명합니다. 처음 보는 사람도 “어디에 뭐가 저장되는지 / 어떤 타입을 쓰는지 / 확장할 때 규칙이 뭔지”를 바로 이해할 수 있도록 정리했습니다.

### 1) 전체 개요

* **Doc 단위**: *워크스페이스 당 1개*
* **저장 대상**

  * 캔버스에 있는 **위젯 목록**
  * 각 위젯의 **레이아웃(x, y, width, height)**
  * 각 위젯의 **컨텐츠(위젯 타입별로 다름)**
  * 렌더 순서를 위한 **widgetOrder**
* **동기화**

  * **문서 데이터**: Yjs Doc (Y.Map, Y.Array, Y.Text)
  * **실시간 커서/편집 프리뷰**: Awareness (문서에 영속 저장 X, 접속자 상태용)


### 2) 루트 트리 구조

Doc에는 **root라는 Y.Map 하나**가 있고, 그 안에 아래 필드들이 들어갑니다.

```ts
root: Y.Map {
  schemaVersion: number
  workspace: Y.Map {
    id: string
    createdAt: number
  }
  widgets: Y.Map<widgetId, Y.Map>
  widgetOrder: Y.Array<string>     // 렌더 순서/레이어 (zIndex 대신 권장)
  meta: Y.Map                      // 확장용(추가 메타데이터)
}
```

### 필드 설명

* **schemaVersion**

  * Doc 스키마가 바뀔 때 마이그레이션을 위해 사용합니다.
* **workspace**

  * 이 Doc이 어떤 워크스페이스에 속하는지 식별 + 생성 시각 저장.
* **widgets**

  * 실제 위젯 데이터 저장소. 키는 `widgetId`.
* **widgetOrder**

  * 화면에 그릴 순서/레이어를 결정합니다.
  * `zIndex`처럼 각 위젯마다 숫자를 들고 있는 대신, **배열 순서 자체가 레이어**가 됩니다.
* **meta**

  * 추후 확장(예: 테마, 전역 설정, 권한 등)을 위한 공간.

### 3) 위젯 공통 데이터 구조

`widgets[widgetId]`는 **각 위젯이 Y.Map**이며, 모든 위젯이 아래 공통 필드를 가집니다.

```ts
widgets[widgetId]: Y.Map {
  id: string
  type: string
  createdAt: number

  layout: Y.Map {
    x: number
    y: number
    width: number
    height: number
  }

  content: Y.Map  // 위젯 타입별 커스텀
}
```

### type (현재 코드 기준)

* `'TECH_STACK' | 'POST_IT' | 'GROUND_RULE' | 'GIT_CONVENTION' | 'COLLABORATION' | 'CODE_FORMAT' | 'COMMUNICATION'`

> 확장 시 규칙: `type`은 위젯 UI와 1:1로 대응되는 “위젯 종류 식별자”입니다. 새로운 위젯을 추가하면 type도 추가됩니다.


### 4) “선택형(Selector)” 컨텐츠 공통 패턴

여러 위젯에서 “옵션들 중 선택” 구조가 반복되기 때문에 아래 공통 패턴을 사용합니다.

### SelectorBlock 기본 형태

```ts
Y.Map<SelectorBlock> {
  selectedId: string | Y.Array<string>     // 단일 선택 or 다중 선택
  options: Y.Map<optionId, OptionItem>
}

Y.Map<OptionItem> {
  value: string | string[] | (도메인에 맞는 타입)
  createdAt: number
}
```

* `selectedId`

  * 단일 선택이면 `string`
  * 다중 선택이면 `Y.Array<string>`
* `options`

  * 선택 가능한 값들의 목록
  * `optionId`는 안정적인 키(예: `"sub_1"`, `"opt_123"`)를 사용

> 팁: value 타입은 위젯에 맞게 확장 가능하지만, **options의 키는 string**, **createdAt은 number(타임스탬프)**를 유지하면 운영이 편합니다.


### 5) 위젯별 content 예시

아래는 “현재 설계안(2026.02.02)” 기준이며, 실제 구현 중에 세부 타입은 조정될 수 있습니다.


### 5.1 TECH_STACK

```ts
content: Y.Map {
  subject: Y.Map<SelectorBlock> {
    selectedId: "sub_1",
    options: Y.Map {
      "sub_1": { value: "Frontend", createdAt: ... },
      "sub_2": { value: "Backend", createdAt: ... },
      "sub_3": { value: "DevOps", createdAt: ... },
    }
  },

  techItems: Y.Array<Y.Map> [
    { id: "react", name: "React", category: "Library" },
    { id: "ts", name: "TypeScript", category: "Language" },
  ]
}
```

* `subject`: “프론트/백/데브옵스” 같은 상위 분류 선택
* `techItems`: 실제 기술 스택 항목 리스트 (배열)


### 5.2 GIT_CONVENTION

```ts
content: Y.Map {
  strategy: Y.Map<SelectorBlock> {
    selectedId: string
    options: Y.Map<optionId, { value: string, createdAt: number }>
  },

  branchRules: Y.Map {
    mainBranch: string
    developBranch: string

    prefixes: Y.Map<SelectorBlock> {          // Multi
      selectedIds: Y.Array<string>
      options: Y.Map<optionId, { value: string[], createdAt: number }>
    }
  },

  commitConvention: Y.Map {
    useGitmoji: boolean

    commitTypes: Y.Map<SelectorBlock> {       // Multi
      selectedIds: Y.Array<string>
      options: Y.Map<optionId, { value: string[], createdAt: number }>
    }
  }
}
```

* `strategy`: 브랜칭 전략(예: Git Flow 등) 단일 선택
* `branchRules`: 브랜치 네이밍 규칙 그룹
* `commitConvention`: 커밋 규칙 그룹

### 5.3 COMMUNICATION

```ts
content: Y.Map {
  communication: Y.Map {
    urgent:   Y.Map<SelectorBlock> { selectedId, options },
    sync:     Y.Map<SelectorBlock> { selectedId, options },
    async:    Y.Map<SelectorBlock> { selectedId, options },
    official: Y.Map<SelectorBlock> { selectedId, options },
  },

  sla: Y.Map {
    responseTime: number
  },

  timeManagement: Y.Map {
    coreTimeStart: string,   // "10:00"
    coreTimeEnd: string
  },

  meeting: Y.Map {
    noMeetingDay: string,    // "None" | "Mon" | ...
    feedbackStyle: string    // "Soft" | "Honest" | ...
  }
}
```

* 긴급/동기/비동기/공식 채널 같은 커뮤니케이션 규칙 + 운영 규칙(SLA, 코어타임 등)


### 5.4 GROUNDRULE / COLLABORATION (CollaborationWidget)

```ts
content: Y.Map {
  prRules: Y.Map {
    activeVersion: Y.Map<SelectorBlock> { selectedId, options },   // Single
    activeStrategy: Y.Map<SelectorBlock> { selectedId, options },  // Single

    labelRules: Y.Map<SelectorBlock> {                             // Multi
      selectedIds: Y.Array<string>
      options: Y.Map<optionId, { value: string, createdAt: number }>
    }
  },

  reviewPolicy: Y.Map {
    approves: number
    maxReviewHours: number
    blockMerge: boolean
  },

  workflow: Y.Map {
    platform: Y.Map<SelectorBlock> { selectedId, options },        // Single
    cycleValue: number
    cycleUnit: string
  }
}
```

* PR 룰 + 리뷰 정책 + 워크플로우(플랫폼/사이클 등) 구조


### 5.5 Naming_Convention

```ts
content: Y.Map {
  frontend: Y.Map {
    variable: string
    function: string
    component: string
    constant: string
  },
  backend: Y.Map {
    variable: string
    function: string
    class: string
    constant: string
  },
  database: Y.Map {
    table: string
    column: string
    index: string
    constraint: string
  },
  common: Y.Map {
    utility: string
    constant: string
    type: string
    enum: string
  }
}
```

---

### 5.6 CODE_FORMAT

```ts
content: Y.Map {
  printWidth: number
  useTabs: boolean
  tabWidth: number
  semi: boolean
  singleQuote: boolean
  jsxSingleQuote: boolean
  bracketSpacing: boolean
  trailingComma: string
  arrowParens: string
  singleAttributePerLine: boolean
}
```

---

### 5.7 POST_IT (포스트잇)

```ts
content: Y.Map {
  text: Y.Text
  backgroundColor: string
  fontSize: number
}
```

* `text`는 Y.Text를 사용해 텍스트 편집 충돌을 자연스럽게 해결합니다.

---

## 6) Awareness 커서/편집 프리뷰 설계

Awareness는 **Doc에 영속 저장되는 데이터가 아니라**, “지금 접속 중인 사람들의 상태”를 공유하기 위한 채널입니다.

### 기본 흐름

1. `provider.awareness` 사용
2. 내 상태 업데이트: `awareness.setLocalStateField(key, value)`
3. 다른 사람 상태 조회/구독:

   * 조회: `awareness.getStates()`
   * 구독: `awareness.on('change', ...)`
4. UI에서 커서/편집 상태 표시

### 상태 스키마

```ts
user: { id, nickname, color }

cursor: { x, y, ts }

manipulationState: {
  widgetId,
  type: 'move' | 'resize',
  layout: { x, y, width?, height? }   // 드래그/리사이즈 프리뷰용
}
```

* `cursor.ts`: 마지막 갱신 시각(또는 시퀀스)로 “최신 커서” 판단에 사용 가능
* `manipulationState`

  * 사용자가 위젯을 **이동/리사이즈 중**일 때만 존재
  * 실제 Doc의 `widgets[widgetId].layout`은 “커밋 시점”에 반영하고,
  * 드래그 중에는 awareness의 preview를 화면에 보여주는 방식이 자연스럽습니다.


## 7) 운영 규칙 & 확장 가이드

### 7.1 widgetOrder 운영

* 위젯을 앞으로 가져오기: `widgetOrder`에서 해당 `widgetId`를 배열 뒤로 이동
* 삭제: `widgets.delete(widgetId)` + `widgetOrder`에서 제거


## 8) 한 줄 요약

* **Doc(root)**: 위젯의 **영속 데이터(레이아웃/컨텐츠/순서)**
* **Awareness**: 접속자들의 **일시적 상태(커서/편집 프리뷰)**
