## 1. 문제 상황

- 동일한 “나가기” 버튼 동작임에도
    - **일부 환경에서는 탭이 정상적으로 닫힘**
    - **일부 환경에서는 전혀 닫히지 않음**
- 재현 조건을 확인한 결과:
    - **링크를 눌러서 진입한 경우 → 닫힘**
    - **주소창에 직접 URL을 입력해 진입한 경우 → 닫히지 않음**

즉, **진입 방식에 따라 `window.close()`의 동작 여부가 달라지는 현상**이 발생했다.

---

## 2. 원인 분석: 브라우저 정책

이 차이는 **브라우저의 보안 정책**에 따른 의도된 동작이다.

### 공식 문서 근거

- MDN Web Docs – `Window.close()`

해당 문서에 따르면:

> 브라우저는 스크립트에 의해 생성된 window만 스크립트로 닫는 것을 허용한다.
> 
> 
> 그렇지 않은 경우 `window.close()` 호출은 무시되거나 아무 동작도 하지 않는다.
> 

[Window: close() method - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/close)

[Window: open() method - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/open)

---

## 3. 정책의 목적: 사용자 주도성 보호

이 정책의 핵심 목적은 다음과 같다.

- 임의의 웹사이트가 사용자의 브라우저 탭을 사용자의 명시적 의도 없이 마음대로 닫는 것을 방지

즉, **탭 종료 권한은 항상 사용자에게만 있어야 한다**는 원칙이다.

| 진입 방식 | 브라우저 인식 | `window.close()` |
| --- | --- | --- |
| `window.open()` 등 스크립트로 열린 창 | 스크립트 소유 | 허용 |
| 링크 클릭 (새 창 / 새 탭) | 일부 환경에서 스크립트 생성으로 간주 | 환경에 따라 가능 |
| 주소창 직접 입력 / 북마크 | 사용자 생성 탭 | ❌ 차단 |

[사용자 활성화로 제어되는 기능 - 웹 보안 | MDN](https://developer.mozilla.org/ko/docs/Web/Security/Defenses/User_activation)

[HTML Standard](https://html.spec.whatwg.org/multipage/nav-history-apis.html#dom-window-close)

---

## 4. 해결 방안

즉, `window.close()` 는 스크립트가 연 팝업을 정리하기 위한 API이기 때문에 

- 이 문제를 인지하고 유지
- 아예 나가기 버튼을 없애기
- 다른 회의실에 있을 때 로비로 돌아가기 정도