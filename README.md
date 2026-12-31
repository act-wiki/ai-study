# AI-Explorer · 动作游戏AI架构研究与HFSM.TS在线实践

在线访问：<https://act-wiki.github.io/ai-study/>

AI-Explorer围绕两条独立主线，帮助游戏开发者看懂优秀动作游戏的战斗AI设计，并在浏览器中亲手编写和调试自己的状态机：

1. AI范例（2款完整拆解档 + 9款精简学习档）：按各款游戏原生架构无损呈现战斗AI决策流、距离感知、权重抽招与招式判定，不强行转译为统一脚本。在线版每款游戏精选保留2–3个高教学价值代表样本：
   - 完整拆解档（拆包浏览 + 只读观测Mod + 实机`trace/0`战报 + 滚动叙事拆解 + 战报调试台）：《怪物猎人：崛起》（原初形态爵银龙、雌火龙、轰龙）、《只狼：影逝二度》（苇名弦一郎、巨型忍者枭、狮子猿）
   - 精简学习档（原生正交流图工作台 + 一页架构分析）：《影之刃零》、《鬼武者：剑之道》、《空洞骑士》、《空洞骑士：丝之歌》、《哈迪斯》、《控制：共振 Demo》、《仁王3 Demo》、《忍者龙剑传4》、《绝区零》
2. 动手试试 · HFSM.TS：面向游戏AI的轻量TypeScript层级状态机方案，具备L0–L2全点号类型补全、确定性单帧5阶段执行时序与两级静态检查，提供「层级可视化编辑 + TypeScript代码」并列同步、常驻实时流程图与全位置断点的在线IDE。

## 在线导航直达

- 网站首页：[https://act-wiki.github.io/ai-study/](https://act-wiki.github.io/ai-study/)
- 完整档代表作：[怪物猎人：崛起](https://act-wiki.github.io/ai-study/games/mhr/) · [只狼：影逝二度](https://act-wiki.github.io/ai-study/games/sekiro/)
- 全11款AI范例目录：[AI范例总览](https://act-wiki.github.io/ai-study/games/)
- HFSM.TS上手与演练：[HelloWorld](https://act-wiki.github.io/ai-study/hfsm/) · [进阶教程](https://act-wiki.github.io/ai-study/hfsm/tutorial) · [在线IDE](https://act-wiki.github.io/ai-study/hfsm/playground) · [语法手册](https://act-wiki.github.io/ai-study/hfsm/spec) · [API与运行参考](https://act-wiki.github.io/ai-study/hfsm/api)
- AI / LLM结构化入口：[llms.txt](https://act-wiki.github.io/ai-study/llms.txt) · [HFSM.TS单文件写作包 llms-hfsm.txt](https://act-wiki.github.io/ai-study/llms-hfsm.txt)

## 非商业教学与研究声明

本仓库为AI-Explorer公开在线版（GitHub Pages）静态站点发布产物。本站为独立动作游戏AI架构研究与HFSM.TS教学实践项目，非商业运营，与所涉游戏开发商及发行商无任何官方关联或背书。

站内引用的商业游戏名称、商标、实机定帧及精选教学配置样本均归各自权利人所有，仅在评论与教学研究最小必要范围内使用；本仓库不包含任何商业游戏可执行程序或原始大型资产包。权利人如有异议请通过邮箱`jskyzero@outlook.com`联系，核实后将第一时间移除对应内容。

© 2017-2026 [设计者笔记](https://design.jskyzero.com/) · 原创文稿、图表与HFSM.TS代码保留权利 · 作者：[jskyzero](https://github.com/jskyzero)
