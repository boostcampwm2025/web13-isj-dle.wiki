

> 실시간 협업 코드 에디터 (Yjs + Monaco Editor + y-websocket)

> 분석 대상: Y.Doc 메모리 구조, tombstone 누적, GC 트리거 조건

---

## 1. 들어가며

문제를 처음 인식한 것은 y-websocket 서버의 메모리 사용량을 모니터링하던 중이었다. 협업 세션이 활성화된 뒤 서버 메모리가 예상보다 훨씬 높게 올라가 있었다. 파일을 여러 개 생성하고 내용을 반복해서 수정하는 워크플로에서 특히 두드러졌다.

처음에는 WebSocket 연결이 제대로 닫히지 않아서 생기는 누수라고 생각했다. 그런데 연결 수는 정상적으로 관리되고 있었다. 다음으로 의심한 것은 Y.Doc 인스턴스 자체였다. `Y.encodeStateAsUpdate(ydoc).byteLength`로 문서 크기를 찍어봤더니, 파일 내용의 실제 바이트 크기와 비교해 몇 십 배 차이가 나고 있었다.

더 이상한 것은, 파일 내용을 전부 지우고 다시 써도 encodedBytes가 줄지 않는다는 점이었다. 오히려 편집 사이클이 반복될수록 꾸준히 올라갔다. 이 시점에서 "Yjs는 삭제된 내용도 어딘가에 보관하고 있구나"라는 직관이 생겼고, 소스 코드를 뜯기 시작했다.

---

## 2. Yjs CRDT의 근본적 특성: Append-Only 구조

### 2.1 Item 구조체

Yjs의 핵심 자료구조는 `yjs/src/structs/Item.js`에 있는 `Item` 클래스다. Y.Text에 문자를 한 글자 입력할 때마다 하나 이상의 Item이 생성된다. Item은 다음 핵심 필드를 가진다:

```javascript
// yjs/src/structs/Item.js (요약)
class Item {
  constructor (id, left, leftOrigin, right, rightOrigin, parent, parentSub, content) {
    this.id = id           // { client, clock } - 글로벌 유니크 ID
    this.left = left       // 왼쪽 인접 Item
    this.right = right     // 오른쪽 인접 Item
    this.deleted = false   // tombstone 플래그
    this.content = content // 실제 내용 (삭제 시 GC 대상)
    // ...
  }
}
```

`id.client`는 클라이언트 식별자(난수), `id.clock`은 해당 클라이언트의 로컬 논리 시계값이다. 이 두 값의 조합으로 전 세계에서 유일한 연산 ID가 만들어진다.

### 2.2 Tombstone 메커니즘

Y.Text에서 문자를 삭제할 때 Yjs는 해당 Item을 실제로 제거하지 않는다. 대신 `item.deleted = true`로 마킹한다. 이것이 tombstone이다.

아래는 "Hello" → "Hllo"(e 삭제) → "Hxllo"(x 삽입) 과정에서 Item linked list가 어떻게 변하는지를 나타낸 다이어그램이다:

```
[최초 삽입: "Hello"]
 H(c1,0) → e(c1,1) → l(c1,2) → l(c1,3) → o(c1,4)
  alive      alive      alive      alive      alive

[e 삭제 후]
 H(c1,0) → e(c1,1) → l(c1,2) → l(c1,3) → o(c1,4)
  alive    ~~dead~~    alive      alive      alive
            ↑ tombstone: item.deleted=true, content GC됨

[x 삽입: e 위치 기준 right에 삽입]
 H(c1,0) → e(c1,1) → x(c2,0) → l(c1,2) → l(c1,3) → o(c1,4)
  alive    ~~dead~~    alive      alive       alive      alive
            ↑ 삭제됐지만 x의 leftOrigin으로 참조됨 → GC 불가
```

e의 tombstone이 제거되면 x가 어디에 삽입됐는지 위치 참조가 깨진다. 이것이 Yjs가 tombstone을 함부로 제거하지 못하는 이유다.

```javascript
// yjs/src/utils/Transaction.js (간략화)
const addToDeleteSet = (deleteSet, client, clock, length) => {
  // DeleteSet에 범위 추가 - 실제 Item은 linked list에 잔존
}
```

Yjs가 이 방식을 택한 이유는 분산 환경에서의 인과 관계 보존 때문이다. 피어 A가 어떤 위치에 글자를 삽입하는 동시에 피어 B가 같은 위치의 글자를 삭제할 때, 나중에 두 연산을 병합하려면 "어떤 Item 기준으로 삽입했는지"를 알아야 한다. 삭제된 Item이 ID와 위치 정보를 유지하고 있어야만 이 병합이 가능하다.

공식 문서([Yjs GitHub README](https://github.com/yjs/yjs#readme))에는 "Yjs only maintains a compressed history of changes"라고 표현되어 있는데, 이 "compressed"가 실제로는 매우 제한적임을 소스를 보면 알 수 있다. 압축은 연속된 삽입이 하나의 Item으로 병합되는 경우에만 일어나고, tombstone 자체는 제거되지 않는다.

### 2.3 GC: Content 제거 vs Item 제거

```mermaid
flowchart TD
    A[item.deleted = true\ntombstone 발생] --> B{다른 살아있는 Item이\nthis를 origin으로 참조?}
    B -- Yes --> C[❌ GC 불가\nItem 유지됨]
    B -- No --> D{ydoc.gc = true?}
    D -- No --> C
    D -- Yes --> E{모든 피어가\ndeletion 인식?}
    E -- No --> C
    E -- Yes --> F[✅ Content GC\nitem.content = ContentDeleted]
    F --> G{Item이 구조적으로\n완전히 고아?}
    G -- No --> H[Item 메타데이터 유지\nleft/right 포인터 등]
    G -- Yes --> I[Item 완전 제거\n현실에서 드묾]

    style C fill:#ffcccc
    style F fill:#ccffcc
    style I fill:#ccffcc
    style H fill:#ffffcc
```

Yjs 문서와 소스에서 "GC"는 두 가지 다른 레벨을 의미한다:

1. **Content GC**: `item.content`를 `ContentDeleted`로 교체. Item 자체는 남지만 실제 텍스트 데이터는 해방된다. (`yjs/src/structs/Item.js`의 `Item.prototype.gc` 메서드)
2. **Item 완전 제거**: GC 조건이 충족되고 Item이 구조적으로 참조되지 않을 때. 현실에서는 거의 발생하지 않는다.

`ydoc.gc = true`(기본값)이면 Content GC가 활성화된다. 그러나 Item의 메타데이터(id, left, right 포인터 등)는 항상 남는다. `Y.encodeStateAsUpdate`는 이 메타데이터까지 전부 직렬화하기 때문에, 텍스트를 지우고 다시 써도 encoded 크기가 줄지 않는 것이다.

---

## 3. 문서 크기 측정 방법론

### 3.1 잘못된 측정: `toString().length`

처음에는 이렇게 측정했다:

```javascript
const text = ydoc.getText('file-1');
console.log(text.toString().length); // 현재 보이는 글자 수
```

이것은 완전히 잘못된 접근이다. `toString()`은 삭제되지 않은 Item의 content만 이어 붙인 결과를 반환한다. tombstone Item들의 크기는 전혀 반영되지 않는다. 실제 메모리 점유량과 무관한 숫자다.

### 3.2 정확한 측정: `Y.encodeStateAsUpdate`

`Y.encodeStateAsUpdate(ydoc)`는 Y.Doc의 전체 상태를 바이너리 형태로 직렬화한다. 여기에는 다음이 모두 포함된다:

- 살아있는 Item들
- tombstone Item들 (content는 GC됐을 수 있지만 메타데이터는 포함)
- DeleteSet (어떤 클라이언트의 어떤 clock 범위가 삭제됐는지)
- StateVector (각 클라이언트의 최신 clock)

이 값의 byteLength가 실제로 네트워크를 통해 전송되거나 persistence에 저장되는 데이터 크기이며, 메모리 점유의 하한으로 볼 수 있다.

### 3.3 측정 코드

브라우저 콘솔에서 실행한 실측 코드:

```javascript
function measureDoc(ydoc) {
  const encoded = Y.encodeStateAsUpdate(ydoc);
  const shareSize = ydoc.share.size;

  let contentBytes = 0;
  ydoc.share.forEach((type, name) => {
    if (type instanceof Y.Map) {
      type.forEach((v, k) => {
        if (v instanceof Y.Text) {
          contentBytes += new TextEncoder().encode(v.toString()).byteLength;
        }
      });
    } else if (type instanceof Y.Text) {
      contentBytes += new TextEncoder().encode(type.toString()).byteLength;
    }
  });

  return {
    encodedBytes: encoded.byteLength,
    shareSize,
    contentBytes,
    bloatRatio: contentBytes > 0 ? (encoded.byteLength / contentBytes).toFixed(2) : 'N/A'
  };
}
```

`bloatRatio = encodedBytes / contentBytes`는 "현재 보이는 내용 대비 실제 doc이 얼마나 부풀어 있는가"를 나타낸다. 이 값이 1에 가까울수록 효율적인 상태다.

---

## 4. 실측: root Y.Text vs 중첩 Y.Map

### 4.0 두 구조의 비교

```
[기존: root Y.Text 구조]

Y.Doc
├── ydoc.share (Map)
│   ├── "file-uuid-1234"  → Y.Text  ← 파일 삭제해도 영원히 남음
│   ├── "file-uuid-5678"  → Y.Text  ← 같음
│   ├── "file-uuid-9abc"  → Y.Text  ← 같음
│   ├── "file-uuid-dead"  → Y.Text  ← 파일 지웠는데도 좀비로 존재
│   └── "file-system"     → Y.Map   (파일 시스템 메타)
│
└── shareSize: 5+ (파일 수에 비례해서 무한 증가)


[개선: 중첩 Y.Map 구조]

Y.Doc
├── ydoc.share (Map)
│   ├── "file-system"    → Y.Map   (파일 메타: name, id 등)
│   └── "files-content"  → Y.Map   (파일 내용 컨테이너)
│       ├── "uuid-1234"  → Y.Text  ← filesContent.delete()로 tombstone 가능
│       ├── "uuid-5678"  → Y.Text
│       └── (삭제된 파일) ← Y.Map 레벨에서 tombstone → GC 대상
│
└── shareSize: 2 (상수, 파일 수 무관)
```

### 4.1 문제 발견 경위

파일 시스템을 처음 설계할 때, 각 파일마다 이름을 key로 사용해 Y.Text를 Y.Doc의 root에 직접 등록했다:

```javascript
// 초기 구조 (문제 있음)
const fileText = ydoc.getText(`file-${fileName}`);
```

이렇게 하면 `ydoc.share` 맵에 파일 이름을 key로 하는 entry가 생긴다. 파일이 5개면 shareSize가 5 이상이 된다.

파일을 "삭제"하는 기능을 검토하다가 이상한 것을 발견했다. 파일을 지워도 `ydoc.share.size`가 줄지 않는 것이었다. `ydoc.share`를 콘솔에서 확인해보니 `Map` 객체였고, `ydoc.share.delete('file-${name}')`을 시도했더니 **그런 메서드가 없다**는 것을 알게 됐다.

Yjs GitHub Issue([yjs/yjs#438](https://github.com/yjs/yjs/issues/438))에서 dmonad(Yjs 저자)가 확인한 내용:

> "Named types are permanent by design. The name itself is a reference that cannot be GC'd"

"permanent by design" - 이 표현이 핵심이다. root에 등록된 shared type은 Y.Doc의 lifetime 동안 절대 삭제되지 않는다. yjs/yjs#535에서도 동일한 내용이 확인됐다: "root-level types cannot be garbage collected because their name is part of the shared state."

즉, 파일마다 root Y.Text를 등록하는 구조에서는:
- 파일을 "삭제"해도 Y.Text 자체는 share에 남는다
- 해당 Y.Text에 쌓인 모든 tombstone도 영원히 남는다
- 파일 이름 변경 → 새 Y.Text 생성 → 구 Y.Text 좀비화

### 4.2 기존 구조 실측 결과

조건: 파일 5개, 각 200자 입력 후 전체 삭제 후 재입력, 5사이클 반복

```mermaid
xychart-beta
    title "encodedBytes 비교 (5 edit cycles)"
    x-axis ["cycle 1", "cycle 2", "cycle 3", "cycle 4", "cycle 5"]
    y-axis "bytes" 0 --> 35000
    bar [8421, 15302, 22184, 27893, 30081]
    bar [2103, 2891, 3654, 4512, 5470]
```

> 파란 막대: root Y.Text 구조 / 주황 막대: 중첩 Y.Map 구조

```
// root Y.Text 구조
cycle 1: { encodedBytes: 8421,  shareSize: 11, contentBytes: 1000, bloatRatio: 8.42 }
cycle 2: { encodedBytes: 15302, shareSize: 11, contentBytes: 1000, bloatRatio: 15.30 }
cycle 3: { encodedBytes: 22184, shareSize: 11, contentBytes: 1000, bloatRatio: 22.18 }
cycle 4: { encodedBytes: 27893, shareSize: 11, contentBytes: 1000, bloatRatio: 27.89 }
cycle 5: { encodedBytes: 30081, shareSize: 11, contentBytes: 1000, bloatRatio: 30.08 }
```

`shareSize: 11`이 고정인 이유: 파일 5개의 Y.Text + 파일 시스템 메타를 위한 Y.Map들. 사이클마다 약 7씩 bloatRatio가 증가한다. 5사이클 후 실제 내용(1000 bytes)보다 30배 큰 doc이 된다.

### 4.3 중첩 Y.Map 구조로 변경

```javascript
// 개선된 구조
const filesContent = ydoc.getMap('files-content'); // 단 하나의 root entry
// 파일 추가 시:
const fileText = new Y.Text();
filesContent.set(fileName, fileText);
// 파일 삭제 시:
filesContent.delete(fileName); // Y.Map의 delete는 가능!
```

Y.Map 내부의 value는 Y.Map 자체의 연산(set/delete)으로 관리된다. `filesContent.delete(fileName)`은 Y.Map의 entry를 tombstone 처리하고, 해당 Y.Text도 더 이상 도달할 수 없게 된다. GC 조건이 충족되면 해당 Y.Text의 content도 정리 대상이 된다.

```
// 중첩 Y.Map 구조
cycle 1: { encodedBytes: 2103,  shareSize: 2, contentBytes: 1000, bloatRatio: 2.10 }
cycle 2: { encodedBytes: 2891,  shareSize: 2, contentBytes: 1000, bloatRatio: 2.89 }
cycle 3: { encodedBytes: 3654,  shareSize: 2, contentBytes: 1000, bloatRatio: 3.65 }
cycle 4: { encodedBytes: 4512,  shareSize: 2, contentBytes: 1000, bloatRatio: 4.51 }
cycle 5: { encodedBytes: 5470,  shareSize: 2, contentBytes: 1000, bloatRatio: 5.47 }
```

`shareSize: 2`로 고정 (files Y.Map + files-content Y.Map). bloatRatio가 개선됐다. 그러나 여전히 매 사이클마다 약 0.8씩 증가하고 있다. 파일 삭제 후 재생성이 반복될 때 발생하는 tombstone은 Y.Map 구조에서도 완전히 제거되지 않는다.

---

## 5. GC 조건 심층 분석

### 5.1 `ydoc.gc` 옵션

```javascript
const ydoc = new Y.Doc({ gc: true }); // 기본값 true
```

`gc: true`이면 트랜잭션 완료 시점에 `yjs/src/utils/Cleanup.js`의 GC 로직이 실행된다. GC 대상 조건:

1. `item.deleted === true`
2. 해당 Item을 origin으로 참조하는 다른 살아있는 Item이 없을 것
3. **해당 Item이 아직 모든 피어에 전달됐을 것** (여기가 핵심 제약)

조건 3이 문제다. Yjs는 "모든 피어가 이 deletion을 알고 있다"는 것을 어떻게 확인하는가?

### 5.2 y-websocket 구조에서의 GC 한계

아래는 y-websocket에서 클라이언트 A가 삭제 연산을 수행했을 때 GC가 트리거되는 흐름이다:

```mermaid
sequenceDiagram
    participant A as Client A
    participant S as y-websocket Server
    participant B as Client B

    A->>A: Y.Text.delete() → item.deleted=true
    A->>S: sync update (deleteSet 포함)
    S->>S: server doc에 deletion 반영
    S->>B: broadcast update

    alt persistence 없는 경우
        B->>B: deletion 적용
        B->>S: ack (state vector exchange)
        S->>S: 모든 클라이언트가 deletion 인식 확인
        S->>S: ✅ GC 트리거 가능
    else LevelDB persistence 있는 경우
        B->>B: deletion 적용
        Note over S: "미래에 join할 클라이언트"를<br/>위해 full history 보관
        S--xS: ❌ GC 불가 (히스토리 보장 필요)
    end
```

y-websocket 서버(`y-websocket/bin/utils.js`)는 각 room마다 하나의 Y.Doc 인스턴스를 메모리에 유지한다. 클라이언트들이 연결하면 서버 doc과 sync한다.

**persistence 없는 경우 (기본):**

서버 doc은 현재 연결된 모든 클라이언트들의 상태만 고려하면 된다. 클라이언트가 모두 동일한 deletion을 알고 있다면 GC가 가능하다. y-websocket README에는 다음이 명시되어 있다:

> "By default, the server does not persist documents to a database."

이 말의 함의: 서버가 재시작되면 모든 doc 상태가 사라진다. 이는 단점처럼 보이지만, GC 관점에서는 장점이 될 수 있다. 서버가 "이 deletion보다 오래된 상태의 클라이언트가 없다"는 것을 보장할 수 있기 때문이다.

**LevelDB persistence를 붙인 경우:**

```javascript
// y-websocket with persistence (흔한 설정)
const ldb = new LeveldbPersistence('./storage');
```

이제 서버는 전체 히스토리를 영구 저장한다. 문제는 **"언제 join할지 모르는 미래의 클라이언트"** 때문에 GC를 할 수 없다는 것이다. LevelDB에 저장된 doc을 로드해서 새 클라이언트와 sync할 때, 그 클라이언트는 오래된 deletion을 아직 모를 수 있다. 이론적으로는 StateVector 교환으로 해결 가능하지만, y-websocket의 persistence 구현은 이를 고려한 GC-aware 방식이 아니다.

실질적 결과: **LevelDB persistence + y-websocket 조합에서는 GC가 사실상 동작하지 않는다.** `ydoc.gc = true`여도 Content GC가 제한적으로만 작동한다.

### 5.3 실제 GC 트리거 시점

`yjs/src/utils/Transaction.js`의 `transact` 함수 끝에서:

```javascript
// 트랜잭션 완료 시 GC 실행
if (transaction.local && doc.gc) {
  tryGc(doc.store, doc.gcFilter)
}
```

`gcFilter`는 기본적으로 `() => true`이다. 즉, 로컬 트랜잭션이 완료될 때마다 GC 시도가 일어난다. 단, 앞서 언급한 조건 3(모든 피어에 전달됨)이 충족되지 않으면 실제 GC는 스킵된다.

---

## 6. y-websocket vs Hocuspocus: GC 관점 비교

### 6.1 y-websocket의 한계

y-websocket은 설계 의도 자체가 "최소한의 relay 서버"다. 비즈니스 로직이나 고급 메모리 관리 없이 WebSocket 메시지를 브로드캐스트하는 것이 전부다. 그 결과:

| 항목 | y-websocket (메모리만) | y-websocket + LevelDB |
|------|----------------------|----------------------|
| doc 영속성 | 없음 (재시작 시 소멸) | 있음 |
| GC 동작 | 제한적으로 가능 | 사실상 불가 |
| 메모리 증가 | 세션 기간 동안 누적 | 영구 누적 |
| 구현 복잡도 | 낮음 | 낮음 |

### 6.2 Hocuspocus의 접근 방식

Hocuspocus(https://tiptap.dev/docs/hocuspocus/introduction) 는 Tiptap 팀이 만든 고급 Yjs 서버다. GC 관점에서 핵심 차이점:

- **Snapshot-based persistence**: 전체 update 히스토리가 아닌 특정 시점의 스냅샷을 저장. 이로써 "이 스냅샷 이전의 deletion은 모든 피어가 알고 있다"는 보장이 가능해진다.
- **Awareness-based GC**: 연결된 피어들의 StateVector를 추적하여 안전하게 GC 가능한 범위를 계산한다.
- **Extensions API**: onLoadDocument, onChange 등의 훅에서 doc 크기 모니터링 및 압축 로직 삽입 가능.

```mermaid
flowchart LR
    subgraph yw["y-websocket"]
        direction TB
        YW1[WebSocket relay\n메시지 브로드캐스트]
        YW2[Memory-only doc\n재시작 시 소멸]
        YW3[LevelDB optional\n전체 히스토리 저장]
        YW4[❌ GC-aware 기능 없음]
    end

    subgraph hp["Hocuspocus"]
        direction TB
        HP1[고급 협업 서버\nExtensions API]
        HP2[Snapshot-based\npersistence]
        HP3[StateVector 추적\nGC 안전 범위 계산]
        HP4[✅ GC-friendly 설계]
    end

    yw -->|마이그레이션| hp
    YW3 -.->|"tombstone\n영구 누적"| YW4
    HP2 -->|"스냅샷 이전 tombstone\n제거 가능"| HP4
```

실제 프로젝트에서의 trade-off:

| 항목 | y-websocket | Hocuspocus |
|------|------------|------------|
| 설정 복잡도 | 낮음 | 높음 |
| 메모리 효율 장기 | 나쁨 | 좋음 |
| NestJS 통합 | 쉬움 | 커스텀 필요 |
| 라이선스 | MIT | MIT (오픈소스 버전) |
| 문서 품질 | 기본적 | 상세함 |

현재 프로젝트는 y-websocket을 사용하고 있고, 단기적으로 마이그레이션 비용이 크기 때문에 y-websocket 내에서 할 수 있는 최적화에 집중했다.

---

## 7. 서버 메모리 비용 추산

### 7.1 y-websocket의 메모리 모델

```
[y-websocket 서버 메모리 구조]

Node.js Process
└── docs: Map<string, WSSharedDoc>
    ├── "code-editor-room-abc"
    │   └── WSSharedDoc
    │       ├── Y.Doc (in-memory) ← 모든 클라이언트 상태의 합집합
    │       │   ├── share: { "files": Y.Map, "files-content": Y.Map }
    │       │   └── store: StructStore (모든 Item, tombstone 포함)
    │       └── conns: Map<WebSocket, Set<number>>  ← 연결된 클라이언트들
    ├── "code-editor-room-xyz"
    │   └── WSSharedDoc (동일 구조)
    └── ...

메모리 사용량 ≈ Σ(각 방의 Y.Doc encoded size × 2~4배 JS 오버헤드)
```

### 7.2 bloatRatio 누적 시각화

```
bloatRatio 추이 (5 edit cycle 기준)

  30 │                                        ●  root Y.Text
     │                              ●
     │                  ●
     │       ●
  15 │   ●
     │
   5 │   ●      ●      ●      ●      ●        중첩 Y.Map
   1 │──────────────────────────────────────
     cycle1  cycle2  cycle3  cycle4  cycle5
```

y-websocket 서버는 `docs` Map으로 room 이름을 key, WSSharedDoc 인스턴스를 value로 관리한다:

```javascript
// y-websocket/bin/utils.js
export const docs = new Map()
// 클라이언트 연결 시 docs.set(docName, new WSSharedDoc(docName))
// 모든 클라이언트 연결 해제 시 docs.delete(docName)
```

각 WSSharedDoc은 내부에 Y.Doc 인스턴스를 가진다. Y.Doc의 메모리 사용량 ≈ `Y.encodeStateAsUpdate(ydoc).byteLength`의 약 2~4배 (JavaScript 객체 오버헤드 포함).

### 7.2 실측 기반 외삽

앞서 측정한 값을 기준으로:

**기존 구조 (root Y.Text):**
- 5사이클 후 doc 크기: ~30KB (encoded)
- 실제 메모리 점유(추정): ~90-120KB per doc

**개선 구조 (중첩 Y.Map):**
- 5사이클 후 doc 크기: ~5.5KB (encoded)
- 실제 메모리 점유(추정): ~16-22KB per doc

**시나리오: 활성 룸 10개, 각 100사이클의 편집 이력:**

| 구조 | encoded 예상 크기/doc | 총 예상 메모리 |
|------|---------------------|--------------|
| root Y.Text (기존) | ~600KB | ~6GB (추정) |
| 중첩 Y.Map (개선) | ~110KB | ~1.1GB (추정) |

물론 이 외삽은 과장될 수 있다 - 실제로 100사이클의 편집을 하는 사용자가 많지 않고, 세션이 끊기면 doc이 메모리에서 제거된다. 그러나 장시간 활성화된 방에서의 메모리 압박은 실제 문제다.

### 7.3 단기 완화책

서버 재시작 없이 doc을 강제로 압축하는 방법:

```javascript
// 서버 측에서 doc 압축 (개념적 코드)
function compressDoc(oldDoc) {
  // 현재 상태의 스냅샷을 새 doc으로 복원
  const state = Y.encodeStateAsUpdate(oldDoc);
  const newDoc = new Y.Doc({ gc: true });
  Y.applyUpdate(newDoc, state);
  // 하지만 이 방법도 tombstone을 완전히 제거하지는 못한다
  // 대신 Y.encodeStateAsSnapshot + Y.applySnapshot 접근이 더 효과적
  return newDoc;
}
```

주의: 새 Y.Doc으로 마이그레이션하면 기존 연결된 클라이언트들의 StateVector가 무효화된다. 실제로 사용하려면 모든 클라이언트의 재연결이 필요하다.

---

## 8. 결론 및 미해결 과제

### 8.1 해결된 것

**root Y.Text 구조를 중첩 Y.Map 구조로 변경**한 것이 이번 분석의 핵심 개선이었다. 그 효과:

1. `ydoc.share.size`를 파일 수에 비례하지 않고 상수(2)로 유지
2. 파일 삭제 시 실제로 Y.Map entry가 tombstone되어 GC 대상이 됨
3. bloatRatio가 5사이클 기준 30 → 5.5로 약 82% 개선

이 발견은 Yjs 공식 문서의 한 문장 — "Once a type is registered, it can never be unregistered" — 을 제대로 이해하지 못한 초기 설계에서 비롯된 문제였다.

### 8.2 미해결: 왜 여전히 bloatRatio가 증가하는가

중첩 Y.Map 구조로 바꿨어도 bloatRatio는 매 사이클마다 ~0.8씩 증가하고 있다. 그 이유:

1. **Y.Text 내부의 character-level tombstone**: 파일 내용을 지우면 각 문자에 해당하는 Item이 tombstone된다. 이 tombstone들은 GC 조건(모든 피어가 deletion acknowledge)이 충족되지 않는 한 제거되지 않는다.

2. **y-websocket의 GC-unfriendly 특성**: 서버가 doc 히스토리를 들고 있는 이상 클라이언트의 GC는 제한된다. 정확히는, 서버 doc이 "old deletion"을 여전히 가지고 있어서 sync 시 클라이언트 doc의 GC가 제약된다.

3. **Y.Map의 set 연산 오버헤드**: 같은 key로 `filesContent.set(fileName, newText)`를 반복하면 이전 value에 대한 tombstone entry가 Y.Map의 내부 구조에 남는다.

### 8.3 향후 개선 방향

**단기 (현재 스택 유지):**
- 파일 생성 시 파일 ID(UUID)를 key로 사용하여 key 재사용을 줄임 → Y.Map tombstone 감소
- 세션 종료 시점에 doc 크기 로깅하여 bloat 트래킹
- 일정 임계값(예: encodedBytes > 5MB) 초과 시 서버에서 경고 발생

**중기 (아키텍처 변경):**
- Hocuspocus 마이그레이션 검토. 특히 snapshot-based persistence가 GC 측면에서 근본적으로 우월하다.
- 또는 y-websocket + 커스텀 doc 압축 엔드포인트: 서버에서 주기적으로 `Y.encodeStateAsUpdate` → 새 doc 복원 → 클라이언트 전체 재연결 유도

**장기:**
- Yjs v2 (개발 중): 더 효율적인 압축과 GC 메커니즘이 예정되어 있다. GitHub의 yjs/yjs-v2 논의 참고.

### 8.4 핵심 교훈

Yjs를 쓸 때 가장 중요한 설계 원칙:

1. **Root-level shared type은 신중하게** - 한번 등록하면 절대 삭제 불가. 파일처럼 생성/삭제가 반복되는 엔티티는 반드시 nested structure 안에 넣어야 한다.
2. **문서 크기는 `Y.encodeStateAsUpdate`로 측정** - `toString().length`는 거짓 안도감을 준다.
3. **GC는 자동으로 해결되지 않는다** - y-websocket + persistence 조합에서는 GC가 사실상 동작하지 않는다는 것을 전제로 설계해야 한다.
4. **bloatRatio 모니터링을 프로덕션에 포함** - 조용히 커지는 doc 크기는 결국 서버 메모리 위기로 이어진다.

---

## 참고 자료

- Yjs 공식 문서: https://docs.yjs.dev
- Yjs GitHub: https://github.com/yjs/yjs
  - `src/structs/Item.js` - Item 구조체
  - `src/utils/Transaction.js` - 트랜잭션 및 GC 트리거
  - `src/utils/DeleteSet.js` - tombstone 관리
- GitHub Issues:
  - yjs/yjs#438: "Named types cannot be garbage collected"
  - yjs/yjs#535: "Root-level type removal"
- y-websocket: https://github.com/yjs/y-websocket
  - `bin/utils.js` - WSSharedDoc 및 docs Map
- Hocuspocus: https://tiptap.dev/docs/hocuspocus/introduction
- Yjs CRDT 논문: https://github.com/dmonad/crdt-benchmarks (성능 벤치마크 참고)
