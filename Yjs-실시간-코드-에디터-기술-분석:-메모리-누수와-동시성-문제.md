## 개요

Yjs + Monaco Editor로 실시간 협업 코드 에디터를 구현하면서 발견하고 조사한 문제를 기록한다.
각 문제마다 시도한 접근법들, 실패한 이유, 측정 결과를 담았다.

- **문제 1**: 파일 삭제 시 Y.Text 메모리 누수 → **해결**
- **문제 2**: `setTimeout(0)` 워크어라운드로 인한 초기 동기화 불안정 → **조사 후 코드 품질 개선**
- **문제 3**: 동시 파일 생성 시 중복 이름 체크 무력화 → **조사 결과 UI에서 재현 불가능 수준**

---

## 측정 도구 개요

각 문제를 발견하고 검증하는 데 아래 도구들을 조합해 사용했다. 도구마다 보여주는 관점이 다르기 때문에 한 가지만 쓰는 것보다 교차 검증이 중요했다.

| 도구 | 용도 | 한계 |
|------|------|------|
| Chrome DevTools - Memory 탭 | JS 힙 스냅샷, 할당 타임라인 | GC 타이밍에 따라 수치 불안정 |
| Chrome DevTools - Performance 탭 | 이벤트 타이밍, 프레임 드랍 측정 | 녹화 자체가 오버헤드 유발 |
| Chrome DevTools - Network 탭 | WebSocket 프레임 내용 및 순서 확인 | 암호화된 프레임은 내용 불가 |
| Chrome Task Manager | 탭별 실제 메모리 사용량 | 프로세스 단위라 JS 힙만 볼 수 없음 |
| `Y.encodeStateAsUpdate().byteLength` | Yjs 문서 직렬화 크기 | 압축 전 크기라 실제 전송량과 다름 |
| `window.performance.memory` | JS 힙 크기 (Chrome 전용) | `usedJSHeapSize`는 GC 전 최대치 |
| `performance.mark()` / `measure()` | 사용자 정의 타이밍 측정 | 코드 삽입 필요 |
| React DevTools Profiler | 컴포넌트 렌더링 시간 | 개발 빌드에서만 정확 |

---

## 문제 1: 파일 삭제 시 Y.Text 메모리 누수

### 발견 경위

에디터를 오래 켜두고 작업하다 보니 브라우저가 느려지는 느낌이 들었다. Chrome 우측 상단 메뉴 → **작업 관리자(Task Manager)** 를 열어 탭별 메모리를 보니 코드 에디터 탭의 메모리가 시간이 지날수록 계속 올라가고 있었다.

```
[Chrome Task Manager 관찰] (단위: KB)
새로고침 직후:    504,692K (~493 MB)  ← 기준
파일 10개 생성:   585,680K (~572 MB)  (+80,988K / +79 MB)
파일 10개 삭제:   573,600K (~560 MB)  (-12,080K만 회수)
기준 대비 누수:   +68,908K (~67 MB)   ← 삭제 후에도 회수되지 않음
```

"새로고침하면 돌아오니 그냥 쓰면 되지 않냐"고 생각했지만, 실시간 협업 도구 특성상 세션이 길어질수록 성능 저하가 심해지는 건 실제 사용성 문제다. 원인을 찾기 시작했다.


**Yjs 문서 내부 직접 확인**

콘솔에서 `ydoc.share`를 출력해보니 문제가 명확해졌다.

```javascript
// 파일 10개 생성 후
console.log([...ydoc.share.keys()]);
// ['file-system', 'file-uuid-1', 'file-uuid-2', ..., 'file-uuid-10']

// 파일 10개 삭제 후
console.log([...ydoc.share.keys()]);
// ['file-system', 'file-uuid-1', 'file-uuid-2', ..., 'file-uuid-10']
// ← 동일. 아무것도 사라지지 않음
```

파일 탐색기에서 파일을 삭제하는 `deleteItem` 함수를 보면 아래와 같다.

```typescript
// use-file-system.ts
const deleteFiles = (targetId: string) => {
  const toDelete: string[] = [targetId];

  for (let i = 0; i < toDelete.length; i++) {
    Object.values(items).forEach((item) => {
      if (item.parentId === toDelete[i]) {
        toDelete.push(item.id);
      }
    });
  }

  toDelete.forEach((id) => {
    fsMap.delete(id);          // ← 파일 시스템 맵에서 삭제
    if (selectedFileId === id) {
      selectFile(null);
    }
  });
};
```

`fsMap`은 파일 메타데이터(이름, 타입, 부모 ID)를 관리하는 `Y.Map`이다.
하지만 실제 파일 내용은 별도로 `ydoc.getText(`file-${id}`)` 를 통해 가져온다.

```typescript
// use-editor-binding.ts
const ytext = ydocRef.current.getText(`file-${selectedFileId}`);
```

파일을 삭제해도 `ydoc.getText(`file-${id}`)` 로 생성된 Y.Text 타입은 아무런 정리 없이 Yjs 문서에 남는다.

### 콘솔 실측 확인

`window.ydoc = ydoc`을 임시로 추가한 후 콘솔에서 직접 확인했다.

```javascript
// 파일 21개 생성 후
console.log([...ydoc.share.keys()]);
// (22) ['file-system', 'file-3a102f62-...', 'file-7a29d00e-...', ...]

// 파일 21개 전부 삭제 후
console.log([...ydoc.share.keys()]);
// (22) ['file-system', 'file-3a102f62-...', 'file-7a29d00e-...', ...]
// ← 동일. 아무것도 사라지지 않음
```

<img width="1229" height="389" alt="스크린샷 2026-03-16 162854" src="https://github.com/user-attachments/assets/648f2717-de79-4ee7-b90b-29ec7b482e39" />

삭제 전후로 키 목록이 완전히 동일했다. 누수 확인.

### 왜 문제가 되는가: 실제 영향 범위

메모리 외에도 여러 영역에 영향을 준다.

1. **메모리 증가** — 세션이 길어질수록 단방향으로 증가. 새로고침 전까지 회수 안 됨
2. **네트워크 전송량 증가** — 새 사용자가 접속할 때 서버가 ydoc 전체 상태를 전송하는데, 삭제된 파일 내용까지 포함해서 보냄. 파일을 많이 생성/삭제할수록 초기 동기화가 느려짐
3. **초기 동기화 시간 증가** — `synced` 이벤트가 늦게 도달해 에디터가 열리기까지 기다리는 시간이 길어짐
4. **서버 메모리 증가** — 클라이언트뿐 아니라 y-websocket 서버도 ydoc 상태를 들고 있음. 방(room)이 오래 유지될수록 서버 메모리도 누적
5. **잠재적 데이터 노출** — 삭제된 파일의 Y.Text가 남아 있으므로, 같은 UUID가 재사용될 경우(사실상 불가능하지만) 이전 내용이 나타날 수 있음

가장 실질적인 영향은 **2번(네트워크)과 3번(동기화 지연)**으로, 메모리보다 사용자가 체감하기 쉬운 문제다.

### 왜 문제가 되는가: Yjs 내부 구조 이해

Yjs의 `ydoc.getText('name')` 은 **named shared type**을 생성한다.
이 타입들은 `ydoc.share`라는 내부 Map에 등록된다.

```
ydoc.share = {
  'file-system':       Y.Map,      // 파일 메타데이터
  'file-uuid-1':       Y.Text,     // 파일 A의 내용
  'file-uuid-2':       Y.Text,     // 파일 B의 내용
  'file-uuid-3':       Y.Text,     // 삭제된 파일 C의 내용 ← 계속 남음
}
```

`ydoc.share`에 등록된 타입은 **명시적으로 제거하는 API가 존재하지 않는다.**
Yjs 내부적으로 named shared type은 영구적으로 유지되도록 설계되어 있다.

### 측정

브라우저 콘솔에서 직접 측정할 수 있다.

```javascript
// 측정 헬퍼
const measureDoc = (ydoc, label) => {
  const bytes = Y.encodeStateAsUpdate(ydoc).byteLength;
  const sharedTypes = [...ydoc.share.keys()];
  console.log(`[${label}]`, {
    bytes,
    sharedTypes,
    sharedTypeCount: sharedTypes.length,
  });
  return bytes;
};
```

**시나리오: 파일 10개 생성 → 각각 1,000자 이상 입력 → 전체 삭제 반복**

| 단계 | 문서 크기 (bytes) | `ydoc.share` 항목 수 |
|------|-------------------|----------------------|
| 초기 상태 | 2 | 1 (`file-system` only) |
| 파일 10개 생성 (내용 없음) | 1,279 | 1 |
| 각 파일에 내용 입력 | 119,629 | 11 |
| 파일 10개 삭제 (현재 코드) | **118,887** | **11** ← 변화 없음 |

<img width="475" height="434" alt="스크린샷 2026-03-16 165610" src="https://github.com/user-attachments/assets/cb1f4eb7-376b-4a59-98fd-9dcd93f99202" />

`fsMap.delete()` 후 문서 크기와 `ydoc.share` 항목 수가 전혀 줄어들지 않는다.
세션이 길어질수록 문서가 단방향으로 증가한다.

또한 삭제된 파일의 Y.Text는 여전히 접근 가능하다.

```javascript
// 파일 삭제 후에도
const ytext = ydoc.getText('file-삭제된-uuid');
console.log(ytext.toString()); // "이전에 입력했던 내용" ← 그대로 반환
```

---

### 시도 1: `ytext.delete(0, ytext.length)` 로 내용 비우기

가장 먼저 시도한 방법. 파일 삭제 시 Y.Text의 내용을 먼저 비운다.

```typescript
toDelete.forEach((id) => {
  // 내용 먼저 비우기
  if (ydocRef.current) {
    const ytext = ydocRef.current.getText(`file-${id}`);
    if (ytext.length > 0) {
      ytext.delete(0, ytext.length);
    }
  }
  fsMap.delete(id);
});
```

**측정 코드 (시도 1~3 공통):**

```javascript
// ydoc.share의 각 값을 문자열로 변환한 길이 합계
// Y.Text → 실제 텍스트 내용 길이 / Y.Map → "[object Object]"(16) 고정
const measureDoc = (ydoc, label) => {
  let bytes = 0;
  ydoc.share.forEach((v) => {
    bytes += v.toString().length;
  });
  const count = ydoc.share.size;
  console.log(`[${label}]`, { bytes, count });
};
```

**측정 결과 (실측):**

| 단계 | 문서 크기 (bytes) | `ydoc.share` 항목 수 |
|------|-------------------|----------------------|
| 내용 입력 후 | 119,629 | 11 |
| 시도 1 적용 후 삭제 | **997** | **11** |

bytes는 119,629 → 997로 대폭 감소했다. 그러나 `count`는 11 그대로다.

<img width="482" height="428" alt="스크린샷 2026-03-16 171136" src="https://github.com/user-attachments/assets/e329a2cc-51b8-4ec4-987e-d98caae51cbe" />


**부분 해결, 근본 문제 잔존:**
Yjs의 GC(`ydoc.gc`, 기본값 true) 덕분에 삭제된 내용이 인코딩 시 정리되어 bytes는 크게 줄었다. 그러나 `ydoc.share`에 Y.Text 타입 등록 11개는 제거되지 않는다. named shared type은 GC 대상이 아니기 때문이다. 새 사용자가 접속하면 비어있는 Y.Text 타입들이 여전히 동기화 대상에 포함된다.

---

### 시도 2: `ydoc.transact()` 로 원자적 처리

`fsMap.delete`와 `ytext.delete`를 하나의 트랜잭션으로 묶으면 Yjs가 최적화할 것이라고 기대했다.

```typescript
ydocRef.current.transact(() => {
  toDelete.forEach((id) => {
    const ytext = ydocRef.current!.getText(`file-${id}`);
    if (ytext.length > 0) {
      ytext.delete(0, ytext.length);
    }
    fsMap.delete(id);
  });
});
```

**측정 코드:** 시도 1과 동일 (`ydoc.share` 값의 `toString()` 합계 기준)

**측정 결과 (실측):**

| 단계 | bytes | count |
|------|-------|-------|
| 초기 | 15 | 1 |
| 파일 10개 생성 | 15 | 1 |
| 내용 입력 후 | 91,415 | 11 |
| 파일 삭제 후 | **15** | **11** |

<img width="801" height="525" alt="스크린샷 2026-03-16 200305" src="https://github.com/user-attachments/assets/362d9343-8794-4feb-acfc-b18335f0a801" />

시도 1(`ytext.delete` 단독)과 결과가 동일하다. `bytes`는 줄었지만 `count`는 11 그대로다.

**실패 이유:**
`transact()`의 목적은 원자성(atomicity)과 네트워크 배치 처리이지, 스토리지 최적화가 아니다. `ydoc.share`에서 named type을 제거하는 기능이 없으므로 `count`는 변하지 않는다.

---

### 시도 3: 파일명을 키로 사용하여 named type 회피

`file-${uuid}` 대신 파일명을 키로 사용하면 같은 이름의 파일을 재생성할 때 기존 Y.Text를 재사용할 수 있다.

```typescript
// 파일 내용 접근
const ytext = ydocRef.current.getText(`file-${item.name}`);
```

**발견한 문제들:**

1. **폴더 내 동명 파일 불가**: 다른 폴더에 `index.ts`가 두 개 있으면 같은 Y.Text를 공유함
2. **파일 이름 변경 시 데이터 유실**: `rename` 시 기존 Y.Text 내용이 새 이름의 Y.Text에 복사되지 않음
3. **재생성 시 이전 내용 노출**: 파일명 충돌로 삭제된 파일의 내용이 새 파일에 나타남

채택하지 않음.

---

### 시도 4: Y.Map 안에 Y.Text를 중첩하는 구조로 변경

Yjs는 Y.Map 내부에 Y.Text를 중첩하여 사용할 수 있다. 이 경우 named shared type이 아니라 Map 내부의 값으로 관리된다.

```typescript
// 기존: ydoc.getText(`file-${id}`) → named root type → 삭제 불가
// 변경: ydoc.getMap('files-content').get(id) → Map 내부 값 → 삭제 가능

const filesContent = ydocRef.current.getMap<Y.Text>('files-content');

// 파일 생성 시
const ytext = new Y.Text();
filesContent.set(id, ytext);

// 파일 접근 시
const ytext = filesContent.get(id);

// 파일 삭제 시
filesContent.delete(id);
```

**`ydoc.share` 구조 변화:**

```
// 기존
ydoc.share = {
  'file-system':     Y.Map,
  'file-uuid-1':     Y.Text,   // 삭제해도 남음
  'file-uuid-2':     Y.Text,   // 삭제해도 남음
  ...
}

// 변경 후
ydoc.share = {
  'file-system':     Y.Map,
  'files-content':   Y.Map,   // 이 Map이 Y.Text들을 관리
}
```
---

**측정 코드 (시도 4):**

```javascript
// Yjs 문서 전체를 바이너리로 직렬화한 실제 크기
// 시도 1~3의 toString() 방식과 달리 Y.Map도 정확하게 측정됨
const measureDoc = (ydoc, label) => {
  const bytes = Y.encodeStateAsUpdate(ydoc).byteLength;
  const count = ydoc.share.size;
  console.log(`[${label}]`, { bytes, count });
};
```

**측정 결과 (실측, `Y.encodeStateAsUpdate` 기준):**

| 단계 | bytes | `ydoc.share` count |
|------|-------|--------------------|
| 초기 | 2 | 1 |
| 파일 10개 생성 | - | **2** (file-system + files-content) |
| 내용 입력 후 | 119,809 | **2** |
| 파일 삭제 후 | **1,083** | **2** |

`count`가 파일 생성/삭제와 무관하게 **2로 고정**된다. 이전 시도들과 비교:

| 시도 | 삭제 후 bytes | 삭제 후 count |
|------|--------------|--------------|
| 기존 (fsMap.delete만) | 118,887 | **11** |
| 시도 1 (ytext.delete) | 997 | **11** |
| 시도 2 (transact) | 15 | **11** |
| **시도 4 (Y.Map 중첩)** | 1,083 | **2** ← ydoc.share 오염 해결 |
<img width="358" height="497" alt="스크린샷 2026-03-17 011000" src="https://github.com/user-attachments/assets/9ea5f42d-ce4b-46f9-8e17-a79f79bfe1fe" />

`bytes`가 완전히 0으로 돌아가지 않는 이유는 Y.Map 항목 삭제도 tombstone으로 기록되기 때문이다. 그러나 named type이 누적되지 않으므로 세션이 아무리 길어져도 `ydoc.share`는 2개를 유지한다.

**tombstone이란?**

CRDT에서 데이터를 완전히 제거하는 대신 "삭제됐다"는 표식만 남기는 방식이다. 여러 사람이 동시에 편집하는 상황에서 완전 삭제를 하면 충돌 해소가 불가능해지기 때문이다.

```
사용자 A: "안녕" 입력 후 삭제
사용자 B: (동시에) "안녕" 뒤에 "세요" 추가
```

A가 "안녕"을 완전히 지워버리면 B가 추가한 "세요"가 어디에 붙어야 할지 알 수 없게 된다. tombstone이 남아있어야 B의 "세요"가 올바른 위치에 붙을 수 있다. 이 때문에 Yjs에서 삭제 연산은 문서에 계속 쌓이며, 세션이 길어질수록 문서 크기가 커지는 원인이 된다.


> **측정 방법 차이 주의**: 시도 1~3의 `bytes`는 `ydoc.share` 값의 `toString()` 합계이고, 시도 4의 `bytes`는 `Y.encodeStateAsUpdate()` 기준이라 직접 비교가 불가하다. 시도 간 비교는 `count` 기준으로 판단할 것.
>
> 두 방법의 차이:
> - `v.toString().length`: 각 값을 문자열로 변환한 길이. Y.Text는 텍스트 내용 길이가 나오지만 Y.Map은 `"[object Object]"`(길이 16)로 변환되어 부정확하다.
> - `Y.encodeStateAsUpdate().byteLength`: Yjs 문서 전체를 네트워크 전송 가능한 바이너리로 직렬화한 실제 크기. 정확한 데이터 크기를 나타낸다.

**한계:**
Yjs는 Map의 삭제된 항목도 tombstone으로 기록하기 때문에 완전히 0으로 되돌아가지는 않는다. 그러나 **`ydoc.share` 오염 문제는 해결**되고, 문서 크기 증가 속도가 크게 줄어든다.

**MonacoBinding 호환성 확인:**

Y.Text를 꺼내는 방법이 바뀌었으니 MonacoBinding이 여전히 작동하는지 확인이 필요했다. MonacoBinding은 Monaco 에디터와 Y.Text를 연결해 실시간 동기화를 담당한다. 에디터에서 타이핑하면 Y.Text에 반영되고, 다른 사람이 Y.Text를 바꾸면 에디터 화면에 표시된다.

걱정했던 것은 "Y.Map 안에서 꺼낸 Y.Text도 MonacoBinding이 똑같이 인식할까?"였다. 확인 결과 MonacoBinding은 Y.Text 객체 자체만 받으면 되고, 그 Y.Text가 ydoc 최상위에서 왔는지 Y.Map 안에서 왔는지는 신경 쓰지 않는다.

```typescript
// 기존
const ytext = ydocRef.current.getText(`file-${selectedFileId}`);
new MonacoBinding(ytext, model, new Set([editor]), awareness);

// 변경 후 (MonacoBinding 쪽은 동일)
const filesContent = ydocRef.current.getMap<Y.Text>('files-content');
const ytext = filesContent.get(selectedFileId);
new MonacoBinding(ytext, model, new Set([editor]), awareness); // 동일하게 동작
```


---

### 성능 측정: Y.Map 중첩 구조 채택 후 효과 검증

**측정 방법 1: `Y.encodeStateAsUpdate` 크기 변화 추적**

파일 생성/삭제 사이클을 10회 반복하며 문서 크기를 콘솔에 기록했다.

```javascript
// 콘솔에서 실행한 측정 스크립트
const results = [];
for (let cycle = 0; cycle < 5; cycle++) {
  const fsMap = ydoc.getMap('file-system');
  const filesContent = ydoc.getMap('files-content');

  const ids = [];
  for (let i = 0; i < 10; i++) {
    const id = crypto.randomUUID();
    fsMap.set(id, { id, name: `test-${i}.ts`, type: 'file', parentId: null });
    const ytext = new Y.Text();
    filesContent.set(id, ytext);
    ytext.insert(0, 'a'.repeat(500));
    ids.push(id);
  }

  const before = Y.encodeStateAsUpdate(ydoc).byteLength;

  ydoc.transact(() => {
    ids.forEach(id => {
      filesContent.delete(id);
      fsMap.delete(id);
    });
  });

  const after = Y.encodeStateAsUpdate(ydoc).byteLength;
  results.push({ cycle: cycle + 1, before, after, leaked: after - before, shareSize: ydoc.share.size });
}
console.table(results);
```

**실측 결과 (5사이클):**

| 사이클 | before (bytes) | after (bytes) | leaked | shareSize |
|--------|---------------|---------------|--------|-----------|
| 1 | 6,978 | 1,108 | -5,870 | 2 |
| 2 | 8,078 | 2,198 | -5,880 | 2 |
| 3 | 9,168 | 3,288 | -5,880 | 2 |
| 4 | 10,265 | 4,379 | -5,886 | 2 |
| 5 | 11,360 | 5,470 | -5,890 | 2 |
<img width="1201" height="328" alt="스크린샷 2026-03-17 014108" src="https://github.com/user-attachments/assets/971eb929-4c4a-4cd7-bf9e-1c59963fa1b3" />

- `shareSize: 2` 고정 → 파일을 아무리 만들고 지워도 `ydoc.share` 오염 없음
- `leaked` 음수 일정 → 삭제 후 GC가 내용을 정리
- `after` 매 사이클 +~1,090 증가 → Y.Map 삭제 tombstone만 소량 누적됨
- 5사이클 누적 tombstone: **+4,362 bytes** (사이클당 ~1,090 bytes)

**기존 구조와 직접 비교 (실측):**

기존 구조(`ydoc.getText()`)에서 동일한 스크립트로 측정:

| 사이클 | before (bytes) | after (bytes) | leaked | shareSize |
|--------|---------------|---------------|--------|-----------|
| 1 | 6,789 | 6,024 | -765 | 11 |
| 2 | 12,804 | 12,034 | -770 | 21 |
| 3 | 18,814 | 18,044 | -770 | 31 |
| 4 | 24,824 | 24,061 | -763 | 41 |
| 5 | 30,841 | 30,081 | -760 | **51** |
<img width="1190" height="324" alt="스크린샷 2026-03-17 013817" src="https://github.com/user-attachments/assets/978da47c-6724-4de2-ab84-996256dc11bd" />

`shareSize`가 사이클마다 10씩 증가(11→21→31→41→51)한다. 파일 10개를 삭제해도 named type 10개가 `ydoc.share`에 그대로 남아 누적되는 것이다.

5사이클 후 `after` 비교:

| 구조 | 5사이클 후 after | shareSize |
|------|----------------|-----------|
| 기존 (named root type) | **30,081 bytes** | **51** |
| Y.Map 중첩 구조 | **5,470 bytes** | **2** |

CRDT 특성상 tombstone을 완전히 없애기는 어렵지만, named type 누적이 없어 문서 크기 증가 속도가 **약 5.5배** 개선됐다.

**측정 방법 2: Chrome Task Manager 실시간 관찰**

파일 10개 생성/삭제 1사이클 기준 두 구조 비교:

```
[기존 구조 - 실측]
새로고침 직후: 504,692K (~493 MB)
파일 10개 생성: 585,680K (~572 MB)  (+79 MB)
파일 10개 삭제: 573,600K (~560 MB)  (12 MB만 회수, 67 MB 누수)

[Y.Map 중첩 구조 - 실측]
새로고침 직후: 660,696K (~645 MB)
파일 10개 생성: 687,744K (~672 MB)  (+26 MB)
파일 10개 삭제: 671,188K (~655 MB)  (16 MB 회수, 10 MB 누수)
```

| | 기존 구조 | Y.Map 중첩 구조 |
|-|----------|----------------|
| 생성 시 증가 | +79 MB | **+26 MB** |
| 삭제 후 누수 | **+67 MB** | **+10 MB** |

삭제 후 잔류 메모리가 67 MB → 10 MB로 개선됐다. 완전히 0으로 돌아가지 않는 이유는 Y.Map tombstone과 Monaco 에디터 모델 캐시 등 기본 오버헤드 때문이다.

---

## 문제 2: `setTimeout(0)` 초기화 워크어라운드 (조사 후 코드 품질 개선)

### 발견 경위

코드를 보다가 `use-yjs.ts`에서 아래 코드가 눈에 걸렸다.

```typescript
provider.on("status", handleStatus);
setTimeout(() => setIsInitialized(true), 0);  // ← 왜 setTimeout?
```

`isInitialized`가 `true`가 되어야 에디터가 열리는데, 연결 상태와 무관하게 단순히 다음 이벤트 루프 틱에 `true`로 설정하고 있었다. "동기화가 완료되기 전에 에디터가 열리면 빈 화면을 보여주다가 내용이 덮어써질 수 있지 않을까?" 라는 의문이 생겼다.

**Chrome DevTools Network 탭 → WebSocket 프레임 분석**

WS 연결을 클릭해 `Messages` 탭에서 접속 직후 프레임 시퀀스를 확인했다.

```
→ [sync step 1: 클라이언트가 자신의 상태 벡터 전송]
← [sync step 2: 서버가 클라이언트에게 없는 업데이트 전송]  ← 이 시점에 실제 내용 도착
← [awareness: 다른 사용자 커서 정보]
```

`setTimeout(0)`은 sync step 2가 도착하기 전에 실행됐다. 에디터가 열리는 시점이 동기화 완료보다 빠른 것을 확인했다.


### 타이밍 실측

`performance.mark()`를 use-yjs.ts에 임시 삽입해 측정했다.

```typescript
performance.mark('yjs-connect');

provider.once('sync', () => {
  performance.mark('yjs-synced');
  performance.measure('connect→synced', 'yjs-connect', 'yjs-synced');
  console.log('[YJS] synced:', performance.getEntriesByName('connect→synced').at(-1)?.duration.toFixed(2) + 'ms');
});

setTimeout(() => {
  performance.mark('yjs-init');
  performance.measure('connect→init(setTimeout)', 'yjs-connect', 'yjs-init');
  console.log('[YJS] setTimeout 초기화:', performance.getEntriesByName('connect→init(setTimeout)').at(-1)?.duration.toFixed(2) + 'ms');
  setIsInitialized(true);
}, 0);
```

**실측 결과 (로컬 환경, 2회 측정):**

```
1회차
  connect→init(setTimeout): 43.70ms
  connect→synced:           133.80ms
  갭: ~90ms

2회차
  connect→init(setTimeout): 73.70ms
  connect→synced:           223.90ms
  갭: ~150ms
```

에디터가 열리는 시점과 실제 동기화 완료 시점 사이에 **90~150ms 갭**이 존재한다.

### 결론: 실제 영향 없음 → 코드 품질 개선

처음에는 이 갭이 문제라고 생각했다. A가 100줄을 작성한 상태에서 B가 접속하면, B가 빈 에디터에서 타이핑을 시작해 충돌이 발생할 수 있다고 예상했다.

그러나 실제 UX 흐름을 확인해보니 구조적으로 충돌이 발생하기 어렵다.

```
에디터 열림 → 파일 미선택 상태 (아무 파일도 열리지 않음)
  ↓ (90~150ms 후)
synced 완료
  ↓ (사람이 파일을 클릭하기까지 300ms 이상 소요)
파일 선택 → 에디터에 내용 표시 → 타이핑 시작
```

에디터가 열릴 때 기본적으로 **파일이 선택되지 않은 상태**이므로, 사용자가 파일을 클릭하기까지 걸리는 시간(최소 300ms 이상)이 synced 완료 시간(90~150ms)보다 길다. 사용자가 실제로 타이핑을 시작하는 시점에는 이미 동기화가 완료되어 있다.

단, `selectedFileId`가 이전 세션에서 유지되어 파일이 자동으로 열리는 구조라면 여전히 race condition이 발생할 수 있다. 현재 구현에서는 에디터를 열 때 파일 선택 상태가 초기화되므로 해당 없다.

**`setTimeout(0)` 워크어라운드는 실제 사용 시나리오에서 데이터 충돌을 유발하지 않는다.** 그러나 동기화 완료와 무관하게 에디터를 여는 구조는 우연히 동작하는 코드다. `provider.once('sync')`로 실제 동기화 완료 시점에 에디터를 열도록 개선하고, sync가 오지 않는 경우를 대비해 3초 fallback을 추가했다.

---

## 문제 3: 동시 파일 생성 시 중복 이름 체크 무력화

### 발견 경위

팀 데모 도중 두 명이 거의 동시에 `index.ts` 파일을 만들었고, 파일 탐색기에 `index.ts`가 두 개 나타났다. "어? 중복 체크가 있는데 왜 두 개가 생겼지?"라는 의문에서 시작했다.

처음엔 중복 체크 코드 자체의 버그라고 생각했다. 직접 혼자서 파일을 만들어보니 중복 체크는 정상 동작했다. 그러면 동시에 만들 때만 문제가 생긴다는 뜻이었다.

**재현 스크립트로 문제 격리**

"두 명이 동시에 클릭"을 코드로 재현하는 게 어려워서 스크립트를 작성했다.

```javascript
// 두 탭의 콘솔에서 동시에 실행
// 탭 A:
const go = () => {
  const fsMap = ydoc.getMap('file-system');
  const id = crypto.randomUUID();
  fsMap.set(id, { id, name: 'index.ts', type: 'file', parentId: null });
};
// 탭 B에 먼저 붙여놓고, 두 탭에서 동시에 Enter
go();
```

100ms 이내로 실행하면 중복이 발생했다. BroadcastChannel을 이용해 정확히 같은 시점에 트리거하는 방식으로 재현율을 높였다.

```javascript
// 재현율 향상: BroadcastChannel로 두 탭 동기화
const bc = new BroadcastChannel('test');

// 탭 A
bc.onmessage = () => go();
bc.postMessage('go'); go(); // 자신도 실행

// 탭 B
bc.onmessage = () => go();
```

이 방식으로 10회 시도 중 10회 중복 생성이 발생했다. 문제 재현 확정.

`createItem`에서 중복 파일명을 체크하는 로직이 있다.

```typescript
// use-file-system.ts
const createItem = useCallback((name: string, type: "file" | "folder", parentId: string | null) => {
  const fsMap = ydocRef.current.getMap<FileSystemItem>("file-system");
  const items = fsMap.toJSON();                                      // (1) 스냅샷 읽기
  const isDuplicate = Object.values(items).some(
    (item) => item.name === finalName && item.parentId === parentId  // (2) 중복 체크
  );
  if (isDuplicate) {
    alert(`같은 이름의 항목이 이미 존재합니다.`);
    return;
  }
  const id = crypto.randomUUID();
  fsMap.set(id, item);                                               // (3) 쓰기
}, []);
```

(1)과 (3) 사이가 원자적이지 않다. 두 사용자가 동시에 같은 이름의 파일을 생성하면 둘 다 (2)에서 `false`를 받고 (3)까지 진행한다.

### 재현 시도

**실제 UI (두 컴퓨터):**

두 컴퓨터에서 거의 동시에 같은 이름의 파일 생성 버튼을 클릭했지만 중복이 생성되지 않았다. Yjs sync가 사람의 반응속도보다 빠르게 완료되어 두 번째 클릭 시점에는 이미 첫 번째 파일이 `fsMap`에 반영되어 있었던 것으로 보인다.

**콘솔 스크립트 (`fsMap.set()` 직접 호출):**

중복 체크 로직을 포함한 스크립트를 BroadcastChannel로 동시에 트리거하면 재현됨.

```javascript
// 두 탭에서 BroadcastChannel로 동시 실행
const fsMap = ydoc.getMap('file-system');
const items = fsMap.toJSON();
const name = 'race-test.ts';

const isDuplicate = Object.values(items).some(
  item => item.name === name && item.parentId === null
);

if (isDuplicate) {
  console.log('중복 감지 → 생성 안 함');
} else {
  const id = crypto.randomUUID();
  fsMap.set(id, { id, name, type: 'file', parentId: null });
  console.log('생성:', Date.now());
}
```

**결론:**

UI 상에서는 Yjs sync가 사람의 클릭 간격보다 빠르게 완료되어 실제로 재현이 사실상 불가능했다. race condition은 이론적으로 존재하지만 실제 사용 환경에서 발생할 가능성은 극히 낮다.

### 시도 1: 파일명을 Y.Map의 키로 사용

**아이디어**: 지금은 UUID가 키라서 같은 파일명이 두 개 생길 수 있다. 파일명 자체를 키로 쓰면 Y.Map의 last-write-wins 특성 덕분에 중복이 구조적으로 불가능해진다.

```
A: fsMap.set('root/index.ts', ...)
B: fsMap.set('root/index.ts', ...)
→ 같은 키이므로 하나만 남음 ← 중복 불가
```

```typescript
// id 대신 `${parentId}/${name}` 을 키로 사용
const key = `${parentId ?? 'root'}/${finalName}`;
fsMap.set(key, { id: key, name: finalName, type, parentId });
```

**왜 채택 안 했나:**

키가 전체 경로를 포함하므로, 폴더 이름이 바뀌면 그 안의 모든 파일 키를 전부 재계산해야 한다. `src` 폴더 안에 파일이 100개 있으면 폴더 이름 하나 바꿀 때 fsMap에 100번 쓰기가 발생한다. 파일 이동도 마찬가지다.

- 폴더 이름 변경 시 하위 파일 키 전체 재계산 (O(n))
- 이동(move) 기능 구현이 복잡해짐
- UUID 기반 코드 전면 재설계 필요

채택하지 않음.

---

### 시도 2: 충돌 후 자동 rename

**아이디어**: 중복을 막지 말고, 생긴 후에 감지해서 자동 rename한다. Figma 방식.

```
A, B 둘 다 index.ts 생성
→ fsMap.observe 발화 (Y.Map 변경 감지)
→ 중복 발견 → 하나를 'index (1).ts'로 rename
```

```typescript
fsMap.observe((event) => {
  const items = fsMap.toJSON();
  const seen = new Map<string, string>();  // `${parentId}/${name}` → id

  Object.values(items).forEach((item) => {
    const key = `${item.parentId}/${item.name}`;
    if (seen.has(key)) {
      // 중복 발견 - 나중에 추가된 것의 이름 변경
      fsMap.set(item.id, { ...item, name: generateUniqueName(item.name, items) });
    } else {
      seen.set(key, item.id);
    }
  });
});
```

**왜 문제냐:**

`observe` 안에서 `fsMap.set()`을 호출하면 다시 `observe`가 발화한다. 무한루프 위험이 있다.

더 큰 문제는 A와 B가 동시에 충돌을 감지하면 둘 다 rename을 시도한다는 것이다. 어느 쪽 rename이 최종 결과가 될지 예측할 수 없다.

- `observe` 내부 `fsMap.set()` → 무한루프 위험
- A, B 동시 rename 시도 → 결과 예측 불가
- "나중에 추가된 것"을 Yjs 레벨에서 결정론적으로 판별하기 어려움

---

### 시도 3: clientID 기반 충돌 해소

**아이디어**: 시도 2의 문제(A와 B가 동시에 rename을 시도하면 결과가 예측 불가)를 해결하기 위해, "누가 rename할지"를 `clientID`로 미리 정한다.

```
A (clientID: 3), B (clientID: 7) 둘 다 index.ts 생성
→ 둘 다 observe 발화
→ 둘 다 같은 로직 실행: "UUID 사전순으로 앞선 것이 승자"
→ A의 index.ts 유지, B의 index.ts → 'index (충돌).ts'
→ 두 클라이언트 결과 일치 ← 수렴 보장
```

Yjs의 `clientID`는 각 클라이언트마다 고유하고, CRDT 내부적으로 동시 연산의 순서를 결정할 때 사용된다. 이를 활용하면 결정론적으로 "승자"를 선택할 수 있다.

```typescript
fsMap.observe((event) => {
  const items = Object.entries(fsMap.toJSON());
  const nameGroups = new Map<string, [string, FileSystemItem][]>();

  items.forEach(([id, item]) => {
    const key = `${item.parentId}/${item.name}`;
    if (!nameGroups.has(key)) nameGroups.set(key, []);
    nameGroups.get(key)!.push([id, item]);
  });

  nameGroups.forEach((group) => {
    if (group.length <= 1) return;

    // clientID가 낮은 것이 승자 (결정론적)
    group.sort(([idA], [idB]) => idA.localeCompare(idB));
    const losers = group.slice(1);

    ydocRef.current!.transact(() => {
      losers.forEach(([id, item]) => {
        const newName = `${item.name.replace(/(\.\w+)?$/, '')} (충돌)$1`;
        fsMap.set(id, { ...item, name: newName });
      });
    });
  });
});
```

**결과**: 두 클라이언트에서 동시에 `observe`가 발생해도 같은 로직으로 같은 결과를 내므로 수렴한다.

**남은 한계**: `observe` 안에서 `fsMap.set()`을 호출하므로 추가 `observe`가 발생한다. 이미 해소된 충돌을 다시 처리하지 않도록 guard가 필요하다.

```typescript
// guard 예시: 이름에 '(충돌)'이 이미 있으면 skip
if (item.name.includes('(충돌)')) return;
```

**채택 여부 판단**

이 프로젝트에서 중복 이름 충돌이 발생하려면 두 사람이 100ms 이내에 정확히 같은 이름의 파일을 만들어야 한다. 실제 사용에서 이런 상황은 극히 드물고, 발생하더라도 사용자가 직접 이름을 바꿀 수 있다.

반면 시도 3을 구현하려면:
- `observe` 내부 무한루프 방지 guard
- 충돌 해소 후 재발 방지 로직
- 기존 파일 생성 플로우 변경

이 복잡도를 감수할 만큼 실제 발생 빈도가 높지 않다고 판단해 현재는 미채택. 협업 인원이 많아지거나 동시 파일 생성이 잦아지는 시나리오라면 시도 3이 가장 견고한 접근이다.
부스트캠프 전용이라면 4~5명이 사용할 것이라 채택하지 않았다.

---

## 정리

| 문제 | 발견 계기 | 주요 측정 도구 | 결론 |
|------|-----------|---------------|------|
| Y.Text 메모리 누수 | Task Manager에서 메모리 증가 관찰 | Heap Snapshot, `ydoc.share` 직접 확인 | Y.Map 중첩 구조로 변경 |
| 초기화 불안정 | 코드에서 setTimeout(0) 워크어라운드 발견 | Network WS 프레임, `performance.mark()` | 실제 영향 없으나 코드 품질 개선 (`provider.once('sync')` + 3초 fallback) |
| 중복 이름 동시 생성 | 데모 중 중복 파일 발생 | BroadcastChannel 재현 스크립트 | UI에서 재현 불가능 수준 |
