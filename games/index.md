# AI范例

> 拆解多款优秀动作游戏Boss的原生AI架构，分为完整档（含Mod与战报调试）与精简档（拆包逻辑浏览与架构分析）。

## 完整拆解学习项目（2款）

- [怪物猎人：崛起（Monster Hunter Rise）](/ai-study/games/mhr/index.md) — 嵌套思考表 FSM
- [只狼：影逝二度（Sekiro: Shadows Die Twice）](/ai-study/games/sekiro/index.md) — Lua Goal栈 · 概率选招与中断

## 精简学习项目（9款）

- [影之刃零](/ai-study/games/pbz/index.md)（S-GAME · UE 5.7 SGameAI · 全解码）— 基于UE 5.7.4 `SGameAI`反射类型结构还原1,419棵真实BehaviorTree（99.24%覆盖率）、43套`AIStrategyConfig`策略路由与20张`StateTree`，呈现3,852处权重与原厂中文节点名，联动`DefaultSGameAI.ini`四档立回标尺。（覆盖：90敌种（54 Boss）· 1,419棵BT · 43策略路由 · 20状态树）
- [鬼武者：剑之道](/ai-study/games/onimusha/index.md)（CAPCOM · RE Engine v4.2 · 全解码）— 与MHR同门对照：基于`TDB`运行期类型反射整理全26敌人族、500张`app.btable`行为表、42,554行指令与3,572处真实随机权重，原生5页签工作台支持子表原地展开、C#招式反查、米制距离刻度与15条一闪轨道对照。（覆盖：全26敌人族（12 Boss + 3精英 + 11常规）· 500张BTable全解码）
- [空洞骑士](/ai-study/games/hollow-knight/index.md)（Team Cherry · Unity 6 PlayMaker · 全解码）— Unity 6000.0.61f1 PlayMaker事件驱动FSM与多并行状态机协同（全45座神居Boss场景1,490/1,490零误差解码、0处opaque权重），画布默认中文易读并可一键切回原始符号。（覆盖：全45座神居Boss · 无上辐光 · 战斗姐妹 · 斯莱）
- [忍者龙剑传4](/ai-study/games/ng4/index.md)（PlatinumGames × Team Ninja · 攻击决策流）— 基于公开版本可读4,187条AI符号、111,159行CSV与91份`BT_PC/TA`表，默认展开56份Boss/杂兵（`BG_1_1–3_3`与`Em`集群）中文攻击决策流，未展开参数诚实标`opaque`。（亮点：56份中文攻击决策流 · 91份BT表 · 4,187条AI符号）
- [空洞骑士：丝之歌](/ai-study/games/silksong/index.md)（Team Cherry · Unity 6 PlayMaker · 全解码）— 与一代同享PlayMaker多FSM中文易读工作台，全量收录42场核心Boss场景（全部零opaque权重解码），完整呈现2,151个自定义Action、`FsmTemplate`复用与`tk2d`帧事件演进。（覆盖：全42场核心Boss · 蕾丝（159态）· 丝之母 · 失落蕾丝）
- [仁王3 Demo](/ai-study/games/nioh3-demo/index.md)（Team Ninja · Katana Engine · 攻击决策流）— 基于公开试玩版可读符号与双RDB结构整理：默认展开97条`Groupthink`群战防围殴决策流、11节点`KTGLBehaviorTree`与20/20`KIDSGRAPH`图样本，双向对照RDB节点。（亮点：97条Groupthink群战决策流 · 20/20 KIDSGRAPH样本）
- [哈迪斯](/ai-study/games/hades/index.md)（Supergiant · 明文Lua + SJSON · 全解码）— 零解包门槛的Lua协程AI（全量168个战斗AI单位 + 358武器 + 250动画SJSON），不仅覆盖EM1–EM4多阶段Boss，也为全部153个小Boss与杂兵补建`SelectWeapon`五级硬规则攻击决策流。（覆盖：全168 AI单位（19 Boss + 11小Boss + 119杂兵 + 19召唤/基类）· 358武器）
- [控制：共振](/ai-study/games/control-resonant/index.md)（Remedy · Northlight Bonsai · Demo全量）— 基于试玩版`COTR` v3与`0xd34db33f`对象树静态解析：Telekinetic Boss 6阶段`.binfsm`、95棵`.binbt`（默认直进BT画布）、365黑板键与119/119`.bineqs`，画布节点/条件/服务/EQS 100%中文易读。（覆盖：Demo 100%全量 · 6阶段FSM + 95 BT + 119 EQS）
- [绝区零](/ai-study/games/zzz/index.md)（HoYoverse · Unity IL2CPP · 纯静态决策流）— 严格限定纯静态研究：默认展开`NAP ECS`战斗攻击决策流与邦布/伙伴协同流，呈现`BehaviorDesigner`+`StateTreeCore`+`ParadoxNotion`四框架与点位打分管线（加密配置标`opaque`）。（亮点：NAP ECS攻击/协同决策流 · 4大AI框架对照 · 137程序集）

## 边界说明与诚实口径

* 站内统一口径：全站各游戏均按自身原生AI范式无损拆解与呈现，绝不强行转译为统一脚本语言；完整档走五步闭环（拆包界面 → 只读Mod → 实机战报 → 滚动叙事主文 → 战报调试台），精简档聚焦原生拆包工作台与架构分析。

1. 默认展开到攻击与战术决策层（攻击决策展开）：所有游戏拆包工作台默认呈现真实攻击/战术决策细节（入口分流、条件/权重过滤、候选招式/连招与阶段打断），不再停留在宏观4框架构图；宏观架构仍可一键切回对照。
2. 中文易读优先，原始符号可查（双语无损对照）：全部画布节点与边默认显示中文易读主标题与原始符号副标，顶栏提供`中文易读 | 原始符号`切换开关，完整保留原始ID、参数键值与源码行号定位。
3. 尽量全量静态提取，未解参数显式标opaque（全量实测边界）：完整档与精简档尽量按本地客户端全量Boss/AI单位静态提取（空洞骑士45、丝之歌42、哈迪斯168、控制：共振Demo 100%全量），凡因加密或未反序列化而无法实测的数值一律显式标`opaque`，绝不凭空编造。
