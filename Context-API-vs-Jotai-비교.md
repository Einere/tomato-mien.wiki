# Context API vs Jotai 비교

## 배경

이 프로젝트에서 Context API + `useReducer` 기반 상태 관리를 Jotai로 교체했다. 교체 원인은 dispatch 함수의 참조 불안정으로 인한 무한 리렌더링 문제였다. 관련 커밋: `28810810`, `6da662f6`.

## 핵심 비교

| 항목 | Context API + useReducer | Jotai |
|------|--------------------------|-------|
| 상태 정의 | `createContext` + `useReducer` | `atom()` / `atomWithStorage()` |
| 상태 변경 | `dispatch({ type, payload })` | `set(atom, value)` 또는 write-only atom |
| 파생 상태 | `useMemo` 또는 selector 패턴 직접 구현 | read-only atom (`atom((get) => ...)`) |
| 영속화 | 직접 구현 (localStorage, IndexedDB 등) | `atomWithStorage` 또는 커스텀 스토리지 어댑터 |
| Provider | 필수 (`Context.Provider`) | 선택적 (`Provider` 없이도 동작) |
| DevTools | React DevTools에서 Context 값 확인 | jotai-devtools 별도 설치 |

## 렌더링 최적화

| 항목 | Context API | Jotai |
|------|-------------|-------|
| 구독 범위 | Context value가 변경되면 **모든 Consumer** 리렌더링 | 해당 atom을 구독한 컴포넌트**만** 리렌더링 |
| 읽기/쓰기 분리 | 상태/디스패치 Context 분리 필요 | `useAtomValue` (읽기) / `useSetAtom` (쓰기) 기본 제공 |
| 쓰기 전용 구독 | 분리해도 Provider 리렌더링 시 value 재생성 위험 | `useSetAtom`은 상태 변경 시 리렌더링 안 됨 |
| 선택적 구독 | 불가능 (Context 단위로 전체 구독) | atom 단위로 세밀한 구독 가능 |

## 함수 참조 안정성

| 항목 | Context API | Jotai |
|------|-------------|-------|
| dispatch 함수 | `useReducer`의 dispatch는 stable | - |
| Provider value | `value={{ dispatch }}`로 래핑하면 매 렌더마다 새 객체 생성 | Provider value 문제 없음 |
| 액션 함수 래핑 | `useCallback` 또는 `useMemo`로 직접 메모이제이션 필요 | `useSetAtom`이 stable reference 반환 |
| useEffect 의존성 | 액션 함수 메모이제이션 누락 시 무한 루프 위험 | write-only atom의 setter는 안정적이므로 안전 |

### 무한 리렌더링 발생 조건 (Context API)

```
상태 변경
  → Provider 리렌더링
  → value={{ dispatch }} 새 객체 생성
  → Consumer 리렌더링
  → useXxxActions() 새 함수 참조 반환
  → useEffect 의존성 변경 → effect 재실행
  → dispatch → 상태 변경 → ∞
```

이 문제를 Context API에서 해결하려면 두 가지가 **모두** 필요하다:

1. Provider value에 dispatch를 직접 전달 (래핑 객체 제거)
2. 액션 함수를 `useMemo`로 메모이제이션

Jotai는 `useSetAtom`이 이 두 가지를 내부적으로 처리한다.

## 액션 패턴

| 항목 | Context API | Jotai |
|------|-------------|-------|
| 액션 정의 | reducer의 switch-case에 집중 | 개별 write-only atom으로 분리 |
| 다중 상태 변경 | 하나의 reducer에서 처리하거나 여러 dispatch 호출 | `get`/`set`으로 여러 atom을 한 번에 조작 |
| 액션 단위 | action type 문자열 기반 | atom 단위 (import해서 사용) |
| 타입 안전성 | action union 타입 + payload 타입 정의 필요 | atom 정의 시 타입 추론 자동 |

### Context API (reducer 패턴)

```typescript
// 모든 액션이 하나의 reducer에 집중
function alarmReducer(state, action) {
  switch (action.type) {
    case 'ADD_RULE': { /* ... */ }
    case 'DELETE_RULE': { /* ... */ }
    case 'TOGGLE_RULE': { /* ... */ }
    // ...
  }
}
```

### Jotai (write-only atom 패턴)

```typescript
// 각 액션이 독립적인 atom으로 분리
const addRuleAtom = atom(null, (get, set) => {
  set(rulesAtom, [...get(rulesAtom), newRule]);
  set(viewAtom, { view: 'editor', ruleId: newRule.id });
});

const deleteRuleAtom = atom(null, (get, set, ruleId: string) => {
  set(rulesAtom, get(rulesAtom).filter((r) => r.id !== ruleId));
  set(viewAtom, 'dashboard');
});
```

## 테스트

| 항목 | Context API | Jotai |
|------|-------------|-------|
| 상태 격리 | 테스트마다 Provider로 감싸야 함 | `createStore()`로 격리된 인스턴스 생성 |
| 상태 직접 조작 | Provider 내부에서만 접근 가능 | `store.get()` / `store.set()`으로 직접 읽기/쓰기 |
| 렌더링 불필요 | reducer를 직접 테스트 가능하나 Provider 통합 테스트는 렌더링 필요 | 컴포넌트 렌더링 없이 atom 로직 테스트 가능 |

## 보일러플레이트

| 항목 | Context API | Jotai |
|------|-------------|-------|
| 상태 하나 추가 | Context 정의 + Provider 수정 + reducer case 추가 + action type 추가 + 훅 수정 | `atom()` 한 줄 |
| 파생 상태 추가 | `useMemo` + 커스텀 훅 | read-only `atom()` 한 줄 |
| 액션 추가 | action type 추가 + reducer case 추가 + 훅에 함수 추가 | write-only `atom()` 정의 |
| Context 분리 | 상태/디스패치 Context 각각 생성 + Provider 중첩 + 훅 각각 작성 | 불필요 (atom 단위로 자동 분리) |

## 장단점 요약

### Context API + useReducer

**장점**
- React 내장 API (추가 의존성 없음)
- `useReducer`의 dispatch는 기본적으로 stable reference
- Redux와 유사한 패턴으로 익숙한 개발자가 많음
- 단순한 앱에서는 충분히 사용 가능

**단점**
- Provider value 래핑 시 참조 불안정 위험
- 액션 함수 메모이제이션을 개발자가 직접 관리
- Context 단위의 거친 구독 (세밀한 리렌더링 제어 불가)
- 상태/디스패치 분리 시 보일러플레이트 증가
- 파생 상태, 영속화 등 직접 구현 필요

### Jotai

**장점**
- atom 단위의 세밀한 구독으로 불필요한 리렌더링 방지
- `useSetAtom`이 stable reference를 보장하여 무한 루프 위험 없음
- 읽기/쓰기 분리가 기본 제공
- 적은 보일러플레이트
- `atomWithStorage`로 영속화 간편
- Provider 없이도 동작 가능

**단점**
- 외부 의존성 추가 필요
- atom이 많아지면 의존 관계 파악이 어려울 수 있음
- React 생태계 외부 도구와의 통합이 제한적일 수 있음
- 디버깅 시 별도 DevTools 필요

## 선택 가이드

| 상황 | 추천 |
|------|------|
| 소규모 앱, 상태가 단순하고 적음 | Context API |
| 여러 컴포넌트가 세밀하게 상태를 구독해야 함 | Jotai |
| useEffect 의존성에 액션 함수를 넣어야 함 | Jotai |
| 파생 상태가 많고 복잡함 | Jotai |
| 외부 의존성을 최소화하고 싶음 | Context API |
| 영속화(localStorage, IndexedDB 등)가 필요함 | Jotai |
| 상태 변경 시 여러 상태를 동시에 조작해야 함 | Jotai |
