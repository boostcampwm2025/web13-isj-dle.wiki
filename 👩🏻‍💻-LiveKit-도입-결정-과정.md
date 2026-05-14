# LiveKit 도입 결정 과정: 비용·배포·팀 상황을 고려한 기술 선택

> 작성 배경: 화상회의 + 실시간 채팅 기능 도입 시 팀 내 기술 결정 과정 기록

> 참여 인원: 4인 (김민영, 박은지, 임승우, 주민찬)

---

## 1. 들어가며: WebRTC가 생각보다 복잡한 이유

처음에는 단순해 보였다. "WebRTC로 화상회의 만들면 되는 거 아니야?"라는 말이 나왔다. 그런데 막상 WebRTC를 직접 구현하려고 [MDN WebRTC API 문서](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)를 뜯어보기 시작하자 생각이 달라졌다.

### WebRTC 연결이 성립하기까지의 과정

WebRTC는 기본적으로 브라우저끼리 직접 연결(P2P)하는 프로토콜이다. 그런데 대부분의 사용자는 공유기(NAT, Network Address Translation) 뒤에 있다. NAT 환경에서는 외부에서 내 컴퓨터로 직접 접속할 수 없기 때문에, 두 브라우저가 연결되기 위해 다음 과정이 필요하다.

**1단계: Signaling (신호 교환)**

두 브라우저가 연결되려면 먼저 서로의 존재를 알아야 한다. 이를 위해 별도의 Signaling 서버(보통 WebSocket 기반)를 거쳐 SDP(Session Description Protocol)라는 연결 제안서를 주고받는다.

```
브라우저 A                Signaling 서버              브라우저 B
    │                          │                          │
    │── SDP Offer ────────────>│── SDP Offer ────────────>│
    │                          │                          │
    │<──────────── SDP Answer ─│<──────────── SDP Answer ─│
```

**2단계: ICE Candidates 교환**

SDP를 교환해도 아직 연결이 안 된다. 브라우저가 자신에게 접속 가능한 주소 후보들(ICE candidates)을 수집해서 상대방에게 보내야 한다. 후보의 종류는 세 가지다:

- **host candidate**: 내 로컬 IP (192.168.x.x 같은 사설 IP). NAT 안에서만 유효하다.
- **srflx candidate (STUN)**: STUN 서버에 요청해서 알아낸 공인 IP. 많은 경우 이걸로 연결된다.
- **relay candidate (TURN)**: STUN으로도 연결 안 될 때 TURN 서버가 중계한다. 서버가 모든 미디어를 대신 전달하므로 서버 비용이 발생한다.

즉, STUN 서버는 무료지만 TURN 서버는 미디어를 직접 전달하므로 대역폭 비용이 든다. 그리고 회사 방화벽처럼 제한적인 네트워크 환경에서는 TURN 없이 연결이 아예 안 된다.

**3단계: N² 확장성 문제**

1:1 연결은 위 과정으로 해결된다. 문제는 참가자가 늘어날 때다.

P2P 구조에서 N명이 서로 연결하려면 `N*(N-1)/2`개의 연결이 필요하다. 10명이면 45개의 연결이다. 더 심각한 건 업스트림이다. 각 참가자는 자신의 영상을 나머지 9명에게 각각 업로드해야 한다. 즉 한 사람이 9개의 스트림을 동시에 업로드한다.

```
[P2P 10명]
각 사람: 9개 업로드 + 9개 다운로드
총 연결: 45개

[SFU 10명]
각 사람: 1개 업로드 + 9개 다운로드
총 연결: 10개
```

이 N² 문제를 해결하기 위해 **SFU(Selective Forwarding Unit)** 라는 서버가 필요하다. SFU는 각 참가자의 영상을 받아서 다른 참가자들에게 포워딩해주는 역할을 한다. 참가자는 서버에 1개만 업로드하면 된다.

팀은 **4인, 부스트캠프 6주 프로젝트, 배포 서버는 NCP 인스턴스(1 vCPU / 1~2GB RAM)** 라는 조건 안에 있었다. "SFU를 어떻게 마련할 것인가"가 기술 선택의 핵심 질문이 됐다.

---

## 2. 대안 비교 분석

### 2.1 검토한 후보들

```
검토 대상:
1. Pure WebRTC (직접 구현)
2. mediasoup (오픈소스 SFU)
3. OpenVidu (오픈소스 화상회의 플랫폼)
4. LiveKit (오픈소스 + 클라우드)
```
### 2.2 Pure WebRTC 직접 구현

**검토 근거**: 외부 서비스 의존 없음, 비용 0원

**포기 이유**:

[MDN Signaling and Video Calling 문서](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling)를 보면, 최소 구현에도 다음이 필요하다:

- WebSocket 기반 Signaling 서버 (SDP 교환용)
- STUN 서버 설정 (공인 IP 취득용, Google 무료 STUN 사용 가능)
- TURN 서버 운영 (제한적 네트워크 대응, 미디어 중계 비용 발생)

여기까지는 P2P 1:1 연결이다. 다수 참가자 지원을 위해서는 SFU가 추가로 필요하다. SFU를 직접 구현하면 곧 다음 항목인 mediasoup과 같은 수준의 작업이 된다.

**결론**: 6주 프로젝트에서 Signaling 서버 + TURN 서버 + SFU를 모두 직접 구현하는 건 비현실적이다.

---

### 2.3 mediasoup (오픈소스 SFU)

**검토 근거**: 오픈소스, 자체 서버에서 운영 가능, 벤더 종속 없음

**mediasoup의 구조**:

mediasoup은 Node.js 위에서 동작하지만, 실제 미디어 처리는 C++ Worker 프로세스가 담당한다. [mediasoup 공식 문서 - Architecture](https://mediasoup.org/documentation/v3/mediasoup/architecture/)에 따르면, Worker는 CPU 코어 하나를 전담으로 사용하며 음영상 디코딩/인코딩 없이 패킷을 포워딩만 해도 CPU 부하가 상당하다.

```
mediasoup 구조:
Node.js (API 레이어)
  └── Worker 프로세스 1 (CPU 코어 1개 전담)
  └── Worker 프로세스 2 (CPU 코어 1개 전담)
  └── ...

공식 문서: "한 Worker당 500개 내외 RTP 스트림 처리"
권장 스펙: 멀티코어 서버 (4+ vCPU)
```

NCP 인스턴스는 1 vCPU였다. Worker를 하나밖에 못 띄우고, 거기에 NestJS 백엔드도 같이 올려야 하는 상황이었다.

**포기 이유**:

- 서버 스펙 미충족: 1 vCPU에서는 미디어 포워딩 시 CPU가 포화 상태가 된다.
- 구현 복잡도: `createWorker()` → `createRouter()` → `createWebRtcTransport()` → `produce()` → `consume()` 순서로 연결을 직접 관리해야 한다. Signaling 프로토콜도 직접 설계해야 한다.
- mediasoup GitHub 이슈들에서 저사양 서버 환경에서 패킷 드랍 문제가 자주 언급된다.

**결론**: 서버 스펙 미충족, 구현 난이도 과도.

---

### 2.4 OpenVidu (오픈소스 화상회의 플랫폼)

**검토 근거**: 오픈소스, SFU 내장, WebRTC 관련 기능 통합 제공

**OpenVidu가 제공하는 것**:

OpenVidu는 WebRTC 미디어 서버, 시그널링, TURN/STUN, 녹화, 모니터링을 한 덩어리로 묶은 올인원 화상회의 플랫폼이다. Community 버전은 무료이며 Docker Compose로 실행 가능하다.

```
OpenVidu Community 구성:
├── WebRTC SFU (미디어 서버)
├── Signaling 서버
├── TURN/STUN 서버
├── 녹화 (Egress)
└── 모니터링 대시보드
```

**포기 이유 1: Community 버전 구조적 한계**

[OpenVidu Deployment Types](https://openvidu.io/latest/docs/self-hosting/deployment-types/) 문서 기준:

- **Single Node만 지원**: 서버 1대에서만 동작. 사용자가 늘면 스케일아웃 불가
- **Docker Compose 구조 고정**: 내부 미디어 서버 로직 수정 불가
- **"회의(Session) 중심" 설계**: 사용자가 Session에 명시적으로 `join()` / `leave()` 해야 연결이 성립

**포기 이유 2: Moyo 서비스 구조와 아키텍처적 불일치**

Moyo의 핵심 요구사항: 아바타 이동과 근접도에 따른 자동 연결/해제. 기술 요건으로 번역하면 "미디어 연결을 코드로 동적으로 제어할 수 있어야 한다".

OpenVidu의 전제는 이와 반대다:

```
OpenVidu 전제 (명시적 join/leave)       Moyo 요구사항 (동적 연결)
─────────────────────────────────────   ─────────────────────────────────
session.join()   ←  명시적 사용자 액션   아바타 이동 → 자동 연결
session.leave()  ←  명시적 사용자 액션   경계 이탈   → 자동 해제
                                         (사용자 액션 없음)
```

아바타가 이동할 때마다 연결을 바꾸려면 OpenVidu 의도 밖의 우회 코드가 계속 필요하다. 결과적으로 "서비스 로직 vs OpenVidu 회피 로직"이 뒤엉기는 구조가 된다.

**포기 이유 3: OpenVidu는 내부적으로 LiveKit 기반**

OpenVidu 공식 문서에 다음과 같이 명시되어 있다:

> "OpenVidu provides a **custom LiveKit distribution**"

OpenVidu의 미디어 엔진이 LiveKit이라는 의미다. OpenVidu를 쓰는 것은 LiveKit 위에 "회의 중심" 제약을 씌운 완제품을 쓰는 것과 같다. OpenVidu로는 불가능한 커스터마이징을 LiveKit으로는 직접 API로 제어할 수 있다.

```
mediasoup     : 완전한 제어, 높은 구현 난이도
OpenVidu      : LiveKit 기반 + 회의 중심 제약 추가
LiveKit       : 프로그래머블 API, 중간 난이도  ← 선택
```

**결론**: 서비스 구조와 구조적으로 불일치. OpenVidu가 내부적으로 LiveKit 기반이라면 제약이 추가된 OpenVidu 대신 LiveKit을 직접 사용하는 것이 합리적이다.

---

## 3. LiveKit 선택 근거

### 3.1 오픈소스 + 셀프호스팅 가능

**공식 문서**: [LiveKit Self-Hosting Guide](https://docs.livekit.io/home/self-hosting/local/)

LiveKit은 Apache 2.0 라이선스 오픈소스다. `livekit/livekit` GitHub 레포를 클론하거나 Docker 이미지를 받아 직접 서버를 운영할 수 있다. 핵심은 **개발 중에는 로컬에서 공짜로 쓰고, 배포 시에만 클라우드 플랜으로 전환할 수 있다**는 유연성이었다.

```bash
# 로컬 개발 시 Docker로 LiveKit 서버 실행 (개발 모드 = 인증 없이 동작)
docker run --rm -p 7880:7880 \
    -p 7881:7881 \
    -p 7882:7882/udp \
    -e LIVEKIT_KEYS="devkey: secret" \
    livekit/livekit-server \
    --dev
```

포트 설명:
- `7880`: HTTP/HTTPS API
- `7881`: WebSocket (클라이언트 연결)
- `7882/udp`: WebRTC 미디어 (UDP 사용이 TCP보다 실시간성 우수)

### 3.2 React 공식 컴포넌트 라이브러리

**공식 문서**: [LiveKit React Components](https://docs.livekit.io/reference/components/react/)

`@livekit/components-react` 패키지가 공식 지원된다. 두 가지 방식으로 쓸 수 있다:

**방식 A: 기본 UI 컴포넌트 사용**
```tsx
// <VideoConference /> 하나로 카메라, 마이크, 화면공유, 채팅까지 포함된 UI가 나온다
<LiveKitRoom serverUrl={...} token={...}>
  <VideoConference />
</LiveKitRoom>
```

**방식 B: 훅만 가져다 쓰기**
```tsx
// UI는 직접 만들고, 참가자 목록 / 트랙 / 채팅 등 내부 상태만 가져온다
const participants = useParticipants();
const tracks = useTracks([Track.Source.Camera]);
const { chatMessages, send } = useChat();
```

우리 프로젝트는 방식 B를 선택했다. 이유는 섹션 6에서 설명한다.

### 3.3 SFU 내장

[LiveKit 아키텍처 문서](https://docs.livekit.io/home/self-hosting/overview/)에 따르면 LiveKit 서버는 SFU 기반이다. 각 참가자는 서버에 자신의 영상/음성을 1개만 업로드하고, 서버가 나머지 참가자들에게 포워딩한다. P2P의 N² 문제가 없다.

mediasoup과 다른 점은 **LiveKit이 관리형 서비스(클라우드)를 제공한다는 것**이다. 서버를 직접 운영하지 않아도 된다.

### 3.4 DataChannel 기반 채팅 내장

**공식 문서**: [useChat 훅](https://docs.livekit.io/reference/components/react/hook/usechat/)

LiveKit은 WebRTC의 **DataChannel** 기능을 이용해 채팅을 제공한다. DataChannel이 무엇인지 이해하면 이게 왜 장점인지 알 수 있다.

WebRTC는 영상/음성(MediaStream) 외에도 임의의 바이너리 데이터를 주고받는 DataChannel을 지원한다. 이미 화상회의 연결이 수립된 상태라면 DataChannel을 추가하는 건 별도의 네트워크 연결 없이 가능하다. LiveKit은 이걸 활용해 `useChat()` 훅을 제공한다.

```typescript
// 화상회의 연결 하나로 영상 + 채팅이 동작한다
const { chatMessages, send, isSending } = useChat();

await send("안녕하세요");        // DataChannel로 전송
console.log(chatMessages);    // 수신된 메시지 배열
```

별도 WebSocket 채팅 서버를 구축하지 않아도 된다. 4인 팀에서 인프라 관리 포인트 하나를 줄이는 것은 의미 있는 차이였다.

---

## 4. 비용 분석: LiveKit Cloud vs 셀프호스팅

### 4.1 LiveKit Cloud 가격 구조

**공식 문서**: [LiveKit Cloud Pricing](https://livekit.io/pricing)

LiveKit Cloud는 참가자 분당 과금이 아닌 **전송된 미디어 데이터 기준 과금**이다.

- 무료 구간: 월 $0 플랜 (개발/테스트용, 기능 제한)
- Start Plan: $100/월 기본료 + 데이터 추가 과금

데모 상황을 직접 시뮬레이션했다:

```
데모 인원: 30명
평균 비디오 해상도: 360p
360p 비디오 비트레이트: 약 300~500Kbps

30명 × 500Kbps × 3600초 = 54,000,000 Kb = 약 54GB 데이터 전송
LiveKit Cloud 단가 ≈ $0.01~$0.05/GB
예상 비용: $0.54~$2.7 (데모 1회 기준)
```

데모 1회 비용은 크지 않다. 문제는 **월간 기본료($100)**였다. 6주 개발 기간 동안 계속 Start Plan을 유지하면 $200+ 비용이 발생한다.

팀이 선택한 전략: **개발 기간에는 로컬 Docker 서버로 비용 0원, 데모 당일만 LiveKit Cloud 무료 티어 또는 유료 플랜 단기 활성화.**

### 4.2 NCP 인스턴스에서 셀프호스팅이 안 되는 이유

LiveKit 서버를 직접 NCP에 올리면 안 될까? 확인해봤다.

[LiveKit 셀프호스팅 요구사항](https://docs.livekit.io/home/self-hosting/local/): 최소 **2 vCPU / 4GB RAM** 권장. 이 이하에서는 미디어 포워딩 중 CPU spike가 발생한다고 명시되어 있다.

```
우리 NCP Standard B (1 vCPU / 2GB RAM) 에서 실행해야 하는 것들:
  ├── NestJS 백엔드 (상시 실행, 메모리 ~300MB)
  ├── LiveKit 서버 (미디어 포워딩 시 CPU 집중)
  └── y-websocket 서버 (Yjs 실시간 동기화)

→ 30명 동시 접속 시 CPU 포화 → 미디어 패킷 드랍 → 화면 끊김
```

다른 무료 서버도 검토했다:
- **Oracle Cloud Always Free Tier**: 1 OCPU / 1GB RAM 인스턴스 2개 → 역시 스펙 부족
- **AWS EC2 Free Tier**: t2.micro (1 vCPU / 1GB RAM) → 더 부족

결국 미디어 서버 운영은 전문 서비스에 위임하는 게 현실적이었다.

---

## 5. LiveKit Chat: 별도 채팅 서버를 만들지 않은 이유

### 5.1 처음에 고려한 두 가지 방향

**A안**: 기존 NestJS WebSocket Gateway에 채팅 이벤트 추가
```typescript
@SubscribeMessage('chat-message')
handleChatMessage(@MessageBody() data: ChatDto) {
  this.server.to(data.roomId).emit('chat-message', data);
}
```

**B안**: LiveKit의 `useChat()` 훅 활용 (DataChannel 기반)

### 5.2 A안의 실제 작업량

A안이 단순해 보이지만, 실제로 필요한 것들을 나열하면:

1. `ChatGateway` 추가 → 이미 복잡한 Gateway 파일이 더 비대해짐
2. 메시지를 어떤 룸에 broadcast할지 결정하는 라우팅 로직
3. 재연결 시 이전 메시지 어디서 불러올지 (서버 메모리? DB?)
4. 테스트 코드

이미 NestJS Gateway에는 아바타 이동(PLAYER_MOVE), 노크(KNOCK_*), 대화 상태(DESK_STATUS_*), awareness 등 다수의 이벤트 핸들러가 있었다. 채팅까지 추가하면 Gateway 하나가 너무 많은 역할을 담당하게 된다.

### 5.3 B안을 선택한 이유

LiveKit `useChat()`은 **이미 수립된 화상회의 연결(DataChannel) 위에서 동작**한다.

```typescript
const { chatMessages, send } = useChat();
// → 별도 WebSocket 연결 없음
// → 서버 코드 없음
// → 재연결 처리 자동 (LiveKit 내부 처리)
```

단, 공식 문서에 명시된 한계가 있다:

> **"Message history is not persisted and will be lost if the component is refreshed."**
> — [useChat 공식 문서](https://docs.livekit.io/reference/components/react/hook/usechat/)

페이지 새로고침 시 채팅 내역이 사라진다. 데모 규모에서는 허용 가능한 트레이드오프로 판단했다.

### 5.4 채널 분리는 직접 구현

LiveKit `useChat()`은 **Room 전체에 broadcast**만 지원한다. 공식 문서 어디에도 채널 필터링 기능은 없다.

우리 프로젝트는 Lobby / Meeting Room / Desk Zone 별로 다른 채팅 채널이 필요했다. 해결 방법은 메시지 payload 안에 채널 정보를 포함시키고, 수신 측에서 필터링하는 것이다.

```typescript
// 전송: 채널 정보를 JSON에 포함
const { send } = useChat();
send(JSON.stringify({
  type: 'chat',
  channel: 'lobby',     // 어떤 채널에 보내는지
  content: '안녕하세요',
  timestamp: Date.now()
}));

// 수신: 현재 채널에 해당하는 메시지만 필터링
const { chatMessages } = useChat();
const filteredMessages = chatMessages.filter(msg => {
  const parsed = JSON.parse(msg.message);
  return parsed.channel === currentChannel;  // 다른 채널 메시지는 무시
});
```

[LiveKit 공식 예제 레포](https://github.com/livekit-examples)에서도 커스텀 메타데이터를 payload에 포함하는 패턴을 확인했다.

---

## 6. LiveKit 내장 UI 컴포넌트를 사용하지 않은 이유

### 6.1 처음에는 GridLayout을 쓰려 했다

**공식 문서**: [GridLayout Component](https://docs.livekit.io/reference/components/react/component/gridlayout/)

```tsx
<LiveKitRoom>
  <GridLayout tracks={tracks}>
    <ParticipantTile />   {/* 참가자 비디오 카드 */}
  </GridLayout>
</LiveKitRoom>
```

컴포넌트 하나로 참가자 비디오 그리드가 만들어진다. 프로토타이핑에는 완벽했다.

### 6.2 커스터마이징 시도에서 막힌 이유

`GridLayout`을 붙인 후 디자인을 수정하려 하자 막혔다.

`GridLayout`은 내부적으로 CSS Grid 속성을 JavaScript로 직접 계산해서 인라인 스타일로 넣는다. `className`으로 외부에서 덮어쓰려 해도 인라인 스타일이 항상 우선순위가 높아 적용이 안 된다.

```typescript
// GridLayout 소스 코드 (components-js GitHub)
// https://github.com/livekit/components-js/blob/main/packages/react/src/components/layout/GridLayout.tsx

// 내부에서 style을 직접 계산해서 인라인으로 넣음 → 외부 className으로 덮어쓰기 불가
const { layout } = useGridLayout(gridEl, trackCount);
```

소스코드를 직접 읽어보니, `GridLayout` 내부에서 `useGridLayout`이라는 훅을 사용하고 있었다. **UI 컴포넌트는 내부 구조를 강제하지만, 훅은 로직만 제공하고 UI는 자유롭게 구성할 수 있다.**

### 6.3 "훅만 쓰기" 전략으로 전환

```tsx
// GridLayout 버리고, useTracks 훅만 가져다 직접 레이아웃 구현
import { useTracks } from '@livekit/components-react';
import { Track } from 'livekit-client';

function VideoGrid() {
  const tracks = useTracks([Track.Source.Camera, Track.Source.ScreenShare]);

  return (
    <div className="grid grid-cols-2 gap-2">  {/* 직접 스타일 제어 가능 */}
      {tracks.map(track => (
        <VideoThumbnail key={track.publication.sid} track={track} />
      ))}
    </div>
  );
}
```

**최종 결정**: LiveKit의 UI 컴포넌트(`GridLayout`, `<Chat />` 등)는 사용하지 않고, **훅(`useParticipants`, `useChat`, `useTracks` 등)만 활용**하여 UI는 직접 구현한다.

이 결정 덕분에 나중에 Sidebar 통합, 썸네일 레이아웃 커스터마이징이 자유로워졌다.

---

## 7. 팀 내 의사결정 과정

**1차 회의 (LiveKit 검토 초기)**
- mediasoup은 1 vCPU 서버에서 운영 불가 → 오픈소스 SFU 직접 운영 포기
- LiveKit Cloud 무료 티어로 개발 기간은 비용 없이 유지 가능 → LiveKit 채택

**2차 회의 (컴포넌트 충돌 발견)**
- `GridLayout` 커스터마이징 불가 확인 + 두 팀원이 같은 컴포넌트 수정 시도로 충돌
- 소스코드 직접 분석 → "로직(훅)만 가져오고, UI는 모두 직접 만든다"로 합의

**3차 회의 (채팅 방향 결정)**
- NestJS Gateway에 채팅 추가 vs LiveKit DataChannel 재사용
- `useChat()` 공식 문서의 "Message history is not persisted" 확인 → 히스토리 포기 대신 구현 단순화 선택
- 채널 분리는 payload에 채널 정보 포함하는 방식으로 직접 구현

---

## 8. 결론 및 회고

### 잘 된 것

1. **훅 + 직접 UI 전략**: `GridLayout`을 일찍 버린 결정이 이후 모든 UI 커스터마이징을 가능하게 했다.

2. **채팅 서버 분리 안 함**: `useChat()` 하나로 채팅 인프라를 해결하면서 NestJS Gateway의 복잡도 증가를 막았다.

3. **비용 전략**: 개발 기간 동안 로컬 Docker로 비용 0원. LiveKit Cloud 계정 추가 생성으로 무료로 데모 시연

### 아쉬운 것

1. **채팅 히스토리 없음**: `useChat()`의 "not persisted" 제약을 알면서도 시간적 여유로 인해 localStorage 보완을 추가 구현하지 못했다. 페이지 새로고침 시 채팅이 사라진다.

2. **JSON.stringify 채널 분리**: 메시지 파싱 오류에 취약하다. LiveKit이 공식으로 채널을 지원하지 않는 이상 피할 수 없는 선택이었지만, try-catch 없이 `JSON.parse`를 쓰면 런타임 오류가 날 수 있다.

3. **초기 셋업 시간**: LiveKit Cloud 계정 생성과 API 키 공유 프로세스가 추가적으로 필요하다

---

## 참고 자료

- [LiveKit 공식 문서](https://docs.livekit.io)
  - [Self-Hosting Overview](https://docs.livekit.io/home/self-hosting/overview/)
  - [React Components Reference](https://docs.livekit.io/reference/components/react/)
  - [useChat Hook](https://docs.livekit.io/reference/components/react/hook/usechat/)
  - [useParticipants Hook](https://docs.livekit.io/reference/components/react/hook/useparticipants/)
  - [GridLayout Component 소스](https://github.com/livekit/components-js/blob/main/packages/react/src/components/layout/GridLayout.tsx)
- [MDN WebRTC API - Signaling and Video Calling](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling)
- [mediasoup Architecture](https://mediasoup.org/documentation/v3/mediasoup/architecture/)
- [LiveKit Pricing](https://livekit.io/pricing)
