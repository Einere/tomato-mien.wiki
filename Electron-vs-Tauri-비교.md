# Electron vs Tauri 비교

## 아키텍처 차이

```
Electron:  앱 = 내 코드 + Chromium(번들) + Node.js(번들)
Tauri:     앱 = 내 코드 + OS WebView(시스템 것 사용) + Rust 바이너리
```

| 항목 | Electron | Tauri |
|------|----------|-------|
| 백엔드 언어 | Node.js (JavaScript) | Rust |
| 렌더링 엔진 | Chromium (앱에 내장) | 시스템 WebView (OS 제공) |
| 프로세스 구조 | Main + Renderer + (Preload) | Rust Core + WebView |
| IPC 방식 | ipcMain / ipcRenderer | Tauri Commands (invoke) |

### 시스템 WebView 매핑

| OS | Tauri가 사용하는 WebView |
|----|--------------------------|
| macOS | WKWebView (WebKit/Safari) |
| Windows | WebView2 (Chromium/Edge) |
| Linux | WebKitGTK (WebKit) |

Electron은 Chromium을 번들하므로 모든 OS에서 동일한 엔진을 사용한다.

## 성능 비교

| 항목 | Electron | Tauri |
|------|----------|-------|
| 번들 크기 | ~150MB+ | ~2-10MB |
| 메모리 사용량 | 높음 (Chromium 프로세스) | 낮음 (시스템 WebView 공유) |
| 시작 속도 | 상대적으로 느림 | 빠름 |
| CPU 사용량 | 높음 | 낮음 |

## 개발 경험

| 항목 | Electron | Tauri |
|------|----------|-------|
| 프론트엔드 | 제한 없음 (React, Vue 등) | 제한 없음 (React, Vue 등) |
| 백엔드 로직 | JavaScript/TypeScript | Rust (필수) |
| npm 패키지 사용 | 프론트 + 백엔드 모두 가능 | 프론트엔드에서만 가능 |
| Node.js API | 직접 사용 가능 | 사용 불가 (Rust로 대체) |
| 학습 곡선 | 낮음 (JS만 알면 됨) | 중간~높음 (Rust 학습 필요) |
| 디버깅 | Chrome DevTools 완전 지원 | DevTools 지원되나 제한적일 수 있음 |
| Hot Reload | 지원 | 지원 |

## 생태계 & 성숙도

| 항목 | Electron | Tauri |
|------|----------|-------|
| 첫 릴리스 | 2013년 | 2022년 (v1) |
| 현재 버전 | v30+ | v2 |
| 커뮤니티 규모 | 매우 큼 | 빠르게 성장 중 |
| 플러그인/라이브러리 | 풍부 (electron-builder, electron-updater 등) | 성장 중 (tauri-plugin 생태계) |
| 대표 앱 | VS Code, Slack, Discord, Notion | 아직 대규모 레퍼런스 적음 |
| 문서화 | 매우 잘 되어 있음 | 잘 되어 있으나 상대적으로 적음 |
| Stack Overflow 답변 | 풍부 | 상대적으로 적음 |

## 크로스 플랫폼 지원

| 플랫폼 | Electron | Tauri |
|--------|----------|-------|
| Windows | O | O |
| macOS | O | O |
| Linux | O | O |
| iOS | X | O (v2부터) |
| Android | X | O (v2부터) |

Tauri v2는 모바일 지원이 추가되어 단일 코드베이스로 데스크톱 + 모바일을 모두 대응할 수 있다.

## 보안

| 항목 | Electron | Tauri |
|------|----------|-------|
| 기본 보안 모델 | contextIsolation, nodeIntegration 등 수동 설정 필요 | 기본적으로 격리됨 (allowlist 기반) |
| 파일 시스템 접근 | Node.js로 자유롭게 접근 | Rust 커맨드 + scope 기반 제한 |
| 공격 표면 | Chromium + Node.js (넓음) | 시스템 WebView + Rust (상대적으로 좁음) |
| 메모리 안전성 | JS 가비지 컬렉션 | Rust 소유권 시스템 (메모리 안전 보장) |

Tauri는 보안을 "기본값이 차단, 필요한 것만 허용"하는 allowlist 방식으로 설계했다.

## 장단점 요약

### Electron

**장점**
- JS/TS만으로 전체 앱 개발 가능 (학습 곡선 낮음)
- 모든 OS에서 동일한 렌더링 결과 보장 (Chromium 번들)
- 거대한 생태계와 풍부한 레퍼런스
- Node.js API 및 npm 패키지 전체 활용 가능
- 검증된 안정성 (VS Code, Slack 등 대규모 프로덕션 사례)

**단점**
- 번들 크기가 큼 (~150MB+)
- 메모리 사용량이 높음 (앱마다 Chromium 인스턴스)
- 모바일 미지원
- 보안 설정을 개발자가 직접 관리해야 함

### Tauri

**장점**
- 번들 크기가 매우 작음 (~2-10MB)
- 낮은 메모리 사용량
- Rust 기반으로 메모리 안전성 보장
- 보안 기본값이 강력 (allowlist 방식)
- v2부터 모바일(iOS/Android) 지원

**단점**
- Rust 학습이 필요 (백엔드 로직 작성 시)
- OS별 WebView 차이로 렌더링 불일치 가능성
- 상대적으로 작은 생태계와 레퍼런스
- Node.js API 직접 사용 불가
- 아직 대규모 프로덕션 검증 사례가 적음

## 선택 가이드

| 상황 | 추천 |
|------|------|
| 프론트엔드 개발자가 빠르게 데스크톱 앱을 만들고 싶다 | Electron |
| 번들 크기와 메모리 최적화가 중요하다 | Tauri |
| Node.js 패키지에 크게 의존하는 앱이다 | Electron |
| 데스크톱 + 모바일을 동시에 지원해야 한다 | Tauri |
| 대규모 팀에서 안정적인 기술이 필요하다 | Electron |
| Rust에 익숙하거나 학습 의향이 있다 | Tauri |
| 보안이 최우선 요구사항이다 | Tauri |
