> HFSM.TS L0–L2 完整API与运行器参考：defineActor、Actor原语句柄、静态图提取（hfsm-graph/0）、createRunner与trace/0导出，由@hfsm/core源码自动提取
<!-- 本文件由 hfsm.ts/scripts/gen-docs.ts 自动生成，请勿手改 -->

# API与运行参考

> [HelloWorld](/ai-study/hfsm/) · [进阶教程](/ai-study/hfsm/tutorial) · [在线IDE](/ai-study/hfsm/playground) · [语法手册](/ai-study/hfsm/spec) · API与运行参考（当前）

本页由`hfsm.ts/scripts/gen-docs.ts`直接从`@hfsm/core`源码提取签名与TSDoc生成，汇总L0–L2角色接口定义、字段/动作构造器、静态图提取（`hfsm-graph/0`）、5阶段单帧运行器`createRunner`与`trace/0`战报导出。日常写AI查阅速查表与执行时序请看[语法手册](/ai-study/hfsm/spec)，逐点手把手学习请看[进阶教程](/ai-study/hfsm/tutorial)，完整实现约束见[HFSM.TS实现规则](/ai-study/specs/hfsm)。

## 角色接口与字段/动作构造器

### `defineActor`

声明角色与宿主之间的接口（`inputs` / `blackboard` / `events` / `tags` / `actions` / `timeUnit`），
直接返回绑定当前角色类型的全套原语与点号补全句柄 `{ state, act, event, tag, when, after, pick, set, wait }`。

```ts
function defineActor<
  const I extends InputMapInput = Record<never, never>,
  const B extends BlackboardMapInput = Record<never, never>,
  const E extends readonly string[] = readonly [],
  const T extends readonly string[] = readonly [],
  const A extends ActMapInput = ActMapInput,
>(
  def: ActorDefInput<I, B, E, T, A>,
): Actor<WidenFieldMap<I>, WidenFieldMap<B>, E[number], T[number], A>;
```

### `enumOf`

声明枚举字段（`inputs`、`blackboard` 与动作参数通用），列表首项同时作为默认值。

```ts
function enumOf<const T extends readonly [string, ...string[]]>(
  values: T,
): EnumDef<T[number]>;
```

### `timer`

声明黑板自动倒计时字段（仅用于 `blackboard`），每帧在「做」阶段自动减 `dt` 并钳制到 `>= 0`。

```ts
function timer(initial = 0): TimerDef;
```

### `clip`

声明单次动作：
- `clip(时长, 参数?)`（时长 `> 0`）：按名义时长在沙盒默认宿主中判定完成；
- `clip(0, 参数?)`：0帧瞬发动作，只调用一次 `host.start`，不停留、不失败，禁止配 `for`，允许放入 `leave`。

```ts
function clip<const D extends number>(duration: D): ClipDef<D, Record<never, never>>;

function clip<const D extends number, const P extends InputMapInput>(
  duration: D,
  params: P,
): ClipDef<D, P>;
```

### `loop`

声明持续循环动作（一直执行直到被 `watch` 打断或 `for` 到时；参数均带默认值）。

```ts
function loop(): LoopDef<Record<never, never>>;

function loop<const P extends InputMapInput>(params: P): LoopDef<P>;
```

## 角色句柄与解构原语（Actor）

### `Actor`

`defineActor(...)` 返回的绑定角色句柄：直接解构 `{ state, act, event, tag, when, after, pick, set, wait }`。

#### `def`

```ts
readonly def: NormalizedActor;
```

#### `Inputs`

仅用于 `typeof 角色.Inputs` 提取外部输入类型，运行时为 undefined。

```ts
readonly Inputs: Readonly<Inputs>;
```

#### `Blackboard`

仅用于 `typeof 角色.Blackboard` 提取黑板类型，运行时为 undefined。

```ts
readonly Blackboard: Readonly<Blackboard>;
```

#### `Self`

仅用于 `typeof 角色.Self` 提取第3参 `self` 类型，运行时为 undefined。

```ts
readonly Self: SelfContext<TagName>;
```

#### `act`

动作句柄映射：敲 `act.` 补全全部已声明动作；直接写 `act.横斩` 或调用 `act.横斩({ args?, for?, if? })`。

```ts
readonly act: ActHandleMap<Inputs, Blackboard, TagName, Acts>;
```

#### `event`

事件句柄映射：敲 `event.` 补全全部已声明脉冲事件；调用 `event.受击(to.硬直, { if? })`。

```ts
readonly event: EventHandleMap<Inputs, Blackboard, TagName, EvName>;
```

#### `tag`

标签句柄映射：敲 `tag.` 补全全部已声明状态标签。

```ts
readonly tag: TagHandleMap<TagName>;
```

#### `state`

声明同层状态集合（默认进入第一个键）；需要跳转的状态写成 `(to) => ({ ... })` 获得同层兄弟补全。

```ts
state<K extends string | number>(
  states: {
    readonly [P in K]: P extends number | `${number}`
      ? ['状态名不能是整数样式', P]
      : StateEntry<
          Inputs,
          Blackboard,
          TagName,
          EvName,
          Extract<keyof Acts, string>,
          NoInfer<Extract<K, string>>
        >;
  },
): StateMachine<Inputs, Blackboard, EvName, Extract<keyof Acts, string>, TagName>;
```

#### `when`

声明条件转移规则：放在 `watch` 中每帧检查并打断，放在 `finish` 中做完时按序检查一次。

```ts
when<T extends string>(
  cond: CondFn<Inputs, Blackboard, TagName>,
  target: TransitionTarget<Inputs, Blackboard, TagName, T>,
): WhenRule<Inputs, Blackboard, TagName, T>;
```

#### `after`

声明停留时长打断规则（仅允许用于 `watch`）：在本状态停留满指定时长且可选 `if` 为真时切往目标。

```ts
after<T extends string>(
  duration: number | NumberFn<Inputs, Blackboard, TagName>,
  target: TransitionTarget<Inputs, Blackboard, TagName, T>,
  opts?: { readonly if?: CondFn<Inputs, Blackboard, TagName> },
): AfterRule<Inputs, Blackboard, TagName, T>;
```

#### `pick`

声明权重抽选跳转目标：可用于 `finish`、`when`、`event.` 与 `after`，权重支持常量或动态 lambda。

```ts
pick<T extends string>(
  entries: readonly PickEntry<Inputs, Blackboard, TagName, T>[],
): PickTarget<Inputs, Blackboard, TagName, T>;
```

#### `set`

在 `do` 或 `leave` 中以0帧写入 `blackboard` 字段（传常量对象或 lambda，严禁写入未知字段）。

```ts
set<R extends Record<string, unknown>>(
  fn: (
    i: Readonly<Inputs>,
    b: Readonly<Blackboard>,
    self: SelfContext<TagName>,
  ) => R & Partial<Blackboard> & NoExtraKeys<R, Blackboard>,
  opts?: { readonly if?: CondFn<Inputs, Blackboard, TagName> },
): SetStep<Inputs, Blackboard, TagName>;
set(
  patch: Partial<Blackboard> & { readonly call?: never },
  opts?: { readonly if?: CondFn<Inputs, Blackboard, TagName> },
): SetStep<Inputs, Blackboard, TagName>;
```

#### `wait`

在 `do` 中原地等待指定时长（常量或 lambda，求值 `<= 0` 时0帧跳过），期间 `watch` 照常生效。

```ts
wait(
  duration: number | NumberFn<Inputs, Blackboard, TagName>,
  opts?: { readonly if?: CondFn<Inputs, Blackboard, TagName> },
): WaitStep<Inputs, Blackboard, TagName>;
```

## 核心结构类型

### `ActorDefInput`

传给 `defineActor(...)` 的角色接口配置，声明外部输入、内部黑板、脉冲事件、状态标签、动作与时间单位。

```ts
interface ActorDefInput<I extends InputMapInput = Record<never, never>, B extends BlackboardMapInput = Record<never, never>, E extends readonly string[] = readonly [], T extends readonly string[] = readonly [], A extends ActMapInput = ActMapInput> {
    readonly inputs?: I;
    readonly blackboard?: B;
    readonly events?: E;
    readonly tags?: T;
    readonly actions: A;
    readonly timeUnit?: TimeUnit;
}
```

### `StateMachine`

`state({ ... })` 返回的状态机对象树，既可作为根AI运行，也可直接挂进父状态的 `states` 字段。

```ts
interface StateMachine<Inputs = Record<string, unknown>, Blackboard = Record<string, unknown>, EvName extends string = string, ActName extends string = string, TagName extends string = string> {
    readonly kind: 'hfsm-machine';
    readonly actor: NormalizedActor;
    readonly states: Readonly<Record<string, StateNodeDef<Inputs, Blackboard, TagName, EvName, ActName, string>>>;
    readonly __types?: {
        readonly inputs: Inputs;
        readonly blackboard: Blackboard;
        readonly events: EvName;
        readonly actions: ActName;
        readonly tags: TagName;
    };
}
```

### `ActDef`

动作定义联合类型：由 `clip(时长, 参数?)`（`clip(0)` 为0帧瞬发）或 `loop(参数?)` 创建。

```ts
type ActDef = ClipDef<number, InputMapInput> | LoopDef<InputMapInput>;
```

### `ActHandle`

单个动作句柄：可直接作为无参 `do` 步骤（`do: act.横斩`），也可调用传入 `{ args?, for?, if? }`。

```ts
type ActHandle<I, B, TagName extends string, ActName extends string, A extends ActDef> = ActStep<I, B, TagName, ActName, IsInstantAct<A>> & {
    <ArgsPatch extends Record<string, unknown> = Record<never, never>>(opts?: ActOptions<I, B, TagName, A, ArgsPatch>): ActStep<I, B, TagName, ActName, IsInstantAct<A>>;
};
```

### `DoStep`

`do` 步骤联合类型：动作步（`act.`）、原地等待（`wait`）与黑板写入（`set`）。

```ts
type DoStep<I = unknown, B = unknown, TagName extends string = string, ActName extends string = string> = ActStep<I, B, TagName, ActName, boolean> | WaitStep<I, B, TagName> | SetStep<I, B, TagName>;
```

### `LeaveStep`

`leave` 步骤联合类型：仅允许0帧步骤（`set` 与 `clip(0)` 瞬发动作）。

```ts
type LeaveStep<I = unknown, B = unknown, TagName extends string = string, ActName extends string = string> = SetStep<I, B, TagName> | ActStep<I, B, TagName, ActName, true>;
```

### `WatchRule`

`watch` 打断规则联合类型：条件 `when`、脉冲事件 `event.` 与停留超时 `after`。

```ts
type WatchRule<I = unknown, B = unknown, TagName extends string = string, EvName extends string = string, T extends string = string> = WhenRule<I, B, TagName, T> | EventRule<I, B, TagName, EvName, T> | AfterRule<I, B, TagName, T>;
```

### `FinishInput`

`finish` 配置：单个同层目标（`to.xxx` 或 `pick(...)`），或由 `when(...)` 与末尾兜底组成的列表。

```ts
type FinishInput<I = unknown, B = unknown, TagName extends string = string, T extends string = string> = TransitionTarget<I, B, TagName, T> | readonly FinishItem<I, B, TagName, T>[];
```

### `PickTarget`

权重抽选跳转目标：由 `pick([[to.A, 70], [to.B, 30, { if? }]])` 创建，可用于 `finish`、`when`、`event.` 与 `after`。

```ts
interface PickTarget<I = unknown, B = unknown, TagName extends string = string, T extends string = string> {
    readonly kind: 'pick';
    readonly entries: readonly PickEntry<I, B, TagName, T>[];
}
```

### `SelfContext`

lambda 第3参 `self`：当前激活状态的只读运行时信息（激活链标签并集与本状态停留时长）。

```ts
interface SelfContext<TagName extends string = string> {
    readonly tags: Readonly<Record<TagName, boolean>>;
    readonly elapsed: number;
}
```

### `TimeUnit`

时间单位：默认按秒（`'second'`）；帧制游戏复刻可声明为帧（`'frame'`）并每帧传正整数 `dt`。

```ts
type TimeUnit = 'second' | 'frame';
```

## 图提取与静态校验

### `extractGraph`

提取静态状态图（`hfsm-graph/0`，纯JSON可序列化）并执行全部构建期静态校验。

```ts
function extractGraph<
  Inputs,
  Blackboard,
  EvName extends string,
  ActName extends string,
  TagName extends string,
>(machine: StateMachine<Inputs, Blackboard, EvName, ActName, TagName>): ExtractGraphResult;
```

### `validateMachine`

仅执行构建期校验并返回全部诊断结果。

```ts
function validateMachine<
  Inputs,
  Blackboard,
  EvName extends string,
  ActName extends string,
  TagName extends string,
>(machine: StateMachine<Inputs, Blackboard, EvName, ActName, TagName>): readonly Diagnostic[];
```

### `formatLambda`

将 TS lambda 格式化为图视图标签：
- 具名函数（如 `const 近身 = (i) => ...`）以函数名作 `text`，悬停展示完整 `source`。
- 匿名箭头函数以箭头右侧表达式作 `text`。

```ts
function formatLambda(fn: (...args: never[]) => unknown, ignoredName?: string): LambdaLabel;
```

## 单帧运行器与沙盒宿主

### `createRunner`

创建 L0–L2 HFSM.TS 运行器：直接解释对象树，严格按 5 阶段单帧心跳推进。

```ts
function createRunner<
  Inputs,
  Blackboard,
  EvName extends string,
  ActName extends string,
  TagName extends string,
>(
  machine: StateMachine<Inputs, Blackboard, EvName, ActName, TagName>,
  options: RunnerOptions = {},
): Runner<Inputs, Blackboard, EvName, TagName>;
```

### `createDefaultSandboxHost`

网页沙盒默认宿主：`clip(>0)` 按契约名义时长判定完成，`clip(0)` 只调用一次 `start`，`loop` 持续运行直到 `stop`。

```ts
function createDefaultSandboxHost(actor: NormalizedActor): Host;
```

## 静态图与诊断类型（hfsm-graph/0）

### `StateGraph`

`hfsm-graph/0` 纯 JSON 静态状态图，由 `extractGraph` 直接从对象树提取，供文档站可视化渲染。

```ts
interface StateGraph {
    readonly schema: 'hfsm-graph/0';
    readonly actor: GraphActorSummary;
    readonly rootId: string;
    readonly nodes: readonly GraphNode[];
    readonly edges: readonly GraphEdge[];
}
```

### `ExtractGraphResult`

`extractGraph` 返回值：包含提取出的静态图及全部错误/告警诊断。

```ts
interface ExtractGraphResult {
    readonly graph: StateGraph;
    readonly diagnostics: readonly Diagnostic[];
    readonly errors: readonly Diagnostic[];
    readonly warnings: readonly Diagnostic[];
    readonly ok: boolean;
}
```

### `GraphNode`

静态图中的一个状态节点（`root`、`composite` 或 `leaf`）。

```ts
interface GraphNode {
    readonly id: string;
    readonly name: string;
    readonly path: readonly string[];
    readonly parentId: string | null;
    readonly kind: 'root' | 'composite' | 'leaf';
    readonly isDefaultEntry: boolean;
    readonly children: readonly string[];
    readonly steps?: readonly GraphStep[];
    readonly tags?: readonly string[];
    readonly leaveSteps?: readonly GraphStep[];
    readonly reachable: boolean;
}
```

### `GraphEdge`

静态图中的一条同层状态转移边。

```ts
interface GraphEdge {
    readonly id: string;
    readonly source: string;
    readonly target: string;
    readonly kind: GraphEdgeKind;
    readonly order: number;
    readonly event?: string;
    readonly after?: number | LambdaLabel;
    readonly cond?: LambdaLabel;
    readonly pickGroupId?: string;
    readonly pickIndex?: number;
    readonly weight?: number | LambdaLabel;
    readonly pickCond?: LambdaLabel;
    readonly selfLoop: boolean;
}
```

### `GraphStep`

静态图中叶子节点或 `leave` 的一条步骤描述（纯 JSON 可序列化）。

```ts
type GraphStep = {
    readonly kind: 'act';
    readonly act: string;
    readonly actKind: ActKind | 'unknown';
    readonly instant?: boolean;
    readonly args?: Record<string, unknown> | LambdaLabel;
    readonly for?: number | LambdaLabel;
    readonly if?: LambdaLabel;
} | {
    readonly kind: 'wait';
    readonly duration: number | LambdaLabel;
    readonly if?: LambdaLabel;
} | {
    readonly kind: 'set';
    readonly patch: Record<string, unknown> | LambdaLabel;
    readonly if?: LambdaLabel;
};
```

### `LambdaLabel`

由 `formatLambda` 提取的 lambda 展示标签，供图视图边标签、步骤标签与检视面板使用。

```ts
interface LambdaLabel {
    readonly name?: string;
    readonly text: string;
    readonly source: string;
}
```

### `GraphActorSummary`

静态图中附带的角色接口摘要，记录 `inputs`、`blackboard`、`events`、`tags` 与 `actions` 的默认值和类型。

```ts
interface GraphActorSummary {
    readonly timeUnit: TimeUnit;
    readonly inputs: Readonly<Record<string, GraphFieldSummary>>;
    readonly blackboard: Readonly<Record<string, GraphFieldSummary>>;
    readonly events: readonly string[];
    readonly tags: readonly string[];
    readonly actions: Readonly<Record<string, {
        readonly kind: ActKind;
        readonly duration?: number;
        readonly instant?: boolean;
        readonly params: Readonly<Record<string, number | boolean | string>>;
        readonly paramDefs?: Readonly<Record<string, GraphFieldSummary>>;
    }>>;
}
```

### `GraphFieldSummary`

```ts
interface GraphFieldSummary {
    readonly kind: 'number' | 'boolean' | 'enum' | 'timer';
    readonly default: number | boolean | string;
    readonly values?: readonly string[];
}
```

### `Diagnostic`

构建期静态校验产生的单条诊断信息（`error` 阻止创建运行器，`warning` 允许继续运行）。

```ts
interface Diagnostic {
    readonly severity: DiagnosticSeverity;
    readonly code: string;
    readonly path: string;
    readonly message: string;
}
```

## 运行时与观察接口类型

### `Host`

宿主执行接口：由外部引擎或沙盒默认宿主实现，负责动作启停与每帧推进。

```ts
interface Host {
    start(act: string, args: Record<string, unknown>): void;
    tick(act: string, dt: number): ActionStatus;
    stop(act: string): void;
}
```

### `Runner`

HFSM.TS 运行器实例：维护当前激活链、`inputs` / `blackboard` / `tags` 状态与历史记录，支持 `emit` / `tick` / `toTraceJsonl`。

```ts
interface Runner<Inputs = Record<string, unknown>, Blackboard = Record<string, unknown>, EvName extends string = string, TagName extends string = string> {
    readonly frame: number;
    readonly time: number;
    readonly path: readonly string[];
    readonly inputs: Readonly<Inputs>;
    readonly blackboard: Readonly<Blackboard>;
    readonly tags: readonly TagName[];
    readonly ended: boolean;
    readonly activeAction: string | null;
    readonly stepTiming: ActiveStepTiming | null;
    readonly stateTimings: readonly ActiveStateTiming[];
    readonly lastTick: TickReport | null;
    readonly history: readonly TickReport[];
    emit(event: EvName): void;
    setBlackboard(patch: Partial<Blackboard>): void;
    tick(dt: number, input?: TickInput<Inputs, EvName>): TickReport;
    toTraceJsonl(opts?: TraceExportOptions): string;
}
```

### `RunnerOptions`

`createRunner` 的可选配置：自定义宿主、观察者、随机种子、单帧转移上限与历史记录开关。

```ts
interface RunnerOptions {
    readonly host?: Host;
    readonly observer?: RunnerObserver;
    readonly seed?: number;
    readonly maxTransitionsPerTick?: number;
    readonly recordHistory?: boolean;
}
```

### `RunnerObserver`

运行器观察者回调集合，用于在每帧转移、步骤执行、权重抽选、动作事件或求值发生时实时订阅。

```ts
interface RunnerObserver {
    onTransition?(event: TransitionEvent): void;
    onDecision?(event: DecisionEvent): void;
    onAction?(event: ActionEvent): void;
    onStep?(event: StepEvent): void;
    onEval?(record: EvalRecord): void;
    onTick?(report: TickReport): void;
}
```

### `TickInput`

单帧 `tick(dt, input)` 的可选输入：仅传本帧变化的 `inputs` 字段及当帧到达的脉冲 `events`。

```ts
interface TickInput<Inputs = Record<string, unknown>, EvName extends string = string> {
    readonly inputs?: Partial<Inputs>;
    readonly events?: readonly EvName[];
}
```

### `TickReport`

单次 `tick(dt)` 的完整结果快照，汇总当前激活路径、标签、动作、步骤/状态倒计时、状态转移、步骤执行、权重抽选与求值记录。

```ts
interface TickReport {
    readonly frame: number;
    readonly time: number;
    readonly dt: number;
    readonly path: readonly string[];
    readonly tags: readonly string[];
    readonly ended: boolean;
    readonly activeAction: string | null;
    readonly stepTiming: ActiveStepTiming | null;
    readonly stateTimings: readonly ActiveStateTiming[];
    readonly transitions: readonly TransitionEvent[];
    readonly decisions: readonly DecisionEvent[];
    readonly actions: readonly ActionEvent[];
    readonly steps: readonly StepEvent[];
    readonly evals: readonly EvalRecord[];
}
```

### `ActiveStepTiming`

当前叶子正在执行的耗时 `do` 步骤倒计时信息（`clip(>0)`、带 `for` 的 `loop` 或 `wait`）。

```ts
interface ActiveStepTiming {
    readonly kind: 'act' | 'wait';
    readonly act?: string;
    readonly stepIndex?: number;
    readonly elapsed: number;
    readonly duration?: number;
    readonly remaining?: number;
}
```

### `ActiveStateTiming`

当前激活状态在单帧末的停留与 `after` 超时倒计时信息（供查看器实时展示）。

```ts
interface ActiveStateTiming {
    readonly stateId: string;
    readonly elapsed: number;
    readonly afterLimit?: number;
    readonly afterRemaining?: number;
}
```

### `TransitionEvent`

单次状态切换事件（`init` / `watch` / `finish` / `end`），附带触发原因、静态图边 ID 与关联求值记录。

```ts
interface TransitionEvent {
    readonly frame: number;
    readonly time: number;
    readonly phase: 'init' | 'watch' | 'finish' | 'end';
    readonly from: readonly string[];
    readonly to: readonly string[];
    readonly cause: string;
    readonly edgeId?: string;
    readonly seq?: number;
    readonly entrySeq?: number;
    readonly reenteredDepth?: number;
    readonly eval?: EvalRecord;
}
```

### `DecisionEvent`

```ts
interface DecisionEvent {
    readonly frame: number;
    readonly time: number;
    readonly phase: 'watch' | 'finish';
    readonly statePath: readonly string[];
    readonly candidates: readonly DecisionCandidate[];
    readonly picked: string;
}
```

### `DecisionCandidate`

单次 `pick` 权重抽选记录。

```ts
interface DecisionCandidate {
    readonly target: string;
    readonly weight: number;
}
```

### `ActionEvent`

宿主动作生命周期事件（`start` / `instant` / `stop` / `done` / `failed`）。

```ts
interface ActionEvent {
    readonly frame: number;
    readonly time: number;
    readonly kind: 'start' | 'instant' | 'stop' | 'done' | 'failed';
    readonly statePath: readonly string[];
    readonly act: string;
    readonly args?: Readonly<Record<string, unknown>>;
}
```

### `StepEvent`

单次 `do` 或 `leave` 步骤执行/启动记录（0帧步骤在执行时记录，耗时步骤在启动帧记录一次）。

```ts
interface StepEvent {
    readonly frame: number;
    readonly time: number;
    readonly phase: 'do' | 'leave';
    readonly statePath: readonly string[];
    readonly stepIndex: number;
    readonly kind: 'act' | 'set' | 'wait';
    readonly act?: string;
    readonly seq?: number;
}
```

### `EvalRecord`

单次 lambda 求值的运行期记录，包含通过只读 `Proxy` 采集到的实际读取字段 `reads` 与返回值。

```ts
interface EvalRecord {
    readonly frame: number;
    readonly kind: EvalKind;
    readonly statePath: readonly string[];
    readonly target?: string;
    readonly label: LambdaLabel;
    readonly reads: Readonly<Record<string, unknown>>;
    readonly result: unknown;
}
```

### `TraceExportOptions`

`Runner.toTraceJsonl` 的导出参数，可指定实体 ID 与帧模式下的 FPS。

```ts
interface TraceExportOptions {
    readonly actorId?: string;
    readonly fps?: number;
}
```

---

## 接下来去哪

- 想亲手在浏览器里写代码、改滑块、点脉冲事件并观察状态机实时跳转与倒计时？打开[在线IDE](/ai-study/hfsm/playground)。
- 想对照速查表与严格5阶段时序？回到[语法手册](/ai-study/hfsm/spec)。
- 想了解远期接入UE5的思路？查看[UE5实战（占位）](/ai-study/hfsm/ue5)。
