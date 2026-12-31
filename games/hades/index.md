> Supergiant《Hades》全量168个战斗AI单位（主线Boss、EM3、九头蛇、区域小Boss与四大地图常规/精英怪）拆解：明文Lua协程循环、33个索引AI与转阶段函数、AIStages与非多阶段攻击决策流图、SelectWeapon五级硬规则选招、358招式与250条SJSON动画、原生px空间射程体系及冥王哈迪斯EM4深度剖析
# 哈迪斯（Hades） （精简档 · 图形工作台）

和《怪物猎人：崛起》层层压栈的思考表FSM不同，也和《只狼》靠概率打分与高频Interrupt抢占驱动的Goal栈不同，Supergiant Games在《Hades》里给出了一套极其克制、完全明文的数据驱动Lua协程架构：没有可视化状态连线图，也没有庞大的行为树节点编辑器，整套高节奏动作Boss战斗全靠4619行`EnemyAI.lua`及配套转场脚本、结构化Lua数据表与SJSON物理/动画层三者清晰分工撑起来。

> 交互工作台：进入《哈迪斯》5页签图形拆包浏览器（Supergiant 5页签原生图形工作台 · 全量168战斗单位 · 358招式 · 33协程函数 · 250动画切片 · 官方简中译名）
> 在「流图 · 招式 · 距离 · 参数 · 源码」5视图中完整浏览主线Boss、EM3、九头蛇、区域小Boss与四大地图常规/精英怪，实时切换常规与极限措施EM1–EM4。多阶段Boss展示阶段与连段图，153个非多阶段小Boss与常规敌兵自动投影为「攻击决策流图」（`AttackerAI`/`AggroAI` → `SelectWeapon`五级硬规则选招 → 候选招式与派生连段）；画布默认「中文易读 | 原始符号」双语显示，全库362个招式ID、168个单位与全部协程100%附中文易读主标题与原始ID副标，支持画布顶栏一键切换。
> 入口：[打开哈迪斯图形工作台 →](/ai-study/games/hades/browser?actor=Hades&tab=flow)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | Supergiant Games · 自研引擎（C++底层移动/碰撞/事件通知 + 明文Lua 5.2脚本 + 明文SJSON数据表） |
| 发售与版本形态 | 2020年正式发售（PC/主机），战斗脚本、物理武器与动画配置以完全明文形式置于`Content/Scripts/*.lua`与`Content/Game/*/*.sjson` |
| 全游戏拆包规模 | 共4765个文件，含97个Lua脚本、288个SJSON配置；`EnemyData.lua`收录208个敌人条目、`WeaponData.lua`收录607条招式/弹道/效果配置、`EnemyWeapons.sjson`含484条物理武器、`EnemyProjectiles.sjson`含304条弹道、`EnemyData.lua`含142处极限措施（EM）覆写 |
| 原生AI核心模型 | 多阶段总控协程（`StagedAI`）+ 通用战斗循环（`AttackerAI`/`AggroAI`/`DoAttackerAILoop`）+ 五级硬规则选招器（`SelectWeapon`）+ SJSON物理/弹道/动画层解耦 |
| 原生时间与空间单位 | 时间严格保留秒（`s`，如`PreAttackDuration`、`FireDuration`、`Fuse`、`durationSec`）；空间保留2D等距世界像素单位（`px`，如`AIAttackDistance`、`MaxPlayerDistance`、`WeaponRange`、`DamageRadius`），不做跨单位换算 |
| 当前站内交付 | 精简档交付：本篇深度架构拆解 + 全屏[Hades原生图形拆包工作台](/ai-study/games/hades/browser?actor=Hades&tab=flow)（收录全量168个战斗AI单位：8主线Boss、2 EM3形态、9九头蛇变体、11区域小Boss、119四大地图常规/精英怪与19召唤物/基类模板；358条完整招式配置含295条武器物理/250条弹道SJSON；33个索引Lua核心与转阶段函数；250条展开继承链的SJSON动画切片；接入104条官方简中译名并支持全画布「中文易读 \| 原始符号」双语切换，非多阶段小Boss与常规怪自动投影为攻击决策流图）；精简档不做游戏内Mod与实时战报录制 |

## 内部AI架构：为什么《Hades》不用传统状态机或行为树

读完`Content/Scripts/EnemyAI.lua`（4619行、99个函数）及配套的转场演出脚本，会发现Supergiant团队把「用顺序协程写清动作节拍」做到了极致。传统FSM在面对「追击超时后绕障加速→超距先闪现→攻击前50%概率侧闪→蓄力末段白闪并现形→连射3发等弹道落地→后摇期间检查血线切阶段」这类动作细节时，极易产生状态爆炸与满屏回边；而行为树又需要每帧重评黑板节点。

《Hades》的解法是把整套Boss战斗拆成职责截然不同的四层——脚本层管顺序节奏与硬规则，SJSON层管位移冲量、弹道判定与精灵帧序列：

  
    
      
        LAYER 1 · 阶段调度
        `StagedAI(enemy)`
        EnemyAI.lua L4217–L4364
      

      [查看EM4阶段流图 →](/ai-study/games/hades/browser?actor=Hades&tab=flow&em=1)
    

    按序遍历`AIStages`，实时合并`PactDataStage`极限措施差分、增删`WeaponOptions`，并在血线或清怪哨兵触发时派发跨文件转阶段协程。

    
      ReachedAIStageEnd (L4395)
      HadesPhaseTransition
      BossStageTransition
      142处EM覆写
    

  

  ↓ 进入当前阶段战斗协程（默认 `AttackerAI`）· 血线/清怪达标即中断回交阶段调度

  
    
      
        LAYER 2 · 33函数协程循环
        `AttackerAI → DoAttackerAILoop → MoveWithinRange → AttackOnce → AttackerFireWeapon`
      

      [查看33函数协程图 →](/ai-study/games/hades/browser?actor=Hades&tab=pipeline)
    

    所有走位逼近、前摇倒计时与等弹道落地均由C++事件回调`wait`/`waitUntil`原地挂起（零帧轮询）；已完整索引`EnemyAI.lua`24个核心/战术函数与4份演出脚本中的9个Boss转阶段协程。

    
      9步通用战斗管线
      4个辅助调度器
      11个EnemyAI战术钩子
      9个跨文件转阶段/演出协程
    

  

  ↓ 每轮进攻经 `SelectWeapon` 硬裁决选招，并由 `GetWeaponAIData`(L4493) 叠合 Default/Shrine 参数

  
    
      
        LAYER 3 · 五级硬规则选招漏斗
        `SelectWeapon → IsEnemyWeaponEligible / IsEnemyWeaponForced`
      

      [查看参数与EM对照 →](/ai-study/games/hades/browser?actor=Hades&tab=params&em=1)
    

    
      <b>①</b> `ForcedWeaponInterrupt` 搭档截胡
      →
      <b>②</b> `ChainedWeapon` 单步派生
      →
      <b>③</b> `WeaponCombo` 固定序列
      →
      <b>④</b> `Forced` 必出池
      →
      <b>⑤</b> `Eligible` 均匀随机
    

    全套战斗无浮点权重表：用出手次数历史（`MinAttacksBetweenUse`/`MaxConsecutiveUses`）防复读，用`WeaponOptions`数组重复项表达整数频率。

  

  ↓ 选定招式键名经同名键与 `InheritFrom` 原型链解耦映射至三类明文 SJSON 资产

  
    
      
        LAYER 4 · SJSON物理、弹道与动画层
        `EnemyWeapons + EnemyProjectiles + CharacterAnim_EnemiesBosses_*`
      

      
        [招式与动画 →](/ai-study/games/hades/browser?actor=Hades&tab=moves)
        [像素距离带 →](/ai-study/games/hades/browser?actor=Hades&tab=distance)
      

    

    
      
        `EnemyWeapons.sjson` · 484条（已入库295）

        `SelfVelocity`突进冲量、`WeaponRange`、`BarrelLength`、`RootOwnerWhileFiring`锁脚与抓地阻尼。

      

      
        `EnemyProjectiles.sjson` · 304条（已入库250）

        弹道形态、`DamageLow/High`、`Speed`、`Fuse`引信与2:1等距椭圆`DamageRadius`。

      

      
        SJSON动画表 · 250条（14份SJSON）

        展开45条`InheritFrom`、170条`ChainTo`衔接链与13条`Slides`滑移帧，对齐Lua三拍计时。

      

    

  

### 1. 33个索引Lua函数：从通用战斗管线到跨文件转阶段钩子

在`DoAttackerAILoop`（`EnemyAI.lua` L750–L963）里，一次完整进攻就是一段自上而下直白易读的顺序过程：选招→处理搭档打断与连招预埋→`MoveWithinRange`走位逼近→概率插播`PreAttackDash`侧闪→`AttackOnce`三段式出手→招后收尾。所有耗时操作都不在Lua里写`Update(dt)`计时器，而是交给C++注册事件后用`waitUntil`挂起协程：

- 走位逼近：`MoveWithinRange`（L1300–L1358）调用`Move()`后向底层注册`NotifyWithinDistance`（把`AIRequireUnitLineOfSight`视线遮挡下沉给引擎），协程原地挂起直到进入`AIAttackDistance`或超时；柱子卡位超时会自动将`LookAheadMultiplier`每次`+0.5`最高提至`3.0`辅助绕障。
- 弹道联动：`AttackerFireWeapon`（L2319–L2460）遇到`WaitUntilProjectileDeath`招式（如冥王与忒修斯投枪）时注册`NotifyOnProjectilesDead`挂起，待枪扎入地形生成回收点后再衔接冲锋。
- 阶段打断哨兵：`AttackOnce`（L1360–L1688）把前摇拆成可追踪的`preAttackStartDuration`与末尾最多`0.5s`的白闪锁定窗`preAttackEndDuration`，并在前摇中、前摇末、发射后三处检查`ReachedAIStageEnd`（L4395–L4403）——一旦血量跌破阈值或增援清空，立刻置`ForcedEarlyExit = true`交还控制权给`StagedAI`。

除最早收录的18个核心函数外，当前拆包快照已补齐全部15个Boss转阶段演出与专属战术协程，使站内`aiCore`索引完整覆盖跨5份Lua脚本的33个函数（可在工作台[协程管线图](/ai-study/games/hades/browser?actor=Hades&tab=pipeline)与[源码视图](/ai-study/games/hades/browser?actor=Hades&tab=source)逐行核对）：

| 职能分组 | 数量 | 覆盖函数、源脚本与精确行号 |
| --- | --- | --- |
| 核心战斗管线（`pipeline`） | 9 | `StagedAI`（`EnemyAI.lua` L4217–L4364）、`AttackerAI`（L729–L748）、`DoAttackerAILoop`（L750–L963）、`SelectWeapon`（L1018–L1092）、`IsEnemyWeaponEligible`（L1094–L1202）、`IsEnemyWeaponForced`（L1204–L1252）、`MoveWithinRange`（L1300–L1358）、`AttackOnce`（L1360–L1688）、`AttackerFireWeapon`（L2319–L2460） |
| 通用调度与召唤辅助（`utility`） | 4 | `ReachedAIStageEnd`（`EnemyAI.lua` L4395–L4403）、`GetWeaponAIData`（L4493–L4515）、`HandleBossSpawns`（L3506–L3627，按`SpawnOptions`控上限召兵）、`AttackAndDie`（L2668–L2685，沸血骷髅等一次性自毁AI） |
| Boss战术协程钩子（`EnemyAI.lua`） | 11 | 冥王`EnemyInvisibility`（L3629–L3722）/`HadesTeleport`（L3724–L3733）/`HadesConsumeHeal`（L4584–L4615）；忒修斯`TheseusChariotAI`（L2207–L2267）/`TheseusGodAI`（L3972–L3994）；复仇女神`HarpySupportAI`（L4026–L4063）/`HandleHarpyRage`（L3786–L3804）/`HarpyBuildRage`（L3854–L3898）/`EnrageHarpyPermanent`（L3900–L3905）；卡戎`CharonGhostCharge`（L4552–L4558）；九头蛇`PickHydraVariant`（L4560–L4582） |
| 跨文件转阶段与演出协程（4份演出脚本） | 9 | `BossStageTransition`（`RoomEvents.lua` L1851–L1900）、`MinotaurFinalStageTransition`（`RoomEvents.lua` L1902–L1912）、`HadesPhaseTransition`（`CombatPresentation.lua` L2592–L2715）、`HandleHadesAssistPresentation`（`CombatPresentation.lua` L3412–L3417）、`TheseusChariotDismount`（`EventPresentation.lua` L3083–L3117）、`HydraStageTransition`（`EventPresentation.lua` L3048–L3075）、`HydraFinalStageTransition`（`EventPresentation.lua` L3077–L3081）、`CharonFightEndPresentation`（`EventPresentation.lua` L2118–L2194）、`Harpy3MapTransition`（`RoomPresentation.lua` L5160–L5266） |

这9个跨文件协程把一个很关键的工程边界暴露出来：`StagedAI`本身只负责按`AIStages`字段调度，而真正处理清屏召唤物、镜头拉近、换BGM、砸毁战车、缩窄房间面积与换血条复活的重量级转场，全部通过字符串配置项`TransitionFunction`和`ThreadedFunctions`委托给`RoomEvents.lua`、`CombatPresentation.lua`、`EventPresentation.lua`与`RoomPresentation.lua`，让AI核心循环始终保持干净。

### 2. `SelectWeapon`五级硬规则与纯数据`AIStages`/EM差分

打开`SelectWeapon`（`EnemyAI.lua` L1018–L1092），可以看到《Hades》的选招完全按五级优先级硬裁决：

1. 外部强制中断（`enemy.ForcedWeaponInterrupt`）：双Boss搭档呼叫合体技时直接截胡。
2. 单步派生连招（`enemy.ChainedWeapon`）：上一招配了`ChainedWeapon`时下轮无条件直出，绕过冷却与随机抽取，拼出精确的2–5段连段。
3. 数组式固定连段（`enemy.ActiveWeaponCombo`）：按`WeaponCombo`数组顺序逐招播完（例如EM4冥王三阶段3发沸血弹+投枪的`HadesBidentRangedChain`）。
4. 强制必出池（`IsEnemyWeaponForced`，L1204–L1252）：在合格候选里筛出满足`ForceFirst`（首招必发）、`ForceUnderHealthPercent`（低于血线强出）、`ForceIfTypeExists`（场内存在特定实体即强出）、`MaxAttacksBetweenUse`（保底必出）或`ForceUseIfReady`（就绪即发）的招式，优先抽取。
5. 常规合格池（`IsEnemyWeaponEligible`，L1094–L1202）：过滤硬规则后用`GetRandomValue`均匀随机。

其中有两个非常克制的工程巧思：一是用「出手次数」而非「秒表」计冷却（`WeaponHistory`按`MinAttacksBetweenUse`与`MaxConsecutiveUses`计数，自动跳过`ChainedOnly = true`派生段并按`GenusName`归类），杜绝玩家满场绕柱把Boss招牌技CD拖好；二是用数组重复项充当整数频率（如冥王二阶段写入两次`HadesCastBeam`、九头蛇熔岩主头写入两次`HydraLavaSpit`），省去一整套浮点权重编辑器。

同理，多阶段切换（`StagedAI`）与惩罚契约「极限措施（EM1–EM4，全表142处覆写）」也全部收口为纯数据差分，几乎不在`EnemyAI.lua`里硬编码Boss名：

- 单位级`ShrineDataOverwrites`：刷出时按`ShrineMetaUpgradeRequiredLevel`覆写顶层数值（如冥王`MaxHealth: 17000 → 22000`、`Phases: 2 → 3`；复仇女神大姐`4400 → 4800`、二姐`4600 → 4900`、三姐`5200 → 5600`）。
- 阶段级`SelectPactLevelAIStage`：进段按EM等级检索`PactDataStage*[level]`（未命中回退`Default`），用`OverwriteTableKeys`原地合并`EquipWeapons`/`UnequipWeapons`/`FireWeapon`/`DumbFireWeapons`/`TransitionFunction`。
- 招式级`ShrineAIDataOverwrites`：`GetWeaponAIData`（L4493）允许单招按EM等级压低冷却或改写前摇（如`HarpyLightning`在EM下把`FireCooldown`从`1.2s`压至`0.6s`）。
- 遭遇战级换单位（EM3）：变化过大的忒修斯与牛头人直接切为继承自原型的`Theseus2`（12000 HP）与`Minotaur2`（16000 HP）。所有EM覆写均可在工作台[参数对照表](/ai-study/games/hades/browser?actor=Hades&tab=params&em=1)逐键核对。

### 3. Lua三拍计时与250条SJSON动画衔接

过去只看`WeaponData.lua`的秒数，很难判断「前摇`0.4s`或发射`3.5s`究竟是播完了一段精灵动画，还是在动画中段截断切入循环」。全量拆包静态解析了14份动画SJSON（含7份Boss动画表190条：`Furies` 46、`Hades` 43、`Minotaur` 40、`Hydra` 22、`Charon` 20、`Theseus` 18、通用表1条；以及7份区域敌兵动画表60条：`Shades` 22、`CharacterAnimationsEnemies`增补10、`WretchAssassin`/`Rat`/`Satyr`各6、`BoneDracon` 4、`WretchThug`/`Wringer`各3），完整展开45条`InheritFrom`继承链，得到250条动画切片，覆盖全库220/358个招式的全部537/537处动画槽位（`PreAttackAnimation` / `FireAnimation` / `PostAttackAnimation`）。

把这250条切片与Lua三拍时长并排核对，能看清Supergiant动画与逻辑解耦的真实做法：

- 26条动画显式声明了`PlaySpeed`（`30` / `36` / `60` fps），可直接算出精确自然时长`durationSec = NumFrames / PlaySpeed`；其余224条省略显式`PlaySpeed`（交由引擎或父模板帧率控制），并利用170条`ChainTo`自动串联链与`Loop = true`循环段承接可变时长，同时在13条重演出动画中嵌入`Slides`关键帧滑移点。
- 决定实战出手与收招切点的永远是Lua里的`PreAttackDuration` / `FireDuration` / `PostAttackDuration`，SJSON动画既可以比Lua窗口长（由Lua在中段切换下一段动画），也可以借`ChainTo`落入循环段等待Lua唤醒：

| Boss与招式 | Lua三拍时长（`s`） | 绑定SJSON动画切片与实测帧数 / 帧率 / 时长 | 衔接特点 |
| --- | --- | --- | --- |
| 冥王`HadesInvisibility` | 前摇`0.4s` | `HadesBattleInvisibility`（`26F` / `36fps` / `0.722s`，含`Slide`帧`12`）→ `Hades_Idle`（`60F` / `30fps` / `2.0s`） | Lua在`0.4s`处截断进淡出并触发`HadesTeleport`瞬移 |
| 冥王`HadesCerberusAssist` | 前摇`0.2s` / 发射`0.5s` | `HadesBattleKnockDown`（`30F` / `30fps` / `1.0s`，`Slide`帧`2`）→ `HadesBattleKnockDownRecover`（`84F` / `30fps` / `2.8s`，含9处`Slides`） | 吹哨后先交三头犬扫场，演出态带多段关键帧位移 |
| 冥王`HadesBidentSpin` / `HadesCastBeam` | `0.6 / 0.3 / 0.6s` 与 `2.0 / 3.5 / 1.4s` | `HadesBattleAttackSpin_Start/Fire/ReturnToIdle`（`100F`）与`HadesBattleCastBeam_Start/Fire/FireLoop/ReturnToIdle`（`175F`） | 借`ChainTo`自动串接三拍；激光发射段经`FireLoop`（`Loop=true`）撑满`3.5s` |
| 阿斯忒里俄斯`MinotaurBullRush`（及EM3`Armored`） | 前摇`0.7s`（冲锋至撞墙） | `Minotaur_BullRushCharge`（`17F` / `30fps` / `0.567s`）→ `Minotaur_BullRush`（`24F` / `30fps` / `0.8s`） | EM3装甲版经`InheritFrom`零复制继承全套帧率与`Slides` |
| 骸骨九头蛇`HydraLavaSpit` / `HydraSummon` | 前摇`1.0s` / 发射`0.2–1.5s` | `EnemyHydraMouthOpening_Start / _Loop / _End`（均为`50F` / `60fps` / `0.833s`） | 高帧率张口循环统一服务喷岩浆与吐龙牙多档发射时长 |
| 复仇女神EM1`SummonMegaeraHarpyBeam` | 前摇`1.0s` | `FuryMultiFuryPreview`（继承`MegaeraMultiFuryHover`，`44F` / `30fps` / `1.467s`）→ `MegaeraMultiFurySkyDive`（`79F` / `30fps` / `2.633s`，3处`Slides`） | 借`InheritFrom`复用悬停预览帧并接俯冲淡出链 |

在工作台[招式与动画视图](/ai-study/games/hades/browser?actor=Hades&tab=moves)中，每张招式卡均已把上述SJSON帧数、秒长标签与前摇/发射/后摇比例条同屏展开，并支持一键跳回流图或源码。

### 4. 原生`px`空间射程体系与SJSON物理判定

在全库358条已解析招式中，有324条携带明确的空间距离、射程或半径配置（冥王哈迪斯关联的43招中有42条）。《Hades》同样把「AI什么时候走过去出招」与「招式实际能打多远」拆成了Lua与SJSON两套原生`px`指标，现已在浏览器[2D像素距离带](/ai-study/games/hades/browser?actor=Hades&tab=distance)视图中同轴可视化：

- Lua空间门槛与走位缓冲：`MinPlayerDistance`（31招）防止远距技贴脸释放（如`HadesBidentThrow ≥ 200px`、`HadesCastBeam ≥ 350px`、`HydraLungeUntethered ≥ 350px`）；`AIAttackDistance`（234招，其中80招为`9999px`全屏锁定技）决定`MoveWithinRange`何时停步出手；`MaxPlayerDistance`（22招）把反身扫击限定在近中距（如`TheseusSpearSpin ≤ 600px`、`HydraSlam ≤ 600px`、`CharonMeleeBack ≤ 300px`、`CharonRadialPush ≤ 400px`）；`AIBufferDistance`/`BufferDistance`（174招）与`DefaultAIData.DashIfOverDistance = 500px`配合，既防走位临界抖动，又在距离拉远时先闪现贴脸。
- SJSON物理位移与等距椭圆判定：`EnemyWeapons.sjson`通过`SelfVelocity`在开火瞬间注入自身突进冲量（冥王直刺`1500`、旋风斩`1350`、弧斩`1450`），并用`WeaponRange`限定位移技长度（`HadesDash`/`HadesSideDash` `500px`、`HadesBidentRecoveryDash` `1400px`）；`EnemyProjectiles.sjson`则给出弹道`Range`（141招）与`DamageRadius`（95招），普遍配`DamageRadiusScaleY = 0.5–0.7`把圆形判定压成贴合2:1等距视角的椭圆。

把两层数值放在同一根`px`数轴上对照，能一眼看穿两类极具欺骗性的实战距离差：其一是`HadesBidentSpin`仅需走近到`AIAttackDistance = 350px`就会起手，但借`SelfVelocity = 1350`滑步叠加`DamageRadius = 600px`（`ScaleY = 0.7`），实际横扫覆盖远超起手距离；其二是`HadesCastBeam`的`AIAttackDistance`只写`50px`，并非要贴着玩家放激光，而是因为配有`MoveToClosestSpawnPoint = true`（走近地图固定锚点50px内）叠加`MinPlayerDistance = 350px`防贴脸，就位后再射出`Range = 2200px`的贯场光束。

## 典型Boss案例拆解：冥王哈迪斯（`Hades`）

下面以终极Boss冥王哈迪斯为例，全部数值100%核对自`EnemyData_Hades.lua`（`EnemyData.lua` L22336–L25567）、`WeaponData_Hades_slice.lua`、SJSON物理/动画切片与33函数源码索引。

### 常规两阶段 vs 极限措施EM4三阶段全景对照

常规难度下冥王为`MaxHealth = 17000`、`Phases = 2`，实际只走`AIStages`前5段（P1三段 + P2两段）；开启EM4（`BossDifficultyShrineUpgrade` Lv.4）后，`ShrineDataOverwrites`直接把血量拉至`22000`、大阶段改为`3`，解锁第6段（以`SetHealthPercent = 0.8`即17600 HP复活进入第3阶段），并经`PactDataStage0`–`PactDataStage5`全面重塑招式池（推荐直接在[冥王EM4阶段流图](/ai-study/games/hades/browser?actor=Hades&tab=flow&em=1)中交互切换对照）：

| 阶段 | 血量区间 | 常规难度配置（17000 HP · 2大阶段） | 极限措施EM4覆写（22000 HP · 3大阶段） |
| --- | --- | --- | --- |
| P1 · S1 | 100% → 66% | 初始池：`HadesInvisibility`、`HadesBidentStrike`、`HadesBidentSpin`、`HadesCast` | 移出`HadesBidentSpin`，加入`HadesBidentThrow`（开局首招必发）与二连旋风斩`HadesBidentSpin2` |
| P1 · S2 | 66% → 33% | `BossStageTransition`转段释放`HadesSpawns`（最多同场6杂兵） | 转段改用`HadesSpawns2`（召出的杂兵获注入隐身+瞬移`DefaultAIData`） |
| P1 · S3 | 33% → 0% | 释放`HadesSpawns`，追加3连派生`HadesBidentStrikeCombo1` | 释放`HadesSpawns2`，追加`HadesBidentStrikeCombo1` |
| P2 · S4 | 100% → 50% | `HadesPhaseTransition`复活，`PreAttackDashChance = 0.5`；移出隐身与单段直刺，加入`HadesCastBeam`（×2配置重数）、`HadesWrath`、`HadesBidentArcCombo1` | 额外移出`HadesCast`与单发投枪，换装强化激光`HadesCastBeam2`（×2，并发3波`650px`推力波`HadesRadialPush`）与投枪三连`HadesBidentThrowCombo1`，并挂后台`HadesWrathPassive`每6s自动补绿罐 |
| P2 · S5 | 50% → 0% | `PermanentlyEnrage = true`（`EnragedWaitMultiplier = 0.8`）；激光升级`HadesCastBeam360`（×2），加入三连闪现旋风斩`HadesMobilityCombo1` | 升级`HadesCastBeam2360`（×2），加入吞噬绿罐回血`HadesConsumeHeal`与25%血强出三头犬`HadesCerberusAssist`，清理旧投枪点位 |
| P3 · S6 | 80% → 0% | 不进入（常规止步于`Phases = 2`） | `HadesPhaseTransition`触发EM4专属复活（`SetHealthPercent = 0.8`，17600 HP）；移出全周激光/三头犬/旧近战连段，加入`HadesBidentRangedChain`与回归隐身`HadesInvisibility`，后台挂载`HadesWrathPassive` + 全场熄灯`HadesReverseDarkness` |

### 隐身瞬移、沸血骷髅与绿罐回血的代码闭环

冥王战里最具辨识度的三套机制，在源码里都是「纯数据参数 + 极简Lua钩子」拼出来的，对应函数均已收入[33函数协程管线图](/ai-study/games/hades/browser?actor=Hades&tab=pipeline)：

- 黑暗头盔隐身瞬移：常规与EM4三阶段装备的`HadesInvisibility`（`PreAttackDuration = 0.4s`、`SkipFireWeapon = true`、`MinAttacksBetweenUse = 4`）执行`EnemyInvisibility`（`EnemyAI.lua` L3629–L3722）淡出，并回调`DefaultAIData.PostInvisibilityFunction = "HadesTeleport"`（L3724–L3733），从场地预设点组`HadesTeleportationPoints`随机挑点瞬移，隐身潜伏`1.0–2.0s`后照常走位选下一招；而所有招式都继承了`DefaultAIData.PreAttackEndFunctionName = "EnemyHandleInvisibleAttack"`，确保冥王在下一招前摇收尾的白闪窗才解除隐身并播`HadesReappear`，完成隐身突袭闭环。
- 沸血骷髅与易伤×2：`HadesCast`（前摇`0.5s`、`AIAttackDistance = 950px`、SJSON弹速`1250`、伤害`25`）带有`StoreAmmoOnHit = 1`与`AmmoDropDelay = 6.5s`。玩家嵌弹期间，冥王顶层`OutgoingDamageModifiers.HadesStoredAmmoVulnerability.StoredAmmoMultiplier = 2.0`把后续全部命中伤害翻倍；骷髅落空或脱落后在地面生成250 HP的`HadesAmmo`单位，运行极简自毁协程`AttackAndDie`（`EnemyAI.lua` L2668–L2685）倒计时`5.0s`引爆`HadesAmmoWeapon`（伤害`20`、`DamageRadius = 1600px`、`ScaleY = 0.5`；EM4经`ShrineDataOverwrites`额外挂载`280px`减速池`HadesAmmoWeaponSlowPools`）。
- 绿罐/墓碑与EM4吞噬回血：二阶段`HadesWrath`（`MinAttacksBetweenUse = 5`、前摇`0.6s`/发射`1.0s`/后摇`1.6s`）通过`AttackSlotsPerTick = 9`从12个固定点位以`0.05s`间隔撒下1 HP的`HadesTombstone`。EM4二阶段半血解锁的`HadesConsumeHeal`集齐四条硬规则：`MaxUses = 1`、`MinAttacksBetweenUse = 15`、`RequireExistingIdsOfType = "HadesTombstone"`、`ForceUseIfReady = true`——满足即强制出手，前摇调用`HadesConsumeHeal`（L4584–L4615）依次锁定最多3个绿罐，每罐光束牵引`2.0s`回复`1500 HP`（最高`+4500 HP`），每罐间隔`0.25s`，收尾派生`ChainedWeapon = "HadesSideDash"`脱身；每次等待`2.0s`后都会复查`ActiveEnemies[urnId] ~= nil`，玩家抢先打碎绿罐即可直接打断当次回血。

### 核心招式节拍、空间距离与SJSON实测速查

下表精选冥王7个代表性招式作结构对照；冥王全部43招及全库358招的完整前摇/发射/后摇时间轴、250条动画帧标签与SJSON原文，请直接前往[浏览器「招式」页签](/ai-study/games/hades/browser?actor=Hades&tab=moves)与[「距离」页签](/ai-study/games/hades/browser?actor=Hades&tab=distance)检索：

| 招式ID | 阅读注释（非官方） | 前摇 / 发射 / 后摇（`s`） | 空间门槛与硬规则（`px`） | SJSON物理/弹道与动画切片 |
| --- | --- | --- | --- | --- |
| `HadesBidentStrike` | 双叉戟前冲直刺 | `0.35 / 0.2 / 0.8` | 触发`350px`（缓冲`300px`）、`MaxConsecutiveUses = 3` | `SelfVelocity = 1500`、伤害`30`、弹速`3000`、射程`700px`；`BidentFlurry` `80F`三拍链 |
| `HadesBidentSpin` | 360°横扫旋风斩 | `0.6 / 0.3 / 0.6`（冷却`1.5–2.0s`） | 触发`350px`、`MaxConsecutiveUses = 2`；EM4换`Spin2 → Spin2Reverse` | `SelfVelocity = 1350`、伤害`40`、半径`600px`（`ScaleY = 0.7`）；`AttackSpin` `100F` |
| `HadesBidentThrow` | 投掷双叉戟+瞬移收枪 | `0.4–0.5 / 等弹道 / 0.4` | 触发`950px`、距玩家`≥200px`、`ForceFirst`、`ChainedWeapon = RecoveryDash` | 伤害`50`、弹速`1000`、射程`1400px`；收枪冲刺`WeaponRange = 1400px`；`BidentThrow` `44F` |
| `HadesBidentArcCombo1` | 二阶段左右弧斩+旋风三连 | `0.65 / 0.2 / 0.15` | 触发`390px`、`MaxConsecutiveUses = 2`；`ArcCombo1 → ArcCombo2 → ArcCombo3` | `SelfVelocity = 1450`、弧斩伤害`30`、末段旋风`40`（`600px`）；`AttackArcOne` `93F` |
| `HadesCastBeam` / `Beam360` | 多向激光 / 360°全周激光 | `2.0(1.5) / 3.5 / 1.4(1.5)` | `MoveToClosestSpawnPoint`（锚点`50px`）、`Beam`需玩家`≥350px`、`×2`重数 | 射程`2200px`、单跳伤害`20`；EM4并发`HadesRadialPush`（`650px` × 3波）；`CastBeam` `175F` |
| `HadesCerberusAssist` | EM4地狱三头犬横扫 | `0.2 / 0.5 / 0.0` | `9999px`全屏、`≤25%`血强出、每段1次；派生扫场 + 并发60发落石 | 冲锋伤害`100`、弹速`1000`；落石`60 × 0.03s`（伤害`50`、`370px`）；`KnockDown` `30F`+`84F` |
| `HadesBidentRangedChain` | EM4三阶段3弹+投枪连段 | 组合壳武器 | `WeaponComboOnly = true`、`MinAttacksBetweenUse = 3`；依次3×`HadesCast` + `HadesBidentThrow` | 沿用子招式SJSON物理与`AttackRange` `48F` / `BidentThrow` `44F` |

## 延伸对比：全Boss阵营的协程复用与专属机制

把补齐后的33个Lua函数放到全Boss阵营对照，可以看到《Hades》如何用同一套`StagedAI` + `AttackerAI`骨架派生出风格迥异的关底战：

- 忒修斯与阿斯忒里俄斯（[Theseus2 EM3战车](/ai-study/games/hades/browser?actor=Theseus2&tab=flow&em=1) / [Minotaur2 EM3装甲](/ai-study/games/hades/browser?actor=Minotaur2&tab=flow&em=1)）：双Boss经`ComboPartnerName`绑定，一方阵亡触发`EnrageOnDeath`延迟`1.0s`狂暴；常规合体技`MinotaurTheseusSlam_Theseus`直接向牛头人写入`ForcedWeaponInterrupt = "MinotaurTheseusSlam_Minotaur"`，自己原地等待`6s`汇合引爆。忒修斯半血后切入`TheseusGodAI`（`EnemyAI.lua` L3972–L3994）召唤开场抽中的奥林匹斯神明放出Wrath大招并挂后台Passive；EM3则直接替换为`Theseus2`（12000 HP，阶段1运行双协程`TheseusChariotAI` L2207–L2267边飙车边投弹，33%血触发`TheseusChariotDismount` `EventPresentation.lua` L3083–L3117炸车步战）与`Minotaur2`（16000 HP，半血经`MinotaurFinalStageTransition` `RoomEvents.lua` L1902–L1912切入强化跳劈与装甲冲锋）。
- 骸骨九头蛇（[HydraHeadImmortal EM2流图](/ai-study/games/hades/browser?actor=HydraHeadImmortal&tab=flow&em=1)）：开场由`PickHydraVariant`（L4560–L4582）从熔岩、砸地、召唤、震荡波4种主头变体中抽取其一，并按互斥表裁剪侧头组合；其5段`AIStages`在66%与33%血线调用`HydraStageTransition`（`EventPresentation.lua` L3048–L3075）开启`NewVulnerability = false`无敌护盾并等待`AIEndWithSpawnedEncounter`侧头清场；EM2经`PactDataStage`把阶段4转场覆写为`HydraFinalStageTransition`（L3077–L3081）断颈脱缰，换装`HydraLungeUntethered`（`MinPlayerDistance = 350px`、`AIAttackDistance = 950px`）与`HydraSlamUntethered`（`MaxPlayerDistance = 800px`）全场追击。
- 复仇女神三姐妹与卡戎（[Harpy2 阿勒克图](/ai-study/games/hades/browser?actor=Harpy2&tab=flow) · [Harpy3 提西福涅](/ai-study/games/hades/browser?actor=Harpy3&tab=flow) · [Charon 卡戎距离带](/ai-study/games/hades/browser?actor=Charon&tab=distance)）：EM1启用独立隐形单位`HarpySupportUnit`运行`HarpySupportAI`（L4026–L4063），每`5.0–6.5s`闪现释放姐妹援护技；二姐阿勒克图靠后台协程`HandleHarpyRage`（L3786–L3804）、招式`HarpyBuildRage`（L3854–L3898）与终局线程`EnrageHarpyPermanent`（L3900–L3905）组成完整怒气爆发闭环；三姐提西福涅在每次`BossStageTransition`时并发`Harpy3MapTransition`（`RoomPresentation.lua` L5160–L5266）熄灯换场逐段缩圈；隐匿Boss卡戎（16500 HP）则用`CharonGhostCharge`（L4552–L4558）轮流唤醒隐形发射源拼出幽灵弹幕墙，并在血量归零时由`CharonFightEndPresentation`（`EventPresentation.lua` L2118–L2194）清屏收尾交还商店交互态。

### 区域小Boss与四大地图精英：非多阶段「攻击决策流图」

在全量补齐168个战斗AI单位后，除了15个带`AIStages`血线切换的关底Boss外，其余153个单位（含全部11个区域小Boss与119个四大地图常规/精英怪）均运行无血线分段的常驻协程（以`AggroAI` 96个、`AttackerAI` 13个、`BlendInAI` 5个为主）。站内工作台同步落地了两项画布能力：一是把非多阶段小Boss与常规敌兵自动投影为「攻击决策流图」（`AttackerAI`/`AggroAI`常驻循环 → `SelectWeapon`五级硬规则选招 → 候选招式节点、`ChainedWeapon`派生连段与`PreAttackDash`侧闪边），不再出现空流图；二是画布默认开启「中文易读 | 原始符号」双语显示，全库362个招式ID、168个单位与全部协程100%呈现中文易读主标题 + 原始ID副标，可在画布顶栏一键切换。

下表精选8个横跨四大地图的代表性区域小Boss与精英怪，点击名称即可直接打开其「攻击决策流图」：

| 代表单位（点击直达决策流图） | 区域与定位 | 血量与协程 | 选招规则与核心招式机制（核自`snapshot.json`） |
| --- | --- | --- | --- |
| [邪恶伏击者（`WretchAssassinMiniboss`）](/ai-study/games/hades/browser?actor=WretchAssassinMiniboss&tab=flow) | 塔尔塔罗斯 · 小Boss | `300 HP` · `AggroAI` | 2招循环：`WretchAssassinStab`前摇`0.1s`执行`TeleportBehindTarget`背刺闪现（`MinAttacksBetweenUse = 2`、冲量`400`、伤害`8`），配`WretchAssassinRanged`（`1200px`）与`EnemyHandleInvisibleAttack`出刀现形 |
| [末日巨岩（`HeavyRangedSplitterMiniboss`）](/ai-study/games/hades/browser?actor=HeavyRangedSplitterMiniboss&tab=flow) | 塔尔塔罗斯 · 小Boss | `850 HP` · `AggroAI` | 单招`HeavyRangedWeaponSplitter`借`MoveToRandomSpawnPoint`（`400–9999px`）满场随机换锚点，`AIAttackDistance = 50px`就位后持续`3.75s`发射`3000px`分裂光束 |
| [超级地狱传道者（`SpreadShotUnitMiniboss`）](/ai-study/games/hades/browser?actor=SpreadShotUnitMiniboss&tab=flow) | 水仙平原 · 小Boss | `425 HP` · `AggroAI` | `SelectWeapon`均匀抽取`SpreadShotMinibossRadial`/`Cone`/`Cross`三系弹幕（`1600px`、伤害`5`），用`MaxAttackers = 3`控同屏攻势 |
| [虚无宝石（`ShieldRangedMiniBoss`）](/ai-study/games/hades/browser?actor=ShieldRangedMiniBoss&tab=flow) | 至福乐土 · 小Boss | `1200 HP` · `AggroAI` | `TargetFriends = true`叠加`FireWeaponAtSelf = true`与`IgnoreSelfType = true`，贴近友军`300px`内施放`ShieldAlliesAoELarge`（半径`875px`群盾） |
| [超级萨提尔教众（`SatyrRangedMiniboss`）](/ai-study/games/hades/browser?actor=SatyrRangedMiniboss&tab=flow) | 冥河神庙 · 小Boss | `1300 HP` · `AggroAI` | `PreAttackDashChance = 1.0`保证每次开火前必接`SatyrDash`（`350px`闪避），随即连射`SatyrMinigun`高速毒镖（弹速`2000`、射程`2000px`） |
| [鼠兽之王（`CrawlerMiniBoss`）](/ai-study/games/hades/browser?actor=CrawlerMiniBoss&tab=flow) | 冥河神庙 · 隐藏小Boss | `12000 HP` · `AttackerAI` | 沿用1 HP常规爬虫骨架拉满血量，以`2×CrawlerRushMiniBoss` + `CrawlerSpawns` + `CrawlerReburrow`重数池驱动高频冲撞、召兵与钻地 |
| [长矛手（精英）（`ShadeSpearUnitElite`）](/ai-study/games/hades/browser?actor=ShadeSpearUnitElite&tab=flow) | 至福乐土 · 精英怪 | `850 HP` · `AggroAI` | `ShadeSpearThrust → Thrust2 → Thrust3`三级`ChainedWeapon`突刺连段（前摇递减`0.5 → 0.3 → 0.15s`、射程`450px`、伤害`15`），远距`≥300px`配`ShadeSpearLeap`长距跃击（冲量`1950`） |
| [护盾兵（精英）（`ShadeShieldUnitElite`）](/ai-study/games/hades/browser?actor=ShadeShieldUnitElite&tab=flow) | 至福乐土 · 精英怪 | `650 HP` · `AggroAI` | `ShadeShieldMeleeElite`（冲量`2100`）必派生`ShadeShieldSpin`（`350px`旋风盾击），并与`ShadeHunkerDownElite`（`2.5s`举盾反击、`1100px`）交替压迫 |

## 边界说明与诚实口径

* 边界说明：本文分析基于《Hades》（Supergiant Games · 明文Lua + SJSON）全量只读静态快照，涵盖全部168个战斗AI单位、358条完整招式配置、33个索引Lua协程函数与250条SJSON动画切片；时间与空间严格保留秒（`s`）与游戏像素（`px`）原生单位；完整协程流图与武器表见[拆包浏览器 → 招式与协程](/ai-study/games/hades/browser?actor=Hades&tab=flow)。

1. 静态明文分析范围（精简档定位）：本专题聚焦静态明文拆包架构分析与全屏5页签图形工作台，不提供游戏内Mod与实机战报录制通道。
2. 实测真源与分类统计口径（168单位 · 358招式 · 250动画）：全文结论、行号与数值均100%核对自原生明文Lua与SJSON；站内`snapshot.json`收录168个战斗AI单位（侧边栏分8主线Boss、2 EM3形态、9九头蛇变体、11区域小Boss、119四大地图常规/精英怪与19召唤物/基类；原始`category`字段中`CrawlerMiniBoss`归于`main-boss`共9条、区域`miniboss` 10条、辅助分`support-aux` 8条与`support` 11条）、358条解析招式（含295武器物理/250弹道SJSON；另4条仅引用ID挂在`Charon`与`CrawlerMiniBoss`招池，合计362招式ID）、33个Lua核心函数与250条展开继承链的SJSON动画切片（220/358招式全部537/537动画槽位100%绑定，26条显式含`PlaySpeed`可算自然秒长）。
3. 译名、双语与数组重数口径（104官译 + 64词典注释）：168个单位中104个采自官方简体中文文本表（`official-zh-CN` 97 + `official-loc` 7），其余64个机关/变体/测试模板及362个招式ID与协程中文标题由静态词典与词法规则生成，支持顶栏一键切回「原始符号」；`WeaponOptions`中重复出现的招式条目表示数组均匀随机的配置重数。
4. 浏览器未纳入范围（引擎C++与波次脚本）：底层C++引擎内部实现的寻路、碰撞体与视线判定，`EncounterData.lua`的完整房间波次刷怪脚本，`EnemyData.lua`中非战斗剧情NPC/测试桩，以及源码视图中为保持阅读密度而折叠的长段语音/台词数组（`*VoiceLines` / `*TextLineSets`）未纳入当前静态浏览解析范围。
