# Electrobun 종합 분석 리포트

> 분석일: 2026-02-27
> 대상 프로젝트: Tomato Mien (Electron 기반 데스크톱 알람 앱)

## 1. Electrobun이란?

Electron과 유사한 멀티 프로세스 구조이지만, 기반 기술이 근본적으로 다르다.

| 계층 | Electron | Electrobun |
|------|----------|------------|
| 메인 프로세스 런타임 | Node.js | **Bun** |
| 렌더러 엔진 | 번들된 Chromium | **시스템 웹뷰** (macOS: WebKit, Windows: WebView2, Linux: WebKitGTK) |
| 네이티브 레이어 | C++ (Chromium 내부) | **C++/Obj-C++/Zig** (FFI) |
| IPC | `ipcMain`/`ipcRenderer` (문자열 채널) | **Typed RPC** (스키마 기반, 타입 안전) |
| 선택적 렌더러 | - | **CEF** (Chromium, opt-in) |

핵심 차별점: **Chromium을 번들하지 않고** OS 내장 웹뷰를 사용하여 번들 크기를 대폭 줄인다.

### 언어 구성 (GitHub 기준)

| 언어 | 비율 |
|------|------|
| C++ | 37.3% |
| TypeScript | 36.9% |
| Objective-C++ | 13.4% |
| HTML | 4.5% |
| Zig | 4.0% |
| CSS | 3.1% |

## 2. 현재 상태

| 항목 | 내용 |
|------|------|
| 최신 버전 | v1.14.4 (2026-02-23) |
| v1.0 출시일 | 2026-02-06 |
| GitHub Stars | 7,254 |
| npm 주간 다운로드 | ~1,373 |
| 라이선스 | MIT |
| **핵심 기여자** | **1명** (YoavCodes, 1,663/1,683 커밋) |

v1.0 도달은 했지만 **초기 안정화 단계**이며, 사실상 **1인 개발 프로젝트**이다.

## 3. 플랫폼 지원

| 플랫폼 | 상태 |
|--------|------|
| macOS 14+ | 공식 지원 |
| Windows 11+ | 공식 지원 |
| Ubuntu 22.04+ | 공식 지원 |
| Windows ARM64 | 미지원 (요청됨) |
| 모바일 | 미지원 |

## 4. 주요 기능

### 윈도우 관리

- `BrowserWindow` 클래스로 네이티브 윈도우 생성
- 타이틀바 스타일: default, hidden, hiddenInset
- 투명 윈도우, 최소화/최대화/전체화면/항상 위 지원

### 웹뷰 (BrowserView)

- URL 로드 또는 인라인 HTML
- 프리로드 스크립트
- 렌더러 선택: `"native"` (시스템 웹뷰) 또는 `"cef"` (Chromium)
- 네비게이션 규칙으로 URL 필터링

### Typed RPC (IPC 대체)

- 스키마 기반 타입 안전 request/response 및 메시지 통신
- `rpc.request.myMethod(params)`, `rpc.send.myMessage(payload)` 형태
- 타임아웃, 와일드카드 리스너 지원
- 수동 직렬화 불필요

### 시스템 통합

- 시스템 트레이 (아이콘 + 메뉴)
- 애플리케이션 메뉴 / 컨텍스트 메뉴
- 전역 단축키
- 네이티브 알림 (title, body, subtitle, silent)
- 클립보드 (텍스트/이미지 읽기/쓰기)
- 파일 다이얼로그, 메시지 박스
- 화면/모니터 정보
- 세션 (쿠키/스토리지) 관리

### 자동 업데이트 (핵심 차별점)

- **bsdiff 바이너리 차분 업데이트**: 패치 크기 최소 **14KB**
- 패치 체이닝: 여러 버전을 순차 패치로 도달
- Zstandard 압축
- 채널 지원 (dev, canary, stable, beta)
- 실패 시 전체 번들 다운로드 폴백

### 빌드 시스템

- `bunx electrobun init`으로 스캐폴딩
- `bun dev`로 개발, `bun build`로 패키징
- 코드 서명/공증 내장

## 5. Electron 대비 장점

### 번들 크기 & 업데이트

| 항목 | Electron | Electrobun |
|------|----------|------------|
| 압축 설치파일 | ~80MB | **~14MB** |
| 설치 후 크기 | ~150MB+ | **~63MB** |
| 업데이트 크기 | 전체 바이너리 | **14KB~ (bsdiff 패치)** |

### 성능

| 항목 | Electron | Electrobun |
|------|----------|------------|
| 시작 시간 | 500ms~2s | **50ms 미만** |
| 유휴 CPU | 높음 (Chromium 오버헤드) | **5% 미만** |
| 메모리 사용량 | 높음 | 낮음 (시스템 웹뷰) |

### 개발자 경험

- **Typed RPC**: 스키마 기반 타입 안전 IPC (문자열 채널 대비 큰 개선)
- 빌드/서명/공증/업데이트 파이프라인 통합

## 6. Electron 대비 단점

### 크로스 플랫폼 렌더링 불일치

- macOS(WebKit), Windows(WebView2), Linux(WebKitGTK) — 플랫폼마다 렌더링 엔진이 다름
- CEF(Chromium) opt-in 시 일관성 확보 가능하지만 ~100MB 추가

### 생태계 미성숙

- npm 주간 다운로드 ~1,373 vs Electron ~3M+
- 서드파티 플러그인 없음
- 문서 불완전

### Bus Factor = 1

- 핵심 개발자 1명, 기업 후원 없음 (Electron은 Microsoft/GitHub 후원)

### API 갭 (Electron에 있지만 Electrobun에 없는 것들)

- `protocol` 핸들러 (커스텀 프로토콜)
- `powerMonitor` / `powerSaveBlocker`
- `desktopCapturer`, `safeStorage`, `nativeImage`
- `nativeTheme` (다크모드 감지)
- `webContents` 수준의 세밀한 제어
- DevTools 지원 제한 (시스템 웹뷰 사용 시)

### Bun 의존성

- Bun 자체가 Node.js 대비 성숙도가 낮음

## 7. Tomato Mien 마이그레이션 가능성 분석

### 변경 불필요한 부분 (React 렌더러 코드)

- React 컴포넌트, 훅, Jotai 스토어
- Zod 스키마, Dexie DB 레이어
- 유틸리티 함수 (평가 엔진, 팩토리 등)
- CSS/Tailwind/디자인 토큰

### 변경 필요한 부분

| 영역 | 현재 (Electron) | 마이그레이션 후 (Electrobun) | 난이도 |
|------|-----------------|------------------------------|--------|
| 메인 프로세스 | `electron/main.js` (Node.js ESM) | Bun TypeScript로 재작성 | 중 |
| 프리로드 | `electron/preload.js` (CJS) | Typed RPC 스키마로 대체 | 중 |
| IPC 4개 채널 | `ipcMain.handle`/`webContents.send` | `defineElectrobunRPC()` | 중 |
| 윈도우 관리 | Electron `BrowserWindow` | Electrobun `BrowserWindow` | 하 |
| 알림 | Electron IPC → Web API 폴백 체인 | 내장 `showNotification()` | 하 |
| 자동 업데이트 | `electron-updater` + GitHub Releases | 내장 `Updater` (bsdiff) | 중 |
| 빌드 | `electron-builder` | Electrobun CLI | 중 |
| `app://` 프로토콜 | 커스텀 프로토콜 (IndexedDB 제한 우회) | **대안 조사 필요** | 높음 |
| `autoplayPolicy` | `no-user-gesture-required` 설정 | **시스템 웹뷰에서 제어 불확실** | 높음 |

### 고위험 영역

1. **알람 사운드 재생**: 현재 `autoplayPolicy: "no-user-gesture-required"`로 사용자 제스처 없이 오디오를 재생하는데, 시스템 웹뷰에서 이 정책을 제어할 수 있는지 불확실
2. **Web Worker + Dexie liveQuery**: 시스템 웹뷰에서 IndexedDB + Web Worker + liveQuery 조합이 동일하게 동작하는지 검증 필요
3. **커스텀 프로토콜 (`app://`)**: 프로덕션에서 `file://`의 IndexedDB 제한을 우회하기 위해 사용 중인데, Electrobun에 동등한 메커니즘이 있는지 불확실
4. **크로스 플랫폼 렌더링**: WebKit(macOS) vs WebView2(Windows) 간 CSS/동작 차이 가능성

## 8. 결론 및 권고

### 현시점 마이그레이션: 비권장

| 이유 | 상세 |
|------|------|
| 성숙도 | v1.0 출시 3주, 프로덕션 검증 사례 극히 적음 |
| Bus factor | 1인 개발 프로젝트, 장기 유지보수 리스크 |
| 알람 앱 특수성 | `autoplayPolicy`, Web Worker, liveQuery 등 핵심 기능의 시스템 웹뷰 호환성 미검증 |
| API 갭 | `protocol` 핸들러, `nativeTheme` 등 현재 사용 중인 Electron API의 대안 부재 |
| ROI | 마이그레이션 비용 대비 현재 Electron 구현에 문제가 없음 |

### 주시할 가치는 있음

- **bsdiff 업데이트 시스템**: 14KB 수준의 패치 업데이트는 매우 혁신적
- **Typed RPC**: 타입 안전 IPC는 DX 측면에서 확실한 개선
- **번들 크기**: ~14MB 압축 설치파일은 사용자 경험에서 큰 장점

**12~18개월 후** 기여자 기반이 확대되고, 생태계가 성장하며, 시스템 웹뷰 관련 이슈들이 해결된다면 재검토할 만하다.

## 참고 자료

- [Electrobun GitHub](https://github.com/blackboardsh/electrobun)
- [Electrobun 문서](https://blackboard.sh/electrobun/docs/)
- [Electrobun npm](https://www.npmjs.com/package/electrobun)
- [Electrobun v1 출시 기사 (UBOS)](https://ubos.tech/news/electrobun-v1-launch-a-fast-tiny-cross%E2%80%91platform-desktop-app-framework-2/)
- [Hacker News 토론](https://news.ycombinator.com/item?id=47069650)
