<html>
<body>
<!--StartFragment--><h2>1. enum (열거형)</h2>
<p><strong>TypeScript 공식문서</strong>: <a href="https://www.typescriptlang.org/docs/handbook/enums.html">Enums</a></p>
<pre><code class="language-tsx">enum Direction {
  Up,
  Down,
  Left,
  Right,
}
</code></pre>
<p><strong>컴파일 결과</strong> (JavaScript):</p>
<pre><code class="language-tsx">var Direction;
(function (Direction) {
    Direction[Direction[&quot;Up&quot;] = 0] = &quot;Up&quot;;
    Direction[Direction[&quot;Down&quot;] = 1] = &quot;Down&quot;;
    Direction[Direction[&quot;Left&quot;] = 2] = &quot;Left&quot;;
    Direction[Direction[&quot;Right&quot;] = 3] = &quot;Right&quot;;
})(Direction || (Direction = {}));
</code></pre>
<h3>특징:</h3>
<ul>
<li><strong>양방향 매핑</strong>: <code>Direction.Up === 0</code> 이고 <code>Direction[0] === &quot;Up&quot;</code></li>
<li><strong>런타임 객체 생성</strong>: IIFE로 감싸진 코드가 번들에 포함됨</li>
<li><strong>Tree-shaking 불가</strong>: 사용하지 않아도 번들에서 제거되지 않음</li>
</ul>
<hr>
<h2>2. const enum</h2>
<p><strong>TypeScript 공식문서</strong>: <a href="https://www.typescriptlang.org/docs/handbook/enums.html#const-enums">Const enums</a></p>
<pre><code class="language-tsx">const enum Direction {
  Up,
  Down,
  Left,
  Right,
}

let dir = Direction.Up;
</code></pre>
<p><strong>컴파일 결과</strong>:</p>
<p><code>let dir = 0 /* Direction.Up */;</code></p>
<h3>특징:</h3>
<ul>
<li><strong>인라인 치환</strong>: 사용처에 값이 직접 삽입됨</li>
<li><strong>런타임 객체 없음</strong>: 번들 크기 감소</li>
<li><strong>제한사항</strong>: <code>isolatedModules</code> 옵션 사용 시 문제 발생 가능</li>
</ul>
<hr>
<h2>3. as const (const assertion)</h2>
<p><strong>TypeScript 공식문서</strong>: <a href="https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions">const assertions</a></p>
<pre><code class="language-tsx">const DIRECTION = {
  UP: &quot;up&quot;,
  DOWN: &quot;down&quot;,
  LEFT: &quot;left&quot;,
  RIGHT: &quot;right&quot;,
} as const;

type Direction = (typeof DIRECTION)[keyof typeof DIRECTION];
// type Direction = &quot;up&quot; | &quot;down&quot; | &quot;left&quot; | &quot;right&quot;
</code></pre>
<p><strong>컴파일 결과</strong>:</p>
<pre><code class="language-tsx">const DIRECTION = {
  UP: &quot;up&quot;,
  DOWN: &quot;down&quot;,
  LEFT: &quot;left&quot;,
  RIGHT: &quot;right&quot;,
};
</code></pre>
<h3>특징:</h3>
<ul>
<li><strong>리터럴 타입 추론</strong>: <code>string</code>이 아닌 <code>&quot;up&quot; | &quot;down&quot; | ...</code>로 추론</li>
<li><strong>readonly 자동 적용</strong>: 모든 속성이 readonly</li>
<li><strong>Tree-shaking 가능</strong>: 사용하지 않는 값은 번들에서 제거됨</li>
</ul>
<hr>
<h3>코드 비교</h3>
<h3>enum 방식</h3>
<pre><code class="language-tsx">enumTool {
WHITEBOARD =&quot;whiteboard&quot;,
CODE_EDITOR =&quot;code-editor&quot;,
}

functionopen(tool:Tool) {}

open(&quot;whiteboard&quot;);// ❌
open(Tool.WHITEBOARD);// ✅
</code></pre>
<blockquote>
<p>문자열을 많이 쓰는 React 코드에선 오히려 번거로움</p>
</blockquote>
<hr>
<h3>as const 방식 (요즘 주류)</h3>
<pre><code class="language-tsx">constTOOL = {
WHITEBOARD:&quot;whiteboard&quot;,
CODE_EDITOR:&quot;code-editor&quot;,
}asconst;

typeTool = (typeofTOOL)[keyoftypeofTOOL];

functionopen(tool:Tool) {}

open(&quot;whiteboard&quot;);// ✅
open(TOOL.WHITEBOARD);// ✅

</code></pre>
<blockquote>
<p>문자열도 되고, 상수도 되고 → 유연함</p>
</blockquote>
<h2>비교 요약</h2>

항목 | enum | const enum | as const
-- | -- | -- | --
런타임 객체 | O | X | O
Tree-shaking | X | - | O
양방향 매핑 | O (숫자형) | X | X
타입 추출 | Direction | Direction | typeof X[keyof typeof X]
isolatedModules | O | X | O
번들 크기 | 큼 | 최소 | 작음


<hr>
<h2>권장 사항</h2>
<p><strong><code>as const</code> 권장 이유</strong>:</p>
<ol>
<li><strong>Tree-shaking 지원</strong>: 번들 최적화에 유리</li>
<li><strong>표준 JavaScript</strong>: 특별한 TypeScript 문법 없이 동작</li>
<li><strong>isolatedModules 호환</strong>: esbuild, swc 등 최신 번들러와 호환</li>
</ol>
<hr>
<h3><code>as const</code> 추천</h3>
<ul>
<li>React / Next.js</li>
<li>상태 관리 (Zustand, Redux)</li>
<li>Sidebar key, mode, action key</li>
<li>문자열 비교가 많은 코드</li>
</ul>
<p>👉 <strong>90%의 FE 코드</strong></p>
<hr>
<h3>⚠️ enum이 나은 경우</h3>
<ul>
<li>서버/클라이언트 공용 SDK</li>
<li>숫자 enum이 필요한 경우</li>
<li>“값을 반드시 enum으로만 쓰게 강제”하고 싶을 때</li>
</ul>
<p><a href="https://dev-102.tistory.com/entry/TypeScript-Enums-vs-as-const">https://dev-102.tistory.com/entry/TypeScript-Enums-vs-as-const</a></p>
<p>공식문서 as const 부분 번역 블로그:</p>
<p><a href="https://soobing.github.io/typescript/typescript-as-const/">https://soobing.github.io/typescript/typescript-as-const/</a></p>
<!-- notionvc: 6217fe5e-882e-4e3d-b817-b6488640116d --><!--EndFragment-->
</body>
</html>## 1. enum (열거형)

**TypeScript 공식문서**: [[Enums](https://www.typescriptlang.org/docs/handbook/enums.html)](https://www.typescriptlang.org/docs/handbook/enums.html)

```tsx
enum Direction {
  Up,
  Down,
  Left,
  Right,
}
```

**컴파일 결과** (JavaScript):

```tsx
var Direction;
(function (Direction) {
    Direction[Direction["Up"] = 0] = "Up";
    Direction[Direction["Down"] = 1] = "Down";
    Direction[Direction["Left"] = 2] = "Left";
    Direction[Direction["Right"] = 3] = "Right";
})(Direction || (Direction = {}));
```

### 특징:

- **양방향 매핑**: `Direction.Up === 0` 이고 `Direction[0] === "Up"`
- **런타임 객체 생성**: IIFE로 감싸진 코드가 번들에 포함됨
- **Tree-shaking 불가**: 사용하지 않아도 번들에서 제거되지 않음

---

## 2. const enum

**TypeScript 공식문서**: [[Const enums](https://www.typescriptlang.org/docs/handbook/enums.html#const-enums)](https://www.typescriptlang.org/docs/handbook/enums.html#const-enums)

```tsx
const enum Direction {
  Up,
  Down,
  Left,
  Right,
}

let dir = Direction.Up;
```

**컴파일 결과**:

`let dir = 0 /* Direction.Up */;`

### 특징:

- **인라인 치환**: 사용처에 값이 직접 삽입됨
- **런타임 객체 없음**: 번들 크기 감소
- **제한사항**: `isolatedModules` 옵션 사용 시 문제 발생 가능

---

## 3. as const (const assertion)

**TypeScript 공식문서**: [[const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)

```tsx
const DIRECTION = {
  UP: "up",
  DOWN: "down",
  LEFT: "left",
  RIGHT: "right",
} as const;

type Direction = (typeof DIRECTION)[keyof typeof DIRECTION];
// type Direction = "up" | "down" | "left" | "right"
```

**컴파일 결과**:

```tsx
const DIRECTION = {
  UP: "up",
  DOWN: "down",
  LEFT: "left",
  RIGHT: "right",
};
```

### 특징:

- **리터럴 타입 추론**: `string`이 아닌 `"up" | "down" | ...`로 추론
- **readonly 자동 적용**: 모든 속성이 readonly
- **Tree-shaking 가능**: 사용하지 않는 값은 번들에서 제거됨

---

### 코드 비교

### enum 방식

```tsx
enumTool {
WHITEBOARD ="whiteboard",
CODE_EDITOR ="code-editor",
}

functionopen(tool:Tool) {}

open("whiteboard");// ❌
open(Tool.WHITEBOARD);// ✅
```

> 문자열을 많이 쓰는 React 코드에선 오히려 번거로움
> 

---

### as const 방식 (요즘 주류)

```tsx
constTOOL = {
WHITEBOARD:"whiteboard",
CODE_EDITOR:"code-editor",
}asconst;

typeTool = (typeofTOOL)[keyoftypeofTOOL];

functionopen(tool:Tool) {}

open("whiteboard");// ✅
open(TOOL.WHITEBOARD);// ✅

```

> 문자열도 되고, 상수도 되고 → 유연함
> 

## 비교 요약

| 항목 | enum | const enum | as const |
| --- | --- | --- | --- |
| 런타임 객체 | O | X | O |
| Tree-shaking | X | - | O |
| 양방향 매핑 | O (숫자형) | X | X |
| 타입 추출 | `Direction` | `Direction` | `typeof X[keyof typeof X]` |
| isolatedModules | O | X | O |
| 번들 크기 | 큼 | 최소 | 작음 |

---

## 권장 사항

**`as const` 권장 이유**:

1. **Tree-shaking 지원**: 번들 최적화에 유리
2. **표준 JavaScript**: 특별한 TypeScript 문법 없이 동작
3. **isolatedModules 호환**: esbuild, swc 등 최신 번들러와 호환

---

### `as const` 추천

- React / Next.js
- 상태 관리 (Zustand, Redux)
- Sidebar key, mode, action key
- 문자열 비교가 많은 코드

👉 **90%의 FE 코드**

---

### ⚠️ enum이 나은 경우

- 서버/클라이언트 공용 SDK
- 숫자 enum이 필요한 경우
- “값을 반드시 enum으로만 쓰게 강제”하고 싶을 때

https://dev-102.tistory.com/entry/TypeScript-Enums-vs-as-const

공식문서 as const 부분 번역 블로그:

https://soobing.github.io/typescript/typescript-as-const/