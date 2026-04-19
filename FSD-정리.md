## 1. FSD 전체 구조 (3단계 계층)

FSD는 코드를 **Layer(레이어) → Slice(슬라이스) → Segment(세그먼트)** 순으로 계층화하여 관리한다.

<img width="519" height="268" alt="image" src="https://github.com/user-attachments/assets/a4ab65be-f580-4d50-86e0-f927bb0d379f" />

- **Layer (최상위):**
    - 레이어는 애플리케이션의 **최상위 물리적 계층**이다. 코드의 영향 범위와 책임의 수준을 결정하며, 아래로 내려갈수록 더 범용적이고 추상적인 코드가 위치한다.
    - **특징**
        - **단방향 흐름**: 상위 레이어는 하위 레이어를 가져올 수 있지만, 하위 레이어는 상위 레이어를 참조할 수 없다. (예: `Shared`는 `Entities`를 알 수 없다.)
        - FSD 표준에서 정의한 레이어 외에 임의로 새로운 레이어를 만드는 것은 권장하지 않는다.
- **Slice (중간)**
    - 슬라이스는 레이어 내부에서 **비즈니스 도메인(값)**에 따라 코드를 나누는 단위다. 코드를 비즈니스 의미 단위로 그룹화하여 관리 효율을 높인다.
    - **종류와 역할**
        - **Entities 슬라이스**: `user`, `post`, `order` 등 비즈니스 객체 단위
        - **Features 슬라이스**: `auth-by-email`, `add-to-cart` 등 구체적인 기능 단위
        - **Pages 슬라이스**: `home`, `profile`, `settings` 등 화면 단위
    - **특징**
        - **슬라이스 간 참조 금지**: 같은 레이어 내의 슬라이스끼리는 서로 참조할 수 없다. (예: `features/login`이 `features/search`를 참조하면 안 됨). 만약 두 슬라이스에서 공통으로 필요한 기능이 있다면, 더 낮은 레이어(`Entities`나 `Shared`)로 해당 기능을 내려야 한다.
        - **Public API (캡슐화)**: 각 슬라이스는 반드시 `index.ts` 파일을 통해 필요한 것만 노출해야 한다. 외부에서는 슬라이스 내부의 깊은 파일 경로(예: `features/auth/ui/Form.tsx`)로 직접 접근해서는 안 된다.
- **Segment (최하위)**
    - 세그먼트는 슬라이스 내부를 **기술적 역할(목적)**에 따라 나누는 최소 단위다. 파일이 어떤 일을 수행하는지 명확하게 분류한다.
    - **종류와 역할**
        - **ui**: 컴포넌트, 스타일, 포맷터 등 시각적 요소
        - **model**: 상태 관리(Store), 데이터 타입(Interface), 비즈니스 로직
        - **api**: 서버 통신 로직 및 요청/응답 타입
        - **lib**: 해당 슬라이스 전용 유틸리티 및 보조 기능
        - **config**: 설정값 및 기능 제어 플래그
    - **특징**
        - **목적 기반 명명**: `components`, `hooks`, `types` 같은 파일 형식 기반이 아니라, `ui`, `model` 같은 목적 기반으로 명명한다.
        - **선택적 사용**: 모든 슬라이스가 5개 세그먼트를 다 가질 필요는 없다. UI만 있는 슬라이스는 `ui` 세그먼트만 가져도 충분하다.
        - **Shared/App의 예외**: 이 두 레이어는 슬라이스 없이 레이어 바로 아래에 세그먼트를 두어 전역적으로 사용한다.

---

## 2. 사용해야 하는 이유 (장단점)

### 왜 사용하는가?

- **느슨한 결합과 높은 응집도:** 각 모듈이 독립적이라 한 곳을 수정해도 다른 곳에 영향이 적다.
- **표준화된 구조:** 팀 내에서 코드 위치를 찾는 고민이 줄어들고 협업 효율이 극대화된다.
- **예측 가능성:** 계층 간 참조 규칙 덕분에 코드가 복잡해져도 '스파게티 코드'가 되는 것을 방지한다.

### 장단점

- **장점:** 유지보수가 쉽고 확장이 용이하다. 비즈니스 로직이 명확히 분리되어 대규모 프로젝트에 유리하다.
- **단점:** 초기 학습 곡선이 높고, 소규모 프로젝트에는 구조가 과하게 복잡(Over-engineering)할 수 있다.

---

## 3. 각 레이어의 역할 (가장 낮은 계층부터 설명)

위로 올라갈수록 구체적인 비즈니스 로직을 담고, 아래로 내려갈수록 추상적이며 재사용성이 높다.

| **레이어** | **개념 및 역할** | **포함 내용 (세그먼트 예시)** |
| --- | --- | --- |
| **Shared** | 특정 비즈니스 로직에 종속되지 않는 범용 도구의 집합 | UI Kit(버튼, 입력창), Axios 설정, 공통 유틸리티 |
| **Entities** | 비즈니스 엔티티(데이터 모델) 중심의 레이어 | `User`, `Product` 등의 데이터 구조, 상태, 최소한의 UI |
| **Features** | 사용자가 수행하는 구체적인 **동작/기능** 위주 | `AddToCart`, `Login`, `SearchPost` |
| **Widgets** | 독립적인 완성형 UI 블록. Feature와 Entity를 조합 | `Header`, `ProductList`, `Sidebar` |
| **Pages** | 실제 경로(Route)에 대응하는 전체 화면 | 위젯과 피처를 배치하여 구성한 페이지 단위 |
| **App** | 애플리케이션 전체 설정이 들어가는 진입점 | Provider(상태 관리), 전역 스타일, 라우터 설정 |

- FSD 참고 자료
    
    https://github.com/boostcampwm2025/refactor-web34-web-os-emulation/wiki/%EA%B8%B0%EC%88%A0%EA%B3%B5%EC%9C%A0:-FSD
    
    https://github.com/boostcampwm2025/refactor-web34-web-os-emulation/wiki/%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81:-FSD
    
    https://feature-sliced.github.io/documentation/kr/docs/get-started/overview
    
    https://youtu.be/64Fx5Y1gEOA?si=8VzhSg7lWKTGH3aG
    