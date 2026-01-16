> 아바타들 간 바운더리에 입장했을 때 가시선을 표현해주기 위해 사용한다.

## 1. 컨벡스 헐(Convex Hull) 알고리즘 개념

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20231218123325/Convex-Hull.jpg)

![Image](https://media.geeksforgeeks.org/wp-content/uploads/20231218123637/Convex-Hull-using-Graham-Scan-2.jpg)

### 1.1 정의

컨벡스 헐은 **2차원 평면에 흩어져 있는 점 집합을 모두 포함하는 가장 작은 볼록 다각형**이다.

직관적으로는 “모든 점을 고무줄로 감싸 놓았을 때, 고무줄이 닿는 외곽선”이라고 이해할 수 있다.

### 1.2 핵심 성질

- **볼록(Convex)**: 다각형 내부의 임의의 두 점을 이은 선분이 항상 다각형 내부에 존재한다.
- **외곽점만 사용**: 내부에 있는 점들은 헐에 포함되지 않는다.
- **점 순서가 중요**: 헐은 시계 혹은 반시계 방향으로 정렬된 점들의 집합이다.

### 1.3 사용 목적

- 점들의 “외형(boundary)”을 정확히 표현
- 면적 계산, 충돌 영역, 그룹 영역 시각화
- 불필요한 내부 점을 제거해 계산·렌더링 단순화

---

## 2. 코드에서 사용한 컨벡스 헐 방식

### 2.1 전체 흐름 요약

`computeConvexHull` 구현은 **Graham Scan 계열 알고리즘**에 해당한다.

1. **기준점(pivot) 선택**
2. **각도 기준 정렬**
3. **외적(cross product)으로 반시계 방향 유지**
4. **오목(turn-back) 발생 시 점 제거**

---

### 2.2 기준점(pivot) 선택

```tsx
let start = 0;
for (let i = 1; i < points.length; i++) {
  if (points[i].y > points[start].y ||
     (points[i].y === points[start].y && points[i].x < points[start].x)) {
    start = i;
  }
}

```

- **y가 가장 큰 점**, 동일하면 **x가 가장 작은 점**을 기준점으로 선택
- 이유:
    - 항상 외곽에 위치하는 점
    - 각도 정렬 시 기준이 명확
- 이 점은 헐의 시작점이 된다.

---

### 2.3 각도 기준 정렬

```tsx
.sort((a, b) => {
  const angleA = Math.atan2(a.y - pivot.y, a.x - pivot.x);
  const angleB = Math.atan2(b.y - pivot.y, b.x - pivot.x);
  if (angleA !== angleB) return angleA - angleB;

  const distA = ...
  const distB = ...
  return distA - distB;
});

```

- 기준점(pivot) 기준으로 **극각(polar angle)** 정렬
- 같은 각도일 경우:
    - **가까운 점 먼저**
    - 이후 외적 검사에서 내부 점이 자연스럽게 제거됨

---

### 2.4 외적(cross product)으로 볼록성 유지

```tsx
while (
  hull.length > 1 &&
  this.cross(hull[hull.length - 2], hull[hull.length - 1], point) <= 0
) {
  hull.pop();
}

```

- 외적 결과:
    - `> 0` : 반시계 방향 (볼록 유지)
    - `<= 0`: 시계 방향 또는 일직선 (오목 or 불필요)
- **오목해지는 순간 이전 점 제거**
- 결과적으로 hull에는 **항상 볼록한 외곽 점들만 유지**

---

## 3. 바운더리 렌더링에의 적용 방식

### 3.1 contactId 기반 그룹화

```tsx
const contactGroups = new Map<string, Array<{ x; y }>>();

```

- 서버/로직에서 이미 계산된 **contactId = 근접 그룹**
- 같은 contactId → 같은 바운더리로 묶음

---

### 3.2 상태 필터링 이유

```tsx
if (!user.contactId ||
    user.avatar.currentRoomId !== "lobby" ||
    user.avatar.state !== "idle") continue;

```

- **idle 상태만 포함**
    - 이동 중인 아바타는 바운더리를 왜곡
- **로비(lobby)만 대상**
    - 바운더리 UI는 특정 공간에서만 의미 있음
- 결과:
    - 시각적으로 안정적인 경계선 유지

---

### 3.3 Convex Hull → “외곽선 점 집합” 생성

```tsx
const hull = this.computeConvexHull(points);

```

- 그룹 내부의 모든 아바타 좌표 → hull
- 내부에 있는 점들은 자동으로 제외
- **시각적으로 깔끔한 그룹 외곽선 확보**

---

### 3.4 패딩(offset) 적용

```tsx
const nx = (sign * dy) / len;
const ny = (-sign * dx) / len;

startX = curr.x + nx * padding;

```

- 헐을 그대로 그리면:
    - 아바타 스프라이트와 겹침
- 법선(normal) 방향으로 **BOUNDARY_OFFSET 만큼 밀어냄**
- 결과:
    - 아바타를 감싸는 “여유 있는 경계선”

---

### 3.5 점선 + 라운드 처리

### 점선

- `BOUNDARY_DASH.LENGTH / GAP`
- 직선(`drawDashedLine`)과 호(`drawDashedArc`)에서 **dash 상태 공유**
- 결과:
    - 선이 끊기지 않고 자연스럽게 이어짐

### 라운드 코너

- 각 꼭짓점에서:
    - 이전 변의 법선
    - 다음 변의 법선
- 두 법선 사이를 **원호(arc)**로 연결
- 결과:
    - 각진 다각형이 아닌 **부드러운 경계 UI**

---

## 4. 이렇게 설계한 이유

### 4.1 Convex Hull을 사용한 이유

- 단순 bounding box:
    - 실제 그룹 형태와 불일치
- 원(circle):
    - 빈 공간 과다
- Convex Hull:
    - **그룹의 실제 외형을 가장 정확하게 표현**
    - 점 수가 늘어나도 안정적

---

### 4.2 idle 상태만 포함한 이유

- 이동 중일 때:
    - 매 프레임 hull이 크게 변함
    - 시각적 깜빡임 발생
- idle 기준:
    - “멈춰서 대화 중인 그룹”이라는 의미가 명확

---

### 4.3 점선 + 라운드 UI를 선택한 이유

- 실선:
    - 물리적 충돌 영역처럼 보일 위험
- 점선:
    - **논리적·사회적 경계**라는 의미 전달
- 라운드:
    - 게임/메타버스 UI에서 심리적 거부감 감소
    - 캐주얼하고 부드러운 인상

---

## 5. 정리

- **컨벡스 헐**은 근접 사용자 그룹의 “실제 외곽선”을 계산하기 위한 핵심 알고리즘이다.
- 코드에서는 Graham Scan 계열을 사용해:
    - 기준점 선정
    - 각도 정렬
    - 외적 기반 필터링
- 계산된 헐을 기반으로:
    - 패딩
    - 점선
    - 라운드 코너를 적용해
- **안정적이고 의미 있는 바운더리 시각화**를 구현했다.