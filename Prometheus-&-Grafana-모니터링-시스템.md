## 1. 도입 배경

### 왜 Prometheus + Grafana인가?

실시간 메타버스 화상회의(WebSocket/WebRTC) 서비스 특성을 고려했을 때, 여러 모니터링 솔루션을 검토한 결과 **Prometheus + Grafana 조합**이 가장 적합하다고 판단했습니다.

| 평가 기준 | Prometheus + Grafana | Datadog / New Relic | ObserveRTC / watchRTC |
|---------|---------------------|---------------------|----------------------|
| **설치/운영** | Docker 기반 직접 설치 | SaaS, 에이전트 설치 후 바로 사용 | SDK/서비스 연동 필요 |
| **비용** | 오픈소스 (서버/스토리지 비용만 발생) | 호스트/데이터량 기준 유료 | 대부분 유료 SaaS |
| **인프라 관찰** | 매우 강함 (CPU, 메모리, HTTP, DB 등) | 매우 강함 + 자동 통합 | WebRTC에만 특화 |
| **커스터마이징** | PromQL, 대시보드, 알람 모두 코드 관리 | UI 중심, 제한적 | 품질 분석에 특화 |
| **저사양 서버** | 단일 바이너리, 초기 도입 가벼움* | 에이전트 + 원격 전송 오버헤드 | 클라이언트 SDK 오버헤드 |

> *단일 바이너리라 초기 도입이 가볍지만, 메트릭·라벨 카디널리티가 많아지면 메모리 사용량이 빠르게 늘어날 수 있어 주기적인 정리와 설계가 중요합니다.

**선택 이유:**
- 부트캠프/초기 단계에서 라이선스 비용 없이 시작 가능 (메트릭 보존 기간이 길어지면 저장소/서버 리소스 비용은 추가 발생)
- `prom-client`로 NestJS와 쉽게 통합
- Docker Compose로 익숙한 패턴으로 구성
- WebRTC 서버 메트릭을 직접 커스텀 정의 가능
- 장기적으로 VictoriaMetrics, AWS Managed Prometheus 등으로 확장 용이

---

## 2. 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                         Production                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐    │
│  │ moyo-server  │────▶│  Prometheus  │────▶│   Grafana    │    │
│  │   :3000      │     │    :9090     │     │    :3001     │    │
│  │  /metrics    │     │              │     │              │    │
│  └──────────────┘     └──────────────┘     └──────────────┘    │
│                              │                                  │
│                              │                                  │
│  ┌──────────────┐            │                                  │
│  │node-exporter │────────────┘                                  │
│  │   :9100      │                                               │
│  └──────────────┘                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 구성 요소

| 서비스 | 역할 | 포트 |
|--------|------|------|
| **moyo-server** | 애플리케이션 메트릭 노출 (`/metrics`) | 3000 |
| **Prometheus** | 메트릭 수집 및 저장 (Time Series DB) | 9090 |
| **Grafana** | 메트릭 시각화 및 대시보드 | 3001 |
| **Node Exporter** | 호스트 시스템 메트릭 수집 (CPU, 메모리 등) | 9100 |

> **Note**: Docker 컨테이너에서 Node Exporter로 호스트 메트릭을 수집하기 위해, 공식 문서 권장대로 `--path.rootfs=/host` 플래그와 `/proc`, `/sys`, `/` 마운트를 사용합니다.

---

## 3. 수집 메트릭 목록

### 메트릭 설계 원칙

**네이밍 컨벤션**: Prometheus 권장 컨벤션에 따라 Counter에는 `_total`/`_count` 접미사, 단위는 base unit(예: `_seconds`, `_bytes`)을 사용했습니다.

**라벨 카디널리티 관리**: 라벨은 분석에 꼭 필요한 축(`room_type`, `status` 등)에만 사용하고, 유저 ID나 세션 ID처럼 카디널리티가 높은 값은 라벨로 사용하지 않습니다. 이는 Prometheus 메모리 사용량 증가를 막기 위한 베스트 프랙티스입니다.

### 3.1 커스텀 비즈니스 메트릭

#### Gauge (현재 값)

| 메트릭명 | 설명 | 라벨 |
|---------|------|------|
| `websocket_connections_active` | 현재 활성 WebSocket 연결 수 | - |
| `users_online_total` | 총 온라인 사용자 수 | - |
| `users_online_by_room` | 방 타입별 사용자 수 | `room_type` |
| `rooms_active_total` | 활성화된 방 수 | `room_type` |

#### Counter (누적 값)

| 메트릭명 | 설명 | 라벨 |
|---------|------|------|
| `s3_requests_total` | S3 요청 총 횟수 | `operation`, `status` |
| `s3_upload_bytes_total` | S3 업로드 총 바이트 | - |
| `socket_room_transitions_total` | 방 이동 이벤트 횟수 | `from_room`, `to_room` |

#### Histogram (분포)

| 메트릭명 | 설명 | 라벨 | 버킷 |
|---------|------|------|------|
| `http_request_duration_seconds` | HTTP 요청 응답 시간 | `method`, `route`, `status_code` | 0.01, 0.05, 0.1, 0.5, 1, 2, 5s |
| `s3_request_duration_seconds` | S3 요청 소요 시간 | `operation` | 0.1, 0.5, 1, 2, 5s |
| `session_duration_seconds` | 사용자 세션 지속 시간 | - | 60, 300, 600, 1800, 3600, 7200초 |

### 3.2 방 타입 (Room Types)

| 타입 | 설명 |
|------|------|
| `lobby` | 로비 |
| `desk_zone` | 데스크 존 |
| `mogakco` | 모각코 |
| `restaurant` | 레스토랑 |
| `seminar` | 세미나실 |
| `meeting` | 미팅룸 |
| `other` | 기타 |

### 3.3 시스템 메트릭 (Node Exporter)

- CPU 사용률
- 메모리 사용량
- 디스크 I/O
- 네트워크 트래픽
- 파일시스템 사용량

### 3.4 기본 메트릭 (prom-client default)

`defaultMetrics: { enabled: true }` 설정으로 자동 수집:
- `process_cpu_*` - Node.js 프로세스 CPU
- `process_resident_memory_bytes` - 메모리 사용량
- `nodejs_eventloop_lag_*` - 이벤트 루프 지연
- `nodejs_active_handles_total` - 활성 핸들 수
- `nodejs_heap_*` - 힙 메모리 상태

---

## 4. Grafana 대시보드 구성

**"MOYO 서비스 현황"** 대시보드 (`moyo-overview.json`)

### 4.1 핵심 지표 패널 (상단 Row)

| 패널 | 타입 | 메트릭 | 임계값 |
|------|------|--------|--------|
| 동시 접속자 | Stat | `users_online_total` | 50(노랑), 100(빨강) |
| WebSocket 연결 | Stat | `websocket_connections_active` | 50(노랑), 100(빨강) |
| 활성 방 수 | Stat | `sum(rooms_active_total)` | 10(노랑), 20(빨강) |
| HTTP p95 응답시간 | Gauge | `histogram_quantile(0.95, ...)` | 0.5s(노랑), 0.8s(빨강) |

### 4.2 트렌드 분석 패널

| 패널 | 타입 | 설명 |
|------|------|------|
| 접속자 추이 | Time Series | 전체 사용자 + WebSocket 연결 시계열 |
| 방별 사용자 분포 | Pie Chart | `room_type` 라벨별 분포 |
| 방별 사용자 추이 | Stacked Time Series | 방 타입별 사용자 변화 |
| HTTP 응답시간 분포 | Time Series | p50, p95, p99 백분위수 |

### 4.3 인프라/운영 패널

| 패널 | 타입 | 설명 |
|------|------|------|
| S3 요청 | Bar Chart | operation별, status별 요청률 (5분 rate) |
| S3 업로드 용량 | Time Series | 누적 업로드 바이트 |
| 방 이동 Top 10 | Table | 최근 1시간 방 전환 패턴 분석 |

### 4.4 대시보드 설정

- **자동 새로고침**: 10초 (실시간성을 유지하면서 Prometheus/Grafana 부하를 줄이기 위해 Grafana 기본 최소값 5초보다 약간 길게 설정)
- **시간대**: Asia/Seoul
- **기본 범위**: 최근 1시간

---

## 5. Docker Compose 분리 전략

### 파일 구조

```
docker-compose.yml                 # 메인 애플리케이션 (server + client)
docker-compose.monitoring.yml      # Production 모니터링
docker-compose.monitoring.dev.yml  # Development 모니터링
```

### 분리 이유

#### 1. 관심사 분리 (Separation of Concerns)
- 애플리케이션과 모니터링 인프라의 독립적 관리
- 모니터링만 재시작해도 서비스에 영향 없음

#### 2. 환경별 설정 차이

| 설정 | Production | Development |
|------|------------|-------------|
| 데이터 보존 기간 | 15일 | 7일 |
| 포트 바인딩 | `127.0.0.1:9090` (로컬만) | `9090` (외부 접근 가능) |
| Node Exporter | 포함 | 미포함 |
| 네트워크 | 자체 생성 | 외부 네트워크 참조 |

#### 3. 선택적 배포

```bash
# 애플리케이션만 배포
docker compose -f docker-compose.yml up -d

# 모니터링 추가 배포
docker compose -f docker-compose.monitoring.yml up -d
```

#### 4. CI/CD 파이프라인 최적화
- 코드 변경 시 애플리케이션만 재배포
- 모니터링 설정 변경 시 모니터링만 재배포

### Prometheus 설정 분리

```
monitoring/prometheus/
├── prometheus.yml      # Production: moyo-server, node-exporter, prometheus
└── prometheus.dev.yml  # Development: moyo-server-dev, prometheus
```

Production에서만 `node-exporter`를 통해 호스트 시스템 메트릭 수집.

**Scrape Interval 설정**: 실시간 WebSocket/WebRTC 특성상 `scrape_interval`은 10~15초 수준으로 설정합니다. 장기 보관용 remote storage를 도입할 경우에는 downsampling을 적용하는 방향을 고려합니다.

### Grafana Provisioning 분리

```
monitoring/grafana/
├── provisioning/           # Production
│   ├── datasources/
│   │   └── prometheus.yml  # moyo-prometheus:9090
│   └── dashboards/
│       └── dashboards.yml
├── provisioning-dev/       # Development
│   ├── datasources/
│   │   └── prometheus.yml  # moyo-prometheus-dev:9090
│   └── dashboards/
│       └── dashboards.yml
└── dashboards/
    └── moyo-overview.json  # 공통 대시보드
```

---

## 6. 메트릭 수집 흐름

### 6.1 실시간 이벤트 기반 수집

```typescript
// WebSocket 연결 시
metricsService.incrementWsConnections();
metricsService.userJoined(roomType);

// WebSocket 해제 시
metricsService.decrementWsConnections();
metricsService.userLeft(roomType);

// 방 이동 시
metricsService.userMoved(fromRoomType, toRoomType);
```

### 6.2 HTTP 요청 자동 측정

`HttpMetricsInterceptor`가 모든 HTTP 요청의 응답 시간을 자동으로 측정:

```typescript
// 요청 시작 시 타이머 시작
const startTime = performance.now();

// 응답 완료 후 메트릭 기록
this.metricsService.observeHttpDuration(method, route, status, durationSeconds);
```

### 6.3 주기적 보정 (Reconciliation)

`MetricsCollectorService`가 5분마다 실제 상태와 메트릭을 동기화:

```typescript
@Cron(CronExpression.EVERY_5_MINUTES)
reconcileMetrics() {
  // 실제 세션 수로 메트릭 보정
  const actualUserCount = this.userService.getSessionCount();
  this.metricsService.reconcileOnlineUsers(actualUserCount);
}
```

**보정이 필요한 이유**: 네트워크 문제로 연결 해제 이벤트가 누락될 수 있어, 주기적으로 실제 상태와 동기화.

---

## 7. 기대 효과 및 이점

### 7.1 운영 측면

- **실시간 서비스 상태 파악**: 동시 접속자, 방별 분포를 한눈에 확인
- **성능 병목 조기 발견**: HTTP 응답시간 p95/p99로 지연 구간 식별
- **용량 계획**: 피크 타임 패턴 분석으로 스케일링 계획 수립
- **장애 대응**: 임계값 기반 색상 표시로 이상 징후 빠른 인지

### 7.2 비즈니스 인사이트

- **사용자 행동 분석**: 방 이동 패턴 Top 10으로 인기 구역 파악
- **세션 지속 시간**: 사용자 체류 시간 분석
- **리소스 사용량**: S3 업로드 추이로 스토리지 비용 예측

### 7.3 개발 측면

- **배포 영향 분석**: 배포 전후 메트릭 비교
- **성능 최적화 검증**: 코드 변경이 응답 시간에 미치는 영향 측정
- **코드로 관리 가능**: 대시보드 JSON, Prometheus 설정 모두 Git 버전 관리

---

## 8. 향후 확장 계획

1. **Alert Manager 연동**: 임계값 초과 시 Slack/Discord 알림
2. **WebRTC 전용 메트릭 추가**: RTT, 패킷 손실률, 비트레이트
3. **로그 통합**: Loki + Grafana로 로그-메트릭 연계 분석
4. **장기 저장소**: VictoriaMetrics로 메트릭 장기 보관

---

## 9. 참고 자료

- [Prometheus 공식 문서](https://prometheus.io/docs/)
- [Grafana 공식 문서](https://grafana.com/docs/)
- [prom-client (Node.js)](https://github.com/siimon/prom-client)
- [@willsoto/nestjs-prometheus](https://github.com/willsoto/nestjs-prometheus)
