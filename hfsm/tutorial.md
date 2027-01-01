> 把L1与L2拆成小知识点逐个配可运行案例讲解，循序渐进拼出哨兵AI与雄火龙em002 Boss复刻
# HFSM.TS进阶教程

> [HelloWorld](/ai-study/hfsm/) · 进阶教程（当前） · [在线IDE](/ai-study/hfsm/playground) · [语法手册](/ai-study/hfsm/spec) · [API与运行参考](/ai-study/hfsm/api)

在[HelloWorld](/ai-study/hfsm/)里，你已经用`defineActor`、`loop`/`clip`、`inputs`、`watch`和`finish`跑通了第一个能巡逻、能出刀、能被打断的AI。

接下来不需要一口气背完规范。这份教程把L1和L2的所有语法拆成独立的小知识点——每个点只解决一个具体的战斗设计问题，配一段10行左右的可直接单步试跑微演示（点右上角即可带源码直入[在线IDE](/ai-study/hfsm/playground)）；每学完一章的综合实战，则直接嵌入完整的在线IDE，原页即可切换「编辑器 / 代码」、查看实时流程图并打断点调试。

- 第一部分（L1进阶基础）：学会内部记账（`blackboard`）、多步招式序列（`do`数组）和连招分层（`states`嵌套），拼出完整哨兵AI。
- 第二部分（L2 Boss四件套）：学会权重抽招（`pick`）、自动霸体标签（`tags`）、离场冷却（`leave`/`timer`）和超时破局（`after`），复刻MHR雄火龙`em002`。

---

## 第一部分 · L1 进阶基础

### 1. 给AI加一块记事本：`blackboard`黑板
外部环境传进来的距离、血量叫`inputs`，AI只能看不能改。但角色自己的体力、架势、连击次数属于内部记账，这就轮到`blackboard`出场。

#### 1.1 `blackboard`与`set`：自己记体力、自己扣体力

在`defineActor`里多写一个`blackboard`并给出默认值，状态里就能用`set(...)`修改它。拖一拖右侧的`目标距离`，亲手看体力如何被自己扣光：

> （交互微演示：`blackboard-set`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 记住一点：`blackboard`只能通过`set`修改，不能在条件函数里直接写`b.体力 = 0`；写常量值直接`set({ 体力: 100 })`，要基于旧值计算就写成`set((i, b) => ({ ... }))`。

#### 1.2 `enumOf`：给有限状态加上防拼错护栏

角色的架势或战斗阶段往往只有固定几种取值（比如`稳固`和`虚弱`）。直接写普通字符串容易手滑打错字，用`enumOf`声明后会获得完整类型补全，第一项自动作为默认值：

> （交互微演示：`enum-of`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 在TS编辑器里，写`set({ 架势: '虚弱' })`自带补全提示，手滑拼成`set({ 架势: '发虚' })`会当场标红拦下；在沙盒里运行非法枚举值同样会被运行期校验拦住。

#### 1.3 `(i, b)`双参分工：外部输入与内部黑板互不打架

你刚才已经注意到，条件和计算函数都写成`(i, b) => ...`：

- 第1参`i`是外部只读`inputs`：一整帧里保持冻结不变，代表本帧感知到的世界快照。
- 第2参`b`是内部只读`blackboard`：同帧里只要前面刚跑过`set`，紧接着的下一步立刻就能读到新值。
- 就算`inputs`和`blackboard`恰好有同名字段，拆成两参也完全不会冲突；用不到`b`时直接省略写成`(i) => ...`即可。

---

### 2. 把招式串成动作序列：`do`数组与步进控制
动作游戏里一次「出招」很少只播一段动画——常常是先放个瞬发特效或扣体力，再挥刀，最后视情况停顿一下。把`do`写成数组，就能把这些步骤按顺序串起来。

#### 2.1 `do`数组与`clip(0)`：0帧瞬发不占时间

动作时长写成`clip(0)`就代表0帧瞬发动作（例如怒吼音效、粒子特效、发个信号）。进状态时，排在前面的`clip(0)`和`set`会一口气全部跑完，直到撞上第一个耗时动作（`clip(>0)`、`loop`或`wait`）才停下来推进时间：

> （交互微演示：`do-instant`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 记住一点：`clip(0)`只触发一次启动回调，不停留，所以不允许再给它配`for`时长上限。

#### 2.2 动态`args`：同一招按血量或状态换参数

不需要为「普通怒吼」和「残血大吼」定义两个动作。无参时直接写`act.怒吼`，需要动态覆盖参数时把它当函数调用，传入`args`即可：

> （交互微演示：`dynamic-args`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 2.3 给循环动作限时：`for`

`loop()`动作本身没有终点（比如`喘息`）。如果想让角色「原地喘息刚好1秒，喘完立刻把体力回满」，只需给这个动作加上`{ for: 1 }`：

> （交互微演示：`for-duration`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 如果喘息中途被外部`watch`打断，后面的`set`不会执行——正好符合「回气被打断就没回满体力」的游戏直觉。

#### 2.4 条件跳过`if`与停顿`wait`：招后灵活留白

`do`里的任何一步（动作、`set`、`wait`）都可以带`{ if: (i, b) => ... }`：条件不满足就静静跳过这一步，继续往下走。

比如「挥完刀后，只有玩家还贴在4米内才停顿观察0.6秒，拉远了就立刻收招」：

> （交互微演示：`wait-if`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- `wait`期间角色不播放新动作，但本状态及外层的`watch`照常生效，随时可以被事件或距离变化打断。

#### 2.5 招式结束分流：条件`finish`

招式完整跑完后不一定只回同一个地方。把`finish`写成数组，就能复用`when`按书写顺序做一次分流，把无条件兜底目标写在最后：

> （交互微演示：`finish-branch`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 本节拼装实战（04）

把上面5个小零件拼进同一份文件，就是完整范例`04-blackboard.hfsm.ts`——展开即可直接在本页试跑，或切进[在线IDE打开04-blackboard](/ai-study/hfsm/playground?preset=04-blackboard)：

> 展开嵌入式在线IDE试跑合集（04-blackboard.hfsm.ts）

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

### 3. 把连招收进盒子：多层嵌套与冒泡
一套三段连招如果每段都平铺在顶层，你就得在第一刀、第二刀、第三刀里各抄一遍「受击进硬直」「太远就脱战」，状态图很快就会乱成蜘蛛网。HFSM.TS用同一套`state({ ... })`把连招装进父盒子里。

#### 3.1 `states`复合状态：把两刀打成一包

一个状态要么写`do`（自己干活的叶子态），要么写`states: state({ ... })`（管一群子状态的复合态），两者二选一。进入复合态时，会自动顺着每个`state({ ... })`里的第一项一路落到最底层的叶子态（`二连斩 › 第一刀`）：

> （交互微演示：`nested-basic`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 3.2 外层一份`watch`管整套连招

把受击打断写在`二连斩`外层，不管角色正砍到第一刀还是第二刀，只要收到`受击`就会立刻由外层统一接管并切往同层的`to.硬直`：

> （交互微演示：`nested-watch`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 切去`硬直`之后`二连斩`已经退出了，自然不会重复触发，也不需要手动重置子状态。

#### 3.3 省略`finish`自动冒泡与同层`to.`隔离

子状态结束时，如果不写`finish`（或者条件`finish`一条都没命中），就会自动「向上冒泡」，告诉父状态「我这套连招打完了」，由外层父状态的`finish`接手下一步：

> （交互微演示：`nested-bubble`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

另外留意`to.`的作用域：`第一刀`里的`to.`只能点出同层兄弟`to.第一刀`和`to.第二刀`，绝不可能越级直接跳去外层的`巡逻`或`硬直`。需要跳出盒子时，要么靠冒泡交回父层`finish`，要么交给外层`watch`打断——层级边界永远干净。

#### 本节拼装实战（05）

把默认入口、外层受击打断和条件冒泡合在一起，就是完整范例`05-nested.hfsm.ts`——展开即可直接在本页试跑，或切进[在线IDE打开05-nested](/ai-study/hfsm/playground?preset=05-nested)：

> 展开嵌入式在线IDE试跑合集（05-nested.hfsm.ts）

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

### 4. L1综合实战：拼出完整哨兵AI（06）
现在你已经攒齐了L0和L1的全部积木。把它们拼成一只真正的动作游戏哨兵，只需要清晰的三层骨架：

```text
巡逻
战斗（外层 watch：低体力受击 → 受击硬直；距离 > 12 → 巡逻）
├── 追击（进态 0 帧怒吼 → 疾跑追击；距离 <= 2 → 二连斩）
├── 二连斩（finish → 喘息）
│   ├── 第一刀（扣 50 体力 → 横斩；贴身且体力够 → 第二刀，否则冒泡）
│   └── 第二刀（回旋斩，结束冒泡）
└── 喘息（for: 1 秒 → 体力 +20；按距离接二连斩或追击）
受击硬直（结束按距离直回战斗或巡逻，避免抖动一帧）
```

直接在下方嵌入式在线IDE里动手试跑完整哨兵AI：可随时在左上角切换「编辑器 / 代码」、观察中间实时流程图、点击任意节点或代码行槽打断点，并把`目标距离`拉近到`<= 8`再拉到`<= 2`看完整的三层状态流转与黑板扣体力：

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 看懂最关键的20帧节奏

以每帧`dt = 0.1s`推进哨兵AI，下面这7个关键节点就能把单帧执行直觉刻进脑子里：

| 帧号 | 当帧变化 | 发生了什么 | 帧末停在 |
| --- | --- | --- | --- |
| 帧 1 | 距离 20 | 默认入口启动`巡逻` | `巡逻` |
| 帧 2 | 距离降到 7 | `when(<= 8)`命中 → 进`战斗/追击`；0帧`怒吼`，当帧推进`疾跑追击` | `战斗/追击` |
| 帧 3 | 距离降到 1.5 | `when(<= 2)`命中 → 进`第一刀`；0帧扣体力`100 → 50`，当帧推进`横斩` | `战斗/二连斩/第一刀` |
| 帧 8 | 保持 1.5 | `横斩`满0.6s → `finish`切入`第二刀`（当帧只启动，下帧才推进） | `战斗/二连斩/第二刀` |
| 帧 16 | 保持 1.5 | `回旋斩`满0.8s → 冒泡给`二连斩`的`finish` → 进`喘息(for: 1)` | `战斗/喘息` |
| 帧 17 | 距离 5 + `受击` | `战斗`外层`受击`命中（体力50 < 60）→ 进`受击硬直`，`喘息`末尾回体力被跳过 | `受击硬直` |
| 帧 20 | 保持 5 | `受击硬直`满0.4s → `finish`见`5 <= 8`直返`战斗/追击` | `战斗/追击` |

记住这两条就够应对99%的场景：
- 被`watch`切进去的新状态，当帧就开始推进`dt`；
- 走`finish`切进去的新状态，当帧只启动动画、下一帧才推进`dt`（且当帧不会立刻被新状态的`watch`打断）。

想细查完整5阶段规则，随时翻[语法手册](/ai-study/hfsm/spec#runtime-invariants)。

#### 把写好的AI接入自己的代码或引擎

拿到导出的`哨兵AI`后，不跑游戏也能用`extractGraph`提取纯JSON状态图做校验，用`createRunner`按帧驱动：

```ts
import { createRunner, extractGraph } from '@hfsm/core';
import { 哨兵AI } from './06-sentinel.hfsm';

// 1. 提取静态图与校验诊断
const { graph, errors, warnings } = extractGraph(哨兵AI);

// 2. 不传 host 时自动使用内置沙盒宿主（按 clip 时长走完）
const ai = createRunner(哨兵AI);
ai.tick(0.1, { inputs: { 目标距离: 7 } });
ai.tick(0.1, { inputs: { 目标距离: 1.5 }, events: ['受击'] });
console.log(ai.path, ai.blackboard);

// 3. 接游戏引擎时，只需实现 start / tick / stop 三个回调
const gameAi = createRunner(哨兵AI, {
  host: {
    start(act, args) { /* 播放动画或触发 0 帧特效 */ },
    tick(act, dt) { return 'running'; /* 播完返回 'done'，异常中止返回 'failed' */ },
    stop(act) { /* 停动画、清判定 */ },
  },
});
```

---

## 第二部分 · L2 Boss四件套

写完小怪再去看商业动作游戏Boss，几乎立刻会撞上四个躲不开的问题：近身总复读同一招太呆板、霸体标记被打断后漏清理、大招不管打没打完都要进冷却、跟玩家干耗绕圈停不下来。L2只加了4组极简原语，正好一对一解决它们。

### 5. 权重抽招：`pick`告别复读机
#### 5.1 静态权重抽招

`pick`本身就是一个跳转目标——凡是能写`to.xxx`的地方（`when`、`event.`、`after`、`finish`）都能直接换成`pick([...])`，不用多造一个空的「抽招中转态」：

> （交互微演示：`pick-static`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 5.2 残血动态权重与`{ if }`条件过滤

Boss往往在残血时更激进，或者某些招式要求耐力够才能放。权重位可以直接写函数，第三项还可以加`{ if }`过滤候选：

> （交互微演示：`pick-dynamic`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 5.3 全排除安全回退与固定`seed`复现

如果某帧所有候选都被`if`过滤掉或权重`<= 0`，这条规则会安静地当作「没命中」继续往下查，绝不会报错或卡死。测试想100%复现某次抽招结果，只要创建运行器时给个固定`seed`：

```ts
const ai = createRunner(选招AI, { seed: 42 }); // 同种子 + 同输入 = 每次抽招完全一致
```

#### 本节拼装实战（07）

展开试跑完整范例`07-pick.hfsm.ts`，或切进[在线IDE打开07-pick](/ai-study/hfsm/playground?preset=07-pick)：

> 展开嵌入式在线IDE试跑合集（07-pick.hfsm.ts）

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

### 6. 状态标签：`tags`与`self`告别忘清霸体
如果用黑板布尔值手写`霸体: true / false`，只要某条异常打断路径漏写了一句`set({ 霸体: false })`，Boss就会从此永久霸体。`tags`把标签的生命周期死死绑在状态上。

#### 6.1 `tags`进挂出卸：自动挂上、自动卸下

先在`defineActor`里声明`tags`，解构出`tag`，然后直接挂在需要的状态上：

> （交互微演示：`tags-basic`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 无论正常砍完、动作失败还是被外部强行打断，只要离开`重劈`，这两个标签就会立刻自动卸下，绝无漏清的可能。
- 嵌套状态里，当前生效标签是「从根到当前叶子」整条激活链上所有`tags`的并集；游戏宿主直接读`ai.tags`就能配合受击盒做霸体或无敌判定。

#### 6.2 用第3参`self.tags`统一判定打断

所有条件函数都悄悄提供了一个可选的第3参`self`，通过`self.tags.<标签名>`可以点号读取当前激活链上的标签。外层`战斗`监听受击时只需写一句`!self.tags.霸体`，根本不用关心里面有多少个子招式带霸体：

> （交互微演示：`tags-self`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 本节拼装实战（08）

展开试跑完整范例`08-tags.hfsm.ts`，或切进[在线IDE打开08-tags](/ai-study/hfsm/playground?preset=08-tags)：

> 展开嵌入式在线IDE试跑合集（08-tags.hfsm.ts）

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

### 7. 离场收尾与自动冷却：`leave`和`timer`
大招往往有两个配对需求：一是离开招式时不管正常打完还是被打断都必须进冷却；二是冷却要每帧自己往下倒数，别逼我在每个状态里重复写扣时间。

#### 7.1 `timer(0)`：每帧自动倒计时的冷却槽

在`blackboard`里用`timer(初值)`声明冷却字段，运行器每帧都会自动把它减掉`dt`并钳制在`>= 0`。读它、改它都和普通数字完全一样：

> （交互微演示：`timer-basic`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 7.2 `do`末尾`set`与`leave`的本质区别

把「命中计数+1」和「进4秒冷却」放在一起对比，分别试跑「正常冲完」与「中途点⚡受击打断」，一眼就看懂两者的区别：

> （交互微演示：`leave-vs-do`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 记住一条铁律：`leave`是瞬时收尾钩子，只允许放0帧步骤（`set`和`clip(0)`），禁止放耗时动作或`wait`（TS类型和校验器都会帮你拦住）。

#### 本节拼装实战（09）

展开试跑完整范例`09-leave-timer.hfsm.ts`，或切进[在线IDE打开09-leave-timer](/ai-study/hfsm/playground?preset=09-leave-timer)：

> 展开嵌入式在线IDE试跑合集（09-leave-timer.hfsm.ts）

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

### 8. 停留超时打断：`after`防干耗
如果玩家一直卡在中距离绕圈，Boss只等贴身条件就会永远干耗下去。`after`用来给整个状态设一个「最多待多久」的闹钟。

#### 8.1 固定时长超时

`after(时长, 目标)`写在`watch`里，从进入该状态那一刻开始计时，时间一到就按`watch`切往目标（目标同样支持`pick(...)`）：

> （交互微演示：`after-fixed`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

#### 8.2 动态时长（入态锁定）与`{ if }`过滤

时长也可以按状态动态计算，还可以加`{ if }`避免在够不着的距离白喷：

> （交互微演示：`after-dynamic`，完整可运行语法见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

- 贴心设计：动态时长只在「进入状态的那一刻」算一次并锁定，不会因为停留中途变量来回抖动导致超时反复横跳。

#### 8.3 一句话分清`for`和`after`

这两个都能控时长，但分工完全不重叠：

| 原语 | 写在哪里 | 管的是谁 | 到时间后发生什么 |
| --- | --- | --- | --- |
| `for` | `do`里的单个动作上 | 这一步动作最多播多久 | 这一步算完成，接着跑后面的`do`或走`finish` |
| `after` | `watch`里 | 整个状态（含整棵复合子树）最多待多久 | 直接按`watch`打断，切往同层目标 |

比如雄火龙飞上天后在空中连续打好几套招，想限制它「整段空中作战最多滞空6秒，到点自动着陆」，用的就是挂在复合态`空中作战`上的`after`。

#### 本节拼装实战（10）

展开试跑完整范例`10-after.hfsm.ts`，或切进[在线IDE打开10-after](/ai-study/hfsm/playground?preset=10-after)：

> 展开嵌入式在线IDE试跑合集（10-after.hfsm.ts）

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

### 9. L2综合Boss：雄火龙`em002`（11）
最后，我们把L0到L2的全部语法放进一只真正的招牌Boss——《怪物猎人：崛起》雄火龙（`em002_00`）。

> 说明：这是用HFSM.TS手写的教学复刻，并非对游戏文件的机械转译；MHR原版思考表仍按原生结构保留在[MHR AI拆包浏览](/ai-study/games/mhr/browser)里。下面每一项核心数值（距离分界`6 / 12 / 17 / 22 / 35m`、地面/空中双模式、闪光坠机）均提炼自仓库里的真实拆包数据。

#### 看看刚学的知识点各自顶在了哪一处

| 雄火龙真实战斗机制 | 用到的HFSM.TS知识点 | 在状态机里的写法 |
| --- | --- | --- |
| 地面 / 空中双模式 | `states`多层嵌套 | `战斗`下分`地面追击`/`地面近战`/`空中作战`（内含起飞、盘旋、俯冲、吐息） |
| 滞空吃闪光弹坠机 | `tags` + `self.tags` | 给整个`空中作战`挂`tag.滞空`，外层`战斗`写一条`event.闪光(to.空中坠地, { if: (i, b, self) => self.tags.滞空 })` |
| 重招与起飞防小蹭伤 | `tags` | `怒吼觉醒`、`后跳起飞`挂`tag.霸体`，受击判断写`!self.tags.霸体` |
| 下地后不能立刻再飞 | `timer` + `leave` | `滞空冷却: timer(0)` + `空中作战`挂`leave: [set({ 滞空冷却: 6 })]`，无论着陆还是坠机必进6秒冷却 |
| 飞久了自动落地 / 追久了起飞 | `after`（入态锁定） | `空中作战`挂`after((i, b) => (b.态势 === '发怒' ? 8 : 6), to.着陆收招)` |
| 地面连段与空中变招 | `pick`权重抽招 | 近身咬击后`65/35`派生甩尾或连咬，空中盘旋`60/40`抽俯冲或吐息 |

#### 顺手学一个小技巧：把长条件抽成具名函数

Boss条件变复杂时，可以把常用判断抽成顶层具名函数（利用`typeof 雄火龙.Inputs`和`typeof 雄火龙.Blackboard`拿到精确类型）。这样不仅代码能复用，流程图连线上还会直接显示干净的中文名，悬停就能看完整表达式：

```ts
type 雄火龙Inputs = typeof 雄火龙.Inputs;
type 雄火龙Blackboard = typeof 雄火龙.Blackboard;

const 触发发怒 = (i: 雄火龙Inputs, b: 雄火龙Blackboard) =>
  i.生命值 <= 60 && b.态势 === '常态';

// 用在 watch 里：图上直接显示简洁的「触发发怒」
when(触发发怒, to.怒吼觉醒)
```

#### 直接试跑与原版对照

拉近距离让它起飞挂上`#滞空`后，点「⚡ 闪光」亲手打落坠机，再看黑板里的6秒`滞空冷却`（也可在嵌入式IDE里切到「编辑器」或给`空中坠地`打断点观察）；对照原版拆包可随时打开[MHR AI拆包浏览查看em002_00原生思考表](/ai-study/games/mhr/browser)：

> （交互式在线IDE演练区，完整语法与范例见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）

---

## 接下来去哪

- 想直接改写任意一份范例、体验编辑器与代码并列互通并实时看图？进入[在线IDE](/ai-study/hfsm/playground)。
- 想随手查L0–L2速查表、四条公理与严格5阶段执行时序？查阅[语法手册](/ai-study/hfsm/spec)。
- 想查`defineActor`、`Actor`原语句柄、`extractGraph`与`createRunner`的完整签名？查阅[API与运行参考](/ai-study/hfsm/api)。
- 想了解远期在UE5里落地的轻方案思路？查看[UE5实战（占位）](/ai-study/hfsm/ue5)。
