> 基于UE5.7.4 SGameAI反射结构与行为树配置快照（90敌种/1,419棵BT/43套策略路由/20张StateTree/3,852处真实权重）及DefaultSGameAI.ini，剖析影之刃零SGameAI格斗立回与策略行为树架构
# 影之刃零（Phantom Blade Zero） （精简档 · 1,419棵BT全解码）

《影之刃零》最有辨识度的工程选择，是灵游坊在Unreal Engine 5.7上没有沿用传统动作游戏“按距离随机抽大招”的扁平状态机，而是直接把街机格斗游戏（FTG）的那套博弈语汇写进了引擎底层。基于UE 5.7.4 `SGameAI`模块反射类型结构，我们完整梳理了1,419棵`BT_*.uasset`行为树（18,016个节点、60,367/60,832节点对象99.24%结构还原）、43套`AIStrategyConfig`策略路由表、20张`StateTree`状态树、3,852处`BTDecorator_Weight`真实权重与898处原生`cm`距离装饰器，并连同`DefaultSGameAI.ini`、`SGameAITags.ini`与`CombatSystem.ini`一并收归交互分析工作台。

> 交互工作台：打开《影之刃零》原生 SGameAI 交互拆包浏览器（原生工作台（流图 | 招式 | 距离 | 参数 | 源码）· 90敌种 · 1,419棵BT · 43策略路由 · 20状态树）
> 支持在`流图`中自由切换`行为树 BT`、`策略路由 Strategy`与`状态树 ST`三种实测视图（默认魔渊`067_MoTian`），直接展开S-GAME原厂中文节点名（如`左小闪`/`右小闪`/`快速红蓝眼`/`短连段起攻_01`）、真实权重百分比、张力与距离装饰器，并一键钻取子行为树，联动`招式`、原生`cm``距离`、`参数`与`源码`视图。
> 入口：[进入原生 SGameAI 工作台 →](/ai-study/games/pbz/browser?actor=067_MoTian)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | S-GAME（灵游坊）· Unreal Engine 5.7.4（`PBZEngine` / `SGameAI`） |
| 实测数据源 | UE 5.7.4 `SGameAI`模块反射类型定义（3,116枚举 / 19,031结构体）+ 行为树/策略表/状态树只读配置快照 + `DefaultSGameAI.ini` / `SGameAITags.ini` / `CombatSystem.ini` / 本地化词条 / Puerts JS |
| 全量解码规模 | 90个敌种与共享包（含54 Boss）、1,419/1,424棵BehaviorTree（18,016节点，节点对象覆盖率99.24%）、43套`AIStrategyConfig`策略路由、20张`StateTree`状态树、3,852处实测权重、898处原生`cm`距离判定、1,841条GAS技能引用与11个EQS |
| 原生AI核心模型 | 四层管线：`BP_PBZMetaAIPawn`群战令牌 → `SGameStateTreeComponent`（`ST_Main` + 决策状态树`DST_*` + 动作状态树`AST_*`）→ `AIStrategyConfig` 29策略槽路由 → `BehaviorTree`（`BTComposite_WeightedSelector` + `BTDecorator_Weight`/`TargetDistance`/`TensionQuery`）→ `BTTask_ActivateAbility`（`GA_*` + 取消窗标签） |
| 原生度量单位 | 长度保持UE厘米/世界单位（`cm`/`uu`，`100uu = 100cm = 1m`），时间保持秒（`s`）与毫秒（`ms`），抽取项严格区分配置权重与触发概率 |
| 当前站内档位 | 精简档（BT/策略路由/StateTree原生5页签交互工作台 + 一页架构拆解，不含战报调试台） |

## SGameAI 四层管线：从群怪调度到 GAS 执行

把20张StateTree、43套`AIStrategyConfig`、1,419棵BehaviorTree与标签参数表拼在一起，可以看到《影之刃零》沿着“群体协同 → 战略意图与策略路由 → 格斗行为树 → GAS执行”切出了四层清晰的接力管线。点击下方卡片可直接跳入工作台对应的实测视图：

  
    
      SGameAI × PBZCombatAsset（UE 5.7 反射类型 99.24% 实测覆盖）
      SGameAI 四层决策与执行管线（点击直达对应原生工作台视图）
    

    
      [魔渊行为树 →](/ai-study/games/pbz/browser?actor=067_MoTian&bt=BT_MoTian_AntiPoke&mode=bt&tab=flow)
      [魔渊策略路由 →](/ai-study/games/pbz/browser?actor=067_MoTian&mode=strategy&tab=flow)
    

  

  
    
      
        
          L1 · 群体协同与领地层
          MetaAI / LeaderAI 车轮战调度与 MobDomain 领地控制
        

        
          [参数总表 →](/ai-study/games/pbz/browser?actor=067_MoTian&tab=params)
          [雾门脚本 →](/ai-study/games/pbz/browser?actor=067_MoTian&tab=source)
        

      

      由`BP_PBZMetaAIPawn`与`BP_MobDomain`统一编排群战攻防节拍：持有`AttackToken`与`LeaderAI`标签的主攻手进攻概率拉满`1.00`，外围杂兵走`EQS_MetaAIMove`环绕游走并以`0.20`概率执行咋呼（Bluffing）；主攻权每`3.0–7.0s`轮换，受击延迟`1.0s`让位、完美格挡瞬间夺权。

      
        BP_PBZMetaAIPawn
        BP_MobDomain
        AITask_GainLeaderAI
        AITask_RequestAttackToken
        MobGroupScript_LinkFogDoor.js
      

    

    
      ↓
      向下契约：写入黑板 `AttackTokenCount` 与 `AI.MetaAIType.LeaderAI` 标签，驱动个体 StateTree 切换主攻或外围牵制姿态
    

    
      
        
          L2 · 高层意图与策略路由层
          UE5 StateTree（20张）+ AIStrategyConfig（43套策略槽分发）
        

        
          [状态树视图 →](/ai-study/games/pbz/browser?actor=067_MoTian&mode=statetree&tab=flow)
          [策略路由图 →](/ai-study/games/pbz/browser?actor=067_MoTian&mode=strategy&tab=flow)
        

      

      `SGameStateTreeComponent`以`ST_Main`、`DST_ActionSelector`与`AST_RunStrategyBehaviorTree`按`AI.Strategy.*`标签派发意图，再由每只怪物的`AIStrategyConfig_*`（如魔渊12策略槽/36行为定义）按权重、硬/软冷却与`Condition_Distance`（`&lt;500cm` / `&gt;700cm`）挑出本次执行的BT。

      
        ST_Main
        DST_ActionSelector
        AST_RunStrategyBehaviorTree
        AIStrategyConfig (43套)
        Condition_Distance
      

    

    
      ↓
      向下契约：选中具体行为树并传入共享 44 键黑板（`BB_Main` / `BB_PBZ`）与 `MergedParameterCollection`
    

    
      
        
          L3 · 格斗立回与策略行为树层
          1,419 棵解码 BehaviorTree（18,016节点 · 3,852实测权重 · 898距离判定）
        

        
          [魔渊反蹭刀 →](/ai-study/games/pbz/browser?actor=067_MoTian&bt=BT_MoTian_AntiPoke&mode=bt&tab=flow)
          [距离标尺 →](/ai-study/games/pbz/browser?actor=067_MoTian&tab=distance)
        

      

      树内由`BTComposite_WeightedSelector`配合子节点挂载的`BTDecorator_Weight`（显式权重或外部参数）执行加权随机，并叠加`BTDecorator_TargetDistance`（`/Script/FunctionalTesting.EComparisonMethod`精确比较符）、`BTDecorator_TensionQuery`张力查询与`BTTask_RunBehavior`子行为树嵌套。

      
        1,419 BehaviorTree
        BTComposite_WeightedSelector
        BTDecorator_Weight (3,852)
        BTDecorator_TargetDistance (898)
        BTDecorator_TensionQuery
      

    

    
      ↓
      向下契约：叶节点经 `BTTask_ActivateAbility` 按资产直调 `GA_*` 或按 `GameplayTagQuery` 动态匹配战术动作
    

    
      
        
          L4 · 技能执行与招式判定层
          SGameLegoAbility（GAS）+ 取消窗标签总线 + Puerts JS
        

        
          [魔渊招式反查 →](/ai-study/games/pbz/browser?actor=067_MoTian&tab=moves)
          [明文源码 →](/ai-study/games/pbz/browser?actor=067_MoTian&tab=source)
        

      

      每个`BTTask_ActivateAbility`均可勾选`EndTaskOnTagAdded`监听`CharacterState.Action.Phase.Combo`或`Cancel`取消窗，不等整段动画播完便无缝衔接下一招，配合`PBZDeflectSystem`弹反体系与198个Puerts脚本完成关卡雾门与Boss统计解耦。

      
        BTTask_ActivateAbility
        Action.Phase.Combo / Cancel
        TacticAction TagQuery
        PBZDeflectSystem
        198 Puerts JS
      

    

  

### 1. 实测拆解：魔渊（`067_MoTian`）的策略路由与行为树内部细节

解析魔渊（93棵BT、5套`AIStrategyConfig`、48项GAS技能、611处权重、175处距离判定）的配置结构后，S-GAME的格斗AI设计不再停留在黑盒猜想，原厂策划编写的中文行为名、冷却与权重清晰可见：

- 顶层策略路由（[`AIStrategyConfig_MoTian`](/ai-study/games/pbz/browser?actor=067_MoTian&mode=strategy&tab=flow)，12策略槽 / 36行为定义）：
  - 在`AI.Strategy.Attack`（主动进攻起手）槽位下，共挂16个候选行为，靠`Condition_Distance`（精确使用`/Script/FunctionalTesting.EComparisonMethod`）把距离切得严丝合缝：`抢招_01/02`限定`< 300cm`，`短连段起攻_01/02`限定`< 500cm`（软冷却30s），`长连段起攻_01`限定`< 700cm`，`远距离起攻_01/02`与`嘲讽_01/02`则要求`> 700cm` / `> 600cm`，`双峰贯耳凹`（`BT_MoTian_AllInAttack_02`）更限定`≤ 250cm`且配60s硬冷却。
  - 在`AI.Strategy.PunishCounter`（确反惩罚）槽位下，5档常规确反各配权重`100`（概率12%），高危确反配权重`150`（18%），贴身终结`BT_MoTian_AllInAttack_02`配权重`200`（24%，60s硬冷却），用纯数据表实现“常规确反为主、条件满足时高权重爆发”的博弈梯度。
- 反蹭刀行为树（[`BT_MoTian_AntiPoke`](/ai-study/games/pbz/browser?actor=067_MoTian&bt=BT_MoTian_AntiPoke&mode=bt&tab=flow)，33/33导出零误差解码）：
  - 入口先用`BTDecorator_TargetDistance`（`> 600cm`）区分远/近两套反制逻辑；
  - 内部由`BTComposite_WeightedSelector`叠加`BTDecorator_TensionQuery`（`Tension ≤ 1.0`）与`BTDecorator_Weight`，在多个原厂中文命名的招式节点间加权分流：`左小闪`（`GA_MoTian_Dodge_L`）、`右小闪`（`GA_MoTian_Dodge_R`）、`后撤步`（`GA_MoTian_Dodge_B`）、`闪击`（`GA_MoTian_Skill`）、`普通换边投02`（`GA_MoTian_GEx_03`），以及经`BTTask_RunBehavior`直接钻入子行为树的`快速红蓝眼`（`BT_MoTian_MixUp_Fast`）；
  - 几乎每个`BTTask_ActivateAbility`都勾选了`EndTaskOnTagAdded = true`，分别监听`CharacterState.Action.Phase.Combo`（闪避/闪击立刻进派生）或`CharacterState.Action.Phase.Cancel`（后撤/换边投在取消窗提前结束任务交还控制权）。
- 快慢择与二阶段柱子择（[`BT_MoTian_P2_PillarMixUp`](/ai-study/games/pbz/browser?actor=067_MoTian&bt=BT_MoTian_P2_PillarMixUp&mode=bt&tab=flow)与[`BT_MoTian_MixUp_Slow_Endure`](/ai-study/games/pbz/browser?actor=067_MoTian&bt=BT_MoTian_MixUp_Slow_Endure&mode=bt&tab=flow)）：树内权重不再是均分，实测可直接看到`300 : 200`（60% / 40%）与`300 : 50 : 20`（81% / 14% / 5%）的偏态权重池，配合`350cm` / `600cm`两档距离装饰器实现高频压制与低频变招突袭。

### 2. L1 群体调度与雾门凸包：MetaAI、LeaderAI 与 Puerts 脚本

多怪围攻在动作游戏里最容易走向两个极端：要么全员齐出刀把玩家瞬间淹没，要么外围敌人木讷罚站。`SGameAI/Content/MetaAI/`通过`BP_PBZMetaAIPawn`、攻击令牌（`AttackTokenCount`/`GroupParameter.AttackToken`）和`AI.MetaAIType.LeaderAI`把“车轮战”写成了可调协议（完整80项明文参数见[参数页签](/ai-study/games/pbz/browser?actor=067_MoTian&tab=params)）：

- 主攻与围观分工：拿到`LeaderAI`的主攻手进攻概率拉满`1.00`；外围成员走`EQS_MetaAIMove`环绕占位，以`MetaAI咋呼概率 = 0.20`做虚张声势假动作，保留包围压迫感却不抢主攻刀。
- 定时轮换与即时夺权：常规主攻权按`3.0–7.0s`轮换；开启`受击时更换LeaderAI = True`（延迟`1.0s`防抖）和`完美格挡时夺取LeaderAI = True`。玩家连招压制主攻手超1秒，旁侧敌人顺势接棒；一旦某怪弹反了玩家，立刻夺权打反击。
- Puerts无侵入关卡与统计脚本：247行源码`MobGroupScript_LinkFogDoor.js`（可在[源码页签](/ai-study/games/pbz/browser?actor=067_MoTian&tab=source)阅读全文）在怪群入战时采集雾门`Spline`点集，用Andrew单调链算2D凸包并向内收缩`60cm`（`INSET_UU = 60`），每`100ms`轮询玩家是否完全跨过门槛再封门；616行`BossCombatRecorder.js`则无侵入监听GAS入战/击杀事件完成图鉴与尝试次数统计。

### 3. L2 高层状态树、29 策略槽与 44 键黑板契约

`SGameStateTreeComponent`管理全作20张核心AI StateTree（可在工作台切换[状态树视图](/ai-study/games/pbz/browser?actor=067_MoTian&mode=statetree&tab=flow)逐张查看），从总控`ST_Main`、三张决策树（`DST_ActionSelector`/`DST_BehaviorTreeAction`/`DST_ActivityAction`）到16张动作状态树（`AST_RunStrategyBehaviorTree`、`AST_Ambush`、`AST_Follow_Advanced`、`AST_Patrol`、`AST_PerformWithHidePoint`等），统一经由29个`AI.Strategy.*`标准策略槽与44个强类型黑板键（`1 Bool / 7 Float / 7 Int / 20 Object / 2 Rotator / 7 Vector`）解耦上层状态与单体BT。

原厂在`SGameAITags.ini`与`CombatSystem.ini`中保留了168条中文设计注释：例如`Ability.TacticAction.JumpOut`直书「跳出板边」，`Ability.TacticAction.Reversal`写明「斗反，强制反击」，`Ability.TacticAction.Skill.MixUp`标为「择」；而`BTTask_ActivateAbility`除了直指`GA_*`资产外，还大量采用`GameplayTagQuery`（如`ANY(Ability.TacticAction.MoveDirection.L, Ability.TacticAction.MoveDirection.R)`）在通用模板树（如`BT_Tactic_Shimmy_08`）里按标签动态匹配不同敌人的闪避/压制技能，实现一套战术模板复用于数十个敌种。

## DefaultSGameAI.ini 格斗立回与反制参数精解

`ProjectPBZ/Config/DefaultSGameAI.ini`第3行明文声明了全游戏通用的80项格斗基线（`7 Bool + 3 Int + 70 Float`），单体Boss可在各自`PDA_SGameAIConfig`中覆写：

  
    UE 原生距离轴（100cm = 1m · 配置权重，非实测概率）
    [在距离页签叠加实测BT阈值 →](/ai-study/games/pbz/browser?actor=067_MoTian&tab=distance)
  

  
    
      0 – 350cm

      贴身攻防区（退出立回）

      低于`350cm`立即退出外圈立回；近战起手闪避/格挡半径均锁定`350cm`，不进攻时闪避上限`400cm`，格挡后反击上限`500cm`。

    

    
      350 – 700cm

      近距立回（起攻/差合主战场）

      配置权重：远离`200` / 二人转`100` / 闪避`100`；近距进攻率`0.75`，起攻上限`700cm`、差合`0–600cm`、摸奖下限`300cm`起。

    

    
      700 – 1500cm

      中距游走（零后撤压迫）

      配置权重：二人转`200` / 靠近`100` / 闪避`100` / 远离`0`（刻意归零防消极拖延）；中距进攻率`0.70`，牵制`≥600cm`，摸奖至`800cm`。

    

    
      1500 – 2500cm+

      远距追近 / 超远阈值

      配置权重：靠近`200` / 二人转`100` / 闪避`100`；远距进攻率降至`0.50`，超`2500cm`触发极远追击或脱战评估；三档二人转均持续`2.0–3.0s`。

    

  

| 机制维度 | 实测明文原值（`DefaultSGameAI.ini`） | 实战手感与工程意图 |
| --- | --- | --- |
| 进攻欲望与破防追击 | `LeaderAI进攻概率 = 1.00` · `目标破防时进攻欲望 = 1.00` · 近/中/远攻率`0.75 / 0.70 / 0.50` · `目标受击状态进攻概率 = 0.50` | 破防与主攻权均拉满100%追击；平时按距离平滑降温，避免远距盲目空挥（`全部攻击距离不满足时保底起攻 = False`） |
| 高压反制与假动作 | `反POKE概率 = 0.90` · `反破军概率 = 0.80` · `远程攻击反制概率 = 0.70` · `打差合概率 = 0.30` · `SMART寸止概率 = 0.20` · `MetaAI咋呼概率 = 0.20` | 对无脑轻击蹭刀和破军强攻给到0.90/0.80高压惩罚，0.20概率寸止专门打乱肌肉记忆弹反 |
| 克制“读指令”与防背板 | 近战起手与远程发射均设`无行为权重 = 300` vs 闪避/格挡/针对各`100`；`autocombo:非autocombo = 100:400`、`套路:非套路 = 100:400` | 配置权重刻意让出50%不反应窗口保住玩家命中正反馈，同时把80%权重留给非固定套路派生防止Boss像背板机器 |
| 防无限连与格斗帧数规则 | `正面/背面脱离计数 = 2` · `允许转格挡计数 = 1`（`转格挡概率 = 0.50`）；`减帧时允许格挡 = False` · `霸体时尝试应对攻击 = False` | 连挨2刀触发脱离防无限连，挨1刀可50%概率转防；同时明令禁止不利帧强防，守住玩家的帧陷阱与确反收益 |

## 高位 Boss 实测解码对照（全90敌种可交互浏览）

下表列出本次全量反序列化中体量最大、最具架构代表性的8位主力Boss（点击任意名称直达工作台对应敌种的原生流图）：

| 敌种与官方译名（直达工作台） | 解码BT / 策略配置 | 解析GAS技能 / 权重 / 距离判定 | 架构特点与实测亮点 |
| --- | --- | --- | --- |
| [`035_HuaShan` 华山剑阵 / 大师兄系](/ai-study/games/pbz/browser?actor=035_HuaShan&tab=flow) | `194 BT` / `2 策略` | `149 技能` · `158 权重` · `29 距` | 全库体量之最，涵盖白/蓝/红/双剑多色派系群战协同与`AIStrategyConfig_HuaShan_TwinSword` |
| [`067_MoTian` 暗魔天堡之主：魔渊](/ai-study/games/pbz/browser?actor=067_MoTian&tab=flow) | `93 BT` / `5 策略` | `48 技能` · `611 权重` · `175 距` | 顶级主线Boss标杆：5套策略配置（含`LongZhu_01–04`龙柱变体）、611处实测权重与完整快慢择/柱子择/反蹭刀树 |
| [`069_GuiChai_Red` 鬼差队长：火流星](/ai-study/games/pbz/browser?actor=069_GuiChai_Red&tab=flow) | `71 BT` / `1 策略` | `55 技能` · `89 权重` · `34 距` | 含双刃鬼差召唤、反蓄力与动态闪避，二阶段独立拆为[`075_GuiChai_Red_P2`](/ai-study/games/pbz/browser?actor=075_GuiChai_Red_P2&tab=flow) |
| [`043_Scavenger` 活人偶清道夫](/ai-study/games/pbz/browser?actor=043_Scavenger&tab=flow) | `50 BT` / `0 策略` | `65 技能` · `105 权重` · `66 距` | 实机首战核心Boss，含专属立回模板树与P2狂攻行为簇，66处距离判定覆盖贴身至中远距 |
| [`077_LengTu` 梦差：冷荼](/ai-study/games/pbz/browser?actor=077_LengTu&tab=flow) | `45 BT` / `0 策略` | `54 技能` · `222 权重` · `49 距` | 多阶段召唤型大Boss，222处实测权重覆盖假闪避、反靠近与P5终战行为树 |
| [`047_LeiDang` “虎炮”：雷当](/ai-study/games/pbz/browser?actor=047_LeiDang&tab=flow) | `37 BT` / `1 策略` | `42 技能` · `151 权重` · `30 距` | 格斗命名最规范的模板Boss，P2断臂拆为[`050_LeiDang_P2`](/ai-study/games/pbz/browser?actor=050_LeiDang_P2&tab=flow)并单设高难`NightMare/`行为树池 |
| [`060_GuiChai_Yellow` 鬼差高手（双钩·陌刀）](/ai-study/games/pbz/browser?actor=060_GuiChai_Yellow&tab=flow) | `37 BT` / `1 策略` | `49 技能` · `84 权重` · `23 距` | 双武备并行且显式分设`Normal/`与`NightMare/`高难独立BT池 |
| [`054_ZuoShang` “组织”冥主：左殇](/ai-study/games/pbz/browser?actor=054_ZuoShang&tab=flow) | `33 BT` / `1 策略` | `37 技能` · `151 权重` · `42 距` | 系列宿敌：151处权重、3套超必杀、`AllIn`直连取消窗，二阶段独立拆为[`076_ZuoShang_P2`](/ai-study/games/pbz/browser?actor=076_ZuoShang_P2&tab=flow) |

此外工作台还独立收录了[`000_SGameAI_Shared`](/ai-study/games/pbz/browser?actor=000_SGameAI_Shared&tab=flow)（引擎级共享巡逻/待机/转身/群战子树）与[`999_Shared_Prototypes`](/ai-study/games/pbz/browser?actor=999_Shared_Prototypes&tab=flow)（跨怪复用的Shimmy晃动试探与通用格斗模板树），完整覆盖从全局框架到单体Boss的全部决策链路。

## 边界说明与诚实口径

* 边界说明：本文分析基于《影之刃零》（S-GAME · Unreal Engine 5.7.4 `SGameAI`）公开版本反射结构与行为树配置只读静态快照，覆盖90个敌种与共享包、1,419棵真实BehaviorTree（18,016节点，解析率99.24%）、43套`AIStrategyConfig`、20张`StateTree`与3,852处真实权重；长度保持UE厘米（`cm`/`uu`），时间保持秒（`s`）与毫秒（`ms`）；完整行为树与策略路由见[拆包浏览器 → 魔渊行为树与策略路由](/ai-study/games/pbz/browser?actor=067_MoTian&bt=BT_MoTian_AntiPoke&mode=bt&tab=flow)。

1. 已静态解析覆盖范围（SGameAI · 99.24%节点覆盖）：基于UE 5.7.4 `SGameAI`模块反射类型定义，离线完成60,367/60,832个BT节点对象（99.24%）、43套`AIStrategyConfig`策略路由与20张`StateTree`状态树结构还原，并结合`DefaultSGameAI.ini`、`SGameAITags.ini`、`CombatSystem.ini`与本地化文本表交叉印证。
2. 0.76%未覆盖Blueprint自定义节点诚实标opaque（极少数opaque节点边界）：约0.76%（465/60,832）运行期未加载蓝图自定义节点（如极少数关卡专用的`AICondition_SwitchDifficulty`或`BTTask_AssignBehaviorTreesToGroupMember`自定义槽）在无对应蓝图CDO映射时显式保留节点骨架并标`opaque`，绝不编造参数值；`BTDecorator_Weight`省略`Weight`字段时严格遵循UE5 CDO默认值`1.0`。
3. 原生5页签工作台边界（精简档定位）：本作交付原生5页签（`流图 | 招式 | 距离 | 参数 | 源码`）离线分析工作台与一页架构拆解，不升级为完整档战报调试台。
