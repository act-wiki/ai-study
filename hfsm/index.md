> 看懂动作游戏Boss思考逻辑后亲手写一个：从5行单态发呆起步，3步跑通HFSM.TS状态、条件切换与受击打断
# HelloWorld：从5行发呆跑通你的第一个AI

> HelloWorld（当前） · [进阶教程](/ai-study/hfsm/tutorial) · [在线IDE](/ai-study/hfsm/playground) · [语法手册](/ai-study/hfsm/spec) · [API与运行参考](/ai-study/hfsm/api)

看懂商业动作游戏的Boss怎么思考之后，最好的巩固方式是亲手写一个、下场试手感。HFSM.TS是一门寄宿在TypeScript里的轻量分层状态机语言——纯文本AI友好、可视化编辑器与代码双端互通、自带实时流程图与断点调试，并保留面向引擎落地的轻方案路径。学一门新语言最好的方式不是先背规则表，而是让最小的状态机立刻跑起来。

## 5行先跑起来
在HFSM.TS里，写一个只会原地发呆的角色真的只需要5行代码（源码见`hfsm.ts/examples/01-idle.hfsm.ts`）：

```ts
import { defineActor, loop } from '@hfsm/core';

const { state, act } = defineActor({ actions: { 发呆: loop() } });

export const actorAI = state({
  发呆: { do: act.发呆 },
});
```

## 3步交互体验
下面的交互演示把入门拆成连续3步，一一对应仓库里的`01`、`02`、`03`三份最小范例。切一下顶部的步骤标签，看看每多一个新概念只需改动哪几行代码（左侧标出了`+`新增与`~`扩展行），顺手拖一拖距离滑块、调一调参数或点一下「受击」按钮，直接感受状态机与代码高亮的实时联动：

<ClientOnly>
  > （网页端内置可运行 HelloWorld 交互演练组件，详见 [/ai-study/llms-hfsm.txt](/ai-study/llms-hfsm.txt)）
</ClientOnly>

## 每一步新增了什么
1. 步骤 1 · 单态发呆（`01-idle.hfsm.ts`）：用`defineActor`声明角色能做的动作，用`loop()`标记持续循环动作，并直接解构出绑定类型的`state`和`act`。`state({ ... })`默认进入第一个键，不需要跳转的状态直接写普通对象`{ do: act.发呆 }`；`act.`自带编辑器点号补全，动作名拼错当场标红。
2. 步骤 2 · 条件切换靠近/发呆（`02-watch.hfsm.ts`）：在`defineActor`补上`inputs: { 目标距离: 20 }`并解构`when`。需要跳转的状态写成`(to) => ({ ... })`，`to.`会自动推导出当前层全部同层兄弟状态。`靠近`在`i.目标距离 <= 5`时切去`to.发呆`，`发呆`在`i.目标距离 > 12`时才切回`to.靠近`——中间5–12m的迟滞区间可以避免角色在边界附近来回抖动。
3. 步骤 3 · 斩击`finish`与受击打断（`03-finish-event.hfsm.ts`）：补齐动作游戏最常见的两种流转——用`clip(0.6)`声明会自己播完的单次动作，播满后顺着`finish: to.待机`自动回落；再在`defineActor`声明`events: ['受击']`，无论正在待机还是挥刀，只要当帧收到受击脉冲，就会被`event.受击(to.硬直)`立刻打断切进硬直。

## 下一步去哪
掌握了`state`、`do`、`watch`（`when`/`event.`）和`finish`之后，就已经拿到了HFSM.TS最核心的骨架。接下来可以按自己的节奏继续深入：

- [继续读进阶教程（04–11）](/ai-study/hfsm/tutorial)：先把黑板`blackboard`、动作序列、多层嵌套冒泡和L2四件套逐个吃透，再拼出完整哨兵与雄火龙`em002` Boss。
- [打开在线IDE亲手搭建与调试](/ai-study/hfsm/playground)：内置IDE默认演练AI与全部阶梯范例，支持**编辑器**与**代码**并列互通（不会写代码也能直接搭状态与条件），配常驻实时流程图、倒计时与全位置断点调试。
- [查阅语法手册](/ai-study/hfsm/spec)：一页看全L0–L2速查表、四条公理与严格5阶段单帧时序。
- [查阅API与运行参考](/ai-study/hfsm/api)：查阅运行器、静态图提取与宿主接口的完整类型签名，或顺手看看[UE5实战（占位）](/ai-study/hfsm/ue5)。
