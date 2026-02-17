# Composite Pattern에서 ECA 패턴으로: 알람 조건 엔진 리팩토링

> 커밋: `a16b16e5` — `refactor: Composite Pattern에서 ECA 패턴으로 알람 조건 엔진 전환`

---

## 1. 변경 전 구조: Composite Pattern

기존에는 GoF의 **Composite Pattern**으로 알람 조건을 설계했다.

```
AlarmRule
  └── condition: TimeCondition | CompoundCondition
        ├── RangeCondition    — 시간 범위 (09:00~17:00)
        ├── IntervalCondition — 간격 (매 15분)
        ├── SpecificCondition — 특정 시각 (14:30)
        └── CompoundCondition — AND/OR 연산자로 재귀 중첩
              ├── operator: "AND" | "OR"
              └── conditions: (TimeCondition | CompoundCondition)[]
```

세 가지 조건 타입(range, interval, specific)이 모두 `TimeCondition`이라는 동일한 union 타입에 속했고, `CompoundCondition`의 `conditions` 배열에 자유롭게 섞어 넣을 수 있었다. 평가 엔진은 재귀적으로 트리를 순회하면서 AND면 `every()`, OR면 `some()`으로 결과를 합쳤다.

### 스키마 (변경 전)

```typescript
export const LogicalOperatorSchema = z.enum(["AND", "OR"]);

export interface CompoundCondition {
  operator: LogicalOperator;
  conditions: (TimeCondition | CompoundCondition)[];
}

export const CompoundConditionSchema: z.ZodType<CompoundCondition> = z.lazy(
  () =>
    z.object({
      operator: LogicalOperatorSchema,
      conditions: z.array(AnyConditionSchema).min(1),
    }),
);

export const AlarmRuleSchema = z.object({
  // ...
  condition: AnyConditionSchema, // ← 단일 condition 필드에 모든 조건이 혼재
});
```

### 평가 엔진 (변경 전)

```typescript
export function evaluateCondition(
  condition: TimeCondition | CompoundCondition,
  currentHour: number,
  currentMinute: number,
): boolean {
  if (isCompoundCondition(condition)) {
    return evaluateCompoundCondition(condition, currentHour, currentMinute);
  }
  switch (condition.type) {
    case "range": return evaluateRangeCondition(condition, ...);
    case "interval": return evaluateIntervalCondition(condition, ...);
    case "specific": return evaluateSpecificCondition(condition, ...);
  }
}

function evaluateCompoundCondition(condition, currentHour, currentMinute) {
  const results = condition.conditions.map(c =>
    evaluateCondition(c, currentHour, currentMinute)
  );
  return condition.operator === "AND"
    ? results.every(Boolean)
    : results.some(Boolean);
}
```

---

## 2. 발견된 버그: Range + OR = 매분 알람

### 증상

사용자가 "09:00~17:00 사이에 15분마다 알람"이라는 의도로 아래처럼 규칙을 만들면:

```
OR
  ├── Range: 09:00 ~ 17:00
  └── Interval: 매 15분
```

- **기대 동작**: 09:00~17:00에만, 15분 간격으로 알람
- **실제 동작**: 09:00~17:00 동안 **매분** 알람 발동

### 원인

OR의 `some()`은 하나라도 `true`이면 전체가 `true`인데, `RangeCondition`은 범위 내의 **모든 분**에 대해 `true`를 반환한다.

| 시각  | Range (09:00~17:00) | Interval (매 15분) | OR 결과                     |
| ----- | ------------------- | ------------------ | --------------------------- |
| 09:00 | `true`              | `true`             | `true`                      |
| 09:01 | `true`              | `false`            | **`true`** — Range가 true   |
| 09:02 | `true`              | `false`            | **`true`** — Range가 true   |
| 09:15 | `true`              | `true`             | `true`                      |

Interval의 결과와 무관하게 Range만으로 매분 알람이 울렸다.

### "AND로 바꾸면 되지 않나?"

AND를 쓰면 이 조합은 정상 동작한다.

| 시각  | Range (09:00~17:00) | Interval (매 15분) | AND 결과 |
| ----- | ------------------- | ------------------ | -------- |
| 09:00 | `true`              | `true`             | `true`   |
| 09:01 | `true`              | `false`            | `false`  |
| 09:15 | `true`              | `true`             | `true`   |

하지만 문제는 **사용자가 OR을 선택할 수 있다**는 것이다. UI에서 AND/OR 토글이 제공되므로, 사용자가 의도치 않게 잘못된 조합을 만들 수 있었다.

---

## 3. 근본 원인 분석: 의미론적 불일치

Composite Pattern의 근본적 문제는 **서로 다른 의미론(semantics)을 가진 조건을 동일한 boolean으로 취급**한다는 것이다.

| 조건 타입           | 실제 역할            | 의미                        |
| ------------------- | -------------------- | --------------------------- |
| `IntervalCondition` | **트리거** (Event)   | "이 시점에 알람을 발동하라" |
| `SpecificCondition` | **트리거** (Event)   | "이 시점에 알람을 발동하라" |
| `RangeCondition`    | **필터** (Condition) | "이 시간대에만 허용하라"    |

트리거는 "언제 발동할지"를 정의하고, 필터는 "언제 허용할지"를 정의한다. 이 두 가지는 본질적으로 다른 역할인데, Composite Pattern에서는 둘 다 `boolean`을 반환하는 노드로 취급되었다.

### 타입 시스템의 한계

기존 타입 시스템에서는 이 의미론적 차이를 표현할 방법이 없었다:

```typescript
// CompoundCondition.conditions에 Range와 Interval이 혼재
type AnyCondition = TimeCondition | CompoundCondition;
// TimeCondition = RangeCondition | IntervalCondition | SpecificCondition
// → 어떤 조건이 트리거이고 어떤 조건이 필터인지 타입으로 구분 불가
```

---

## 4. 해결: ECA(Event-Condition-Action) 패턴 도입

### ECA 패턴이란

ECA(Event-Condition-Action)는 이벤트 기반 시스템에서 널리 사용되는 패턴이다. Active Database, CEP(Complex Event Processing), IoT 규칙 엔진 등에서 업계 표준으로 사용된다.

```
Event:     "무엇이 트리거를 발동시키는가" (interval, specific time)
Condition: "트리거가 발동되었을 때, 실제로 실행해도 되는가" (time range)
Action:    "알람 발동" (notification + sound)
```

- **Event (트리거)**: OR 결합. 하나라도 발동하면 알람 후보.
- **Condition (필터)**: AND 결합. 모두 통과해야 알람 실행.
- **Action**: 트리거 발동 + 필터 통과 시 실행.

### 핵심 설계 변경

```
변경 전: rule.condition = CompoundCondition { operator: AND, conditions: [Range, Interval] }
변경 후: rule.triggers = [IntervalCondition]    ← OR 결합 (하나라도 발동하면 알람)
         rule.filters  = [RangeCondition]       ← AND 결합 (모두 통과해야 알람)
```

### 스키마 (변경 후)

```typescript
export const TriggerConditionSchema = z.union([
  IntervalConditionSchema,
  SpecificConditionSchema,
]);

export const FilterConditionSchema = RangeConditionSchema;

export const AlarmRuleSchema = z.object({
  // ...
  triggers: z.array(TriggerConditionSchema).min(1), // 최소 1개 필수
  filters: z.array(FilterConditionSchema).default([]), // 0개 허용
});
```

`RangeCondition`은 `TriggerConditionSchema`에 포함되지 않으므로 `triggers` 배열에 넣을 수 없고, `IntervalCondition`은 `FilterConditionSchema`에 포함되지 않으므로 `filters` 배열에 넣을 수 없다. **타입 시스템이 잘못된 조합을 컴파일 타임에 차단**한다.

### 평가 엔진 (변경 후)

재귀 순회 → 단순한 2단계 평가:

```typescript
export function evaluateRule(
  triggers: TriggerCondition[],
  filters: FilterCondition[],
  currentHour: number,
  currentMinute: number,
): boolean {
  const filtersPass = filters.every(f =>
    evaluateCondition(f, currentHour, currentMinute),
  );
  if (!filtersPass) return false;
  return triggers.some(t => evaluateCondition(t, currentHour, currentMinute));
}
```

`filters.every(pass) && triggers.some(pass)` — 필터를 모두 통과하고, 트리거 중 하나라도 매칭하면 알람 발동.

---

## 5. DB 마이그레이션

기존 Dexie에 저장된 레거시 데이터를 위해 `version(2)` 업그레이드 마이그레이션을 구현했다.

```typescript
function migrateConditionToECA(condition: LegacyCondition): {
  triggers: TriggerCondition[];
  filters: FilterCondition[];
} {
  const triggers: TriggerCondition[] = [];
  const filters: FilterCondition[] = [];

  function walk(cond: LegacyCondition) {
    if (cond.operator && Array.isArray(cond.conditions)) {
      for (const child of cond.conditions) {
        walk(child);  // 재귀 트리를 플랫하게 순회
      }
    } else if (cond.type === "range") {
      filters.push(cond);   // Range → filters
    } else if (cond.type === "interval" || cond.type === "specific") {
      triggers.push(cond);  // Interval, Specific → triggers
    }
  }

  walk(condition);

  // triggers가 비어 있으면 기본값 추가 (min(1) 제약)
  if (triggers.length === 0) {
    triggers.push({ type: "interval", intervalMinutes: 60 });
  }

  return { triggers, filters };
}
```

Dexie의 `version(2).upgrade()` 훅에서 기존 `condition` 트리를 순회하며 `type`에 따라 `triggers`/`filters`로 분류한 뒤, 레거시 `condition` 필드를 삭제한다.

---

## 6. UI 변경

재귀적 `ConditionGroup` 컴포넌트를 삭제하고, 플랫한 구조로 전환했다:

```
변경 전: LogicTree → ConditionGroup (재귀, AND/OR 토글 포함)
변경 후: LogicTree
           ├── FilterSection (FilterCondition[], AND 시맨틱)
           │     └── ConditionRow → TimeRangeInput
           └── TriggerSection (TriggerCondition[], OR 시맨틱)
                 └── ConditionRow → IntervalInput | SpecificTimeInput
```

- AND/OR 연산자 토글 제거 — 결합 방식이 구조에 내재
- `TriggerSection`에서는 Interval/Specific만 추가 가능
- `FilterSection`에서는 Range만 추가 가능
- 사용자가 역할이 다른 조건을 잘못 조합할 수 없음

---

## 7. 삭제된 코드

| 파일/심볼                         | 이유                                           |
| --------------------------------- | ---------------------------------------------- |
| `CompoundConditionSchema`         | 재귀 복합 조건 불필요                          |
| `AnyConditionSchema`              | union 타입 불필요                              |
| `LogicalOperatorSchema`           | AND/OR 연산자 선택 불필요                      |
| `typeGuards.ts`                   | `isCompoundCondition` 등 타입 가드 불필요      |
| `ConditionGroup.tsx`              | 재귀 UI 컴포넌트 불필요                        |
| `createDefaultCompound()`         | CompoundCondition 팩토리 불필요                |
| `hasTriggerCondition()`           | 재귀 탐색 유틸 불필요                          |
| `evaluateCompoundCondition()`     | 재귀 평가 함수 불필요                          |

---

## 8. 변경 효과 요약

| 항목          | 변경 전 (Composite)                  | 변경 후 (ECA)                         |
| ------------- | ------------------------------------ | ------------------------------------- |
| 조건 구조     | 단일 `condition` 트리 (재귀)         | `triggers[]` + `filters[]` (플랫)     |
| 역할 구분     | 없음 (전부 boolean 노드)             | 타입 시스템으로 강제                  |
| 연산자        | 사용자가 AND/OR 선택                 | 고정 (triggers=OR, filters=AND)       |
| 버그 가능성   | Range를 OR에 넣으면 매분 알람        | **컴파일 타임에 차단**                |
| 평가 복잡도   | 재귀 순회 + typeGuards               | 2줄 (`every` + `some`)               |
| UI 복잡도     | 재귀 ConditionGroup + AND/OR 토글    | 플랫 TriggerSection + FilterSection   |
| 스키마 복잡도 | `z.lazy()` 재귀 + 수동 타입 선언     | 단순 `z.union()` + `z.array()`        |

### 핵심 교훈

동일한 인터페이스(`boolean`을 반환하는 조건)를 가졌더라도, **의미론이 다른 것들을 같은 컬렉션에 넣으면 안 된다.** 타입 시스템으로 역할을 분리하면 잘못된 조합 자체가 불가능해진다.
