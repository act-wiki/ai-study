> 基于Remedy Northlight COTR v3 Demo 100%全量只读拆包（全部95棵BT、1份Boss FSM、119份EQS、88份战斗Luau、365黑板键），剖析Bonsai行为树/阶段FSM三明治架构、画布中文易读双语工作台与艺术家共振体（boss_telekinetic）全流程拆解
# 控制：共振（CONTROL Resonant） （精简档 · 图形工作台）

作为Remedy在2026年推出的《控制》正统续作试玩版，《CONTROL Resonant (Demo)》运行在新一代Northlight引擎（项目代号`heron`）之上。相比前作偏重掩体枪战与投掷的传统架构，本作引入了大量近战连段、反重力异常空间作战与多阶段巨型Boss遭遇战，其底层AI也演化为一套边界清晰的混合范式：站内拆包已实现Demo 100%全量覆盖（并非抽样）——由引擎内置的`bonsai`行为树（全部95棵）与阶段FSM（1份Boss 6阶段状态机）担当决策骨架，经365个黑板键串联冷却、护甲破防与战斗令牌，再用全量119份`.bineqs`空间查询和Mercuna 2D/3D导航处理立体场地与反重力平面，最后通过521份Luau脚本（含88份已提取常量表的战斗脚本）与430份Motion Matching数据库、277份AnimGraph完成演出与动作闭环。

> 交互工作台：直接打开Northlight Bonsai原生拆包浏览器（Northlight Bonsai 4页签图形工作台 · Demo 100%全量覆盖 · 中文易读 | 原始符号（流图 | 距离 | 参数 | 源码））
> 全量收录Demo实装的全部95棵BT + 1份Boss FSM + 119份EQS + 88份战斗Luau（并非抽样），并已完成画布100%中文易读双语升级：艺术家共振体6阶段FSM、3,545个BT节点、4,668条条件装饰器、812条服务挂载、365个黑板键与916项EQS任务均默认以中文易读主标题 + 原始符号副标呈现，支持顶栏一键切换`中文易读 | 原始符号`。
> 入口：[进入Bonsai行为树浏览器 →](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic&tab=bt)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | Remedy Entertainment · Northlight引擎（项目代号`heron`，反射清单含3,770个RTTI类，其中AI/Combat相关783个） |
| 归档与序列化格式 | `COTR` v3（`base-generic.rmdtoc` + `stream0-generic.rmdtoc` LZ4分块，共134,225份通用资产）；AI资产统一采用`0xd34db33f` v2自界定嵌套对象树 |
| 原生AI核心模型 | Demo 100%全量覆盖（非抽样）：`bonsai`行为树（全部95份`.binbt`，含3,545个BT节点、4,668条条件装饰器、812条服务挂载）+ 阶段有限状态机（1份`.binfsm`，6态10转移）+ 环境空间查询（119/119份`.bineqs`全量递归解码，含916项EQS任务，`undecodedEqsPaths = []`）+ 365个去重黑板键 |
| 脚本与动作底盘 | 内嵌Roblox Luau v6字节码（全Demo 521份`.binlua`，其中88份战斗/Boss/AI脚本完成只读常量表与`nl_*` API扫描）+ 430份`.binmotiondb`（26.57 MB，Motion Matching）+ 277份`.binanimgraph`（4.54 MB）+ 8,028份`.binanimclip` |
| 导航与空间支撑 | Mercuna 2D地面网格（68份`.binmnav`）+ Mercuna 3D空中八叉树导航（68份`.binmnav3d`），支持抛物线跳链、高程分层与反重力行走平面法向比对 |
| 站内交付口径 | 精简档（静态只读拆包，不做游戏内Mod与实时战报录制）：提供本文深度架构剖析与4页签图形化[Bonsai原生浏览器](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic&tab=bt)（默认直入行为树BT，节点可一键钻入原版6阶段FSM）；全Demo 95 BT + 1 FSM + 119 EQS + 88战斗Luau 100%全量入库，画布默认「中文易读 \| 原始符号」双语显示，支持顶栏一键切换 |

## Northlight `bonsai` × `heron` 分层架构

把试玩版反射元数据中的783个AI/Combat RTTI类与全部215份递归解码的`.binbt`/`.binfsm`/`.bineqs`交叉比对，可以看到Remedy将引擎通用AI与项目专属战斗业务切成了边界明确的两层：

1. 通用引擎层（`bonsai::` / `content::BehaviorTree*` / `content::FiniteStateMachine*` / `content::EQS*`）：负责图执行引擎、黑板属性路径（`content::BonsaiPropertyPath`）、通用控制流节点（Selector/Sequence/RandomSelector/Parallel/Loop/Reference/ChildTree）、冷却服务（`CountdownService`）、卡位检测（`StuckDetectionService`）、群体攻击令牌（`TicketUserDecorator`）以及2D/3D EQS打分管线。这一层不绑定具体敌人或关卡规则。
2. 项目战斗层（`heron::` / `contentgame::`）：向Bonsai注册本作独有的行为任务、服务与装饰器，包括近战连段（`BehaviorTreeUseMeleeNode`、`AIMeleeCombo`）、投射物序列发射（`ProjectileLaunchService`、`ProjectileCanReachTargetDecorator`）、激光预警与实伤光束（`BeamEmitterService`）、重力异常贴壁与抛物线跃击（`RetainGravityAnomalyService`、`MovePlaneUpComparisonDecorator`、`GenerateArchedAirPathBTNode`、`FlyAlongPathBTNode`）、处决接管（`ExecutionNode`）以及场地危害区生成（`EqsEntitySpawnerService`）。

这两层之间通过两座桥梁松耦合协作：一是[365个黑板属性路径](/ai-study/games/control-resonant/browser?tab=params)（所有`BonsaiPropertyPath`按字符串键名读写），二是`LuaEventDecorator` / `CallScriptDecorator`（BT与FSM节点进入或退出时向Luau脚本发射具名事件，例如`phase_one`、`show_health_bar`、`unhide_weakpoint`、`start_fly_to_high_point`，再由角色或竞技场脚本通过`knowledge_property_bool`/`knowledge_property_position`反向写回黑板状态与世界坐标）。

## `0xd34db33f` v2 二进制树与 `type_hash` 反射机制

Northlight把`.binbt`、`.binfsm`、`.bineqs`统一序列化成一种极其便于离线解析的自界定嵌套对象树，每个对象固定携带20字节头：

```text
+0x00  uint32  magic     = 0xd34db33f  (小端 3f b3 4d d3)
+0x04  uint32  formatVer = 2
+0x08  uint32  byte_len  = 本对象（含全部嵌套子对象）的总字节跨度
+0x0c  uint32  type_hash = CRC32(IEEE 802.3, lowercase(C++限定类名))
+0x10  uint32  cls_ver   = 类序列化版本号
+0x14  ...     字段载荷与递归嵌套的 0xd34db33f 子对象
```

对照引擎RTTI清单与装饰器/服务基类内嵌的编辑器标签串，可以确认`type_hash`正是对小写C++反射限定类名（如`content::behaviortreerootnode` → `0xdb6b6dc9`、`content::bonsaipropertypath` → `0x07a69e60`、`content::finitestatemachinestatenode` → `0xdf265749`）求IEEE CRC32。当前[源码与RTTI视图](/ai-study/games/control-resonant/browser?actor=fsm_boss_telekinetic_states&tab=source)登记的131个唯一`type_hash`口径如下：

- 126个经CRC32精确核实（`verified`），覆盖全部组合节点、任务节点、条件/写入装饰器、后台服务与主流EQS评分任务；
- 4个按父子继承与二进制载荷结构推断（`inferred`）：`0x15981bae`（`.binbt`资源句柄槽）、`0x1d79fbfe`（`.binfsm`资源句柄槽）、`0x5b130496`（`.bineqs`资源句柄槽）均固定64字节包裹单个`r::ResourceId`，以及`0x3f102fb1`（`EQSDotCompareTask`到`EQSTask`的中间基类，在全量119份EQS中现于全部10份镜头点积查询内）；
- 1个保持`opaque`：`0x9d622431`（在`PanicService`内部成对出现30次，每段32字节含单个浮点参数`2.5`/`5`/`6`/`8`，确切C++结构名尚未从RTTI命中）；
- 全量补齐剩余104份`.bineqs`后，原始对象树内还检出3个尚未入表`typeHashGlossary`的专项EQS任务哈希，均保留内嵌英文任务标签：`0x120fe10e`（21份地面刷怪查询，标签`moveplane comparison task`，读取`ThreatPositionUpDirection`）、`0x9fdb4cd9`（6份游侠/治疗者查询，标签`path distance - deprioritize jumps`）与`0x163460dc`（1份`eq_vending_machine_run`，标签`path preferred distance task`，浮点参数`35 / 10 / 2`）。

在全量215份递归解码文件里，除`helpers_missing_tree`和Boss FSM外的213份`.binbt`/`.bineqs`均满足根对象末尾`strings`数组由`N`个设计师节点名与`N`个GUID严格等长拼接，并与树内全部`content::GraphNode`（`0xd90ccdca`）按DFS前序一一对应。正因为这一特性，站内浏览器既能无损保留编辑器原始节点名与反射符号，又在此之上完成了画布100%中文易读双语升级——Boss 6阶段FSM、3,545个BT节点、4,668条条件装饰器、812条服务挂载、365个黑板键与916项EQS任务均默认以中文易读主标题 + 原始符号副标呈现，顶栏支持一键切换`中文易读 | 原始符号`。

## 365 黑板、119 全量 EQS 与 Luau / MotionDB 表现闭环

### 1. 365 个黑板键：替代硬编码的通信总线

全库365个去重Blackboard键承担AI内部通信总线职责，在浏览器[参数页](/ai-study/games/control-resonant/browser?tab=params)可按分类与读写模式（`R`/`W`/`RW`）反查每一棵关联树。按职责可归纳为四类模式：

- 集中冷却计时：主行为树通常在根部或高层Selector挂接单个`CountdownService`，每帧统一递减多个整型冷却键（如`ShootingCooldown`、`StompCooldown`、`BigProjectileCooldown`、`DamageZoneCooldown`），招式分支只需用`DecoratorIntCondition`判零并在出手时经`SetIntKnowledgePropertyDecorator`重填，避免叶子节点各自维护计时器。
- 跨敌种机制开关：护甲、部位破坏与精锐绝招都以布尔/计时键驱动行为树分流。例如希斯隐士（[`bt_hermit`](/ai-study/games/control-resonant/browser?actor=bt_hermit&tab=bt)，375对象）以`ArmorWasDestroyed`标记破甲后的战术切换；希斯追猎者·精锐（[`bt_pursuer_mini_boss`](/ai-study/games/control-resonant/browser?actor=bt_pursuer_mini_boss&tab=bt)，633对象）用`BladestormCooldown`/`BladestormActive`/`BladestormDuration`驱动并行突进与`HitService("slash")`；希斯运输者·精锐（[`bt_blob_miniboss`](/ai-study/games/control-resonant/browser?actor=bt_blob_miniboss&tab=bt)，1022对象）则借`WeakSpotDestroyed`与`NumberOfMiniBlobs`控制破防与召唤上限。
- 群体节奏令牌：常规敌兵普遍挂载`TicketUserDecorator`申请`melee`、`shoot_heavy`、`shoot_fodder`、`leap`等战斗令牌，从系统层限制同屏多怪同时发起高频强袭。
- 目标感知代理：`PrimaryTarget.Distance`、`PrimaryTarget.AimPosition`、`PrimaryTarget.HasLoF`、`PrimaryTarget.LastGroundPosition`、`PrimaryTarget.NormalizedDirectionTo`等点号路径直接读取感知组件，供BT装饰器、Aim服务与EQS共用。

### 2. 119/119 全量 `.bineqs` 空间查询全景

补充拆包已完成Demo内全部119份`.bineqs`的对象树递归解码（100%覆盖，`undecodedEqsPaths = []`），在浏览器[距离页](/ai-study/games/control-resonant/browser?actor=eq_stuck_teleport&tab=distance)可逐项查看2D采样环预览、锚点黑板键与过滤评分管线。按顶层生成方式统计，119份查询清晰落入三类管线：

- 2D地面网格采样（71份，`EQSDynamicGridGeneratorNode`）：以目标或自身为中心展开水平采样点阵（如`eq_brute_melee_position`为半径4m/步长1m、`eq_artillery_reposition`为35m/2m、`eq_stuck_teleport`为40m/2.5m）；部分复杂查询会串联双层2D网格（如[`eq_ranger_follow_gravity_anomaly`](/ai-study/games/control-resonant/browser?actor=eq_ranger_follow_gravity_anomaly&tab=distance)先以65m/4m粗采样再叠0.5次级网格）。
- 3D空中体积采样（27份，`EQSDynamic3DGridGeneratorNode`）：专供飞行与悬停单位配合Mercuna 3D导航使用（如[`eq_unstuck_flying_enemies`](/ai-study/games/control-resonant/browser?actor=eq_unstuck_flying_enemies&tab=distance)半径30m/步长4m、[`eq_seekers_circle_target`](/ai-study/games/control-resonant/browser?actor=eq_seekers_circle_target&tab=distance)、[`eq_drifter_reposition`](/ai-study/games/control-resonant/browser?actor=eq_drifter_reposition&tab=distance)）。
- 无网格直评分（21份，`EQSRootNode → EQSScoreNode`）：用于遭遇战刷怪点筛选（如`eq_artillery_spawn`、`eq_generic_fast_melee_ground_spawn`），直接对外部传入候选点执行安全区、预约间隔、高程与反重力法向过滤。

全量119份文件共挂载916次`EQSTask`实例，最高频的空间约束依次是：欧氏距离裁剪/偏好（116份，其中线性裁剪99份、偏好距离81份、随机距离45份）、导航区修饰`EQSNavMeshModifierTask`（111份）、远离队友已预约点`EQSKeepDistanceFromReservedPositionsTask`（89份）、夹角评分`EQSAngleCompareTask`（66份）、高程差`EQSElevationTask`（54份）、遭遇战边界`EQSInEncounterAreaTask`（48份）、视线检测`EQSLineOfSightTask`/`EQSLosTask`（各40份）、绝对高度`EQSHeightTask`（15份）、危险区规避`EQSHazardFieldTask`（13份）与镜头点积盲区测试`EQSDotCompareTask`（10份）。

| 空间场景家族 | 代表性 EQS 资产（直达距离页） | 网格与锚点实测 | 关键评分与过滤机制 |
| --- | --- | --- | --- |
| 镜头盲区脱困 | [`eq_stuck_teleport`](/ai-study/games/control-resonant/browser?actor=eq_stuck_teleport&tab=distance)（52对象） | 2D网格 `40m / 2.5m` · `PrimaryTarget.LastGroundPosition` | `camera dot compare task`（参数`-1`，读`CameraPosition`/`CameraDirection`）优先玩家背后盲区；叠加45°夹角、距镜头7m与7.1–15m裁剪、4m避预约点、避危险区与`los` |
| 近战包抄与贴身 | [`eq_brute_surround_target_ground`](/ai-study/games/control-resonant/browser?actor=eq_brute_surround_target_ground&tab=distance)（43对象）<br>[`eq_brute_melee_position`](/ai-study/games/control-resonant/browser?actor=eq_brute_melee_position&tab=distance)（39对象） | 2D网格 `12m / 2m` 与 `4m / 1m` · `PrimaryTarget.LastGroundPosition` | 围攻圈剔除4m内过近点并偏好8m环带、裁剪120°/优选60°扇区；贴身位缩至4m网格与80°裁剪；两者均强制与队友预约点保持3m间隔防叠人 |
| 远程炮击与狙击 | [`eq_artillery_reposition`](/ai-study/games/control-resonant/browser?actor=eq_artillery_reposition&tab=distance)（48对象）<br>[`eq_sniper_reposition_far`](/ai-study/games/control-resonant/browser?actor=eq_sniper_reposition_far&tab=distance)（43对象） | 2D网格 `35m / 2m` 与 `35m / 3m` | 炮击单位剔除玩家10m内点、偏好25m距离并叠高程差与`lof to player`；狙击手偏好30m距离并串联`elevation task`与`height task`抢占高点 |
| 拟态掩体与避跳 | [`eq_ranger_fake_cover`](/ai-study/games/control-resonant/browser?actor=eq_ranger_fake_cover&tab=distance)（46对象） | 2D网格 · `ActualPosition` | 用`[gen] no line of sight task`（`1.2`）搜寻无视线遮蔽点，叠加4m避预约与`0x9fdb4cd9`（`path distance - deprioritize jumps`）抑制高频翻越跳跃，与`eq_ranger_fake_cover_out_of_cover`成对切换 |
| 3D空中与重力平面 | [`eq_seekers_circle_target`](/ai-study/games/control-resonant/browser?actor=eq_seekers_circle_target&tab=distance)（32对象）<br>[`eq_ranger_follow_gravity_anomaly`](/ai-study/games/control-resonant/browser?actor=eq_ranger_follow_gravity_anomaly&tab=distance)（44对象） | 3D网格 · `ActualPosition`<br>双层2D网格 `65m / 4m → 0.5` | 追踪球用`air reservation distance task`与`preferred elevation task`（`5 / 2 / 7 / 3`）维持悬停高程带；21份地面刷怪查询用`0x120fe10e`（`moveplane comparison task`）核对`ThreatPositionUpDirection`反重力行走平面 |
| 艺术家Boss专属 | [`eq_boss_telekinetic_move_away`](/ai-study/games/control-resonant/browser?actor=eq_boss_telekinetic_move_away&tab=distance)（40对象）<br>[`eq_boss_telekinetic_debris_stuck`](/ai-study/games/control-resonant/browser?actor=eq_boss_telekinetic_debris_stuck&tab=distance)（34对象）<br>[`eq_boss_telekinesis_debris_spawn_damage_zone`](/ai-study/games/control-resonant/browser?actor=eq_boss_telekinesis_debris_spawn_damage_zone&tab=distance)（32对象） | 2D网格 · `ActualPosition` | 后撤查询增加相对`ArenaCenter`的50m场地裁剪防止退界；卡位脱困接入`PlayerCameraPosition`/`PlayerCameraDirection`盲区点积、4m预约距与`-10`危险区惩罚；三阶段伤害区刷点结合距离与目标法向夹角生成 |

### 3. Luau v6 战斗脚本常量表与 MotionDB / AnimGraph 表现衔接

全Demo共有521份`.binlua`（Luau v6字节码），本次从战斗、AI角色、关卡Boss与投射物目录中筛选出88份核心脚本，对其常量表与引擎API符号做了静态只读扫描（86份提取出明文常量表，另2份35B空桩，不反编译也不执行VM指令），完整结果可在浏览器[参数页 → Luau 战斗脚本常量](/ai-study/games/control-resonant/browser?tab=params)检索：

- 引擎能力接口（`nl_*`）：88份脚本中出现频次最高的是事件注册`nl_add_event_handler`（71份）、流式加载检查`nl_is_streamed_in`（47份）、音频触发`nl_audio_post_event`（42份）、跨脚本调用`nl_call_function`（39份）、玩家与坐标读取`nl_player`/`nl_world_position`（各38份）、定时事件`nl_add_timed_event`（32份），以及特效与动画控制`nl_particle_system_create`（18份）、`nl_gfx_graph_float`（17份）、`nl_anim_param_float`（11份）、`nl_spawn_bundle`（9份）。
- 行为树事件回流：36份战斗脚本显式调用`add_behavior_tree_event_handler`接收Bonsai发出的具名事件，并成对监听`ai_spawning_started`/`ended`（25/22）、`faltered_start`/`end`（26/25）、`seize_target_started`/`ended`（22/14）、`ai_melee_started`/`ended`（14/14）与`combat_transition`（14）等标准战斗回调。当部位被击破或关卡节点就绪时，脚本通过`knowledge_property_bool`（如`leviathan_weakspot_script`写`WeakSpotDestroyed`、`ranger_script`写`Seized`）或`knowledge_property_position`把状态写回黑板，再由上层BT/FSM消费。
- 动作匹配与动画图底层：上层BT发出移动或技能请求后，落地表现交由430份`.binmotiondb`（总计26.57 MB，全部位于`data/animations/motionmatching/heron/`）与277份`.binanimgraph`（总计4.54 MB）承接。这两类Northlight专有压缩动画资产不含反射TypeTree，二进制表体保持`opaque`边界，仅收拢路径、体量与静态可读符号。但从可读符号仍可清晰看到BT与动画图的直连通道：例如艺术家Boss的`tkdebris_main.binanimgraph`（25,066 B）直接暴露`ability_storm`、`abilitystormfloat`、`abilitystormshooting`、`RagdollKeyframed`等参数，旁挂`tkdebris_ability_storm_move_db.binmotiondb`（75,112 B）与`tkdebris_dmg_fullbody_db.binmotiondb`（4,616 B）两份运动匹配库，以及`tkdebris_add_damage`、`tkdebris_body_aim`、`tkdebris_lookat`、`tkdebris_cloth`、`tkdebris_blink`、`tkdebris_ragdoll`六张辅助动画图，让上层行为树无需维护繁琐的步态与转身子状态。

## 典型 Boss 案例剖析：艺术家共振体（`boss_telekinetic`）

在Demo本地化与资产线索中，`boss_telekinetic`对应市中心区的核心共振体Boss——官方中文名「艺术家」（`BOSS_DEBRIS` / `DELUXE_MM_TK_TELEKINETIC: 艺术家共振体`，档案编号`RE-ZD`）。它的AI横跨1份`.binfsm`、8份`.binbt`、3份专属`.bineqs`以及5份直接联动的战斗/竞技场`.binlua`，完整展示了Northlight最具特色的「BT → FSM → BT三明治架构」。

### 1. 顶层总控树：[`bt_boss_telekinetic.binbt`](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic&tab=bt)（503对象，29图节点，64黑板键）

Boss的真正入口并不是FSM，而是外层总控行为树`bt_boss_telekinetic.binbt`。它的根`global state selector`承担两件跨阶段全局事务：

- 挂接单个`CountdownService`同时驱动9条全局倒计时：`ShootingCooldown`、`StompCooldown`、`RepositionCountdown`、`SeekersCooldown`、`PatternCooldown`、`SwipeCooldown`、`BigProjectileCooldown`、`DamageZoneCooldown`、`DamageZoneBlockTimer`。
- 按严格自左向右的优先级拦截高优中断：`variable init`（一次性初始化40余个黑板键） → `if dead, do nothing` → 全局反应选择器（`waiting for timeline`过场等待、`execution`玩家处决、`damage reaction`受击、`falling`+`landing animation`坠落落地、`non-lethal falter`与常规`falter`硬直、`suspended`悬浮受控） → 最后才把常规战斗控制权交给`BehaviorTreeReferenceNode("fsm")`，即中层阶段状态机`fsm_boss_telekinetic_states.binfsm`。

把全局中断与倒计时留在外层BT、把不可逆阶段切换交给中层FSM的拆法十分克制：无论Boss处于一阶段、二阶段还是三阶段，被打入硬直、处决或切入过场时间轴时，外层Selector都能立刻抢占，无需在每个阶段BT内重复铺设受击分支。

### 2. 中层 6 阶段状态机：[`fsm_boss_telekinetic_states.binfsm`](/ai-study/games/control-resonant/browser?actor=fsm_boss_telekinetic_states&tab=fsm)（142对象）

对`.binfsm`原始连接段核实后，6个`FiniteStateMachineStateNode`与10条转移边（6条常规推进 + 4条`idle`直达捷径）的拓扑关系如下；点击任一状态卡片可直接跳转对应阶段行为树画布：

  
    
      Northlight FiniteStateMachineData · 142 对象
      fsm_boss_telekinetic_states.binfsm（6 状态 / 10 转移）
    

    
      主线推进 (6)
      idle 跳关捷径 (4)
      入态 Lua 事件
      [在画布打开 FSM →](/ai-study/games/control-resonant/browser?actor=fsm_boss_telekinetic_states&tab=fsm)
    

  

  
    
      
        Entry
        →
        [State #0
            入口枢纽 / 路由
          
          idle
          `bt_boss_telekinetic_idle` · 11对象 · 默认开局或读档分流](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_idle&tab=bt)
      

      
        
        BossPhase == 0
        ↓
      

      [State #4
          开战前序
        
        intro
        `bt_boss_telekinetic_intro` · 19对象 · 置位`IntroStarted`、发`show_health_bar`并锁定瞄准](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_intro&tab=bt)
      
        
        !IsTimelineActive &amp;&amp; InCombat
        ↓
      

      [State #5
          Phase 1
          Lua: phase_one
        
        first phase
        `bt_boss_telekinetic_projectile_phase` · 584对象 · 9m近战4连段 + 0.9/0.8血线逐层解锁弹幕](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_projectile_phase&tab=bt)
      
        
        Health ≤ 0.7 (70%)
        ↓
      

      [State #3
          Phase 2
          Lua: phase_two
        
        projectile storm
        `bt_boss_telekinetic_projectile_storm` · 204对象 · 升空10s → 33s弱点蓄力窗 → 2s瞄准 + 18s终极弹幕](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_projectile_storm&tab=bt)
      
        
        ProjectileStormDone == true
        ↓
      

      [State #2
          Phase 3
          Lua: phase_three
        
        final phase
        `bt_boss_telekinetic_final_phase` · 581对象 · 取消血线锁 + 30m强化投射物 + 20m念力碎屑伤害区](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_final_phase&tab=bt)
      
        
        IsDead == true
        ↓
      

      
        [State #1
            终结阶段
          
          death
          `bt_boss_telekinetic_death` · 8对象 · 等待死亡演出收尾](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_death&tab=bt)
        
          on fsm state completed
          →
          ExitNode
        

      

    

    <aside class="crShortcutLane" aria-label="idle 枢纽4条直达捷径">
      
        
        idle 枢纽直达捷径（4 条）
      

      除常规`BossPhase == 0`进入`intro`外，State #0保留4条跳关出边，兼顾读档恢复与关卡调试断点：

      
        [!IsTimelineActive && BossPhase == 1
          → first phase (#5)](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_projectile_phase&tab=bt)
        [BossPhase == 2
          → projectile storm (#3)](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_projectile_storm&tab=bt)
        [BossPhase == 3
          → final phase (#2)](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_final_phase&tab=bt)
        [IsDead == true
          → death (#1)](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_death&tab=bt)
      

      
        
          驱动本 FSM 的 6 个黑板键
          [反查读写 →](/ai-study/games/control-resonant/browser?tab=params)
        

        
          `BossPhase`
          `Health`
          `InCombat`
          `IsDead`
          `IsTimelineActive`
          `ProjectileStormDone`
        

      

    </aside>
  

Remedy把`idle`设计为默认路由与读档/测试断点共用的枢纽态（按`BossPhase == 0/1/2/3`和`IsDead`直达各阶段），而正常流程则沿`intro → first phase → projectile storm → final phase → death → ExitNode`单向推进，并在三个战斗主体阶段入口经`LuaEventDecorator`向脚本层广播`phase_one`/`phase_two`/`phase_three`。

### 3. 底层分阶段行为树、Boss EQS 与 Luau 脚本闭环

- 入场态（[`bt_boss_telekinetic_intro`](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_intro&tab=bt)，19对象）：切换导航模式、置位`IntroStarted`、触发`show_health_bar`，并启动`AimService`持续盯住`PrimaryTarget.AimPosition`；与此同时`barrage_boss_intro_controller.binlua`托管开场过场时间轴`barrage_boss_intro_timeline`与跳过逻辑，结束后移交一阶段。
- 一阶段投射压制（[`bt_boss_telekinetic_projectile_phase`](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_projectile_phase&tab=bt)，584对象）：入场先消费`DoCombatTransition`发`start_first_phase`并甩出一发开场`launchsequence_big`。主循环里若玩家贴身进入`PrimaryTarget.Distance ≤ 9m`且`StompCooldown`就绪，则进入`RandomSelectorNode`从4套近战连段（`aistomp→aiswipe→aistomp`、`aistomp→aiswipe→aiswipe`、`aiswipe→aiswipe`、`aistomp→aiswipe`）中随机抽选反击；当`RepositionCountdown`到期时调用[`eq_boss_telekinetic_move_away`](/ai-study/games/control-resonant/browser?actor=eq_boss_telekinetic_move_away&tab=distance)，在相对`ArenaCenter` 50m的场地圆内拉开安全距。远程攻击按血量阶梯加码：`Health`过`0.9`线开放20m内`launchsequence_big`重型投射物（由`projectile_boss_telekinetic_big.binlua`处理落点冲击波`iw_boss_telekinetic_debris_car_projectile_impact`），过`0.8`线解锁`launchsequence_1`水平弹幕、`launchsequence_seekers`追踪弹（射程40m）与`launchsequence_2`进阶弹幕。
- 二阶段弹幕风暴（[`bt_boss_telekinetic_projectile_storm`](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_projectile_storm&tab=bt)，204对象）：血量触及`0.7`转场后，Boss先锁`DisableFullBodyDamage`防常规受击打断，调用脚本`hide_platforms`与Lua事件`toggle_mouth_blocker`，随后读取由`barrage_boss_arena_script.binlua`写入黑板的`AbilityPositionAir`（`super_attack_air`）升空（`tkdebrisabilitystormmove`，上限10s，对应`tkdebris_ability_storm_move_db.binmotiondb`）。紧接着进入长达33s的`wait - charge ability`高潮博弈窗口：向`boss_telekinetic_debris_script.binlua`发出`unhide_weakpoint`并置位动画参数`weakpointrevealed`暴露弱点，同时驱动`unhide_platforms`/`vfx_destroy_platforms`操控场地平台；若玩家未能在蓄力期打断，则在`hide_weakpoint`（1s）后发`projectile_storm_start`，经2s瞄准前摇进入18s终极弹幕轰炸（`abilitystormshooting` + `launchsequence_ultimate`，弹体破碎与物理初速度由`projectile_boss_telekinetic_storm.binlua`接管）。收尾播放`tkdebrisabilitystormcompleted`落地并置位`GroundedMode`与`ProjectileStormDone = true`，交回FSM切入终局。
- 三阶段终局强化（[`bt_boss_telekinetic_final_phase`](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_final_phase&tab=bt)，581对象）：顶层先检视`WeakPointDestroyed`（来自`boss_telekinetic_debris_script`与`barrage_boss_arena_script`的`on_destroyed_weakpoint`回调）与`WeakPointStun`兑现破防硬直收益；常规招式彻底取消一阶段的0.9/0.8血量门槛，EQS脱离范围扩展至20m并在移动中开关`damage_zone_timer_on/off`，重型投射物升级为30m射程的`aiprojectile2` + `launchsequence_big_2`（持续参数由3升至5）。同时新增`EqsEntitySpawnerService`调用[`eq_boss_telekinesis_debris_spawn_damage_zone`](/ai-study/games/control-resonant/browser?actor=eq_boss_telekinesis_debris_spawn_damage_zone&tab=distance)在玩家周边20m内刷出念力碎屑持续伤害区，由`telekinesis_debris_damage_zone_script.binlua`接管预警延迟`zone_activation_delay`、持续时长`zone_duration`与盒体/球体碰撞检测（`nl_test_box_point`/`nl_test_sphere_sphere`），受`DamageZoneCooldown`与`DamageZoneBlockTimer`双计时器节流。
- 卡位防白嫖子树（[`bt_boss_telekinetic_debris_stuck`](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic_debris_stuck&tab=bt)，107对象）：在一阶段与三阶段均作为`stuck behavior`被外部引用。一旦`StuckDetectionService`将`StuckState`置非零，Boss先在15m内随机发射`launchsequence_1`/`launchsequence_2`压制玩家，随后关闭避障并调用专属[`eq_boss_telekinetic_debris_stuck`](/ai-study/games/control-resonant/browser?actor=eq_boss_telekinetic_debris_stuck&tab=distance)（结合玩家镜头点积盲区、4m避预约与`-10`危险区惩罚）执行脱困移动。

## 边界说明与诚实口径

* 边界说明：本文分析基于《CONTROL Resonant (Demo)》（Remedy · Northlight Bonsai）PC试玩版100%全量静态只读解码快照，完整涵盖全部95棵`.binbt`（3,545节点、4,668装饰器、812服务）、1份Boss 6阶段`.binfsm`、119/119份`.bineqs`、365个黑板键与88份战斗Luau常量表；完整行为树与EQS见[拆包浏览器 → 行为树与RTTI](/ai-study/games/control-resonant/browser?actor=bt_boss_telekinetic&tab=bt)。

1. 试玩版实装范围边界（Demo 100%全量）：本页与工作台仅覆盖PC公开试玩版已实装登场的AI行为树、艺术家Boss阶段状态机与空间查询配置，支持画布`中文易读 | 原始符号`一键切换，不涉及非试玩版实装条目。
2. EQS与type_hash核实口径（126 verified · 4 inferred · 1 opaque）：119/119份`.bineqs`已实现100%对象树递归解码（`undecodedEqsPaths = []`）；`catalog.json`登记的131个唯一哈希中126个经IEEE CRC32精确核实，4个为结构/继承推断，`PanicService`内部的`0x9d622431`（30次出现）诚实保留为`opaque`；全量补齐EQS后新检出的3个专项任务哈希（`0x120fe10e`、`0x9fdb4cd9`、`0x163460dc`）保留原始哈希与内嵌编辑器标签，尚未完成CRC32入表核实。
3. Luau指令与动作资产边界（无反射TypeTree）：全Demo 521份`.binlua`当前针对88份战斗/AI/Boss脚本提取了只读Luau v6字符串常量表与`nl_*` API符号，未对Luau VM指令反编译，其余非战斗脚本未入站内快照；430份`.binmotiondb`（26.57 MB）与277份`.binanimgraph`（4.54 MB）因无反射TypeTree，二进制表体如实标为`opaque`，仅保留路径、体积与静态可读符号清单。
4. 纯静态只读交付边界（精简档定位）：本作按AI-Explorer精简档收口，不做游戏内调试Mod，也不接入实时战报录制与场地回放；全文及浏览器内全部结论均来自静态二进制只读快照。
