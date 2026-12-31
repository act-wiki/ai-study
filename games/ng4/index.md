> 基于公开版本可读C++类型符号表、111159行基础与补丁CSV资产表及Assets/Config全局配置，剖析白金+Team Ninja新引擎的BehaviorComponent、91份BT_PC/TA双轨行为表、黑板序列信号闭环与DataSheet数据表驱动范式
# 忍者龙剑传4（NINJA GAIDEN 4） （精简档 · 图形工作台）

《忍者龙剑传4》由白金工作室（PlatinumGames）与Team Ninja联合打造，底层运行在一套带有鲜明白金基因（`pt::framework`命名空间）的自研新引擎之上。尽管绝大多数数据分块采用DirectStorage GDeflate硬件压缩格式，但结合公开版本可读C++类型符号表、补齐补丁卷后的全部12份明文CSV索引（`111,159`行），以及两份直读的`Assets/Config/*/config.bin`全局配置切片，已经足以看清这套高速动作AI的四层组件骨架、91份双轨行为表粒度、黑板序列信号闭环与章节Boss编排。

> 交互工作台：打开《忍者龙剑传4》攻击决策流与原生架构浏览器（4页签图形工作台（流图 | 规则 | 名册 | 源码）· 全56家族黑板闭环决策流）
> 默认进入中文`攻击决策流`，全56家族可切换黑板闭环图（默认`EM1500`，涵盖`PL0500`隼龙与`EM0700–EM1600`，直观展开`BehaviorPriority → BT_PC/TA双轨 → sequence_track帧信号反推BlackboardManager → ActionTrigger/Execute → PhysicsSettings`），支持一键切换`宏观架构图`与`中文易读 | 原始符号`双语标注，GDeflate未解压处标`opaque`；并可跨页签检索183项规则、56组名册与4份源码摘要。
> 入口：[进入攻击决策流浏览器 →](/ai-study/games/ng4/browser?tab=flow&mode=decision&entity=ng4-em1500)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | Team Ninja / PlatinumGames · 自研新引擎（`pt::framework` + `app::`） |
| 资产与容器实测 | 全部12份明文CSV共`111,159`行（10份基础卷`@image0..9.csv` `90,026`行 + 2份补丁卷`@patch_image0..1.csv` `21,133`行），索引DirectStorage GDeflate分块`.dat`；公开版本可读C++符号表含`4,187`条AI与Behavior符号及`91`份`BT_PC*/BT_TA*`行为表；全局`Assets/Config/*/config.bin`采用明文结构配置 |
| 原生AI核心模型 | 白金系扁平组件 + 双轨行为表 + 序列轨道 + 强类型数据表：`BehaviorComponent` / `BehaviorPriority` + `91`份`BT_PC/TA` ↔ `app::BlackboardManager` / `BlackBoardActionTriggerComponent` ↔ `15,175`份`sequence_track.bin`（`SendBlackBoardSignalSequence`）+ `DataSheetEventExecutorComponent`（`345`份`DataSheet.bin` / `103`套`TableSchema`） |
| 战斗与物理基础 | 超高速近战攻防、空中连段、血槽技与断肢处决（Obliteration）；`PhysicsSettings.dat`在物理层直接拆分`PlAttack`/`PlDamage`/`EmAttack`/`EmDamage`/`PlEmAttack`攻防通道与`Env_Destruction*`破坏层 |
| 当前站内档位 | 精简档（纯静态类型符号、12份CSV全量普查、`Assets/Config`与10份未压缩`sequence_track.bin`样本解析，配4页签双层图形工作台[默认全56家族黑板闭环决策流 / 宏观架构图](/ai-study/games/ng4/browser?tab=flow&mode=decision&entity=ng4-em1500)，不含GDeflate分块展开与实机Mod） |

## 内部架构分析：组件优先级、双轨行为表与黑板序列闭环

对比[《影之刃零》](/ai-study/games/pbz/)的UE5 StateTree/BehaviorTree与[《鬼武者》](/ai-study/games/onimusha/)的RE Engine BTable，《忍者龙剑传4》代表了日式高速动作游戏的第三条技术路线——重轻量C++组件与时间轴序列轨道、轻庞大可视化节点树，再借强类型数据表把战斗调优彻底外置。工作台默认提供全56家族可切换中文[黑板闭环攻击决策流](/ai-study/games/ng4/browser?tab=flow&mode=decision&entity=ng4-em1500)（默认`EM1500`，支持一键切回[宏观架构图](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l1)与`中文易读 | 原始符号`，GDeflate未解压处诚实标`opaque`）：

  
    
      Platinum pt::framework + app:: · 四层前向管线与反向帧信号闭环
      组件优先级 × 91份BT_PC/TA × 15,175条sequence_track.bin运行拓扑
    

    
      前向调度L1–L4
      序列反向信号闭环
      未压缩Config落点
      [攻击决策流（56家族）→](/ai-study/games/ng4/browser?tab=flow&mode=decision&entity=ng4-em1500)
      [宏观架构图 →](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l1)
    

  

  
    
      [L1
          实体行为与优先级层
          4,187符号 · 91份BT_PC/TA
        
        BehaviorComponent / BehaviorPriority + BT_PC*(47) & BT_TA*(44)
        全员继承`BehaviorAppBaseImpl`，按`BehaviorPriority`仲裁帧级抢占；涵盖`BehaviorEnemyBreakParts`断肢与Boss战场动态地形组件。](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l1)
      
        
        读写黑板状态并按优先级派发动作/阶段切换
        ↓
      

      [L2
          黑板信号闭环层
          19条核心符号
        
        app::BlackboardManager ↔ BlackBoardActionTrigger / Execute
        每帧维护全局与个体战斗信号，键值变更瞬间唤醒触发器并经`BlackboardActionExecuteComponent`落地切招或防反。](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l2)
      
        
        触发DataSheet事件流与强类型动作参数查表
        ↓
      

      [L3
          强类型数据表与事件层
          345 DataSheet · 103 Schema · 235 AssetTable
        
        pt::framework::DataSheetResource + DataSheetEventExecutorComponent
        `TableSchema.bin`与`TableRecord/Dev.bin`严格1:1:1配对，驱动`ActionParam`、关卡刷怪与`SETRTN_BOSS_2ND_MODE`转阶段。](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l3)
      
        
        绑定骨骼动画与精确帧窗时间轴
        ↓
      

      [L4
          高密度时间轴序列轨道层
          15,175 track · 14,553 mot · 9,461 group
        
        sequence_track.bin + animdata.mot + groupdata.bin
        以`BeginTime`/`EndTime`/`InvokeOnce`/`WorkType`/`Reset`精确控帧，承载招式判定、取消窗、断肢处决与敌群波次。](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l4)
    

    <aside class="ngArchSide" aria-label="序列反向信号闭环与未压缩Config实测落点">
      
        
          
          L4→L2反向帧信号闭环（消除轮询空窗）
        

        
          
            1 · 动作帧窗发射
            `sequence_track.bin`（`BeginTime`–`EndTime` / `InvokeOnce`）调用`SendBlackBoardSignalSequence`
          

          ↓ 精确帧点写黑板键值

          
            2 · 黑板中枢更新
            `app::BlackboardManager::update`刷新个体与战场状态位
          

          ↓ 键值变更即时唤醒

          
            3 · 触发器抢占执行
            `BlackBoardActionTriggerComponent` → `BlackboardActionExecuteComponent`零延迟切入派生/防御/转阶段
          

        

        
          [19条黑板符号 →](/ai-study/games/ng4/browser?tab=rules&group=ng4-blackboard-cluster)
          [10份未压缩样本 →](/ai-study/games/ng4/browser?tab=source&file=ng4-uncompressed-samples)
        

      

      
        
          
          未压缩Assets/Config实测落点（57项直读）
        

        
          PhysicsSettings.dat（28项碰撞通道）

          
            `PlAttack`
            `PlDamage`
            `EmAttack`
            `EmDamage`
            `PlEmAttack`
            `Env_Destruction*`
          

        

        
          Contents.dat（29项全局总表入口）

          
            `Pl0000WeaponAssetTable`
            `Pl0500WeaponAssetTable`
            `StageSettingsDataSheet`
            `AbyssRoadDataSheet`
            `BossChallengeResultData`
          

        

        
          [57项Config规则 →](/ai-study/games/ng4/browser?tab=rules&group=ng4-assets-config)
          [原始摘要 →](/ai-study/games/ng4/browser?tab=source&file=ng4-assets-config-file)
        

      

    </aside>
  

### 1. 扁平化行为组件与91份`BT_PC*`/`BT_TA*`双轨行为表

公开可读的4,187条AI与行为符号表明，本作几乎所有动态战斗实体都挂在同一套扁平组件基座上（对应宏观架构[L1层](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l1)）：

- 统一组件与优先级仲裁：`BehaviorComponent::updateStatus`与`BehaviorAppBaseImpl`构成全员行为基类，经`BehaviorPriority`裁决高优动作抢占；敌人部位破坏与断肢拆分为独立的`BehaviorEnemyBreakParts`，连Boss战场交互地形（`BehaviorYukakuBossFloor`）和可破坏场景（`BehaviorDestruction`）都直接复用同一套Behavior生命周期。
- 91份双轨中层行为表（[规则页全量清单](/ai-study/games/ng4/browser?tab=rules&group=ng4-bt-pc-tables) / [原始汇总](/ai-study/games/ng4/browser?tab=source&file=ng4-assets-config-file)）：静态符号表共命中91份双轨行为表——包含47份`BT_PC*`与44份`BT_TA*`，覆盖从`EM0000`到`EM1600`外加尾段`EM8000`（`BT_TA8000_0000`）与`EM9000`（`BT_TA9000_0000`）共计32个实体号段。
- 名册交叉关联与分拆粒度：32个行为表号段中，有18个直接与56组实体名册中的`EM0000–EM1600`一一对齐；另有14个仅见于行为表符号（含`EM0400`/`EM0420`、环绕`EM1400`细拆出的`EM1410–EM1460`共10个子号段，以及`EM8000`/`EM9000`）。观察命名分布可见明显规律：多阶段大型Boss或高阶切形态精英普遍沿`0000/0001/0002`分拆出3–6张表（`EM0800`、`EM1300`、`EM1500`均达上限6张，呈4份`BT_PC` + 2份`BT_TA`配置）；15个家族共带有18份`_L`后缀变体表（如`BT_PC1500_0002_L`、`BT_TA1500_0000_L`、`BT_PC0040_0001_L`），而基础武装兵`EM0000`则仅挂4份`BT_TA`且独有`_C`变体`BT_TA0000_0004_C`。相对地，双主角兼镜像Boss`PL0000`与`PL0500`名下均无`BT_PC/TA`表，与它们直接复用玩家组件骨架（`Pl0000Impl`/`Pl0000Boss_ChargeMove`/`PL0500_BOSS`）的特征一致。在未解压GDeflate表体前，`BT_PC`/`BT_TA`以及`_L`/`_C`的确切运行期语义保持诚实留白。

### 2. 序列帧反向驱动黑板的闭环设计

黑板子系统虽然只露出19条核心符号（见[黑板符号簇](/ai-study/games/ng4/browser?tab=rules&group=ng4-blackboard-cluster)与[宏观架构L2层](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l2)），却是支撑忍龙式零空窗攻防手感的关键枢纽。传统行为树若隔几帧才轮询动画是否播完，连招衔接和防反切换总会多出数帧迟滞；而本作在[L4层](/ai-study/games/ng4/browser?tab=flow&mode=arch&layer=ng4-l4)的15,175条`sequence_track.bin`中直接内置`app::sequence::SendBlackBoardSignalSequence`及其参数结构`SendBlackBoardSignalSequenceParameter`，允许动作时间轴在任意精确帧窗主动写黑板，经`app::BlackboardManager::update`瞬间唤醒`BlackBoardActionTriggerComponent::update`，再由`BlackboardActionExecuteComponent`无延迟切入下一段派生、格挡或转阶段。

从`@image0.dat`中未压缩（`comp=0`）的10份实测样本（[`uncompressed_sequence_track_samples.json`](/ai-study/games/ng4/browser?tab=source&file=ng4-uncompressed-samples)）中，我们已经直接读出`sequence_track.bin`内部明文键名：`InvokeOnce`、`BeginTime`、`EndTime`、`WorkType`、`Reset`与`Asset`，实证时间轴轨道采用自描述键值序列化格式。

### 3. 全量12份CSV资产分布与强类型`DataSheet`体系

将最初普查的10份基础卷（`@image0..9.csv`，`90,026`行）与补充解析的2份补丁卷（`@patch_image0..1.csv`，`21,133`行）合并后，全部12份CSV共包含`111,159`行资产索引（对应规则页[资产规模分布](/ai-study/games/ng4/browser?tab=rules&group=ng4-containers)与[DataSheet符号簇](/ai-study/games/ng4/browser?tab=rules&group=ng4-datasheet-cluster)）。核心非美术逻辑数据全部收束在8类高度规整的容器中：

| 容器子文件 | 基础卷（`@image0..9`） | 补丁卷（`@patch_image0..1`） | 全量合计 | 职责与架构意义 |
| --- | --- | --- | --- | --- |
| `sequence_track.bin` | 10,006 | 5,169 | 15,175 | 全库数量最多的逻辑资产；承载招式判定、特效、取消窗与黑板信号发射，补丁卷新增占比达34.1% |
| `animdata.mot` | 11,938 | 2,615 | 14,553 | 骨骼动画本体（配`append.data`附加数据）与动作时间基线 |
| `groupdata.bin` | 4,388 | 5,073 | 9,461 | 敌群编组与战场波次编排，补丁卷贡献超过全量半数（53.6%） |
| `layout.bin` | 302 | 49 | 351 | 关卡刷怪点、触发体积与战斗区域空间布局 |
| `DataSheet.bin` | 275 | 70 | 345 | `pt::framework::DataSheetResource`强类型配置表（关卡、事件、奖励、动作参数），由`DataSheetEventExecutorComponent`直接解释执行 |
| `AssetTable.bin` | 202 | 33 | 235 | 角色、武器与场景依赖映射表（如`Pl0000WeaponAssetTable`、`Pl0500WeaponAssetTable`） |
| `TableSchema.bin` | 65 | 38 | 103 | 发行版仍随包保留的自描述表结构定义，与`TableRecord`/`TableRecordDev`保持严格1:1:1三件套配对 |
| `TableRecord.bin` (+`TableRecordDev.bin`) | 各65 | 各38 | 各103 | 运行期强类型表记录正文与开发期镜像，支撑`ActionParam`等战斗数值高密度数据化迭代 |

补丁卷的数据增量很有工程参考价值：仅2份补丁CSV就追加了5,169份`sequence_track.bin`、5,073份`groupdata.bin`、70份`DataSheet.bin`与38套新的`TableSchema/Record/RecordDev`三件套，说明发售后期的敌群波次调优、招式取消窗修正与Boss事件微调，绝大多数都通过数据表与序列轨道热替换完成，几乎无需改动C++主干。

### 4. 未压缩`Assets/Config`实测：物理攻防通道与全局注册表

在GDeflate压缩卷之外，安装目录的`Assets/Config/*/config.bin`保留了可直接静默读取的未压缩全局配置文件，本轮补充解析一次性抽出57项明文注册项（见[规则页Config清单](/ai-study/games/ng4/browser?tab=rules&group=ng4-assets-config)与[原始实测文本](/ai-study/games/ng4/browser?tab=source&file=ng4-assets-config-file)）：

- 战斗物理碰撞分层（`PhysicsSettings.dat` · `Assets/Config/5438a420e7e403ae/config.bin`，28项通道标记）：
  - 攻防受击隔离：明确划分`PlAttack`（玩家攻击盒）、`PlDamage`（玩家受击盒）、`EmAttack`（敌人/Boss攻击盒）、`EmDamage`（敌人受击与断肢部位盒），以及双方共用的`PlEmAttack`、`PlEmDamage`，把招式命中、招架反击与部位破坏检测在物理通道层干净拆开；
  - 推挤、机关与破坏交互：配齐`Push`防穿模推挤、`Env_JumpThrough`/`Fix_JumpThrough`单向跃穿、`Gimmick`/`PlGimmick`/`EmGimmick`/`NpcGimmick`/`PlEmGimmick`五类机关通道，以及多达8条场景破坏细分通道（`Env_Destruction`、`Env_DestructionDynamics`、`Env_Destruction_CameraThrough`、`Env_Destruction_NoAttach`、`SmDestruction`等），与组件侧的`BehaviorDestruction`和Boss拆地形机制严丝合缝；另有`SoundAreaPlayer`与`SoundAreaPlayer_PlSide`服务玩家侧声学区判定。
- 全局资产与模式总表（`Contents.dat` · `Assets/Config/c5a5b963ba5498da/config.bin`，29项明文入口）：
  - 角色与场景依赖表：直接登记`Pl0000WeaponAssetTable`、`Pl0500WeaponAssetTable`双主角武器映射表，以及`ParentSceneAssetTable`、`IncludeAssetTable`/`IncludeAssetTableTitle`/`IncludeAssetTableStage`、`CutSceneAssetTable`、`TutorialAssetTable`、`PointJumpAssetTable`、`ArchiveTextAssetTable`、`ParentAssetTable`；
  - 玩法与战斗`DataSheet`清单：显式列出`StageSettingsDataSheet`、`AbyssRoadDataSheet`、`RewardDataSheet`、`PriceIncreaseDataSheet`、`WantedDataSheet`、`OrderDataSheet`、`ItemDataSheet`、`UIHudParamDataSheet`、`ActVoVariationsDataSheet`、`ClosedCaptionDataSheet`；
  - 多模式结算与反馈：含`TriggerEffect`与7组模式结算结构（`ChapterResultData`、`PurgatoryResultData`、`AbyssResultData`、`AbyssSectionResultData`、`ChallengeResultData`、`BossChallengeResultData`、`AllResultData`），直接勾勒出主线章节之外的炼狱（Purgatory）、深渊（Abyss）与Boss试炼共享同一套DataSheet配置管线的全局骨架。

## 典型Boss与章节编排案例：56组名册与双轨行为表交叉对照

1,630条实体符号被归并为56组完整名册（12位Boss、6类精英、33类常规敌兵与5组主角/友方，见[名册全表](/ai-study/games/ng4/browser?tab=roster&roster=ng4-pl0000)与[高位Boss节选](/ai-study/games/ng4/browser?tab=source&file=ng4-enemy-ids)）。把类型符号规模与91份`BT_PC*/BT_TA*`行为表交叉对照，可以一眼看出各核心Boss与高阶形态怪的复杂度分布：

| 实体家族（直达名册） | 定位 | 关联符号 / 阶段标记 | 匹配`BT_PC/TA`表 | 实测核心战斗机制与代表符号 |
| --- | --- | --- | --- | --- |
| [`PL0000`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-pl0000) | 主角 / 镜像Boss | 421 / 20 | 无`BT_PC/TA` | 含`PL0000_BOSS`、`Pl0000Boss_ChargeMove`、`Pl0000Impl`与`Pl0000WeaponAssetTable`，主角模组直复用于人形镜像对决 |
| [`PL0500`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-pl0500) | 隼龙 / `RyuBoss` | 302 / 4 | 无`BT_PC/TA` | 含`PL0500_BOSS`、`Shrine2-4_RyuBoss_Spawner`、`Pl0500WeaponAssetTable`及火/暗/凤/风四系忍法（`Ninpo_Fire/Drak/Phoenix/Wind`） |
| [`EM1500`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1500) | 多阶段破坏巨型Boss | 99（敌方第一）/ 10 | 6（4 PC + 2 TA，含2份`_L`） | `Em1500LoopBodyCtrl`、`BuildBreakLightning`、`SK_build_BossGround_PH1/PH2_Before_a00_phasechange`两阶段破坏战场切换及横纵火息/侧眼激光 |
| [`EM0700`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em0700) | 多机械臂重装Boss | 72 / 40 | 3（1 PC + 2 TA，含1份`_L`） | 独立控制`ArmA`/`ArmB`/`ArmC`/`ArmAll`四组臂部组件，协同3路`Laser`、`Missile`与多型`Bomb`饱和压制 |
| [`EM1000`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1000) | 九尾狐 / 妖伞Boss | 57 / 2 | 5（3 PC + 2 TA，含1份`_L`） | `EM1000_FOX`、`Em1000TreeImpl`地形妖树、`Umbrella_Guard`伞防、`MistZone`迷雾区与`TailCatch`/`FoxBomb` |
| [`EM1600`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1600) | 力量/速度双模式Boss | 55 / 2 | 3（3 PC + 0 TA） | 显式拆分`EM1600_POWER`与`EM1600_SPEED`双姿态，配`BladeTrap`/`BombTrap`刃阵陷阱与`WarpCombo1–3`瞬移连段 |
| [`EM1200`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1200) | 地狱鲨鱼Boss | 47 / 1 | 4（2 PC + 2 TA，含1份`_L`） | 对应`ClubAndHell3-3_SharkBoss_Spawner`，具备`CallFish`召鱼群、`BiteCatch`咬投、`SharkBossPhase2`与`enter_hellgate` |
| [`EM1400`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1400) | 暗影/旧式双态Boss | 38 / 1 | 4（3 PC + 1 TA） | 含`EM1400_OLD`与`EM1400_SHADOW`变体及重力球/牵引/10m与20m重力弹；周边另细拆出`EM1410–EM1460`共10组BT子号段 |
| [`EM1100`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1100) | 天狗Boss | 35 / 3 | 3（2 PC + 1 TA） | 对应`Shrine2-4_TenguBoss_Spawner`，含`FlyMode`/`FlyModeEnd`空地切换、`Phase2_Start`、`Funnel`浮游刃与`WingShot` |
| [`EM1300`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em1300) | 二阶段远程斩击Boss | 20 / 5 | 6（4 PC + 2 TA，含2份`_L`） | 符号精炼但行为表满配6张，含`2ND_MODE_Start`、`Phase2_Ranged_Slash`与转阶段演出`Mvt_Phasechange_Frame_Break_Cine` |
| [`EM0800`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em0800) | 三武器切形态精英 | 18 / 11 | 6（4 PC + 2 TA，含2份`_L`） | 具备完整`hammer`/`sword`/`whip_modechange_st/lp/ed`三武器切态与`em0800_phasechange`，行为表密度与终极Boss持平 |
| [`EM0900`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em0900) | 陷阱机械Boss | 12 / 4 | 5（3 PC + 2 TA，含1份`_L`） | 含`EM0900_BOSS`、`SETRTN_EM0900_BOSS_APPEAR`、`BladeTrap`/`BombTrap`、`Machinegun`与`EnergyCannon` |

常规与精英梯队同样体现出清晰的分层复用：标准武装敌兵家族[`EM0000`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em0000)（66符号 / 4份`BT_TA`）单靠一个大号段覆盖长刀、步枪、导弹与飞行步枪（`FLY_RIFLE`）及强敌变体；精英[`EM0520`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em0520)（51符号）扩展出`_2`至`_5`及`SHADOW`多体暗影分身与居合次元斩；炮塔载具精英[`EM0410`](/ai-study/games/ng4/browser?tab=roster&roster=ng4-em0410)（41符号 / 1份`BT_TA`）专职`TurnFort`/`TurnLaser`/`BigLaser`旋转火力网。

在关卡宏观编排侧（见[关卡与试炼清单](/ai-study/games/ng4/browser?tab=rules&group=ng4-boss-progression)及[符号簇摘要](/ai-study/games/ng4/browser?tab=source&file=ng4-clusters-bb-ds)），符号表清晰划分了主线第1章至第6章各关卡Boss调度节点（如`BG_1_1_Boss`–`BG_1_3_Boss`、含半友方交互节点`BG_2_3_Boss_HalfNPC`的多阶段节点至`BG_6_2_Boss_02`）与独立Boss挑战试炼任务（`BossChallengeMission*`），统一由`BossChallengeManager::update`与`BossChallengeJobSystem::update`调度，并配有专属断肢终结与二阶段演出钩子（`OBLITERATE_BOSS`、`OBLITERATE_BOSS_RYU`、`FINISH_ATK_BOSS`、`Boss_Finish_Filter_RYU`、`SETRTN_BOSS_2ND_MODE`）。

## 边界说明与诚实口径

* 边界说明：本文分析基于《忍者龙剑传4》（PlatinumGames × Team Ninja）12份明文CSV索引（111,159行）、公开版本可读C++类型符号与`Assets/Config/*/config.bin`全局配置只读静态整理，覆盖4,187条AI符号、91份`BT_PC*/BT_TA*`行为表与56组实体名册；完整黑板闭环与名册见[拆包浏览器 → 攻击决策流与名册](/ai-study/games/ng4/browser?tab=flow&mode=decision&entity=ng4-em1500)。

1. 已实测解码范围（111,159行CSV · 4,187符号）：核实`sequence_track.bin`（15,175）、`animdata.mot`（14,553）、`groupdata.bin`（9,461）、`layout.bin`（351）、`DataSheet.bin`（345）、`AssetTable.bin`（235）及`TableSchema/TableRecord/TableRecordDev.bin`（各103份）体量；直读`PhysicsSettings.dat`（28项碰撞通道）、`Contents.dat`（29项总表入口）与10份未压缩`sequence_track.bin`样本。
2. 压缩块边界说明（DirectStorage GDeflate）：数据分卷中绝大多数分块采用DirectStorage GDeflate硬件压缩格式，本轮零依赖静态架构梳理未做分块批量解压，因此345份`DataSheet.bin`、103套`TableRecord`与15,175份`sequence_track.bin`的表内行记录与逐招帧数暂未展开并标`opaque`。
3. 语义克制与交付范围（符号来源与精简档定位）：全部类型符号严格取自公开版本可读C++ RTTI/符号表与未压缩全局配置样本；`BT_PC`/`BT_TA`及`_L`/`_C`后缀的精确运行期分工在未展开表体前如实保留为观察事实。本作按精简档交付，不包含游戏内Mod与实机战报录制。
