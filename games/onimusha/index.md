> 对比MHR的RE Engine思考表，基于TDB运行期类型反射与只读行为表快照（26族/500张BTable/42,554行指令/3,572处随机权重/8,346条Action映射）剖析鬼武者新一代app.btable双轨虚拟机、小队攻击许可与剑戟一闪架构
# 鬼武者：剑之道（Onimusha: Way of the Sword） （精简档 · 全26族BTable全解码）

同样跑在CAPCOM自研的RE Engine上，拿《鬼武者：剑之道》与本站完整档拆解的[怪物猎人：崛起（MHR）](/ai-study/games/mhr/)做横向对照，能一眼看出RE Engine在2021年到新一代剑戟动作项目之间的AI架构跃迁。基于公开版本运行期类型反射（`TDB`元数据）对`app.user_data.EnemyAllBTableList`与动作字典的只读快照整理，我们完整梳理了全26个敌人族、500张`app.btable`行为表、42,554行指令、3,572处真实随机权重、5,499条子表跳转、4,242条跨表调用与8,346条Action GUID → C#招式类映射，并结合15条`app.motion_track.*`帧轨道类型与1,490项弹反一闪交互符号，看清这套新一代剑戟AI引擎的完整运行逻辑。

> 交互工作台：打开《鬼武者：剑之道》原生 app.btable 交互拆包浏览器（原生工作台（流图 | 招式 | 距离 | 参数 | 源码）· 全26敌人族500张BTable全解码）
> 直接浏览实测解码的500张`app.btable`行为表与42,554行指令（佐佐木岩流、酒吞童子双形态、源义经、罗掌愿、大唾拉、弁庆、道狂、畏风/抚雷等12Boss档 + 百秽/怒伐天/夜鸟3精英 + 一目笠/血儿固等11常规兵），支持在`流图`中原地展开`JUMP`与跨表`CALL_IMPORT`、实时切换`中文易读 | 原始符号`，并在`招式`、原生米制`距离`、`参数`（含5组TDB82枚举与15条一闪轨道）和`源码`之间双向定位。
> 入口：[进入原生 BTable 拆包工作台 →](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=37&tab=flow)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | CAPCOM · RE Engine v4.2（新一代`ace.btable` / `app.btable`双轨虚拟机架构） |
| 实测数据源 | 运行期类型反射（`TDB`元数据）只读快照（`EnemyAllBTableList` 26族、500张`cBTableExportData`、8,346条Action GUID映射、5组枚举）+ 公开类型符号（15条`app.motion_track.*`帧轨道、3,311条`Em*`符号、1,490项弹反一闪交互） |
| 运行期核心管线 | `app.EnemyController` → `app.cEnemyAIControllerEntity` → `app.cEnemyAICore`（双轨`<BTableUpdater>`：`_MainBTableManager`主战轨道 + `_InterruptBTableManager`打断轨道，配`<AIStateManager>`与`<EmStateInfoManager>`）；群战调度由`app.EnemyManager._SquadManager`统一发放`_AttackPrivilegeList`攻击许可与`_ChanbaraRhythm`剑戟节奏 |
| 全量解码规模 | 26个可战斗敌人族（12 Boss含双形态`Em507_00/01`、3精英、11常规兵）、500张唯一BTable、42,554行指令、14/14种VM操作符、5,499/5,499条表内`JUMP`、4,242/4,242条跨表`CALL_IMPORT`、3,572/3,572处真实随机权重、2,417处已解析C#动作调用 |
| 战斗节奏特点 | 时代剧剑戟对决（Chanbara），围绕精准防御、方向弹反、当身架招、见切、拼刀锷迫、力动破防与一闪/连锁一闪构建高密度回合交互 |
| 当前站内档位 | 精简档（全26族BTable原生5页签交互工作台 + 一页架构拆解，不含战报调试台） |

## 内部架构演进：从MHR嵌套思考表到`ace.btable`双轨虚拟机

在MHR里，怪物大脑靠数百张`snow.enemy.EnemyThinkData`（RSZ用户数据表）构成5层嵌套思考栈，外层挑状态、内层按距离与血气状态以配置权重抽招。到了《鬼武者：剑之道》，RE Engine不再把决策塞进巨型单怪状态表，而是把AI核心拆解为清晰的四层协同架构：运行期外层状态机 + `ace.btable`双轨字节码虚拟机 + 方向化弹反响应动作类 + `.mot`帧级判定轨道。你可以直接点下方右侧任一层进入工作台对应视图核对实测数据：

  
    
      
        BASELINE · RE ENGINE (2021)
        MHR嵌套思考表范式（对照基线）
      

      
        单怪巨型RSZ配置树
        `snow.enemy.EnemyThinkData`5层嵌套栈

        按状态表 → 距离环/怒气血气子表 → 权重抽招表层层下钻，以“AI主动按态势挑招”为核心。

      

      ↓ `_ConditionList`顺序求值 + 计时/计数器过滤

      
        单向出招权重抽取
        条件表 + 离散权重池 + 软冷却覆写

        玩家打断多归口为通用硬直/倒地/御龙态，较少把“被精防后变招”或“拼刀角力”拆成独立决策表。

      

      ↓ 下发动作ID至动作表与部位伤害盒

      
        60fps整数帧动作层
        动作序列与攻击判定帧

        偏重怪物大体型部位破坏、动作前摇与多招衔接，防御交互以回避/防御性能检定为主。

      

      
        参考本站完整档标杆：
        [查看MHR原生思考表拆解 →](/ai-study/games/mhr/)
      

    

    
      
        NEXT-GEN · ONIMUSHA WOTS (TDB82 VERIFIED)
        鬼武者新一代`ace.btable`双轨剑戟四层架构
      

      [L1 · AICore状态机与小队令牌层
          AIStateManager · SquadManager
        
        `cEnemyAICore` + `_AttackPrivilegeList` + `_ChanbaraRhythm`
        外层仅切4态（`Combat`/`Patrol`/`Alert`/`ReturnHome`），群战经`_SquadManager`统一调度攻击令牌与剑戟节奏，防多人同步围殴。](/ai-study/games/onimusha/browser?actor=em503_00&tab=params)
      ↓ 经`&lt;BTableUpdater&gt;`双轨并行驱动（主战轨 + 打断轨）

      [L2 · ace.btable 双轨虚拟机层
          500表 · 42,554行 · 14操作符
        
        `_MainBTableManager` + `_InterruptBTableManager`（23个功能槽位）
        用14种VM操作符执行`IF/ELSE_IF`距离与态判定、`RANDOM`整数权重抽选、表内`JUMP`与跨表`CALL_IMPORT`；精防/见切/力动破防均走独立切片表。](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=37&tab=flow)
      ↓ 经`cRequestFullBodyAction`与8,346条GUID字典下发C#招式类

      [L3 · C#动作类与方向化弹反响应树
          8,346映射 · 1,490弹反交互
        
        `c1MotAtkAct` / `cMoveAttack` / `cChanbaraSequenceBegin` × 4向格挡弹反树
        同一招`AtkL/R/U/D`按玩家防御品质展开`PlBlock`、`PlParry`、`PlParry_Back`、`GreatParry`、`Rikido_PlParry`与`WaitForIssen`分支。](/ai-study/games/onimusha/browser?actor=em503_00&tab=moves)
      ↓ 由`via.motion.MotionFsm2`按动画帧轴驱动判定盒与变速

      [L4 · 动作时间轴与一闪/弹反帧窗层
          15条motion_track · 7条mesh_cut
        
        `AttackCollision_Parryable` · `EnemyRikidoIssenActivateTrack` · `PlayerChainIssenTrack`
        把可弹反窗、力动/连锁一闪窗、HitStop顿帧与吸魂直接钉在`.mot`帧轴上，变速与顿帧时零漂移同步。](/ai-study/games/onimusha/browser?actor=em503_00&tab=params)
      
        直接查看Em503实测距离分档与权重抽选：
        [打开 Em503_00_CMBT_MAIN#T37 →](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=37&tab=flow)
      

    

  

  
    
      01
      双轨防打断抢占：主战表`_MainBTableManager`负责常规出招与走位，`_InterruptBTableManager`专管被精防、见切、力动破防、玩家阵亡与转阶段插队，互不污染栈帧。
    

    
      02
      数据驱动脚本虚拟机：整张BTable本质是扁平指令表，仅用14种哈希操作符即可表达嵌套条件、复合`AND/OR`、整数随机权重池与跨表复用，策划改表无需改C#代码。
    

    
      03
      帧窗与逻辑解耦：精确到帧的可弹反窗与一闪激活窗沉入`app.motion_track.*`动画轨道，自动跟随`SmoothTimeScale`与HitStop缩放。
    

  

### 1. 运行期核心与`ace.btable` 14操作符虚拟机实测

基于类型反射观测`app.EnemyController`运行期对象结构后，我们完整核实了游戏的AI对象链路：每个敌人控制器经`<MainControllerEntityHolder>.<Entity>`（`app.cEnemyAIControllerEntity`）持有核心`AICore`（`app.cEnemyAICore`），内部并排挂着四套组件——`<BTableUpdater>`（同时管理主战轨`_MainBTableManager`与打断轨`_InterruptBTableManager`）、`<AIStateManager>`（宏观4态切换）、`<EmStateInfoManager>`（维护`_CombatPoint`战意与`_AlertPoint`警戒值）以及`<TargetManager>`。全场景群战协同则收口到单例`app.EnemyManager._SquadManager`，集中分配`_AttackPrivilegeList`攻击许可令牌与`_ChanbaraRhythm`拼刀节奏，常规杂兵在出招指令前常见`cDisableAttackPrivilegeCancel`（427处），正是为了锁定已拿到的攻击令牌、防止连段中途被小队调度收回。

拆开全库500张BTable、42,554行指令后，发现CAPCOM ACE BTable虚拟机一共只依赖14种操作符哈希（已100%还原，零未知操作符）：

| 操作符分组 | 虚拟机指令 | 全库实测次数 | 工程作用 |
| --- | --- | --- | --- |
| 条件分支与逻辑组合 | `IF` / `ELSE_IF` / `ELSE` / `END_IF` / `AND` / `OR` | 4,900组`IF/END_IF` | 支持多层嵌套与复合逻辑，高频命令为`cCheckXZDistance`（2,258次，实测`op=0`为`≤`、`op=1`为`≥`）、`cCheckActionResult`（814次）、`cCompareFloatValue`（768次）、`cCheckChanbaraSequenceAttackIndex`（676次）与`cCheckAngle`（387次） |
| 权重随机抽选 | `RANDOM_BEGIN` / `RANDOM_BRANCH` / `RANDOM_END` | 1,413组抽选、3,572个分支权重 | 块内各分支直接携带整数权重（如`30/20/20/30`或`40/60`），零浮点漂移、可直接归一化为出招概率 |
| 子表与跨表控制流 | `JUMP` / `CALL_IMPORT` / `RETURN` / `STOP` / `BREAK` | 5,499次表内`JUMP` + 4,242次跨表`CALL_IMPORT` | 通过GUID在同表子表（`T0/T1/...`）间跳转，或跨表调用公共`*_ACTION`子表实现招式模块复用 |
| 动作与状态执行 | `EXEC` | 16,010条指令命令 | 最高频为`cRequestFullBodyAction`（3,816次，经`_ActionIndexBody` GUID索引至具体C# Action类）、`cSetFloatValue`（1,736次）、`cRegisterComboBreak`（797次）与`cRequestMoveAction`（591次） |

### 2. 实例直击：从佐佐木岩流（`Em503_00_CMBT_MAIN`）看Boss距离分档与随机权重

打开工作台默认的Boss样本[佐佐木岩流 `Em503_00_CMBT_MAIN`](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=37&tab=flow)（共包含21张关联BTable、320张子表、2,359行指令、40个已解析C#招式类与94处原生米制距离判定），整个决策链一览无余：

- 顶层形态分流（[`T0`](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=0&tab=flow)）：仅6行指令——先用Boss专属命令`cEm503CheckMode`判断当前战斗形态，命中则`JUMP T1`，否则`JUMP T2`，将不同阶段的招式节奏干净隔开。
- 贴身到远距四段分流（[`T37`](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=37&tab=flow)）：同一张子表自上而下用`cCheckXZDistance`按原生米制依次切出四个距离档：
  - `水平距离 ≤ 3m`（贴身）：进入4支`RANDOM`权重池（总权100），按**30% / 20% / 20% / 30%**分别跨表调用`Em503_00_ACTION#T97`、`T98`、`T99`、`T101`；
  - `水平距离 ≤ 4m`（近距过渡）：空分支直通收尾；
  - `水平距离 ≤ 6.5m`（中距压制）：进入2支`RANDOM`权重池，按**40% / 60%**跨表调用`Em503_00_ACTION#T100`与`T103`；
  - `水平距离 ≤ 12m`（远距突进）：确定性调用`Em503_00_ACTION#T100`快速拉近。
- 原地展开跨表招式：在画布中点击任意`Em503_00_ACTION#T97`节点的「+ 原地展开」，即可直接把跨表子表内的`cRequestFullBodyAction`与对应C#动作类展开在同一棵正交树里；切换到[距离页签](/ai-study/games/onimusha/browser?actor=em503_00&tab=distance)还能在米制标尺上一次性纵览该Boss全部94处距离阈值。

### 3. 23个功能槽位与15条一闪/弹反帧轨道

`EnemyAllBTableList`按功能职责把每个敌人的行为表挂在23个标准槽位下，CAPCOM把时代剧剑戟对抗拆成了与巡逻、主战平级的第一公民切片表：

| 槽位分组 | 代表槽位 | 架构职责 |
| --- | --- | --- |
| 宏观生命周期（5槽） | `Table_CMBT`、`Table_APPEAR`、`Table_PTRL`、`Table_ALRT`、`Table_REHM` | 出场演出、巡逻、警戒、主战决策与脱战归巢闭环 |
| 剑戟回合与反制（8槽） | `Table_CMBT_CHANBARA_RYTHM`、`Table_JUST_GUARDED`、`Table_MIKIRI`、`Table_RIKIDO_BREAK`、`Table_ATEMI`、`Table_BLADE_LOCK_LOWER_PLAYER_LOSE`、`Table_CMBT_CHAIN_ISSEN`、`Table_ATTACK_BREAK` | 剑戟主/怯双节奏、被精防后变招、见切应对、力动破防、当身架招、拼刀锷迫、连锁一闪衔接与弹崩冲击 |
| 大招、小队与环境打断（10槽） | `Table_CMBT_ULTIMATE_ATTACK`、`Table_ATTACK_ORDER`、`Table_CONTACT_AVOID`、`Table_PRESSURE`、`Table_UNIQUE_INTERRUPT`、`Table_REMATCH_PHASE_CHANGE_START`、`Table_PL_DIE_INTERRUPT`、`Table_ZAKO_SMASH_INTERRUPT`、`Table_TERRAIN`、`Table_GIMMICK_INTERACT` | 必杀技、小队指令、防贴脸重叠、压迫态、转阶段切表、玩家阵亡/复活与拉门/墙壁等环境打断 |

与逻辑表配合的帧级判定窗则全部沉入`.mot`动画轨道（全15条实测轨道完整收录在工作台[参数页签](/ai-study/games/onimusha/browser?actor=em503_00&tab=params)）：其中3条核心剑戟窗`AttackCollision_Parryable`（可弹反攻击盒）、`EnemyRikidoIssenActivateTrack`（敌人力动一闪激活窗）与`PlayerChainIssenTrack`（玩家连锁一闪接续窗）直接与7条攻防碰撞轨及`CharacterHitStopTrack`顿帧、`SoulAbsorption`吸魂同轴，确保Boss子体变速或拼刀顿帧时攻防判定帧零漂移。

## 全26个可战斗敌人族全量对照

`EnemyAllBTableList`实测共收录26个完整可战斗敌人族（12个Boss档含酒吞童子双形态`Em507_00`/`Em507_01`、3个精英族、11个常规幻魔与人类兵族），中文角色名依据官方《幻魔杂记》23份图鉴与拆包动作/命令实测特征逐一核对映射，全部500张BTable已按家族打包进工作台按需懒加载。点击任意名称可直接跳入对应敌种的原生流图：

| 实体家族与中文名（直达工作台） | 分组 | BTable表数 | 子表 / 指令行 | 解析招式 / 距离判定 | 关键结构特征（BTable + .sdata实测） |
| --- | --- | --- | --- | --- | --- |
| [佐佐木岩流 `Em503_00`](/ai-study/games/onimusha/browser?actor=em503_00&tab=flow) | Boss | 21 | 320 / 2,359 | 40 招 / 94 距 | 全库最复杂多子体Boss；专属`cEm503CheckMode`阶段切流，叠加背后脑状触手连斩与306项弹反/一闪交互 |
| [酒吞童子·形态一 `Em507_00`](/ai-study/games/onimusha/browser?actor=em507_00&tab=flow) / [形态二 `Em507_01`](/ai-study/games/onimusha/browser?actor=em507_01&tab=flow) | Boss双形态 | 13 / 12 | 双全量独立表 | 洒酒点火 / 喷火 | 全库唯一拆成两套完整家族表条目的双形态Boss，自带葫芦子体`GourdSubUnit`，切形态直接整体换表 |
| [罗掌愿 `Em502_00`](/ai-study/games/onimusha/browser?actor=em502_00&tab=flow) | Boss | 17 | 完整剑戟主/反制表 | 含`PARRIED_MAIN`专表 | 断缘幻魔Boss；实测红线连接判定`cEm502CheckConnectStatus`、念力砸物与二阶段巨剪刀冲刺，含172项弹反变体 |
| [源义经 `Em514_00`](/ai-study/games/onimusha/browser?actor=em514_00&tab=flow) | 最终Boss | 22 | 含转阶段切表 | 37 招 · 含八艘跳 | 多阶段最终剑豪Boss；实测白衣/盔甲/鬼武者三阶切换、三角跳空中连踢与`ATEMI_MAIN`/`MIKIRI_AFTER` |
| [大唾拉 `Em500`](/ai-study/games/onimusha/browser?actor=em500_00&tab=flow) · [大夜鸟 `Em501`](/ai-study/games/onimusha/browser?actor=em501_00&tab=flow) · [弁庆 `Em504`](/ai-study/games/onimusha/browser?actor=em504_00&tab=flow) | Boss | 12–17 | 主战+反制切片 | 即身佛 / 双足 / 体术 | 大唾拉含吞食即身佛与武器卡滞，大夜鸟含四足/双足架势与尾疗，弁庆含体术连段与吸魂气焰强化 |
| [道狂 `Em510`](/ai-study/games/onimusha/browser?actor=em510_00&tab=flow) · [畏风 `Em512`](/ai-study/games/onimusha/browser?actor=em512_00&tab=flow) · [抚雷 `Em513`](/ai-study/games/onimusha/browser?actor=em513_00&tab=flow) · [吉冈清十郎 `Em515`](/ai-study/games/onimusha/browser?actor=em515_00&tab=flow) | Boss | 11–18 | 含双人联携与教学 | 弹幕 / 龙卷 / 浮游雷 | 道狂主控分身弹幕与召唤自爆怪，畏风/抚雷具备`Em512Em513`双人联携一闪，吉冈清十郎承载序章教学对话轨 |
| [百秽 `Em300`](/ai-study/games/onimusha/browser?actor=em300_00&tab=flow) · [怒伐天 `Em301`](/ai-study/games/onimusha/browser?actor=em301_00&tab=flow) · [夜鸟 `Em304`](/ai-study/games/onimusha/browser?actor=em304_00&tab=flow) | 精英 | 21–27 | 高密度剑戟中坚 | 巨斧铺毒 / 双翼 / 雷尾 | 承接杂兵与Boss之间的强对抗层级；百秽挂27张表与返血毒雾，怒伐天含双翼血刃强化，夜鸟带雷电尾攻 |
| [一目笠 `Em100`](/ai-study/games/onimusha/browser?actor=em100_00&tab=flow) · [首灯](/ai-study/games/onimusha/browser?actor=em102_00&tab=flow) · [棘丸](/ai-study/games/onimusha/browser?actor=em104_00&tab=flow) · [一目将](/ai-study/games/onimusha/browser?actor=em106_00&tab=flow) · [胧乌](/ai-study/games/onimusha/browser?actor=em107_00&tab=flow) · [亡邪](/ai-study/games/onimusha/browser?actor=em108_00&tab=flow) · [血儿固](/ai-study/games/onimusha/browser?actor=em110_00&tab=flow) · [鳍姬](/ai-study/games/onimusha/browser?actor=em111_00&tab=flow) · [吉冈门人](/ai-study/games/onimusha/browser?actor=em112_00&tab=flow) | 常规兵（11族） | 多表共享基座 | 刀/弓/盾/分裂/水游 | 跨表复用公共`ACTION` | 一目笠派生基础人形64表骨架，血儿固含伸缩触手与分裂起身，鳍姬含潜游水陆切换，胧乌含贴墙倒挂滑翔 |

与MHR把全套AI塞进单怪RSZ文件不同，《鬼武者：剑之道》常规幻魔族广泛采用`CALL_IMPORT`跨表复用公共`Em100_00_ACTION`等通用招式表（工作台已按BFS闭包自动打通每族的跨表引用），而Boss则按战斗阶段与剑戟反制事件独立切片，既减少了重复维护成本，也让“精防变招、见切应对、力动破防、连锁一闪”真正成为架构级的一等公民。

## 边界说明与诚实口径

* 边界说明：本文分析基于《鬼武者：剑之道》（CAPCOM · RE Engine v4.2）运行期类型反射（`TDB`元数据）与`app.btable`只读行为表快照，完整覆盖26个可战斗敌人族、500张`app.btable`行为表、42,554行指令、3,572处随机权重与8,346条Action GUID映射；距离保持原生米制（`m`）；完整行为表与招式反查见[拆包浏览器 → Em503主战BTable流图](/ai-study/games/onimusha/browser?actor=em503_00&btable=Em503_00_CMBT_MAIN&sub=37&tab=flow)。

1. 已100%无损解码范围（500 BTable · 42,554行全解码）：基于只读类型反射从运行期`app.user_data.EnemyAllBTableList`与动作表整理全部26个敌人族（12 Boss含双形态`Em507_00/01`、3精英、11常规兵），14/14种VM操作符、5,499条表内`JUMP`、4,242条跨表`CALL_IMPORT`、3,572处整数随机权重与2,417处C#动作调用均已无损还原。
2. 离线工作台边界与未纳入项（精简档定位）：本作交付原生5页签（`流图 | 招式 | 距离 | 参数 | 源码`）离线分析工作台与一页架构拆解，不升级为完整档战报调试台；本次聚焦行为表决策逻辑，未纳入骨骼动画（`.mot`）资源起止帧数据，全26族已对照官方《幻魔杂记》与实测特征采用中文名呈现，并保留`Em***_00`原始编号副标。
3. 实测比较语义与原始符号对照（距离比较符与双语标注）：`cCheckXZDistance`的`_CheckMethod`经全26族`IF/ELSE_IF`阶梯链路交叉核实：`0`为`≤`（2,211处）、`1`为`≥`（530处）、仅出现在高度差检测中的`2`标为`高差(op=2)`（6处）；画布默认中文易读并支持一键切回原始符号。
