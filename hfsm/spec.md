> HFSM.TS L0–L2语法速查表、四条核心公理、进阶四件套、严格5阶段执行时序与两级静态检查
# HFSM.TS语法手册

> [HelloWorld](/ai-study/hfsm/) · [进阶教程](/ai-study/hfsm/tutorial) · 语法手册（当前） · [API与运行参考](/ai-study/hfsm/api) · [在线IDE](/ai-study/hfsm/playground)

本页把HFSM.TS L0–L2的全部原语、核心公理、进阶四件套与严格5阶段执行时序收在一处，方便写代码时随手查阅。想跟着独立小例子一步步写完哨兵与雄火龙`em002`，可以先看[进阶教程](/ai-study/hfsm/tutorial)；完整工程实现细则与哨兵20帧验收表见[HFSM.TS实现规则](/ai-study/specs/hfsm)。

## 1. L0–L2 速查表
| 层级 | 分类 | 原语 / 写法 | 语义 |
| --- | --- | --- | --- |
| L0–L1 | 角色接口 | `defineActor({ inputs?, blackboard?, events?, tags?, actions, timeUnit? })` | 声明宿主边界，直接解构`{ state, act, event, tag, when, after, pick, set, wait }`；用`typeof 角色.Inputs`/`Blackboard`/`Self`取类型 |
| L1 | 字段构造 | `enumOf(['常态', '发怒'])` | 声明枚举字段（`inputs`/`blackboard`/动作参数通用），首项为默认值 |
| L2 | | `timer(初值)` | `blackboard`专用自动倒计时字段，每帧在「做」阶段减`dt`并钳制到`>= 0` |
| L0–L1 | 动作构造 | `loop(参数?)` / `clip(时长, 参数?)` / `clip(0, 参数?)` | 持续循环动作 / 单次动作 / 0帧瞬发动作（`clip(0)`禁配`for`，允许放入`leave`） |
| L0–L1 | 状态结构 | `state({ 名字: {...} \| (to) => ({...}) })` | 唯一状态容器，默认进入第一个键；`(to) =>`获得本层兄弟`to.`补全，嵌套写`states: state({ ... })` |
| L0–L1 | 做（`do`） | `act.动作` / `act.动作({ args?, for?, if? })` | 宿主动作（`act.`点号补全） |
| L1 | | `wait(时长, { if? })` | 原地等待（常量或lambda，`<= 0`时0帧跳过），期间`watch`照常生效 |
| L1 | | `set(对象或lambda, { if? })` | 0帧写入`blackboard`字段 |
| L0–L1 | 看（`watch`） | `when((i, b, self) => 条件, 目标)` | 每帧检查，为真即打断并切往同层目标（`to.xxx`或`pick(...)`） |
| L1 | | `event.事件(目标, { if? })` | 本帧收到脉冲事件（且`if`为真）即打断；仅允许用于`watch` |
| L2 | | `after(时长, 目标, { if? })` | 本状态停留满指定时长（且`if`为真）即打断；仅允许用于`watch` |
| L1 | 接（`finish`） | `finish: 目标` / `[when(..., 目标), 兜底]` | 做完或失败时按序检查一次；未命中或不写则交回父状态 |
| L2 | 进阶四件套 | `pick([[to.A, 70], [to.B, 30, { if? }]])` | 权重抽选跳转目标，可用于`finish`/`when`/`event.`/`after` |
| L2 | | `tags: [tag.霸体]` + `self.tags.霸体` | 进状态自动挂上、离状态自动卸下；`ai.tags`与`self.tags`暴露整条激活链并集 |
| L2 | | `leave: [set(...), act.瞬发]` | 离场0帧收尾（仅允许`set`与`clip(0)`），无论做完、失败还是打断均会执行 |

## 2. 四条核心公理
整门语言只建立在4条规则上（源自仓库根目录`HFSM.TS.md`）：

1. 万物皆状态：只有`state({ ... })`一套容器概念；顶层AI是`state({ ... })`，复合状态的`states`里嵌套的也是`state({ ... })`。
2. 容器即语义：`[...]`永远表示按顺序（`do`/`leave`顺序执行，`watch`/`finish`按序匹配）；`{ ... }`表示任选其一，默认进入第一个键，绝不会自动滑进下一个键。
3. 父状态不允许有动作：一个状态要么用`do`执行动作，要么用`states`管理子状态，不能两者同时存在。
4. 单帧时序确定：每次`tick(dt)`严格按5个阶段推进——帧首准备、看（`watch`从外向内）、做（推进时钟与当前`do`）、接（`finish`从内向外并退场跑`leave`）、帧尾收尾。

```text
tick(dt, { inputs?, events? }?)
  ├─ 阶段 0 · 帧首准备（冻结 inputs、合并事件、首帧惰性建链）
  ├─ 阶段 1 · 看（watch：从外向内、从上到下，单帧至多命中 1 次）
  ├─ 阶段 2 · 做（消费 dt：timer 倒计时、各层 elapsed 累加、推进当前 do 耗时步）
  ├─ 阶段 3 · 接（finish：从内向外逐层判 finish、逐层退场跑 leave 并切入新态）
  └─ 阶段 4 · 收尾（清空本帧事件、生成本帧 TickReport）
```

## 3. 层级与同层跳转
L0–L2只记一条跳转规则：`watch`和`finish`永远跳往同一个`state({ ... })`字典里的同层兄弟状态，不能跨层跳。

- 需要跳转的状态写成`(to) => ({ ... })`，`to.`经TypeScript `NoInfer<K>`自动推导出当前层全部兄弟键名，内层误用外层`to.`时编译期与构建期双重报错；不需要跳转的状态直接写普通对象`{ do: act.发呆 }`。
- 想让一组状态共用同一条打断（比如整个战斗过程都监听`受击`），把它们包进一个复合状态，在复合状态上写`watch`跳往同层兄弟即可；跳走后该复合状态不再激活，天然不会重复触发。
- 进入复合状态时，沿每一层`state({ ... })`的第一个键一直落到叶子。
- `finish`不写视同空列表，写单个目标视同单元素列表，写数组时按序检查一次（无条件兜底目标或全常量无条件`pick`只能放末尾）。全部未命中或不写`finish`时，本层退场并交回父状态继续跑父状态的`finish`；冒泡到根状态则停掉所有动作，`ai.ended === true`。
- `watch`不会自己打断自己（目标为本状态自己时不触发，`pick`中也会自动剔除自己）；`finish`允许跳回自己，表示重新从头执行本状态。

## 4. 只读参数`(i, b, self)`与TS lambda
所有动态判断与计算（`when`、`{ if }`、`set`、`args`、动态`for`/`wait`/`after`/权重）统一使用`(i, b, self?) => ...`签名，用不到后面的参数可直接省略：

- `i`（`inputs`）：帧首冻结的外部只读快照，整帧不变；
- `b`（`blackboard`）：AI自己的黑板只读视图，本帧前面`set`写入后立即可见；因为两参拆分，`inputs`与`blackboard`允许重名；
- `self`（L2可选第3参）：`self.tags.<标签名>`反映当前整条激活链的标签并集，`self.elapsed`反映当前状态自进入以来累计推进的时间。
- 运行时对`i`、`b`、`self`均经只读`Proxy`保护并记录读取字段（`EvalRecord.reads`），检视面板可直接显示`i.目标距离 = 7 → true`、`self.tags.霸体 = true`。
- 站内沙盒禁用`Math.random`与`Date`；L2随机抽招走运行器内置可设种子伪随机源（`createRunner(machine, { seed })`），同种子同输入序列完全可复现。
- 图上直接展示条件源码：匿名箭头函数展示箭头右侧表达式，具名函数（可用`typeof 角色.Inputs`/`typeof 角色.Blackboard`/`typeof 角色.Self`标类型）直接显示中文名、悬停看完整源码。

## 5. L2 进阶四件套
- 权重抽招`pick`：`pick([[to.A, 70], [to.B, 30, { if: (i, b) => ... }]])`本身就是跳转目标，可直接填进`finish`、`when`、`event.`与`after`。权重支持常量正数或动态lambda；动态权重`<= 0`或`if`为假的候选自动排除，放在`watch`里还会自动剔除本状态自己；全部排除导致总权重`<= 0`时视同本条规则未命中。
- 状态标签`tags`与`tag.`：在`defineActor`声明`tags: ['霸体', '无敌']`，状态上写`tags: [tag.霸体]`。进入状态自动挂上，离开状态（做完、失败或打断）自动卸下；宿主经`ai.tags`读取，lambda经`self.tags.霸体`读取。
- 离场收尾`leave`与冷却计时`timer`：`timer(初值)`在黑板里读作普通数字、用普通`set({ 滞空冷却: 6 })`重置，每帧在「做」阶段统一减`dt`并钳制到`>= 0`。`leave`可挂在叶子或复合状态上，仅允许0帧步骤（`set`与`clip(0)`，含各自`{ if }`），无论正常做完、动作失败还是被`watch`打断都会在动作`stop`之后执行。
- 停留超时`after`：`after(时长, 目标, { if? })`仅允许写在`watch`里，跟踪该状态自进入以来的`elapsed`。支持正数常量或动态lambda；动态时长在进入状态时求值一次并锁定（若动态返回`<= 0`则在随后首次`watch`检查时立即触发超时），带`1e-9`容差比较，与`when`/`event.`按书写顺序同等检查。

## 6. 严格执行时序与易混场景
| 场景 | 严格先后顺序 |
| --- | --- |
| 同态`do`末尾`set` vs `finish` vs `leave` | `do`末尾`set`（仅正常做完执行） → 判本层`finish` → 跑本层`leave` + 卸本层`tags` → 进入新态 |
| 子态冒泡到父态 | 判`子.finish`（未命中） → 跑`子.leave` + 卸`子.tags` → 判`父.finish`（命中） → 跑`父.leave` + 卸`父.tags` → 进新态 |
| `watch`打断嵌套子树 | `watch`命中 → `stop`叶子动作 → 从叶到被替换层逆序跑`leave` + 卸`tags` → 从外到内挂新`tags`并启动新叶子（当帧推进`dt`） |
| 动作返回`'failed'` | `host.stop(act)` → 跳过本态`do`剩余步骤 → 直接进入阶段3判本层`finish` → 跑`leave` |
| `watch`切入 vs `finish`切入 | `watch`切入的新态当帧就推进`dt`；`finish`切入的新态当帧只`start`、下帧才推进`dt`，且当帧不检其`watch` |
| `timer`扣减 vs `leave`设冷却 | `timer`在阶段2开头扣`dt`；`watch`的`leave`在阶段1设冷却、当帧阶段2扣首帧`dt`；`finish`的`leave`在阶段3设冷却、下帧阶段2才开始扣`dt`（两种情形下实测冷却总时长都精确等于设定值） |

补充边界规则：

- 首帧不抖动：第1帧先沿默认入口挂齐初始链与`tags`、锁定初始`after`，暂不启动叶子`do`；若首帧就被`watch`抢占，未正式进入的初始状态不执行`leave`。
- 0帧级联上限：全0帧叶子进入即完成并当场级联`finish`；单帧转移超过默认上限16次直接抛错并附带本帧走过的状态路径。
- 时长容差与帧模式：时长比较统一带`1e-9`容差，动作做完当帧多出来的`dt`不结转；`timeUnit: 'frame'`要求所有常量及动态时长（`after`/`wait`/`for`/`timer`）与`dt`均为整数帧。运行器`toTraceJsonl()`导出标准`trace/0` JSONL（含`transition`、`decision`与输入/黑板变量）。

## 7. 两级静态检查
| 检查方 | 时机 | 覆盖范围 |
| --- | --- | --- |
| `tsc` | 敲代码时 | `inputs`/`blackboard`/`events`/`tags`/`actions`类型与点号补全；`act.`、`event.`、`tag.`、`to.`、`i.`、`b.`、`self.tags.`精确补全；`set`与`args`精确键检查；`clip(0)`禁写`for`；`leave`禁放`loop`/`clip(>0)`/`wait`；`do`与`states`互斥；`event.`与`after`禁放入`finish`；全层级`to.`同层隔离；状态键名禁整数样式 |
| 构建期校验 | `extractGraph` / `validateMachine` / `createRunner` | 兜底复查角色接口、同层目标与`set`键名；常量时长（`clip(>0)`/`for`/`wait`/`after`）为正有限数、`clip(0)`非负、`timer`初值`>= 0`（`frame`下为整数）；`pick`常量权重`> 0`且候选非空；状态名禁含`/`；`leave`仅含0帧步；`finish`兜底项后不可达报错；纯0帧状态环报错；不可达状态告警；根直接子状态条件`finish`缺兜底告警；无`for`且祖先链无有效非自环`watch`的`loop`死锁告警 |

## 8. 完整最小标准范例（L0–L2 全特性）
下面是一份可直接通过`@hfsm/core`类型检查、构建校验与在线IDE运行的最精简完整`.hfsm.ts`范例，集中展示了`defineActor`、`enumOf`、`timer`、`loop`/`clip`/`clip(0)`、多层嵌套`state`、`watch`（`when`/`event.`/`after`）、`pick`、`tags`、`leave`、`wait`、`set`与具名类型谓词的标准写法：

```ts
import { clip, defineActor, enumOf, loop, timer } from '@hfsm/core';

export const 首领 = defineActor({
  inputs: {
    目标距离: 15,
    姿态: enumOf(['常态', '狂暴']),
  },
  blackboard: {
    连击数: 0,
    大招冷却: timer(0), // 每帧在「做」阶段自动减 dt 并钳制到 >= 0
  },
  events: ['受击'],
  tags: ['霸体'],
  actions: {
    巡视: loop(),
    追击: loop({ 速度: 1 }),
    原地喘息: loop(),
    轻斩: clip(0.6),
    大招斩: clip(1.0),
    受击硬直: clip(0.4),
    怒吼: clip(0, { 音量: 1 }), // 0帧瞬发，禁配 for，允许放入 leave
  },
});

const { state, act, event, tag, when, after, pick, set, wait } = 首领;

// 具名谓词可用 typeof 角色.Inputs / Blackboard / Self 标注类型，流程图直接显示函数名
const 可放大招 = (i: typeof 首领.Inputs, b: typeof 首领.Blackboard) =>
  i.目标距离 <= 5 && b.大招冷却 === 0;

export const 首领AI = state({
  巡视: (to) => ({
    do: act.巡视,
    watch: [
      when((i) => i.目标距离 <= 10, to.战斗),
      event.受击(to.受击硬直),
    ],
  }),
  战斗: (to) => ({
    watch: [
      // 带霸体标签时免疫受击打断；脱战后退回巡视
      event.受击(to.受击硬直, { if: (_i, _b, self) => !self.tags.霸体 }),
      when((i) => i.目标距离 > 16, to.巡视),
    ],
    states: state({
      追击: (to) => ({
        do: [
          act.怒吼({ args: (i) => ({ 音量: i.姿态 === '狂暴' ? 2 : 1 }) }),
          act.追击({ args: (i) => ({ 速度: i.姿态 === '狂暴' ? 1.5 : 1 }) }),
        ],
        watch: [
          when(
            (i) => i.目标距离 <= 5,
            pick([
              [to.轻斩, 70],
              [to.大招, (i) => (i.姿态 === '狂暴' ? 60 : 30), { if: 可放大招 }],
            ]),
          ),
          after(4, to.喘息),
        ],
      }),
      轻斩: (to) => ({
        do: [act.轻斩, set((_i, b) => ({ 连击数: b.连击数 + 1 }))],
        finish: to.喘息,
      }),
      大招: (to) => ({
        tags: [tag.霸体],
        do: [
          wait(0.2),
          act.大招斩,
          set((_i, b) => ({ 连击数: b.连击数 + 1 })),
        ],
        // 无论正常打完、动作失败还是中途被打断，离场必进 6 秒冷却并触发 0 帧收尾怒吼
        leave: [set({ 大招冷却: 6 }), act.怒吼({ args: { 音量: 2 } })],
        finish: to.喘息,
      }),
      喘息: (to) => ({
        do: act.原地喘息({ for: 1 }),
        finish: [when((i) => i.目标距离 <= 5 && i.姿态 === '狂暴', to.轻斩), to.追击],
      }),
    }),
  }),
  受击硬直: (to) => ({
    do: act.受击硬直,
    finish: [when((i) => i.目标距离 <= 10, to.战斗), to.巡视],
  }),
});

export default 首领AI;
```

运行、静态校验与导出`trace/0`战报的最小调用方式：

```ts
import { createRunner, extractGraph, validateMachine } from '@hfsm/core';

const issues = validateMachine(首领AI);         // 静态检查错误与告警（Diagnostic[]）
const { ok, graph } = extractGraph(首领AI);     // 导出 hfsm-graph/0 静态图（graph.nodes / graph.edges）
const runner = createRunner(首领AI, { seed: 42 });
const report = runner.tick(0.1, { inputs: { 目标距离: 5, 姿态: '狂暴' }, events: ['受击'] });
// report.path 为当前激活状态路径（如 ['战斗', '追击']），report.tags 为当前生效标签数组
const traceJsonl = runner.toTraceJsonl();
```

## 9. 常见错误与禁止写法（写作铁律）
编写或生成`.hfsm.ts`时须严格遵守以下约束，任一条违背都会在`tsc`或构建期校验中直接报错：

| 禁止写法 | 正确替代 | 拦截时机 |
| --- | --- | --- |
| 在同一状态里同时写`do`与`states` | 父状态只写`states`，把动作放进叶子子状态的`do` | `tsc` + 构建期 |
| 内层子状态引用外层`to.xxx`跨层跳转 | 每层`state({ ... })`只能跳本层兄弟；想向上切出时由子态结束冒泡给父态`finish`，或在父态写`watch` | `tsc` + 构建期 |
| 在`finish`里写`event.xxx(...)`或`after(...)` | `event.`与`after`仅允许写在`watch`里；`finish`只接受目标、`when(...)`或`pick(...)` | `tsc` + 构建期 |
| 在`leave`里写`loop`、`clip(>0)`或`wait(...)` | `leave`仅允许0帧步骤：`set(...)`与`clip(0)`瞬发动作 | `tsc` + 构建期 |
| 给`clip(0)`动作传`{ for: ... }` | 0帧瞬发动作不可配`for`，需要持续时长请改为`clip(>0)`或`loop()` | `tsc` + 构建期 |
| 在lambda里用`Math.random()`、`Date`、`setTimeout`或`async` | 随机用`pick(...)`（可设种子复现），冷却用`timer(...)`，超时用`after(...)` | 沙盒运行期 |
| 状态键名包含`/`或使用纯整数键（如`'0'`） | 使用可读中文或英文标识符作为状态键名 | `tsc` + 构建期 |
| 在`finish`数组里把无条件兜底目标写在条件项前面 | 条件项（`when`）放前面，无条件兜底目标或全常量无条件`pick`必须放末尾 | 构建期 |

## 10. 深入阅读与后续演进
L3高级能力（跨契约模块挂载与`map`、父层内部监听、`entry`入场分流、`done`/`failed`/`exit()`、`edge`/`reenter`、`meta`与快照）待L0–L2在真实实战中充分打磨后再逐条定稿。当前可继续查阅：

- [进阶教程](/ai-study/hfsm/tutorial)：从`04`到`11`逐点吃透L1–L2独立语法，再拼成完整哨兵与雄火龙`em002`实战AI。
- [API与运行参考](/ai-study/hfsm/api)：查阅`defineActor`、`Actor`句柄、`extractGraph`、`validateMachine`、`createRunner`与`Host`的完整类型与签名。
- [在线IDE](/ai-study/hfsm/playground)：在线改代码（带语法高亮与点号补全）、实时看流程图倒计时与变量/事件触发调试。
- [HFSM.TS实现规则](/ai-study/specs/hfsm)：L0–L2完整设计规范与哨兵20帧逐帧验收表。
- [完整单文件AI参考包（llms-hfsm.txt）](/ai-study/llms-hfsm.txt)：聚合本页语法、6份完整可运行范例与`@hfsm/core` API签名的纯文本合集。
- [UE5实战（占位）](/ai-study/hfsm/ue5)：了解远期在UE5里落地的轻方案思路。
