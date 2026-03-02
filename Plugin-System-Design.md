# Plugin System Design

## 개요

Tomato Mien에 플러그인 아키텍처를 도입하여, 포모도로 타이머처럼 코어와 패러다임이 다른 기능을 독립적으로 추가할 수 있게 한다.

## 결정 사항

| 항목 | 결정 | 근거 |
|------|------|------|
| 배포 방식 | 빌트인 번들링 | npm workspace 패키지로 존재, 빌드 시 번들링. 설정에서 on/off |
| 플러그인 범위 | 전체 기능 단위 | 자체 뷰, 서비스, 스토어, Worker 보유 가능 |
| 아키텍처 패턴 | Plugin Interface + Central Registry | `activate(ctx) → contributions` 패턴. VS Code 확장과 유사 |
| 토글 반영 시점 | 앱 재시작 후 | 구현 단순, 상태 정리 걱정 없음 |

## 핵심 인터페이스

### TomatoPlugin (플러그인이 구현)

```typescript
interface TomatoPlugin {
  id: string;
  name: string;
  version: string;
  description?: string;
  activate(ctx: PluginContext): PluginContributions;
  deactivate?(): void;
}
```

### PluginContext (코어 → 플러그인 제공 API)

```typescript
interface PluginContext {
  notifications: {
    show(title: string, body: string): Promise<void>;
  };
  audio: {
    playAlarm(): Promise<void>;
  };
  db: {
    getTable<T>(name: string): Table<T>;
  };
  settings: {
    get<T>(key: string, defaultValue: T): T;
    set(key: string, value: unknown): void;
  };
}
```

### PluginContributions (플러그인 → 코어 등록)

```typescript
interface PluginContributions {
  views?: ViewContribution[];
  navItems?: NavItemContribution[];
}

interface ViewContribution {
  id: string;
  component: React.ComponentType;
}

interface NavItemContribution {
  viewId: string;
  label: string;
  icon: string;
  order?: number; // 기본: 50
}
```

## PluginManager

```typescript
class PluginManager {
  private plugins: Map<string, RegisteredPlugin>;

  registerAll(plugins: TomatoPlugin[]): void;
  activate(pluginId: string): void;
  deactivate(pluginId: string): void;
  getViews(): ViewContribution[];
  getNavItems(): NavItemContribution[];
  getPluginList(): PluginInfo[];
}
```

## 라이프사이클

```
앱 시작
  → HydrationGate (DB 마이그레이션)
  → PluginManager.registerAll(builtinPlugins)
  → 설정에서 enabled 플러그인 확인
  → enabled 플러그인의 activate(ctx) 호출
  → PluginContributions 수집
  → AppShell이 views/navItems를 동적 렌더링

설정에서 플러그인 off
  → 설정 저장 (enabledPlugins 업데이트)
  → "재시작 필요" 안내
  → 재시작 시 해당 플러그인 activate() 호출하지 않음
```

## 패키지 구조

```
packages/
├── plugin-core/                   # @tomato-mien/plugin-core
│   └── src/
│       ├── types.ts               # TomatoPlugin, PluginContext, PluginContributions
│       ├── PluginManager.ts
│       └── index.ts
├── plugin-pomodoro/               # @tomato-mien/plugin-pomodoro (예시)
│   └── src/
│       ├── index.ts               # pomodoroPlugin: TomatoPlugin
│       ├── PomodoroView.tsx
│       ├── pomodoroAtoms.ts
│       ├── PomodoroService.ts
│       ├── pomodoroSchema.ts
│       └── utils/
│           └── pomodoroTimer.ts
├── design-tokens/                 # 기존
├── ui/                            # 기존
├── view-transition/               # 기존
└── docs/                          # 기존
```

## 코어 변경 (1회성)

| 파일 | 변경 | 설명 |
|------|------|------|
| `src/store/atoms.ts` | `ViewState` 타입 확장 | 플러그인 뷰 ID를 수용하도록 string 확장 |
| `src/components/Layout/AppShell.tsx` | 뷰 렌더링 동적화 | if-else → PluginManager 기반 lookup |
| `src/components/Layout/BottomNav.tsx` | 탭 동적화 | 코어 탭 + 플러그인 탭 병합 |
| `src/App.tsx` 또는 `HydrationGate` | 초기화 | PluginManager.registerAll() 호출 |
| `src/components/Settings/SettingsView.tsx` | 플러그인 관리 UI | 플러그인 목록 + on/off 토글 |
| `src/db/TomatoMienDB.ts` | 플러그인 설정 저장 | enabledPlugins를 settings 또는 별도 테이블에 저장 |

## 코어가 유지하는 것 (플러그인화하지 않음)

- Dashboard, Editor, Settings 뷰
- 알람 규칙 시스템 (triggers/filters/ECA 패턴)
- Electron 메인 프로세스 메뉴
- 알림/사운드 인프라 (PluginContext로 노출만)

## 포모도로 플러그인 예시

```typescript
// packages/plugin-pomodoro/src/index.ts
export const pomodoroPlugin: TomatoPlugin = {
  id: "pomodoro",
  name: "Pomodoro Timer",
  version: "1.0.0",
  description: "25분 작업 → 5분 휴식 사이클",

  activate(ctx) {
    service = new PomodoroService(ctx.notifications, ctx.audio);
    return {
      views: [{ id: "pomodoro", component: PomodoroView }],
      navItems: [{ viewId: "pomodoro", label: "Pomodoro", icon: "timer", order: 30 }],
    };
  },

  deactivate() {
    service?.destroy();
    service = null;
  },
};
```

플러그인 내부는 자율적으로 구성:
- Jotai atom으로 세션 상태 관리
- PomodoroService에서 상태 머신(work→break→work) 구현
- 코어의 notifications/audio API 재사용

## 확장 가능성

`PluginContributions`에 optional 필드를 추가하여 비파괴적으로 확장 가능:

```typescript
interface PluginContributions {
  views?: ViewContribution[];
  navItems?: NavItemContribution[];
  // 향후 추가 가능:
  // menuItems?: MenuContribution[];
  // conditionTypes?: ConditionTypeContribution[];
  // settingsSections?: SettingsSectionContribution[];
}
```

기존 플러그인은 새 필드를 반환하지 않으므로 영향 없음.
