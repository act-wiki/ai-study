> 基于公开试玩版可读模块符号与双RDB（root.rdb+system.rdb）资产结构分析，剖析Katana Engine四层AI架构、20/20全量_RGK0000图分布、Groupthink 97条群战防围殴协议、ShuraIkusaba修罗双轨Boss与Chara/Mujina脚本生态
# 仁王3 Demo（Nioh 3 Demo） （精简档 · 图形工作台）

分析《仁王3 Demo》最值得细看的工程切片，是Team Ninja在Katana Engine（KTGL）中打磨出的一套层次分明的多人混战与个体分层框架。基于公开试玩版保留的625+条核心AI可读符号，以及`root.rdb`（184,223条）与`system.rdb`（68,987条）共253,210条双RDB资产目录普查，全部20/20份`_RGK0000` KIDSGRAPH状态图（合计4,556个`INGK0000`节点块）、97条`Groupthink::*`群战规则、15条`ShuraIkusaba::*`修罗战场双轨Boss接口与89条`Chara::*`（含24条拟态箱怪`Chara::Mujina::*`）脚本原语均已悉数核实。

> 交互工作台：打开《仁王3 Demo》攻击决策流与原生架构工作台（4页签图形工作台（流图 | 规则 | 名册 | 源码）· 双RDB 20/20图全通 · 3套中文攻击决策流）
> 默认进入中文`攻击决策流`，提供3套专题决策树（默认`Groupthink`97原语5段群战防围殴审批决策树、个体`aigraph→KTGLBehaviorTree→招式集`、修罗战场+貉拟态箱怪触发树），支持一键切换`宏观架构图`与`中文易读 | 原始符号`双语标注，KTID未反查处诚实标`opaque`；并可跨页签查验268条规则、20/20份`_RGK0000`图名册与625行明文符号。
> 入口：[进入攻击决策流工作台 →](/ai-study/games/nioh3-demo/browser?tab=flow&mode=decision&entity=nioh3-groupthink)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | Team Ninja / KOEI TECMO · Katana Engine（KTGL） |
| 模块符号与双RDB容器 | 公开试玩版可读模块符号 + 双RDB共253,210条资产条目——`package/root.rdb`（`_DRK0000`，184,223条 / 42种`type_hash` / 111个`.fdata`）+ `package/system.rdb`（68,987条）；另含`archive/archive_00..19.bin`（`LFMB`） |
| 原生AI四层模型 | L1 `Groupthink::*`（97条群战协同与防围殴原语）→ L2 `kids::aigraph`（20/20份`_RGK0000` KIDSGRAPH，共4,556个`INGK0000`块 + `LocalBlackboard` + 14项API）→ L3 `KTGLBehaviorTree`（11类节点 + `BehaviorTreeThread` + `CActionSetNode`）→ L4 `kids::automaton` AnimGraph + `_A2G0400` + `_N1G0000` |
| 关卡与特色妖怪接口 | 625+条核心AI/行为符号，含15条`ShuraIkusaba::*`修罗战场双轨Boss编排、89条`Chara::*`感知与触发盒接口（内含24条拟态箱怪`Chara::Mujina::*`）及`Duel`/`WaveBattle`/`Mugen`统一Boss框架 |
| 站内交付口径 | 精简档（纯静态RDB/EXE架构解析 + 4页签双层图形工作台[默认3套中文决策流 / 宏观架构图](/ai-study/games/nioh3-demo/browser?tab=flow&mode=decision&entity=nioh3-groupthink)，不含游戏内Mod与实机战报录制） |

## Katana Engine四层AI架构与双RDB资产底层

对照公开试玩版可读符号与双RDB资产结构，Katana Engine把多怪混战调度、宏观状态流转、战术招式树与骨骼动画执行切为四层，每层通过32-bit KTID哈希或明确的数据契约向下交付。工作台画布默认展开3套中文[攻击决策流](/ai-study/games/nioh3-demo/browser?tab=flow&mode=decision&entity=nioh3-groupthink)（群战防围殴、个体大脑、修罗战场与貉），支持一键切换[宏观架构图](/ai-study/games/nioh3-demo/browser?tab=flow&mode=arch&layer=nioh3-l1)与`中文易读 | 原始符号`标注（KTID未反查处标`opaque`）；点击下方任意层级或右侧索引胶囊，可直接跳入对应画布或规则分组：

  
    
      Katana Engine (KTGL) · 4-Layer AI Architecture
      四层协同堆栈与向下数据契约
    

    
      L1 群战调度
      L2 状态图/黑板
      L3 行为树
      L4 动画/导航
      [攻击决策流 →](/ai-study/games/nioh3-demo/browser?tab=flow&mode=decision&entity=nioh3-groupthink)
      [宏观架构图 →](/ai-study/games/nioh3-demo/browser?tab=flow&mode=arch&layer=nioh3-l1)
    

  

  
    
      [L1 · 群战指挥与防围殴层
          97条原语 · 6态势 · 6计时器
        
        Groupthink:: 群战协同与主攻权配额中枢
        多阵营列表 → 14项`Exclusion*`裁剪 → 徒党/前锋排序 → 门票审批与FPS自适应冷却。](/ai-study/games/nioh3-demo/browser?tab=flow&mode=arch&layer=nioh3-l1)
      
        [状态控制 (20)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-0)
        [门票判定 (27)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-1)
        [互斥过滤 (14)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-3)
        [97符号原文](/ai-study/games/nioh3-demo/browser?tab=source&file=nioh3-groupthink-list)
      

    

    
      
      ↓ 写入6态群战指令（Attack/Attention/Defense/FollowUp/Rescue/StaminaRecover）与主/副目标
    

    
      [L2 · 高层状态图与黑板层
          20/20 _RGK0000（4,556块）· 14项API
        
        kids::aigraph（KIDSGRAPH + LocalBlackboard）
        经`AIGraphAgentNameHash`/`StateMachineNameHash`绑定二进制图，配局部黑板与`mud::from_kidshost::EvaluateScript`。](/ai-study/games/nioh3-demo/browser?tab=flow&mode=arch&layer=nioh3-l2)
      
        [aigraph API (14)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-aigraph)
        [root 7图 (2,861块)](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0xce279af4)
        [system 13图 (1,695块)](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x102dd706)
        [20图头部表](/ai-study/games/nioh3-demo/browser?tab=source&file=nioh3-rgk-headers)
      

    

    
      
      ↓ 按宏观状态激活对应的行为树线程、动态链接子树与局部黑板参数
    

    
      [L3 · 战术决策树与招式集层
          11类BT节点 · BehaviorTreeThread
        
        KTGLBehaviorTree + CActionSetNode动作集
        独立线程运行复合/装饰/叶节点，以`CBehaviorTreeDynamicLinkNode`热插拔招式子树，由`ActionSet_id_`索引招式表。](/ai-study/games/nioh3-demo/browser?tab=flow&mode=arch&layer=nioh3-l3)
      
        [11类BT节点](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-bt-nodes)
        [ShuraIkusaba (15)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-shura-boss)
        [Chara/Mujina (89)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-chara-api)
      

    

    
      
      ↓ 向角色动作系统发出`RequestActionTrans`与`ActionID`请求
    

    
      [L4 · 动作图与导航执行层
          18,323 _A2G0400 · 6 _N1G0000 · 5 mmdb
        
        kids::automaton AnimGraph + 骨骼分层混合 + 导航网格
        经`ApplyAction*`落地动画状态机，由`LayeredBlendSkeleton`叠加上半身远程射击并结合导航网格位移。](/ai-study/games/nioh3-demo/browser?tab=flow&mode=arch&layer=nioh3-l4)
      
        [dok_191f2be8样本](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-dok-0x191f2be8)
        [42种RDB魔数](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-rdb-types)
        [625行AI符号](/ai-study/games/nioh3-demo/browser?tab=source&file=nioh3-ai-strings)
      

    

  

### 1. 双RDB→FDATA分块解压打通：253,210条资产与20/20 `_RGK0000`全量核验

Katana Engine不按可读路径存放资源，而是经`IDRK0000`索引表按32-bit `type_hash`与`file_hash`映射到`.fdata`数据卷。本次补充拆包同时打通了两套差异化压缩格式：

- `package/root.rdb`（184,223条 / 42种`type_hash` / 111个`.fdata`）：采用`flags=0x120000`分块格式（4B块长 + zlib流），抽检完成40/42种`type_hash`魔数普查（可在[规则页42种RDB魔数表](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-rdb-types)检索）。
- `package/system.rdb`（68,987条）：采用`flags=0x420000`扩展分块格式（10B块头 = 2B块长 + 8B块哈希 + zlib流），定位并字节精确解出存放于`0x38f972af.fdata`中的全部13份系统级`_RGK0000`图。

两座RDB合计覆盖253,210条资产条目，其中与AI决策、动作和空间寻路直接相关的核心容器如下：

| `type_hash` | 条目数 | 实测魔数 | 角色说明 |
| --- | --- | --- | --- |
| `0xb1630f51` | 20（`root` 7 + `system` 13） | `_RGK0000` / `INGK0000` | `KIDSGRAPH`状态与行为图，20/20全部字节精确解出，合计4,556个`INGK0000`节点块 |
| `0x20a6a0bb` | 12,149 | `_DOK0000` / `IDOK0000` | `KIDSOBJDB`核心对象数据库，样本[`0x191f2be8`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-dok-0x191f2be8)直接露出敌人动画图与脚本行为更新桥接 |
| `0x6fa91671` | 18,323 | `_A2G0400` | G2A骨骼动画资产 |
| `0x54738c76` | 10,444 | `OC1G2` | 场景与角色碰撞体 |
| `0x786dcd84` | 6 | `_N1G0000` | 大型关卡导航网格，供AI寻路与包围走位 |
| `0xcbfd49b2` | 5 | `mmdb0002` | Motion DB动作元数据库 |

核对全部20/20份已解`_RGK0000`的二进制头（完整逐行清单见[`KIDSGRAPH_20_RGK_Headers.txt`](/ai-study/games/nioh3-demo/browser?tab=source&file=nioh3-rgk-headers)），所有文件均严格遵循`HeaderSize=32`（`0x20`）、`Ver=14`（`0x0e`）的统一结构，且偏移`+0x10`处的uint32节点数声明与全文扫描`INGK0000`签名计数达成100%字节吻合（总解包体积1,790,860B，共4,556块）。把20张图按来源卷与节点规模分层后，可以看到清晰的工程职责分化：

| 来源卷与分块格式 | 规模档位（份数） | 文件哈希（`INGK0000`块数 / 解压字节） | 架构观察 |
| --- | --- | --- | --- |
| `root.rdb`（`0x8baaa1ce.fdata`，`flags=0x120000` · 7份合计2,861块 / 1,097,348B） | 重型主图 · 430–431块（3份） | [`0xce279af4`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0xce279af4)（431 / 162,988B）、[`0x05c37956`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0x05c37956)（430 / 162,640B）、[`0xd813e276`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0xd813e276)（430 / 162,640B） | 全部分布在392–431块窄区间，且出现三组完全等长双胞胎图（162,640B×2、152,344B×2、152,196B×2），疑似同骨架变体或双版本状态机模板 |
| `root.rdb`（同上） | 常规主图 · 392–393块（4份） | [`0x1e710c81`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0x1e710c81)（393 / 152,344B）、[`0x92b508c4`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0x92b508c4)（393 / 152,344B）、[`0x0bc5547f`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0x0bc5547f)（392 / 152,196B）、[`0x20e55b61`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-rgk-0x20e55b61)（392 / 152,196B） | 与430块档合计贡献全库62.8%节点块（2,861/4,556），承载主力角色/敌人的重型通用宏观图 |
| `system.rdb`（`0x38f972af.fdata`，`flags=0x420000` · 13份合计1,695块 / 693,512B） | 大型系统图 · 301–430块（3份） | [`0x102dd706`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x102dd706)（430 / 165,340B）、[`0x8698a511`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x8698a511)（398 / 158,308B）、[`0x024496ee`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x024496ee)（301 / 123,628B） | 体量与`root.rdb`主图相当（`0x102dd706`更达165,340B全库最大字节），承担常驻核心系统级控制图 |
| `system.rdb`（同上） | 中型系统图 · 121–185块（2份） | [`0x0fd85e42`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x0fd85e42)（185 / 79,820B）、[`0x8e1fea2e`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x8e1fea2e)（121 / 49,864B） | 跨数量级阶梯的中段，对应独立子系统或专项状态机 |
| `system.rdb`（同上） | 轻量模块图 · 29–63块（5份） | [`0x7d27d0cb`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x7d27d0cb)（63 / 24,052B）、[`0xc5b96011`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0xc5b96011)（54 / 22,412B）、[`0xe2b5c40e`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0xe2b5c40e)（45 / 21,068B）、[`0xf48e2834`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0xf48e2834)（43 / 20,740B）、[`0x29333715`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x29333715)（29 / 17,292B） | 紧凑型辅助状态图，常用于伴随行为、机关交互或轻量控制回路 |
| `system.rdb`（同上） | 极简子图 · 4–14块（3份） | [`0xe6526cb6`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0xe6526cb6)（14 / 8,360B）、[`0x4c54a89c`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x4c54a89c)（8 / 1,420B）、[`0x896d93ea`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-sysrgk-0x896d93ea)（4 / 1,208B） | 最小图仅4个`INGK0000`块、1.2KB，证实`system.rdb`同时收纳极轻量原子级状态图模板 |

而在12,149份`_DOK0000`对象库中，已解样本[`dok_191f2be8.bin`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-dok-0x191f2be8)（3,200B）暴露出14条可读符号，包括`AnimGraph::CP_HUMAN_COMMON_UPPER_GATLING_SHOOT_LOOP_ENEMY`、`kids::animationgraph::blend::LayeredBlendSkeleton`、`CreateApplyTargetSkeletonClone`与`mud::from_kidshost::UpdateBehavior`。这印证了KIDSOBJDB充当引擎粘合容器：把敌人上半身远程射击循环叠加层、骨骼克隆混合与宿主机脚本行为更新封装在一起，免去AI层为“边移动边射击”拆出组合爆炸的静态动作态。

### 2. 双层个体大脑：`kids::aigraph`（14项API）与`KTGLBehaviorTree`（11类节点）

个体决策层面，Katana Engine把高层状态流转与底层招式树分置两套模块：

- 高层状态与黑板层（[`kids::aigraph` 14项接口](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-aigraph)）：其中9项负责KTID哈希配置绑定（`AIGraphAgentNameHash`、`AIGraphStateMachineNameHash`、`AIGraphObjDBHash`、`AIGraphObjectDatabaseResourceHash`、`AIGraphObjectNameHash`、`AIGraphSingletonDBHash`、`AIGraphHelperObjectNameHash`、`AIGraphExecuteHelper`、`AIGraphSettingBase`，外加`HasLocalBlackboard`/`LocalBlackboardHash`/`LocalBlackboardObjectHash`），1项执行运行时宏观条件求值（`kids::aigraph::EvaluateConditionForAIGraph`），4项提供黑板参数读写（`GetBlackboardParameter`/`SetBlackboardParameter`及两项`Vector4`向量重载），并经`mud::from_kidshost::EvaluateScript`与关卡脚本互通。
- 战术行为树与招式集层（[`KTGLBehaviorTree` 11类节点](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-bt-nodes)）：运行在独立`BehaviorTreeThread`上，11类标准节点职责齐整——

| 节点角色 | 实测节点类（共11类） | 工程职责 |
| --- | --- | --- |
| 复合控制节点（4类） | `CBehaviorTreeRootNode`、`CBehaviorTreeSequentialNode`、`CBehaviorTreeOneSelectorNode`、`CBehaviorTreeParallelNode` | 根节点、顺序执行、单选优先级分支与并行监控 |
| 装饰器节点（4类） | `CBehaviorTreeDecoratorNode`、`CBehaviorTreeConditionDecoratorNode`、`CBehaviorTreeLoopDecoratorNode`、`CBehaviorTreeReverseDecoratorNode` | 基类包装、条件准入拦截、循环重复与布尔取反 |
| 子树链接节点（2类） | `CBehaviorTreeStaticLinkNode`、`CBehaviorTreeDynamicLinkNode` | 静态子树复用与运行时按黑板热插拔子树（不同武器模组、常暗/狂暴阶段无需复制整棵行为树） |
| 叶任务节点（1类） | `CBehaviorTreeLeafNode` | 结合`CActionSetNode`（`ActionSet_id_`）索引招式表，并配合`EnemySearchOn/Off/PauseNode`控制感知开关，最终经`Character::RequestActionTrans`与`kids::placeable::model::ApplyAction*`（含循环、镜头/光照联动重载）落地动作 |

## 核心子系统剖析：`Groupthink` 97条群战防围殴协议

仁王系列经常同时让玩家面对2–5名近战与远程敌人，在修罗战场（`ShuraIkusaba`）或同行NPC任务中甚至会出现敌方、友军与第三方混战。公开试玩版符号表保留的全部97条`Groupthink::*`符号（原文见[`Groupthink_97_Rules.symbols`](/ai-study/games/nioh3-demo/browser?tab=source&file=nioh3-groupthink-list)），完整勾勒出Team Ninja把“一窝蜂围殴”驯服成“有节奏车轮战”的五段式管线：

  
    
      Groupthink::* · 97 Symbols / 5-Stage Anti-Gank Pipeline
      群战协同防围殴5阶段调度流水线
    

    
      [在攻击决策流画布展开 →](/ai-study/games/nioh3-demo/browser?tab=flow&mode=decision&entity=nioh3-groupthink)
      [按分组浏览全部97条 →](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-0)
    

  

  
    [01 阵营建表
      多阵营初始化
      `InitEnemy/Friend/Third/WorldNpcList` + `CopyList`生成工作副本
      gt-2 · 17条](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-2)
    →
    [02 互斥过滤
      14项`Exclusion*`
      剔除未察觉、脱战、远程射击中、特定动作态与已占职责候选怪
      gt-3 · 14条](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-3)
    →
    [03 排序编队
      徒党与前后职责
      `SortListByRoleVanPriority` / `ForTotouOpponent`，头设前锋尾设支援
      gt-2 · 职责派发](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-2)
    →
    [04 门票审批
      镜头与态势核验
      查`LockonTarget`、倒地、难度与注视人数，满额则`CancelWantToAttack`
      gt-1 · 27条](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-1)
    →
    [05 派发与冷却
      6态势 + FPS计时
      下发6态与主副目标，按`TimerByFPS`折算6套冷却并随机错峰
      gt-0(20) + gt-4(19)](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-4)
  

站内浏览器已将全部97条原语按职责拆分为5组，每组内部结构高度工整：

| 分组（直达规则页） | 数量 | 核心机制与代表符号 |
| --- | --- | --- |
| [状态与目标控制（`nioh3-gt-0`）](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-0) | 20 | 写入6大群战态势（`SetCharacterStateAttack`/`Attention`/`Defense`/`FollowUp`/`Rescue`/`StaminaRecover`）、邻近同伴联动救援/补刀（`SetNear[Player]CharacterStateFollowUp/Rescue`）、强制撤回攻击申请（`CancelCharacterWantToAttack`）、执行态锁定（`SetCharacterPlanExecute`）及主副目标分离（`SetMainTarget*`/`SetSubTarget*`） |
| [态势感知与门票判定（`nioh3-gt-1`）](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-1) | 27 | 总条件入口`ConditionDetermination`；个体举手与状态/危机检测（`IsCharacterWantToAttack`、`IsCharacterDanger`、`IsCharacterRequestFollowUp`、`IsCharacterAwareJustNow`、`IsCharacterDistanceModeChanged`、`IsCharacterState*`）；玩家镜头与公平保护（`IsTargetPlayerLockonTarget`、`IsTargetDownState`、`IsNormalDifficulty`、`IsTargetOtherTotouTarget`、`IsTargetPlayerAttacked`） |
| [阵型队列与职责分配（`nioh3-gt-2`）](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-2) | 17 | 四阵营建表（`InitEnemyGroupList`/`FriendGroupList`/`ThirdGroupList`/`WorldNpcList` + `InitList`/`CopyList`）、4种队列排序（`SortList`/`SortListPriority`/`SortListByRoleVanPriority`/`SortListForTotouOpponent`）、人数查询（`GetRegistrationNum`/`GetRoleRegistrationNum`）与4种职责赋予（`SetRoleFromHead`/`SetRoleFromEnd`/`SetRoleAll`/`SetRoleRandom`） |
| [互斥排除过滤器（`nioh3-gt-3`）](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-3) | 14 | 5对对称`*` / `*Other`过滤原语（`ExclusionActStateExt`、`ExclusionCharaType`、`ExclusionFarAttackState`、`ExclusionMtdFlag`、`ExclusionRole`）叠加察觉态（`ExclusionAware`/`ExclusionNotAware`）、脱战中（`ExclusionGetawayFromPlayer`）与非操控角色（`ExclusionNotControlledCharacter`） |
| [冷却与节拍计时器（`nioh3-gt-4`）](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-gt-4) | 19 | 6套独立计时器（Attack/Attention/Defense/FollowUp/Interrupt/Rescue各自配`Get`/`Reset`，含延长冷却`ResetCharacterAttackTimerExtend`与随机打断冷却`SetCharacterInterruptTimerRand`）、同屏注视计数（`Get/ResetCharacterAttentionCount`）及帧率补偿原语`GetNumberToBeAddedToTimerByFPS` |

把这5组符号合在一起看，有四个值得动作游戏AI工程直接借鉴的细节：

1. 对称式过滤器（`*` vs `*Other`）：14条`Exclusion*`里把远程攻击态、扩展动作态、角色类型、职责和动作表标记全部做成正反成对接口，调度器既可以“剔除正在射箭的怪避免齐射”（`ExclusionFarAttackState`），也可以“剔除非远程怪只留射手分配掩护位”（`ExclusionFarAttackStateOther`），用极少原语表达出灵活的集合筛选。
2. 「徒党」排序与头尾职责分工：在日语语境中“徒党（Totou）”指结伙围攻。调度器用`SortListForTotouOpponent`与`SortListByRoleVanPriority`对通过筛选的敌人重排后，直接`SetRoleFromHead`把头部近身怪推成前锋主攻手、`SetRoleFromEnd`把尾部远距怪压到外围牵制或远程支援，再用`SetSubTargetControlledCharacter`保证即使敌人主目标是同行NPC友军，依然把玩家挂在副目标槽防背刺。
3. 镜头锁定保护与同伴救援拆火：当个体举手申请进攻（`IsCharacterWantToAttack`）时，系统会核查`IsTargetPlayerLockonTarget`（自己是否位于玩家镜头锁定焦点）、`IsTargetDownState`（玩家是否倒地）、`IsNormalDifficulty`（难度档位）与`GetCharacterAttentionCount`（同屏盯防人数）。配额已满就调用`CancelCharacterWantToAttack`撤票，把多余怪物切入`Attention`盯防或`StaminaRecover`回精；反之若同伴濒危受压（`IsCharacterDanger` / `GetNearPlayerDanger`），则触发`SetNearPlayerCharacterStateRescue`让玩家身边的敌人瞬间切入贴身救援拆火。
4. FPS自适应计时与随机错峰：`Groupthink::GetNumberToBeAddedToTimerByFPS`显式按实时帧率折算计时器步进，根治高刷新率PC上群战进攻节奏意外加速的通病；`SetCharacterInterruptTimerRand`与`ResetCharacterAttackTimerExtend`则用来打散同步冷却，避免多怪在同一帧整齐划一地同时出手。

## 修罗战场双轨Boss调度与`Chara`脚本生态

本次补充提取把主程序里的`ShuraIkusaba::*`（15条全量）与`Chara::*`（89条全量）一并纳入规则库，揭示出动作AI之外的关卡编排与仁王特色妖怪脚本机制。

### 1. `ShuraIkusaba::*`（15条）双轨Boss编排与多模式统一框架

在[修罗战场规则组（15条）](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-shura-boss)与名册[`ShuraIkusaba Boss System`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-shura-boss)中，可以看到本作将开放战场探索与Boss战清晰切为三条模式轨道：

- 三态场域流转：脚本通过`IsOpenFieldMode`（开放战场）判定常规状态，进入区域精英/小Boss战切入`IsAreaBossMode`，推进至终局头目切入`IsLevelBossMode`；击破区域Boss后调用`SetClearAreaBoss`并经`ReturnOpenFieldMode`平滑退回开放地图，联机模式下同步广播`Online::MissionSyncShuraIkusabaClearAreaBoss`。
- 场域坐标与生命周期：`CreateBoss`与`CreateGadget`负责实体与机关创建，`GetBossPlacementID`、`GetBossStageID`、`GetLevel`管理实例归属，`GetBossBattleStartBoxID`（开战触发盒）、`GetBossBattleWarpPos`（战前传送落位）与`GetLevelBossEntrancePos`（关卡终局Boss入口点）精准控制拉战与空气墙封锁，同时配对`PlayBossBGM`/`StopBossBGM`托管演出节拍。
- 跨模式共享接口：对比名册中的[`Duel / Wave / Mugen Bosses`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-duel-wave)，单挑对决（`Duel::GetBossPlacementID`/`Duel::IsAliveBoss`）、波次混战（`WaveBattle::GetBossEnemyIDInNowWave`/`GetLastDefeatedEnemyID`）与无间狱/无限模式（`Mugen::IsAllMugenBossesDead`）均复用同一套PlacementID驱动的MissionScriptFunction编排范式。

### 2. `Chara::*`（89条）：24条拟态箱怪“貉”、探索灵兽感知与联机触发盒

[`Chara::*`全量89条接口](/ai-study/games/nioh3-demo/browser?tab=rules&group=nioh3-chara-api)横跨特殊妖怪剧本、探索伴随感知、几何空间检测与联机触发四个切面：

- 拟态宝箱怪“貉”（`Chara::Mujina::*`，24条专属接口，对应名册[`Chara::Mujina & Gadget::Nurikabe`](/ai-study/games/nioh3-demo/browser?tab=roster&roster=nioh3-mujina-nurikabe)）：这24条原语几乎完整还原了仁王标志性宝箱怪的全流程剧本机——开箱前先由`Create`/`IsAppearSomewhere`/`IsMujina`就位，玩家吹口哨时由`IsSuccessYubibueGesture`（口哨动作判定）直接逼其现身，否则由`WarpAndRequestActionTransMujina`、`RequestScenarioActionMujina`与`RequestEffectMujina`跳出宝箱；随后借助`Character::CopyEquipmentFromPlayerToEnemy`克隆玩家全套外观装备，再调用`TransformToShigurui`化身玩家镜像（配`GetShiguruiPos`/`RequestActionTransShigurui`/`RequestEffectShigurui`/`IsDeadShigurui`）；进入互动博弈阶段，貉通过`ShowGesture`做出指定动作、`IsNowGesture`与`CheckShiguruiGesture`校验玩家是否回敬了相同动作，并用`AddRecordAngerMujina`记录激怒次数；动作猜对则走`Escape`和平离场并通过`DropItemItemBox`/`DropItemTable`发奖，若玩家失误或直接出刀（`IsAttack`），便调用`SetAIActive`唤醒完整战斗AI直至`Dead`/`DeleteCharacter`。同类交互式墙妖“涂壁”也保留了`Gadget::Nurikabe::GetPlacementEnemyID`与`SetInitScenarioAction`的同源挂钩。
- 探索灵兽距离感知与听觉屏蔽：系统专门为木灵（`GetDiscoverDistanceKodama`、`IsExistKodama`）、魑魅（`GetDiscoverDistanceSudama`）、善擦猫妖（`GetDiscoverDistanceSunekosuri`）与商店NPC（`GetDiscoverDistanceShopNPC`）提供统一发现距离接口；战斗侧则有`DisableHearingInsideBox`（指定盒体区域内屏蔽敌人听觉，防止隔墙穿帮拉怪）、`GetLinkEnemyID`（同组敌群仇恨联动），以及极具和风城郭特色的`SetUpUguisuFloorFlagAICoopCharaInArea`（“莺声地板”踩踏响板AI协战区标记）。
- 精确距离与联机几何触发器：距离查询同时备齐3D欧氏距、2D水平XZ距与免开方平方距（`GetPlayerLength`、`GetPlayerLengthXZ`、`GetNearestPlayerLength`、`GetNearestPlayerSquaredLength`），以及带/不带遮挡剔除的近距判别（`IsNearPlayer`、`IsNearPlayerXZ`、`IsNearPlayerWithoutShielding`、`IsNearPlayerXZWithoutShielding`）。区域触发细分为`Area`、`Box`、`Cylinder`、`PlacementBox`与`PlacementBoxGroup`五类空间体，并按联机角色与滞空状态精细切分——区分房主（`IsHostPlayerEnterCylinder`）、协战客机（`IsCoopPlayerEnterBox`/`PlacementBox`/`PlacementBoxGroup`）、召唤单位（`IsSummonCharacterEnterCylinder`），以及着地/非滞空约束（`IsPlayerEnterCylinderNotAir`、`IsSomeoneEnterAreaGround`/`BoxGround`/`CylinderGround`、`IsSomeoneLandingGroundNotAir`），避免联机多玩家进出或跳跃腾空时误触发Boss封门与AI激活。
- 关卡动态调参与增益挂钩：保留`SetAIEventFlagForMission`、`SetMaxHpCoefficient`、`SetDropAmritaCoefficient`、`ExchangeEnemyDropID`与`GrantBuffPlayer`/`GrantSpaBuffPlayer`（温泉增益）等脚本接口，让关卡进度与多周目/联机人数可直接调制AI事件标志、血量倍率与掉落表。

## 边界说明与诚实口径

* 边界说明：本文分析基于《仁王3 Demo》（Team Ninja · Katana Engine）公开试玩版可读模块符号与双RDB资产目录（`root.rdb` + `system.rdb`，合计253,210条资产）静态只读整理，收录625+条核心AI/行为符号与全部20/20份`_RGK0000` KIDSGRAPH样本；完整决策流与规则表见[拆包浏览器 → Groupthink与规则](/ai-study/games/nioh3-demo/browser?tab=flow&mode=decision&entity=nioh3-groupthink)。

1. 已静态核实范围（625+符号 · 253,210 RDB条目）：整理全部97条`Groupthink::*`、11类`KTGLBehaviorTree`节点、14项`kids::aigraph`接口、15条`ShuraIkusaba::*`修罗Boss原语与89条`Chara::*`（含24条`Chara::Mujina::*`）；完成40/42种RDB `type_hash`类型普查，解析20/20份`_RGK0000` KIDSGRAPH（4,556个`INGK0000`节点块头部计数吻合）与`_DOK0000`动画桥接样本`0x191f2be8`。
2. 反向字典未接入边界（32-bit KTID哈希）：`_RGK0000`与`_DOK0000`内部的节点名、动作集ID与黑板键均以32-bit KTID哈希索引存储，在未接入完整KTID反向字典前暂无法将20份已解图逐节点还原为特定Boss的具名招式流程图，对应具体参数与名额浮点统一标`opaque`。
3. 暂缓归档与精简档定位（LFMB辅助容器）：`archive/archive_00..19.bin`参数容器未纳入本次静态整理；本作按AI-Explorer精简档收口，所有结论与图表均取自静态只读快照，不制作游戏内调试Mod，也不接入实机战报录制。
