> 空洞骑士Unity 6000.0.61f1 Mono全量45场神居Boss战无损与PlayMaker v1参数补解档案、中英双语图形工作台、五机并行与单主控范式深度剖析，以及tk2d动画帧事件与DamageHero判定盒实测
# 空洞骑士（Hollow Knight） （精简档 · 图形工作台）

如果说《怪物猎人：崛起》的Boss AI是层层下钻的静态思考表，《只狼》是动态算权重的Lua Goal栈，那么Team Cherry在《空洞骑士》里交出的是另一套极具独立团队智慧的答案：以Unity插件PlayMaker为核心的事件驱动有限状态机（FSM），把动作帧、刚体位移、音效粒子、条件分支与多机事件总线全部装配进同一张可视状态图里。

随着PlayMaker旧版v1 `ActionData.byteData`二进制参数的完整补解，我们已将站点快照从早期6场扩展至全量45场神居Boss战（覆盖诸神堂全员、三姐妹进阶战、五门终战、全部7位梦境战士与隐藏无尽左特试炼）：全部1490台场景`PlayMakerFSM`达成1490/1490精确字节匹配，222处随机选招态盲区清零至`0`，并同步提取4913段`tk2d`精灵剪辑与462个`DamageHero`/2D碰撞传感器判定盒。工作台现已升级为「中文易读 | 原始符号」双语节点画布与可即时检索的45场Boss场景选择器（`PlayMakerScenePicker`）。

> 交互工作台：在线浏览全量45场神居Boss战、459台核心FSM与10份共享模板（PlayMaker 5页签双语图形工作台 · 中文易读 | 原始符号 · 流图 | 招式 | 距离 | 参数 | 源码）
> 完整收录神居诸神堂、五门终战、7位梦境战士与永恒苦痛左特群战：1490/1490精确字节匹配、222处随机招池权重0盲区；支持顶栏45场Boss检索切换与「中文易读 | 原始符号」一键对照，联动4913段`tk2d`帧率/事件帧与462个2D判定框。
> 入口：[打开图形工作台 →](/ai-study/games/hollow-knight/browser?actor=GG_Radiance&tab=flow)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | Team Cherry · Unity `6000.0.61f1`（Mono运行时）+ PlayMaker可视化状态机 + 2D Toolkit（`tk2d`）精灵动画 |
| 拆包与补解方式 | 场景资产关闭TypeTree（`enable_type_tree: false`）；对照`PlayMaker.dll`元数据裁剪4处序列化新增字段后，对全量45个神居Boss场景的1490个`PlayMakerFSM`与52个共享`FsmTemplate`达成1490/1490精确字节匹配（`exact_byte_match_fail = 0`）；同时完整补解PlayMaker旧版v1 `ActionData.byteData`二进制参数，使全量222处随机状态实现零盲区（`opaqueRandomCount = 0`） |
| 代码与资源规模 | `Assembly-CSharp`含1206个自定义`FsmStateAction`子类、203个战斗AI相关`MonoBehaviour`；全作501个场景（含126个Boss/神居场景）、`resources.assets`内置52个共享`FsmTemplate`与33个`tk2d`动画集合；45场景补采4913段`tk2dClips`（含63段事件帧剪辑、93个事件帧）与462个`hitboxes`（369个`DamageHero` + 93个空间传感器） |
| 原生AI核心模型 | 事件驱动FSM（`FsmState` + `FsmTransition` + `GlobalTransitions`）+ 节点内有序`FsmStateAction`动作栈 + `SendRandomEventV2/V3`防复读保底池 + 跨FSM事件总线（`SendEventByName` / `BroadcastAll` / `SetFsm*`） |
| 工作台与交互 | 5页签双语PlayMaker图形工作台（流图 / 招式 / 距离 / 参数 / 源码），顶栏内置可按中文名、英文名、场景ID与标签即时筛选的45场Boss选择器（`PlayMakerScenePicker`）；画布与检查器默认「中文易读」模式（中文状态/事件/全局标签并保留原始英文副标），可一键切回「原始符号」核对 |
| 原生时间与空间单位 | 秒（`Wait` / `WaitRandom` / `tk2d`帧率时长）与Unity 2D世界坐标（`SetPosition` / `SetVelocity2d` / `FloatCompare` / `BoxCollider2D`尺寸），全站原样保留不换算 |
| 本站定位与快照 | 精简档（静态拆包分析与5页签图形工作台，不做游戏内Mod与战报录制）；快照收录全量45场神居Boss战（原始1490台FSM去重裁剪为459台核心FSM，含7271态、9167条局部转移、256条全局抢占、26475条动作、6232个变量、2267条跨机消息、222处随机态0盲区）与10份共享模板，中英官方译名核对自解包本地化XML（`EN/ZH_Titles.dec.xml`与`EN/ZH_Journal.dec.xml`） |

## 内部AI架构剖析：为什么Team Cherry选PlayMaker

在3人核心团队的体量下，2D动作游戏Boss研发最大的瓶颈不是寻路算法，而是「调前摇帧数、判定盒开关、音效震屏、转阶段演出与随机节奏」的迭代速度。拆开45个神居Boss场景全量1490台FSM（快照保留459台核心机、累计26475条动作实例）后，可以看到PlayMaker在《空洞骑士》中承担了极其清晰的四层职责：

  
    
      ARCHITECTURE STACK
      PlayMaker 四层战斗执行栈
    

    
      L1 · 强抢占中断

      `GlobalTransitions`硬中断：`STUN` / `QUICK STUN` / `ZERO HP` / `ARENA 1 END` / `KILLED`随时打断当前动作栈。

    

    
      L2 · 公平决策与门控

      `IntCompare`血线切段 + `GetXDistance`/`FloatCompare`位置筛选 + `SendRandomEventV2/V3`权重/连出上限/轮空保底。

    

    
      L3 · 有序动作流水线

      单态内按索引串行执行：`FaceObject` → `Tk2dPlayAnimationWithEvents` → `SetVelocity2d` → `ActivateGameObject`。

    

    
      L4 · 精灵动画与2D物理层

      `tk2d`剪辑播完/`eventFrames`回推事件；`DamageHero`(1或2格血)与`PolygonCollider2D`/`BoxCollider2D`承担伤害与感知。

    

  

  
    
      MULTI-FSM MESSAGE BUS · GG_RADIANCE
      无上辐光五机并行消息拓扑（252条跨机事件）
    

    
      
        Control 100态

        主骨架 · 瞬移时机 · 转场 · Death HP=720

      

      
        Phase Control 17态

        监听 TOOK DAMAGE · 2600 / 2150 / 1850 / 1100

      

      
        Attack Choices 29态

        A1(8招) / A2(6招) 纯抽招与间隔控节奏

      

      
        Attack Commands 55态

        13个 Global Events · 剑阵/射线/光球弹幕工厂

      

      
        Teleport 10态

        隐身移位与现身光环

      

      
        外围机关 30态

        Boss Control(15) · Spike Control(9) · Beam Sweeper(6)

      

    

    
      `Phase Control` ── `SetFsmBool(Rage Ready / Ascend Ready)` / `STUN 1` ──▶ `Control`
      `Control` ⇄ `TELEPORT / TELEPORTED` ⇄ `Teleport`
      `Attack Choices` ── `EYE BEAMS / ORBS / NAIL FAN` ──▶ `Attack Commands` ──▶ `ATTACK END`
    

  

### 1. 有序`FsmStateAction`动作栈替代手写协程

每个状态（`FsmState`）内部不是黑盒脚本，而是一条按索引顺序执行的`FsmStateAction`流水线。全量45场景快照459台核心FSM累计26475个Action实例里，排名最靠前的依次是`SendEventByName`(1593)、`ActivateGameObject`(1516)、`Wait`(1203)、`Tk2dPlayAnimation`(993)、`SetVelocity2d`(848)、`AudioPlayerOneShotSingle`(780)、`FloatCompare`(760)、`GetPosition`(752)、`Tk2dPlayAnimationWithEvents`(737)、`FindChild`(716)与`BoolTest`(632)。

典型攻击态高度一致：`FaceObject`面向玩家 → `Tk2dPlayAnimationWithEvents`播放前摇动画 → 动画播完触发`FINISHED` → 切入攻击态开启`ActivateGameObject`（或`SetPolygonCollider`）激活判定子物体并施加`SetVelocity2d` → `Wait`或收招动画结束回到`Idle`。动画、物理、判定与音效全部钉在同一条流水线上，所见即所得。

### 2. Local Events与Global Events分离正常节奏与强抢占

- Local Transitions（局部出边）负责常规招式推进，如`FINISHED`、`CLOSE`、`TELE OUT`或随机池派发的招式名事件。
- Global Transitions（全局抢占入口）相当于硬件中断：无论当前运行到哪个动作态，只要收到`STUN`、`QUICK STUN`、`ZERO HP`、`ARENA 1 END`或`KILLED`，立刻打断动作栈跳入处理态。大黄蜂、梦魇格林与纯粹容器都把受击失衡交由独立11态`Stun Control`子机累计，满阈值后向主控发射全局`STUN`；而纯粹容器在蓄力爆球（`Focus Charge`）与触手前摇（`Tendril Antic`）则会先向`Stun Control`发`STUN CONTROL STOP`临时锁住硬直，收招再发`STUN CONTROL START`恢复。

### 3. 公平随机选招：`SendRandomEventV3`的防复读与保底

动作游戏若直接用纯随机选招，极易连续四次复读同招或整场不见招牌技。Team Cherry在原版`SendRandomEvent`之上扩展出`SendRandomEventV2`与`SendRandomEventV3`：

- `weights[]`控制各候选事件的相对配置权重。
- `eventMax[]`配合`trackingInts[]`（如`$Ct Slash`）记录连续命中次数，触顶后强制屏蔽该招。
- `missedMax[]`配合`trackingIntsMissed[]`（如`$Ms Pillars`）记录连续轮空次数，超限后触发保底必出。

### 4. 单主控FSM vs 多并行FSM协同

横向对照全量45场神居Boss战，Team Cherry根据战斗结构自然分出两类组织范式：

- 单主控范式：伟大骨钉贤者斯莱（133态）、假骑士（128态）、纯粹容器（125态）、失败冠军（117态）与大黄蜂（77态 / 85态）把走位、距离守卫、阶段切换与招式执行收拢在一张大FSM里，只把硬直统计（11态`Stun Control`）、弹反叮当（`nail_clash_tink`）和空中刺球/刀光拆成独立附属机。
- 多机并行协同范式：当Boss同时存在「本体瞬移 + 异步弹幕生成 + 场地地刺切换」（无上辐光）或「多Boss同台合击编排」（螳螂领主、战斗姐妹`GG_Mantis_Lords_V`、奥罗与马托双130态、永恒苦痛左特群战`GG_Mighty_Zote`）时，拆分为多台并行FSM，经`SendEventByName`、`BroadcastAll`与`SetFsmBool`解耦联动。

## 全量45场神居Boss速览与直达

45场神居Boss战（诸神堂全员 + 三姐妹进阶战 + 有翼诺斯克 + 五门终战 + 7位梦境战士 + 永恒苦痛左特群战）均已达成1490/1490精确字节匹配与0随机池盲区，支持在工作台顶栏45场Boss选择器中即时检索，并默认以「中文易读」画布配原始英文符号副标打开。以下按战局类型列出新增与代表性Boss直达入口：

  
    
      万神殿终战与进阶变体
      五门压轴、三姐妹同台与骨钉大师系
    

    
      [战斗姐妹`245态 · 14随机`](/ai-study/games/hollow-knight/browser?actor=GG_Mantis_Lords_V&tab=flow)
      [伟大骨钉贤者 斯莱`202态 · 133主控`](/ai-study/games/hollow-knight/browser?actor=GG_Sly&tab=flow)
      [骨钉大师 奥罗与马托`320态 · 双130主控`](/ai-study/games/hollow-knight/browser?actor=GG_Nailmasters&tab=flow)
      [绘画大师 席奥`168态 · 81主控`](/ai-study/games/hollow-knight/browser?actor=GG_Painter&tab=flow)
      [有翼诺斯克`104态 · 飞空变体`](/ai-study/games/hollow-knight/browser?actor=GG_Nosk_Hornet&tab=flow)
      [剧团团长 格林`200态 · 105主控`](/ai-study/games/hollow-knight/browser?actor=GG_Grimm&tab=flow)
    

  

  
    
      梦境回响与全部7位梦境战士
      本体强化梦境战与7位圣巢亡灵
    

    
      [失落近亲`163态 · 294剪辑`](/ai-study/games/hollow-knight/browser?actor=GG_Lost_Kin&tab=flow)
      [失败冠军`191态 · 117主控`](/ai-study/games/hollow-knight/browser?actor=GG_Failed_Champion&tab=flow)
      [灵魂暴君`156态 · 双阶段`](/ai-study/games/hollow-knight/browser?actor=GG_Soul_Tyrant&tab=flow)
      [纯白防御者`172态 · 90主控`](/ai-study/games/hollow-knight/browser?actor=GG_White_Defender&tab=flow)
      [灰色王子 左特`197态 · 17随机`](/ai-study/games/hollow-knight/browser?actor=GG_Grey_Prince_Zote&tab=flow)
      [马科斯`105态 · 梦境战士`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_Markoth&tab=flow)
      [泽若`119态`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_Xero&tab=flow)
      [胡长老`139态`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_Hu&tab=flow)
      [加利安`110态`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_Galien&tab=flow)
      [戈布`118态`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_Gorb&tab=flow)
      [马尔穆`96态`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_Marmu&tab=flow)
      [无眼`111态`](/ai-study/games/hollow-knight/browser?actor=GG_Ghost_No_Eyes&tab=flow)
    

  

  
    
      圣巢核心强敌与无尽试炼
      其余诸神堂基础Boss与隐藏左特群战
    

    
      [蜂巢骑士`149态 · 34判定盒`](/ai-study/games/hollow-knight/browser?actor=GG_Hive_Knight&tab=flow)
      [叛徒领主`149态 · 61主控`](/ai-study/games/hollow-knight/browser?actor=GG_Traitor_Lord&tab=flow)
      [灵魂战士`126态 · 圣所精英`](/ai-study/games/hollow-knight/browser?actor=GG_Mage_Knight&tab=flow)
      [守望者骑士`146态 · 多体车轮`](/ai-study/games/hollow-knight/browser?actor=GG_Watcher_Knights&tab=flow)
      [永恒苦痛 · 左特群战`350态 · 16随机`](/ai-study/games/hollow-knight/browser?actor=GG_Mighty_Zote&tab=flow)
    

    其余22场诸神堂场景（无上辐光、梦魇格林、大黄蜂初/二战、螳螂领主、纯粹容器、残破容器、假骑士、灵魂大师、粪虫防御者、神明驯服者、收藏家、水晶/暴怒守卫、躁郁的毛里克、诺斯克、乌姆、奥波路波、吸虫之母、格鲁兹之母、大型苔藓冲锋者与反击蝇之王）均已全量入库，可在工作台顶栏45场Boss选择器中一键检索直达。

  

## 典型Boss案例剖析

### 案例一：无上辐光（`GG_Radiance`）——五FSM并行架构

无上辐光场景原生包含219个`PlayMakerFSM`（快照去重154份重复弹幕与55份环境机，收录10台核心机，含252条跨机消息）。核心战斗由挂载在`Absolute Radiance`本体上的五台并行FSM分工协作，外围再由`Boss Control`(15态)、`Spike Control`(9态)与`Beam Sweeper`(6态)承接场地机关。[在工作台查看五机并行拓扑 →](/ai-study/games/hollow-knight/browser?actor=GG_Radiance&tab=parallel)

| 并行FSM | 状态数 | 核心职责 | 关键血线与机间消息 |
| --- | --- | --- | --- |
| `Absolute Radiance::Control` | 100 | 主节奏骨架：开场演出、瞬移时机（`Tele First?`按`1:1`在直出与先瞬移间二选一；A2阶段`A2 Tele Choice` 10点位等权抽点）、阶段演出与终局`Death HP = 720`收束 | 向`Teleport`发`TELEPORT`；向`Attack Choices`发`ARENA 1 START` / `ARENA 1 END`；向`Attack Commands`发`RAGE EYES` |
| `Absolute Radiance::Attack Commands` | 55 | 弹幕执行工厂：挂13个Global Events（`COMB TOP/L/R`、`EYE BEAMS`、`NAIL FAN`、`ORBS`、`ASCEND BEAM`、`FINAL ORBS`等），专职生成剑阵、射线与光球 | 动作完毕回发`ATTACK END`；向外围`Eye Beam Burst1..3`与`Attack Obj`派发`ANTIC`/`FIRE`/`END` |
| `Absolute Radiance::Attack Choices` | 29 | 纯决策抽招机：只负责P1与P2平台战抽招与控间隔，不碰弹幕生成；挂2个Global Events（`ARENA 1 END` / `ARENA 2 END`） | 向`Attack Commands`派发招式事件；收尾发`CAST END`交还节奏权 |
| `Absolute Radiance::Phase Control` | 17 | 血线监视器：在`Idle 1~4`监听`TOOK DAMAGE`，按4条硬阈值切段——`P2 Spike Waves = 2600`、`P3 A1 Rage = 2150`、`P4 Stun1 = 1850`、`P5 Acend = 1100` | 广播`SPIKE WAVES` / `SPIKES OUTER` / `SPIKES NONE`；经`SetFsmBool`直写`Control`的`$Rage Ready`与`$Ascend Ready`；派发`STUN 1` |
| `Absolute Radiance::Teleport` | 10 | 独立瞬移执行器：封装消失、隐身、移位与现身光环动画 | 完成后回发`TELEPORTED` |

对比`Attack Choices`中的`A1 Choice`与`A2 Choice`（均为`SendRandomEventV3`），可以看到P1地面战到P2平台战的招池收束策略（[定位Attack Choices流图 →](/ai-study/games/hollow-knight/browser?actor=GG_Radiance&tab=flow)）：

| 候选事件 | A1 Choice 权重（总6.25） | A1 max / missed | A2 Choice 权重（总5.0） | A2 max / missed |
| --- | --- | --- | --- | --- |
| `EYE BEAMS`（三连光束） | `1.0`（16.0%） | max=2 / missed=10 | `1.0`（20.0%） | max=2 / missed=10 |
| `NAIL FAN`（环状光剑） | `1.0`（16.0%） | max=2 / missed=10 | `1.0`（20.0%） | max=2 / missed=10 |
| `ORBS`（追踪光球） | `1.0`（16.0%） | max=1 / missed=12 | `1.0`（20.0%） | max=1 / missed=10 |
| `BEAM SWEEP L` / `R`（左右横扫光墙） | 各`0.75`（各12.0%） | max=1 / missed=12 | 各`0.75`（各15.0%） | max=1 / missed=12 |
| `NAIL TOP SWEEP`（上方剑雨） | `0.75`（12.0%） | max=1 / missed=12 | 未列入A2池 | — |
| `NAIL L SWEEP` / `R SWEEP`（左右剑墙） | 各`0.5`（各8.0%） | max=1 / missed=12 | 合并为`NAIL LR SWEEP` `0.5`（10.0%，再经`L or R Choice` `1:1`分流） | max=1 / missed=12 |

在`A1 Choice`与`A2 Choice`动作栈的第0步，均留有一条禁用态（`enabled: false`）的`SendEventByName("ORBS")`，属于制作组调优光球弹道时临时锁招后关闭保留的真实开发留痕（[在源码视图核验原始JSON →](/ai-study/games/hollow-knight/browser?actor=GG_Radiance&tab=source)）。

### 案例二：梦魇之王格林（`GG_Grimm_Nightmare`）——等权招池与差异化约束

梦魇之王格林采用「101态主控`Nightmare Grimm Boss::Control` + 36态场景总控`Grimm Control::Control` + 17态`Real Bat::Control` + 11态`Stun`」架构（场景全量61机、快照10机、115条跨机消息）。[打开梦魇格林流图 →](/ai-study/games/hollow-knight/browser?actor=GG_Grimm_Nightmare&tab=flow)

主控的`Move Choice`先经`BoolTest($First Move, isFalse: SLASH)`处理首招守卫，再进入`SendRandomEventV3`。令人意外的是，五大核心招式`FIREBATS`、`SLASH`、`AIR DASH`、`SPIKES`、`PILLARS`的基础权重完全相同，全是`1:1:1:1:1`（各占20%）。真正塑造出高强度又公平节奏的是第二层上下限约束与衍生微调：

- `SLASH`（升龙爪击，冲速`Slash Speed = -50`）：允许最多连出3次（`max=3`）、轮空4轮保底（`missed=4`），随后进`Slash Height`（`SendRandomEventV2`）按`HIGH: 0.3 (max=1)` vs `LOW: 0.7 (max=3)`决定斩击高度。
- `FIREBATS`（火蝠，弹速`Firebat Speed = -25`）与`AIR DASH`（空中下踢，斜冲速`AD Speed = 55`、落地横冲`G Dash Speed = -58`）：统一设为`max=2 / missed=5`；火蝠落点先由`FB Hero Pos`对比`$Hero X`与场地中线`88`决定瞬移至左或右侧。
- `SPIKES`（全场地刺）与`PILLARS`（四连火柱）：连出上限锁死为`max=1`，轮空保底分别为`6`与`5`，杜绝强走位压制技能连续刷屏。
- 贴身与河豚守卫：触发`Auto Evade?`时若`$Evaded`为假，按`EVADE: 0.2` vs `FINISHED: 0.8`决定是否后撤（`Evade Speed = 25`）；进河豚弹幕前，`Balloon Check`用`GetDistance`校验玩家距离，若`$Distance < 6`则触发`CANCEL`重新选位。

### 案例三：大黄蜂初战 vs 二战（`GG_Hornet_1` vs `GG_Hornet_2`）——单主控的立体迭代

随着v1 `ActionData`完整解码，大黄蜂从苍绿之径初战（77态，[查看初战流图](/ai-study/games/hollow-knight/browser?actor=GG_Hornet_1&tab=flow)）到王国边缘二战（85态）的每一处数值、动画与选招权重变动都完全透明。Team Cherry没有重写状态机，而是沿用同一条`Idle → G Sphere? → Can Throw? → Move Choice A/B`主干，从五个维度把Boss推向更高强度（[对比二战参数表 →](/ai-study/games/hollow-knight/browser?actor=GG_Hornet_2&tab=params)）：

| 维度 | 大黄蜂初战（`GG_Hornet_1` · 77态） | 大黄蜂二战（`GG_Hornet_2` · 85态） | 工程作用 |
| --- | --- | --- | --- |
| 速度与重力变量 | `A Dash Speed = 30`、`G Dash Speed = -25`、`Gravity = 1.5` | `A Dash Speed = 35`、`G Dash Speed = -30`、`Gravity = 2.5` | 冲刺更凌厉，跳跃抛物线更短促 |
| 喘息计时器 | `Idle Wait = 0.5–0.75s`、`Run Wait = 0.5–1.0s`（`Escalation` `HP <= 90`压至`0.1–0.4s` / `0.35–0.75s`） | `Idle Wait = 0s`、`Run Wait = 0.25–0.6s`（`Escalation` `HP <= 480`解锁`$Can Barb = true`） | 二战彻底压掉常规待机空窗，半血后转入空中刺球控场 |
| 前摇`tk2d`剪辑 | `G Dash Antic`(10f@18fps `0.556s`)、`A Dash Antic`(9f@20fps `0.45s`)、`Sphere Antic A`(7f@12fps `0.583s`)、`Throw Antic`(14f@18fps `0.778s`)、`Jump Antic`(4f@12fps `0.333s`) | 全线换为`Q`加速剪辑：`G Dash Antic Q`(`0.444s`)、`A Dash Antic Q`(`0.3s`)、`Sphere Antic A Q`(7f@20fps `0.35s`)、`Throw Antic Q`(`0.556s`)、`Jump Antic Q`(`0.25s`) | 直接通过削减前摇帧数或拉高FPS压缩`0.083s–0.233s`反应窗 |
| `Move Choice A`（可投针） | `AIRDASH / SPHERE A / G DASH / THROW` = `0.25:0.25:0.25:0.25`，`max=[2,1,2,1]`、`missed=[5,7,5,3]` | 四招`0.2:0.2:0.2:0.2`（同为等权25%），但`THROW`放宽至`max=2 / missed=5`（`max=[2,1,2,2]`，`missed=[5,7,5,5]`） | 解除投针单次连出限制，减少中远距僵持 |
| `Dmg Response`受击回应 | `EVADE 0.30 / JUMP 0.15 / ATTACK 0.15 / IDLE 0.40` | `EVADE 0.20 / JUMP 0.20 / ATTACK 0.40 / COUNTER 0.20` | 删去40%原地发呆，反打权重暴涨并加入20%弹反 |

几个藏在解码数据里的精妙细节：

- 场地边缘防投空门控（`Can Throw?`）：两战都在抽招前检查`$Self X`与`$Throw X L(22.51)` / `$Throw X R(30.16)`及玩家朝向——只有背靠场地一侧、面朝宽阔中场时才允许进入含`THROW`的`Move Choice A`，否则切入3招`Move Choice B`（`AIRDASH 0.33 / SPHERE A 0.33 / G DASH 0.34`，`max=[2,1,2]`、`missed=[5,7,5]`），彻底避免朝墙面甩针的蠢动作。
- 二战专属格挡反击链：`Idle`的`EVADE`事件在二战不再直入后跳，而是先经过`Ev Or Counter`（`EVADE 0.5 / COUNTER 0.5`）。一旦选出`COUNTER`，`Counter Stance`维持`0.75s`架势；若玩家劈中触发`BLOCKED HIT`，瞬间向`$GameManager`发`FreezeMoment(0)`顿帧，连出`CA 1 → CA 2`两段反击并依次激活`Hit Counter 1` / `Hit Counter 2`（6顶点多边形判定）。
- 刺球生成与防重叠算法：二战在`G Sphere?`（`SPHERE G 0.2 / FINISHED 0.8`，`max=[1,5]`）的`FINISHED`出口插入`Barb?`，仅当`$Can Barb`为真且场上`$Barbs < 5`时按`BARB 0.2 / FINISHED 0.8`（有意思的是直接复用了`$Ct G Sphere`与`$Ct Miss`计数器）进入`Barb Throw`，驱动10态子机`Barb Region::Spawn Barbs`在`18.85×5.2`区域内以`0.12s`间隔刷出3颗刺球，每颗都会校验与前一颗距离是否小于`$Min Distance = 3`并重试（计次超过`500`自动切一帧`Frame 2/3`防卡死），放完后广播`BARB READY`同时展开刺球判定。[在距离视图查看大黄蜂传感器区间 →](/ai-study/games/hollow-knight/browser?actor=GG_Hornet_2&tab=distance)

### 案例四：螳螂领主（`GG_Mantis_Lords`）——中央节拍器驱动三姐妹合击

螳螂领主是全作最教科书级的「中央节拍器 + 多同构舞者」设计（场景全量25机、快照13机、19处随机态全部解码）。三位领主`Mantis Lord`、`Mantis Lord S1`与`Mantis Lord S2`各自运行一份完全同构的59态FSM（51个变量，水平冲刺`Dash Speed = 55`、空中下戳`Dstab Speed = -65`、飞盘`Lance Speed = 32`），仅靠布尔开关`$Sub`区分角色：主领主初始`$Sub = false`独立迎战，二、三姐妹初始`$Sub = true`驻留在`Sub Idle`中只听调度指令。[查看螳螂领主三机调度网 →](/ai-study/games/hollow-knight/browser?actor=GG_Mantis_Lords&tab=parallel)

1. 一阶段单挑（`Attack Choice`）：先执行3条防挂墙越界坐标守卫——只要玩家`$Hero Y > 19`、`$Hero X < 20.16`或`$Hero X > 39.87`，立刻跳过随机池强制触发`HIGH THROW`贴墙放飞盘逼回地面；玩家处于场地常规区时，用`SendRandomEventV3`按`DASH : DSTAB : THROW = 1:1:1`抽招（`max=[2,3,2]`，`missed=[5,5,5]`）。
2. 二阶段双人合击（`Battle Sub::Start` · 19态）：一阶段结束即由`MLORD START SUB`唤醒中央节拍器。其核心状态`Choose Move`同样先过3条防挂墙守卫直发`HIGH THROW`，随后以`SendRandomEventV3`在7种双人套路间等权（`1:1:1:1:1:1:1`）编排，精准错开两位姐妹的入场延迟：

| 合击套路 | 配置权重与上限 | 姐妹1（`$Mantis 1`）指令 | 姐妹2（`$Mantis 2`）指令与延迟 | 空间校验与收尾节奏 |
| --- | --- | --- | --- | --- |
| `STAB DASH` | w=1 · max=2 / missed=10 | `DSTAB`（`0s`） | `DASH`（延迟`0.8s`） | 等`2.75s`重随主副顺序 |
| `DASH STAB` | w=1 · max=2 / missed=10 | `DASH`（`0s`） | `DSTAB`（延迟`1.5s`） | 等`2.75s`重随主副顺序 |
| `DOUBLE STAB` | w=1 · max=2 / missed=10 | `DSTAB`（`0s`） | `DSTAB`（延迟`0.75s`） | 等`2.2s`回到`Choose Move` |
| `DOUBLE DASH` | w=1 · max=2 / missed=10 | 按`$Hero X`相对`$Centre X`出`DASH L/R`（`0s`） | `1.5s`后经`$Pincer Min/Max X`（`27.24`/`33.35`）动态改向再冲 | 次轮等`2.25s`回`Set Subs` |
| `PINCER` | w=1 · max=2 / missed=10 | `DASH R`（`0s`） | `DASH L`（`0s`同时夹击） | `Pincer Check`要求`$Hero X ∈ [27.24, 33.35]`，落空则置`$Ms Pincer = 999`下次补发 |
| `D THROW NARROW` / `WIDE` | 各w=1 · max=1 / missed=12 | `NARROW/WIDE THROW L`（`0.5s`） | `NARROW/WIDE THROW R`（`0.5s`） | 等`4.0s`待回旋飞盘收束，严控不连出 |

一旦二阶段任一姐妹倒下，全局事件`KILLED`会把两位姐妹的`$Sub`同时置为`false`，存活的一位立刻通过`Sub Idle`的`CANCEL`退回独立单挑循环；而8态`Mantis Battle::Battle Control`全程监视`$Battle Enemies`，归零后广播`MANTIS DEFEAT`触发全员鞠躬演出。这套中央节拍器架构在续作《丝之歌》的机枢舞者中被进一步推向297态编舞总控。

### 案例五：纯粹容器（`GG_Hollow_Knight`）——125态巨型单机与精准距离门控

纯粹容器（Pure Vessel）是全神居最具代表性的高密度单体Boss主控之一（125个状态位列全作前五，仅次于斯莱133态、奥罗与马托双130态及假骑士128态），含151个变量与2条全局硬直抢占（`STUN` / `QUICK STUN`），同物体并行挂载9态`Dreamnail Reject`与11态`Stun Control`，再外挂`Dash Stab`与`Slash1/2/3`等判定子机（场景全量43机、快照13机）。v1参数全量补解后，可以看到它在阶段切线、权重演化与瞬移补位上的极高严谨度（[查看125态主控流图 →](/ai-study/games/hollow-knight/browser?actor=GG_Hollow_Knight&tab=flow)）：

#### 1. 藏在`Set Phase HP`里的真实三阶段切线（2/3与1/3血）

查看`Set Phase HP`的动作栈会发现一个单靠变量名绝不会猜到的工程真相：原第1步`IntOperator($HP / 2 → $Half HP)`被设为`enabled: false`禁用，紧接着两条启用的运算实际执行的是`$Quarter HP = $HP / 3`与`$Half HP = $Quarter HP × 2`。也就是说，尽管变量沿用了空洞骑士原版的旧命名，纯粹容器在`Phase?`里真正的三阶段分界其实是66.7%（2/3血）与33.3%（1/3血），而非字面上的半血与四分之一血（[在源码页签核对Set Phase HP →](/ai-study/games/hollow-knight/browser?actor=GG_Hollow_Knight&tab=source)）。

#### 2. 三阶段`SendRandomEventV3`招式池演化

| 招式事件 | Choice P1（>66.7%血） | Choice P2（33.3%–66.7%血） | Choice P3（≤33.3%血 · 权重总和1.20） |
| --- | --- | --- | --- |
| `SLASH`（三连大斩） | `0.25`（25%）· max=2 / ms=5 | `0.20`（20%）· max=2 / ms=6 | `0.15`（12.5%）· max=1 / ms=7 |
| `DASH`（高速平刺） | `0.25`（25%）· max=2 / ms=5 | `0.20`（20%）· max=2 / ms=6 | `0.15`（12.5%）· max=2 / ms=8 |
| `DSTAB`（升空砸地剑柱） | `0.25`（25%）· max=2 / ms=5 | `0.20`（20%）· max=2 / ms=6 | `0.20`（16.7%）· max=2 / ms=7 |
| `SMALL SHOT`（扇形飞剑） | `0.25`（25%）· max=2 / ms=5 | `0.20`（20%）· max=2 / ms=6 | `0.20`（16.7%）· max=1 / ms=7 |
| `FOCUS`（灵魂爆球） | — | `0.20`（20%）· max=1 / ms=6 | `0.10`（8.3%）· max=1 / ms=8 |
| `TENDRIL`（虚空触手） | — | — | `0.40`（33.3%）· max=1 / ms=5 |

进入三阶段后，虚空触手`TENDRIL`以`0.40`权重（占比三分之一）与全池最低的`missedMax = 5`迅速占据舞台中心，同时`eventMax = 1`保证它绝不会连续两次刷脸；此外在`Choice P3`第0步也能看到一条禁用态`SendEventByName("FOCUS")`调试留痕。

#### 3. 选招后严格的距离门控 + 瞬移补位闭环

不同于大黄蜂先测距再进招池，纯粹容器采用「先公平抽招，再按招式专属X轴距离窗决定原地出招还是瞬移改位」的策略（[在距离视图逐条核对阈值 →](/ai-study/games/hollow-knight/browser?actor=GG_Hollow_Knight&tab=distance)）：

- `Slash Distance Check`：测得`$Distance > 12`即触发`TELE OUT`瞬移贴脸；否则直接挥出`Slash Speed = 30`的三连斩。
- `Dash Distance Check`：要求玩家处于中距黄金带`10 ≤ $Distance ≤ 20`，过近（`< 10`）或过远（`> 20`）一律`TELE OUT`重排位置，再以`Dash Speed = 60`疾驰突刺。
- `Smallshot Distance`：距离过近（`$Distance < 13`）即`TELE OUT`拉开射扇形剑雨。
- `Dstab Tele?`：超距（`$Distance > 22`）必瞬移，否则`1:1`二选一原地跃起或从玩家头顶瞬移下砸。
- `Pos Check`（`FOCUS`专属）：检查本体`$Self X`是否越过`40.21`或`51.54`贴边，必要时走`Focus L/R`移向中场，蓄力`0.4s`期间关闭`Stun Control`霸体免打断。
- `Tendril Distance Check`：只要`$Distance > 0`（几乎恒成立）便先写入`$Tele Event = "TENDRIL"`并`TELE OUT`拉出安全起手位，再释放`0.75s`前摇的18.046单位超长虚空触手。

瞬移入场后，`Tele Choice P2 3`优先执行先前写入的`$Tele Event`，若未指定（例如硬直恢复`Stun Tele?` 50%概率触发的瞬移）则按`COUNTER 0.1 / SLASH 0.2 / DASH 0.2 / DSTAB 0.25 / SMALL SHOT 0.25`抽选落点招式（一阶段`Tele Choice P1`为`COUNTER 0.2 / SLASH 0.4 / DASH 0.4`）。近身处于`Idle`（`$Idle Time = 0.5s`）时若贴近触发`Close React`（`SendRandomEventV3`），还会按`FINISHED(留守): 0.6 (max=3, ms=2)`、`COUNTER: 0.2 (max=1, ms=4)`、`EVADE: 0.2 (max=1, ms=4)`做出即时防御反制——其`Counter Stance`架势为`0.5s`，后撤速度`Evade Speed`高达`-70`。

## `tk2d`精灵动画帧事件与`DamageHero`2D判定盒

全量45场神居Boss战共提取4913段`tk2dClips`（含63段带`eventFrames`剪辑、93个事件帧）与462个场景`hitboxes`（369个`DamageHero`静态判定盒：61个2血 / 289个1血 / 19个动态0血，加93个2D空间传感器）。下表以6大核心深度样本展示PlayMaker状态机与底层2D渲染/物理碰撞的精细耦合（[打开招式与判定页签查看逐招帧轴 →](/ai-study/games/hollow-knight/browser?actor=GG_Hollow_Knight&tab=moves)）：

| 场景（Boss） | `tk2dClips` | 含`eventFrames`剪辑 | `DamageHero`静态判定盒（2血 / 1血 / 0血动态） | 空间传感器`sensor` |
| --- | --- | --- | --- | --- |
| `GG_Radiance`（无上辐光） | 106 | 8 | 35（9个2血 / 26个1血） | 1（`Phase2 Detector`） |
| `GG_Grimm_Nightmare`（梦魇格林） | 149 | 5 | 23（20个2血 / 2个1血 / 1个本体初始0血） | 3（`Behind/Uppercut Range`等） |
| `GG_Hollow_Knight`（纯粹容器） | 343 | 10 | 22（全部22个均为2血） | 9（`Slash/Dash/Evade/Above/Wall Range`等） |
| `GG_Hornet_1`（大黄蜂初战） | 90 | 0 | 5（全部1血） | 6（`A Dash/A Sphere/Evade Range`等） |
| `GG_Hornet_2`（大黄蜂二战） | 90 | 0 | 7（全部1血，新增`Hit Counter 1/2`） | 7（新增`Barb Region` `18.85×5.2`） |
| `GG_Mantis_Lords`（螳螂领主） | 67 | 0 | 7（全部1血） | 1（`Bow Range`） |
| 6大精读样本小计 | 845 | 23 | 99（51个2血 / 47个1血 / 1个动态0血） | 27 |
| 全量45场神居Boss合计 | 4913 | 63 | 369（61个2血 / 289个1血 / 19个动态0血） | 93 |

从中可以归纳出三条非常实用的2D动作游戏工程规律：

1. 精灵帧数即招式节拍，超短有效窗配独立判定子物体：`tk2d`剪辑普遍采用12–20fps（平台显现等高频特效达40fps）。前摇多用12–18fps给足可读性（如纯粹容器`Slash1 Antic`为8f@12fps = `0.667s`），真正挥刀有效帧则被压缩到极致——梦魇格林`Slash 1/2/3`全为1f@20fps（`0.05s`），纯粹容器`Slash1`为2f@20fps（`0.1s`）、`Slash2/3`各1f@20fps（`0.05s`）。FSM在进入各段时直接经`ActivateGameObject`开关对应的独立子物体，省去复杂的运行时动画曲线插值。
2. 一代`eventFrames`克制使用，与《丝之歌》形成清晰代际演进：全量45场景仅63段剪辑嵌入了`tk2d`帧事件，其中6大精读样本占23段——纯粹容器10段（如`Plume Burst` 15f@20fps在`[1, 11]`帧、`Roar Init` 7f@12fps在`[2]`帧、`Stun Land` 6f@12fps在`[3]`帧触发）、无上辐光8段（含6段40fps平台显现`Plat * Appear`在`#4/#6/#7`帧点亮可站立碰撞体，以及`Recover` 13f@12fps在`[4]`帧触发）、梦魇格林5段（如`Flash` `[4]`、`Scream1/2` `[1, 9]`），新增的斯莱、奥罗与马托、席奥也各有7段；而早期制作的大黄蜂与螳螂领主完全没有使用`eventFrames`（0段），全靠`Tk2dPlayAnimationWithEvents`的`animationCompleteEvent`播完切态。这与续作《丝之歌》在长连招动画中高频埋点`triggerEvent`驱动多态续播形成了鲜明对照。
3. `DamageHero`双血/单血分级与`PolygonCollider2D`精准贴合：
   - 纯粹容器场景静态提取的22个`DamageHero`无一例外全是`damageDealt = 2`（含本体`Idle`/`Stun`/`Head`箱体，以及贴合巨剑与触手轮廓的`Slash1` 7顶点`5.218×3.381`、`Slash2` 10顶点`13.326×5.03`、`Slash3` 11顶点`11.032×5.242`、`T Hit` 5顶点`18.046×4.913`多边形）。
   - 梦魇之王格林则演示了「静态零伤+运行期动态赋伤」技巧：本体`Nightmare Grimm Boss`的静态`DamageHero.damageDealt = 0`（防止鞠躬开场与硬直倒地碰伤玩家），FSM在`Out Pause`与`Spike Return`经`SetDamageHeroAmount`将其切为`2`，进入`Stun Reset`或`Death Start`再切回`0`；而`Dash Spike`(4顶点)、`Slash1/2/3`(5/6/7顶点)与16根`Nightmare Spike`(3顶点尖刺`0.823×10.552`)均为静态2格血。
   - 无上辐光清晰区分弹幕危险度：8条`Radiant Beam`与1条`Ascend Beam`射线设为2格血，25根`Radiant Spike`（7顶点多边形`0.641×2.321`）与`Spike Collider`地刺保持1格血；大黄蜂与螳螂领主则全程保持1格血。

## 边界说明与诚实口径

* 边界说明：本文分析基于《空洞骑士》（Team Cherry · Unity `6000.0.61f1` PlayMaker）全量45场神居Boss战只读拆包快照，1,490/1,490台`PlayMakerFSM`零字节失配无损解码且222/222处随机选招态零`opaque`盲区；时间与空间严格保留秒、`tk2d`帧/FPS与Unity 2D世界单位；逐招帧轴与碰撞体见[拆包浏览器 → 招式与判定](/ai-study/games/hollow-knight/browser?actor=GG_Radiance&tab=moves)。

1. 已100%无损解码范围（45场景 · 1,490 FSM）：覆盖诸神堂全员、战斗姐妹`GG_Mantis_Lords_V`、有翼诺斯克`GG_Nosk_Hornet`、骨钉大师与贤者、灵魂战士、全部7位梦境战士及永恒苦痛`GG_Mighty_Zote`；PlayMaker v1与v2动作参数全量还原，同步收录4,913段`tk2dClips`（含63段事件帧剪辑）、462个场景`hitboxes`（369个`DamageHero` + 93个传感器）与10份共享`FsmTemplate`。
2. 精简档定位与克隆过滤口径（459核心 / 1,490全量）：本作交付离线静态拆包分析与5页签双语图形工作台，不提供游戏内Mod与实时战报录制；工作台保留459台核心Boss/并行子机/关键机关FSM，将530台重复克隆弹幕与501台纯环境/UI辅助机按结构折叠并在顶栏统计浮层如实保留原始场景总数；非神居常规探索场景与其余42份辅助模板未纳入在线快照。
3. 运行期Prefab弹幕边界（场景静态挂载对象）：文中与工作台「招式 / 距离」页签呈现的462个`hitboxes`均提取自45个神居场景资产内的静态挂载对象；运行期经`SpawnObjectFromGlobalPool`从外部Prefab池动态实例化的弹幕（如追踪光球、火蝠、刺球等）归属源Prefab资产，未重复计入场景静态`hitboxes`总数。
4. 双语标注与局内出招口径（阅读注释与官译核对）：工作台默认「中文易读」模式下对状态名、事件名、FSM名及95+高频Action补充的中文标题均属基于状态机语义整理的阅读注释，原始英文标识与参数键值始终并排保留并支持一键切回「原始符号」；Boss中英官方译名核对自本地化XML；`SendRandomEvent*`配置权重与`eventMax`/`missedMax`及前置守卫共同决定局内节奏。
