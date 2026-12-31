> 丝之歌Unity 6000.0.61f1全量42场核心Boss战原生TypeTree无损拆包档案、中英双语PlayMaker工作台、两代架构演进，以及tk2d帧事件与DamageHero拼刀体系实测拆解
# 空洞骑士：丝之歌（Hollow Knight: Silksong） （精简档 · 图形工作台）

相隔数年，《空洞骑士：丝之歌》没有推翻一代的PlayMaker状态机底座，而是把这套体系打磨成了一台更庞大、更模块化、交互粒度直逼帧级的2D动作AI工厂。得益于UnityFS资产包原生携带完整TypeTree结构化元数据，我们已将站点快照扩展至全量42场核心Boss战场景与15份共享模板（437台核心FSM、17069态、638处随机选招态且0盲区），并扫描全部62个`tk2danimations*.bundle`与42个场景包，补全了1752段`tk2d`精灵剪辑（665段带关键帧事件、叠加蕾丝库23段构成688段`tk2dEventClips`）与1392个`DamageHero`/2D碰撞判定框（含283个`canClashTink`可拼刀框）。工作台现已配备支持42场Boss即时检索的`PlayMakerScenePicker`与「中文易读 | 原始符号」双语节点画布。

> 交互工作台：在线浏览全量42场丝之歌Boss战（437台核心FSM · 17069态）与15份共享模板（PlayMaker 5页签双语图形工作台 · 中文易读 | 原始符号 · 流图 | 招式 | 距离 | 参数 | 源码）
> 原生TypeTree全量无损解码、638处随机招池0盲区：涵盖崇高圣母灵丝、失心蕾丝、蕾丝初/二战、机枢与三叶草舞者、歌姬卡梅丽塔与壳王卡汗；支持顶栏42场Boss检索切换与「中文易读 | 原始符号」双语画布，联动1752段`tk2d`帧事件时间轴与1392个2D伤害/传感框（含283个可拼刀判定）。
> 入口：[打开拆包浏览器 →](/ai-study/games/silksong/browser)

## 游戏与AI基础档案

| 维度 | 说明 |
| --- | --- |
| 开发商与引擎 | Team Cherry · Unity `6000.0.61f1`（Mono运行时）+ 升级版PlayMaker + 2D Toolkit（`tk2d`）精灵帧事件 |
| 资产与解码方式 | 2226个UnityFS资产包（含662个场景包、184个Boss场景、69个`fsmtemplates`包；`manifest.json`索引59个标准动画包，扫描全部62个`tk2danimations*.bundle`与42个核心Boss场景包），原生自带TypeTree结构定义，直接零猜测结构化还原 |
| 代码与模板规模 | `Assembly-CSharp`达7590个类型、`PlayMaker`核心165个类型；自定义`FsmStateAction`达2151个（对比一代1206个，+78.4%），战斗AI相关`MonoBehaviour`达596个（对比一代203个）；全作共享`FsmTemplate`达229个（对比一代52个） |
| 站内快照规模 | 收录全量42场核心Boss战场景（原始2964台FSM去重裁剪为437台核心FSM，共17069个状态、25103条局部转移、641条全局抢占、81807个Action、13372个变量、4348条跨机消息、638处随机选招态且0盲区）+ 15份共享战斗模板；补齐1752段`tk2dClips`（665段含`eventFrames`、919个事件帧，叠加蕾丝动画库23段构成688段`tk2dEventClips`）与1392个`hitboxes`（847个`DamageHero`伤害框含283个`canClashTink`与1个`forceParry` + 545个2D传感框） |
| 工作台与交互 | 5页签双语PlayMaker图形工作台（流图 / 招式 / 距离 / 参数 / 源码），顶栏内置可按中文名、英文名、区域与场景ID即时筛选的42场Boss选择器（`PlayMakerScenePicker`）；画布与检查器默认「中文易读」主标题并保留原始英文符号副标，支持一键切回「原始符号」核验 |
| 原生AI核心模型 | 事件驱动多FSM + `SendRandomEventV3/V4`与`V3ActiveBool`公平随机池 + 共享`FsmTemplate`组件化 + `tk2d`关键帧脉冲驱动连段 + `DamageHero.canClashTink`拼刀弹反 + `EventRegister`事件总线 |
| 原生时间与空间单位 | 秒（`Wait` / `invulnerableTime`）、`tk2d`整数帧/FPS与Unity 2D世界坐标，全站原样保留不做换算；中英官方译名取自`EN/ZH_Journal.dec.xml`与`EN/ZH_Titles.dec.xml` |

## 两代架构演进：从《空洞骑士》到《丝之歌》

两代作品均运行在`Unity 6000.0.61f1` Mono上。值得注意的是，站内对一代《空洞骑士》全量45场神居Boss战的旧版v1 `ActionData`压缩位也已完成全量补全解码（1490/1490精确字节匹配、222处随机选招盲区归零，并同步提取4913段`tk2dClips`与462个`hitboxes`），因此现在可以把两代工程底座放平在完全同等的精度上对比：

| 演进维度 | 空洞骑士（一代） | 丝之歌（二代） | 工程意义 |
| --- | --- | --- | --- |
| 自定义`FsmStateAction` | 1206个 | 2151个（+78.4%） | 高频战斗原语全面封装（`FaceObjectV2`、`CheckAlertRangeByName`、`CheckIsCharacterGrounded`、`DecelerateV2`、`SendRandomEventV4`），大幅压低单态拼装噪音 |
| 战斗AI相关类 | 203个 | 596个 | C#辅助组件与PlayMaker状态节点边界更清晰，射线接地、武器等级伤害缩放、拼刀弹反与织针琴感知下沉为稳定组件 |
| 共享`FsmTemplate` | 52个（集中于`resources.assets`） | 229个（拆入69个独立AssetBundle） | 通用硬直（`Stun Control` 17态）、多段受击结算（`hornet_multi_wounder` 20态）、杂兵通用框架（`pilgrim_behaviour` 60态）与终局武器子机（`silk_boss_blade` 51态）全面模块化 |
| PlayMaker序列化格式 | 场景关闭TypeTree，早期Boss混用v1/v2 `ActionData`（现已在仓内全量解码，45场景1490/1490字节精确匹配） | 统一v2格式并扩展4处核心字段：`Fsm`输出变量与`OutputEvents`/`ResetVariablesOnEnable`、`FsmState.HandlesOnEvent`、`FsmTransition.linkTarget`、`FsmVariables`查找缓存 | 支撑模板化子机动态启停重置、状态内联事件处理与更高频的跨机事件派发 |
| 公平随机原语 | `SendRandomEvent` / `V2` / `V3`（手动绑定`trackingInts`黑板变量） | 新增`SendRandomEventV4`与`SendRandomEventV3ActiveBool` | V4内置连出上限与轮空保底并集成`activeBool`阶段/站位条件开关，无需为每个招池声明成对追踪变量 |
| 2D判定与拼刀机制 | 常规`DamageHero` + 独立`tink_effect`/`nail_clash_tink`子机 | `DamageHero`原生携带`canClashTink`与`forceParry`标志，配合`hornet_multi_wounder`/`Multihitter`多段结算子机 | 刀剑/铃刃招式与纯躯干撞击在判定层直接分化：42场景847个`DamageHero`中有283个开启`canClashTink`（覆盖29场战斗），统一支撑大黄蜂的拼刀铿锵手感 |
| 音乐与生态交互 | 无全局通用演奏反应原语 | 新增`CheckHeroPerformanceRegion`与`CheckHeroPerformanceRegionV2`（42场景中38个共出现943次调用，含864次V1与79次V2） | 大黄蜂演奏织针琴（Needolin）时，从杂兵、精英到主线Boss均可按配置半径与延迟切入`SING`/`NEEDOLIN`专属彩蛋或唤醒分支 |

### 帧级动作AI闭环：PlayMaker × `tk2d`脉冲 × `DamageHero`拼刀

把补充拆包得到的FSM状态图、`tk2dClips`关键帧表与`DamageHero`碰撞体拼在一起，可以看到《丝之歌》战斗AI最具代表性的四段式实时管线：

  
    架构管线
    PlayMaker 路由 → 公平随机池 → tk2d 关键帧脉冲 → DamageHero 拼刀与多段结算
  

  
    
      01 · 状态路由与空间传感
      
#### 距离门槛 + 2D传感盒

      通过`FloatCompare`、`CheckAlertRange`与545个2D传感框（`Wall Range`、`Evade Range`、`Close Range`）划分近/中/远区，并叠加`CheckHeroPerformanceRegionV2`监听织针琴。

      
        [查看距离分界 →](/ai-study/games/silksong/browser?actor=song_tower_01&tab=distance)
      

    

    →

    
      02 · 公平随机选招
      
#### SendRandomEventV3 / V4

      用`weights`定基础权重，靠`eventMax`锁连出上限、`missedMax`保底必出，再经`activeBool`（如`$P2`、`$Rematch`、`$In Both Corners`）动态切池。

      
        [查看选招参数 →](/ai-study/games/silksong/browser?actor=belltown_shrine&tab=params)
      

    

    →

    
      03 · tk2d 关键帧步进
      
#### 1752 剪辑 / 688 事件剪辑

      首态用`Tk2dPlayAnimationWithEvents`起播，后续连段改用`Tk2dWatchAnimationEvents`无缝续听同一段精灵动画的`triggerEvent`帧脉冲，动作与出招严丝合缝。

      
        [查看帧事件轴 →](/ai-study/games/silksong/browser?actor=song_tower_01&tab=moves)
      

    

    →

    
      04 · 判定、拼刀与中断
      
#### 847 伤害框 / 283 可拼刀

      开启`PolygonCollider2D`/`BoxCollider2D`判定框：`canClashTink=true`触发金属拼刀；多段斩击置`damageDealt=0`并交由`hornet_multi_wounder`/`Multihitter`经`MULTI HIT CONNECT`与`PARRIED`结算。

      
        [查看拼刀清单 →](/ai-study/games/silksong/browser?actor=memory_ant_queen&tab=moves)
      

    

  

这里有一个补充拆包后才彻底看清的底层细节：在全量42场景的847个静态`DamageHero`伤害框里，伤害值呈三档分布——292个为`damageDealt = 2`（2格血重击/Boss接触）、448个为`damageDealt = 1`（1格血），还有107个显式写着`damageDealt = 0`。检查蕾丝二战的`Combo Slash 2::FSM`（20态）与`MultiHit::Multihitter`（7态）后可以确认：这些`damageDealt = 0`的判定框并非无效框，而是把`DamageHero`本身用作接触触发器与拼刀开关（例如蕾丝的7个多段斩击框全部开启`canClashTink: true`），命中瞬间由挂载在同物体上的`hornet_multi_wounder`/`Multihitter`子机向上层发送`MULTI HIT CONNECT`、检测大黄蜂十字绣弹反（`PARRIED`）或钟缚受击，再调用`TakeQuickDamage` / `DamageHeroDirectly`完成多段扣血（浏览器`招式`页中统一标记为`DamageAsset`）。此外，全部847个`DamageHero`条目均已提取`forceParry`字段，全库仅在白愈厅指挥官（`ward_02_boss`）的`Attack Hit`检出1处`forceParry: true`，其余846个均为`false`。

## 全量42场Boss全景与拼刀/`tk2d`分布

横向摊开全量42场已入库的核心Boss战场景（原生TypeTree全解、638处随机态0盲区），可以清晰看到从序章兽型Boss到终局剑斗、双人编舞与记忆试炼在状态规模、关键帧密度与拼刀策略上的分层设计。下表先列出14场终局与旗舰样本，紧随其后为其余28场Boss战一键直达入口：

| 场景与官方译名 | 主体HP | 核心/全量FSM | 载入态数 | `tk2d`剪辑（事件剪辑） | 2D判定（伤害/传感） | `canClashTink`拼刀框 | 直达工作台 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 崇高圣母 灵丝（`cradle_03`） | 1204 | 10 / 99 | 362 | 55（18） | 16（13 / 3） | 10 | [流图](/ai-study/games/silksong/browser?actor=cradle_03&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=cradle_03&tab=moves) |
| 失心蕾丝（`abyss_cocoon`） | 1800 | 10 / 61 | 351 | 73（31） | 19（14 / 5） | 8 | [流图](/ai-study/games/silksong/browser?actor=abyss_cocoon&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=abyss_cocoon&tab=moves) |
| 蕾丝二战（`song_tower_01`） | 800 | 14 / 30 | 354 | 63（23 / 46库） | 16（11 / 5） | 8 | [流图](/ai-study/games/silksong/browser?actor=song_tower_01&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=song_tower_01&tab=moves) |
| 机枢舞者（`cog_dancers_boss`） | 300×2 | 12 / 115 | 614 | 18（8） | 7（6 / 1） | 4 | [并行](/ai-study/games/silksong/browser?actor=cog_dancers_boss&tab=parallel) · [招式](/ai-study/games/silksong/browser?actor=cog_dancers_boss&tab=moves) |
| 三叶草舞者（`clover_10`） | 300×2 | 10 / 144 | 635 | 20（10） | 23（13 / 10） | 8 | [流图](/ai-study/games/silksong/browser?actor=clover_10&tab=flow) · [并行](/ai-study/games/silksong/browser?actor=clover_10&tab=parallel) |
| 歌姬 卡梅丽塔（`memory_ant_queen`） | 1500 | 10 / 77 | 735 | 102（39） | 71（48 / 23） | 36 | [流图](/ai-study/games/silksong/browser?actor=memory_ant_queen&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=memory_ant_queen&tab=moves) |
| 壳王 卡汗（`memory_coral_tower`） | 1650 | 14 / 614 | 945 | 49（19） | 167（131 / 36） | 19 | [流图](/ai-study/games/silksong/browser?actor=memory_coral_tower&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=memory_coral_tower&tab=moves) |
| 守卫 赛斯（`shellwood_22`） | 1185 | 8 / 23 | 243 | 53（20） | 33（19 / 14） | 14 | [流图](/ai-study/games/silksong/browser?actor=shellwood_22&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=shellwood_22&tab=moves) |
| 魅影（`organ_01`） | 650 | 10 / 54 | 325 | 76（22） | 37（28 / 9） | 4 | [流图](/ai-study/games/silksong/browser?actor=organ_01&tab=flow) · [招式](/ai-study/games/silksong/browser?actor=organ_01&tab=moves) |
| 针师长（`peak_07`） | 910 | 10 / 27 | 283 | 51（23） | 37（17 / 20） | 2 | [流图](/ai-study/games/silksong/browser?actor=peak_07&tab=flow) · [距离](/ai-study/games/silksong/browser?actor=peak_07&tab=distance) |
| 原初罪者（`slab_10b`） | 1300 | 10 / 49 | 258 | 37（16） | 16（12 / 4） | 5 | [流图](/ai-study/games/silksong/browser?actor=slab_10b&tab=flow) · [参数](/ai-study/games/silksong/browser?actor=slab_10b&tab=params) |
| 末代裁决者（`coral_judge_arena`） | 720 | 10 / 50 | 327 | 59（14） | 41（14 / 27） | 0 | [流图](/ai-study/games/silksong/browser?actor=coral_judge_arena&tab=flow) · [距离](/ai-study/games/silksong/browser?actor=coral_judge_arena&tab=distance) |
| 黑寡妇（`belltown_shrine`） | 360 | 12 / 38 | 293 | 42（13） | 17（8 / 9） | 4 | [流图](/ai-study/games/silksong/browser?actor=belltown_shrine&tab=flow) · [参数](/ai-study/games/silksong/browser?actor=belltown_shrine&tab=params) |
| 荒沼翼主（`greymoor_08_boss`） | 600 | 10 / 18 | 280 | 48（23） | 24（13 / 11） | 6 | [距离](/ai-study/games/silksong/browser?actor=greymoor_08_boss&tab=distance) · [招式](/ai-study/games/silksong/browser?actor=greymoor_08_boss&tab=moves) |

  
    
      序章、主线前中期与兽系Boss（9场）
      苔藓洞窟、髓骨区、壳木林与蚀阶断桥
    

    
      [苔藓之母`120HP · 260态`](/ai-study/games/silksong/browser?actor=tut_03&tab=flow)
      [双苔藓之母`350HP · 411态`](/ai-study/games/silksong/browser?actor=weave_03&tab=flow)
      [钟道兽`150HP · 239态`](/ai-study/games/silksong/browser?actor=bone_05_boss&tab=flow)
      [蕾丝（初战）`250HP · 185态`](/ai-study/games/silksong/browser?actor=bone_east_12&tab=flow)
      [第四圣咏团`500HP · 70态`](/ai-study/games/silksong/browser?actor=bone_east_08_boss_golem&tab=flow)
      [残暴的兽蝇`650HP · 170态`](/ai-study/games/silksong/browser?actor=bone_east_08_boss_beastfly&tab=flow)
      [颅骨暴君`450HP · 123态`](/ai-study/games/silksong/browser?actor=bonetown_boss&tab=flow)
      [碎裂者长姊`310HP · 285态`](/ai-study/games/silksong/browser?actor=shellwood_18&tab=flow)
      [蚀阶断桥`105态 · 剧情/刃蛛`](/ai-study/games/silksong/browser?actor=coral_19&tab=flow)
    

  

  
    
      圣堡、高庭、牢狱与记忆空间（8场）
      剧场演艺、圣咏骑士团、重哨兵与焚身图腾
    

    
      [特罗比奥`950HP · 364态`](/ai-study/games/silksong/browser?actor=library_13&tab=flow)
      [圣咏骑士`800HP · 185态`](/ai-study/games/silksong/browser?actor=hang_17b&tab=flow)
      [高庭重哨兵`1150态 · 36拼刀`](/ai-study/games/silksong/browser?actor=hang_04_boss&tab=flow)
      [圣堡群战`516态 · 20拼刀`](/ai-study/games/silksong/browser?actor=song_05&tab=flow)
      [白愈厅指挥官`1000HP · 237态`](/ai-study/games/silksong/browser?actor=ward_02_boss&tab=flow)
      [育母蝇`700HP · 760态`](/ai-study/games/silksong/browser?actor=slab_16b&tab=flow)
      [炽焰之父`90HP · 434态`](/ai-study/games/silksong/browser?actor=wisp_02&tab=flow)
      [灵丝之心记忆`48态`](/ai-study/games/silksong/browser?actor=memory_silk_heart_lacetower&tab=flow)
    

  

  
    
      纺络湾、珊瑚界、灰沼与外域头目（11场）
      海盗港、螺钻系、沼泽萨满、鸦庭审判与钟道巨兽
    

    
      [湾港海盗王`400HP · 1210态`](/ai-study/games/silksong/browser?actor=bay_01_boss&tab=flow)
      [巨翼海鸥王`1000HP · 811态`](/ai-study/games/silksong/browser?actor=bay_island_pillars&tab=flow)
      [湾岛地底巨兽`950HP · 138态`](/ai-study/games/silksong/browser?actor=bay_island_basement_boss&tab=flow)
      [巨型螺钻王`820HP · 311态`](/ai-study/games/silksong/browser?actor=coral_27&tab=flow)
      [双子螺钻`400HP · 308态`](/ai-study/games/silksong/browser?actor=coral_11&tab=flow)
      [灰珊瑚武士`900HP · 19拼刀`](/ai-study/games/silksong/browser?actor=coral_39&tab=flow)
      [沼泽萨满（格罗尔）`650HP · 914态`](/ai-study/games/silksong/browser?actor=shadow_18&tab=flow)
      [鸦庭审判长`1300HP · 999态`](/ai-study/games/silksong/browser?actor=room_crowcourt_02&tab=flow)
      [船坞斩卫`720HP · 288态`](/ai-study/games/silksong/browser?actor=dock_09&tab=flow)
      [落魄主厨 卢戈利`600HP · 259态`](/ai-study/games/silksong/browser?actor=dust_chef&tab=flow)
      [钟道巨蜈蚣`10000HP · 157态`](/ai-study/games/silksong/browser?actor=bellway_centipede_arena&tab=flow)
    

  

放眼全部42场Boss战，一个极清晰的判定分化规律浮出水面：283个`canClashTink: true`拼刀框全部落在29场持械、利刃或武装类对手战中（歌姬卡梅丽塔36、高庭重哨兵36、湾港海盗王33、圣堡群战20、壳王卡汗19、灰珊瑚武士19、守卫赛斯14、崇高圣母灵丝10，以及蕾丝二战、失心蕾丝、三叶草舞者与圣咏骑士各8个），而其余13场冲撞/落石/法术类场景（残暴的兽蝇、颅骨暴君、钟道兽、苔藓之母、双苔藓之母、第四圣咏团、末代裁决者、特罗比奥、沼泽萨满、湾岛地底巨兽、巨型/双子螺钻与记忆空间）可拼刀框全部为`0`，改用高比重`damageDealt = 2`重击与弹幕封走位压制玩家（例如前期150 HP的钟道兽，其本体与落钟全部11个`DamageHero`清一色为2格血伤害）。

## 典型Boss案例深度剖析

### 案例一：蕾丝二战（`song_tower_01` · `Lace Boss2 New`）

摇篮高塔的蕾丝二战是展示《丝之歌》高速剑斗AI与拼刀机制的绝佳主样本（点击直达[蕾丝二战流图](/ai-study/games/silksong/browser?actor=song_tower_01&tab=flow) / [招式与拼刀判定](/ai-study/games/silksong/browser?actor=song_tower_01&tab=moves) / [距离与传感框](/ai-study/games/silksong/browser?actor=song_tower_01&tab=distance)）；同一条角色演进链还可以在工作台横向对照深坞初战[蕾丝（初战，`bone_east_12` · 132态）](/ai-study/games/silksong/browser?actor=bone_east_12&tab=flow)与深渊茧室的隐藏终局战[失心蕾丝（`abyss_cocoon` · 1800 HP · 206态主控）](/ai-study/games/silksong/browser?actor=abyss_cocoon&tab=flow)：

- 基础面板与缩放：`HealthManager.hp = 800`，受击无敌时间`invulnerableTime = 0.25s`，配置五档武器等级伤害乘区（`Level1Mult: 1.75`、`Level2Mult: 1.2`、`Level3Mult: 1.0`、`Level4Mult: 0.85`、`Level5Mult: 0.85`）。
- 状态机规模：主控`Lace Boss2 New::Control`包含159个状态、236条局部转移、2条全局抢占（`FATAL DAMAGE → Death`、`STUN → Stun Constrain?`）、915个Action与140个变量；同物体并行挂载17态共享模板`Stun Control`、7态`Multicircle`与5态`Circle Slash Catch`，外加`Combo Slash 2::FSM`（`×2`）、`Charge Hit`、`Downstab Hit`、`Circle Slash Mutli`、`Combo Slash BodyCatcher`五组20态多段结算机与`MultiHit`、`MultiHit Air`、`hero damager`（`×2`）等6–7态`Multihitter`。

#### 1. 百分比三阶段切换与全局安全网

在`Init`状态，蕾丝先通过`GetHP`读取总血量，再用`MultiplyIntByFloat`动态算好两条转阶段红线：

- `$P2 HP = 0.75 × HP`（600 HP）：切入`P2 Shift 1/2`播放`Mid Battle Roar`（`Wait(1.8s)`战吼），置`$Phase = 2`与`$Did P2 Shift = true`。
- `$P3 HP = 0.40 × HP`（320 HP）：切入`P3 Roar`（`Wait(1.8s)`战吼），置`$Phase = 3`并设`$Rage Slashes = 2`，在`CrossSlash?`节点解锁大范围交叉斩循环。

每次`Idle`等待`$Idle Time = 0.65s`或受击后，路由严格按`P3 Check → P2 Check → CrossSlash? → Distance Check`依次检验。同时在`Idle`与`Distance Check`内挂有三条环境与互动守卫：`CheckYPosition($Tele Out Floor = 95)`防跌落平台（触发`TELE → Tele Out`瞬移归位）、`CheckIsCharacterGrounded`（3条射线、`GroundDistance = 1.5`）悬空立刻切`FALL`，以及`CheckHeroPerformanceRegionV2`（半径`8`单位、延迟`0.2s–0.3s`）监听大黄蜂演奏织针琴切入`SING`。

#### 2. 距离阈值6.0分流、传感盒与近/远双选招池

`Distance Check`通过`FloatCompare($Distance, 6)`把常规决策一分为二，同时配合场景内5个2D传感框（如`Wall Range` 11.96×35.178、`Evade Range` 12.0×8.451、`Above Range` 12.0×12.787、`NoThwip Range` 9.47×6.149）修正贴墙与防空逻辑：

| 决策状态 | 距离条件与前置守卫 | 随机原语 | 候选事件与目标 | 配置权重 | 连出上限 / 轮空保底 |
| --- | --- | --- | --- | --- | --- |
| `Close` | `$Distance <= 6`；前置`CheckAlertRangeByName`、`CheckAlertRange($Wall Range)`贴墙强切`J SLASH`与接地检测 | `SendRandomEventV3` | `COMBO → ComboSlash 1` / `J SLASH → J Slash Antic` | `1.0` (66.7%) / `0.5` (33.3%) | `COMBO`: max=2, missed=2；`J SLASH`: max=1, missed=4 |
| `Far` | `$Distance > 6`；重置`$Hops = 0`，选中后统一走`Hop To ...`垫步起手 | `SendRandomEventV3` | `COMBO` / `CHARGE` / `J SLASH` | `1.0 : 1.0 : 1.0`（各33.3%） | `COMBO`: max=1, missed=4；`CHARGE`: max=1, missed=2；`J SLASH`: max=2, missed=3 |
| `Cross To J Slash?` | 冲锋穿身后经`Charge Crossup?`校验（`$Charges Performed < 3`且背身距离`< 12`） | `SendRandomEventV4` | `FINISHED → Crossup Antic` / `J SLASH → Force J Slash` | `0.75` (75%) / `0.25` (25%) | `FINISHED`: max=3, missed=1；`J SLASH`: max=1, missed=3 |

#### 3. 0.65秒格挡反击与地面/空中双派生

蕾丝标志性的架刀弹反由一条紧凑闭环驱动：

1. 进入`Counter Antic`播放`Counter Antic Fast`后进入`Counter Stance`，以`Wait(0.65s)`维持格挡架势。
2. 期间若玩家劈砍命中触发`BLOCKED HIT`，立刻跳转`Counter Hit`：向`$GameManager`发送`SendMessage("FreezeMoment", int: 4)`制造4级顿帧，点亮`$Parry Clash Effect`火花并播报语音。
3. 顿帧结束进入`Counter Type`，通过`SendRandomEventV4`在两条高威胁反打路线间等权二选一：`GROUND`（w=0.5, max=2, missed=2）走`RapidSlash Charge`地面疾风连斩，`AIR`（w=0.5, max=2, missed=2）走`Counter TeleOut`瞬移升空劈斩。

#### 4. `tk2d`帧事件直驱三连斩与8个拼刀判定框

在`song_tower_01`中，FSM直接引用的63段`tk2dClips`里共有23段带关键帧触发点（加上共享库内其余23段，共46段`tk2dEventClips`）。以三连斩`Combo Slash Triple`（32帧 @ 24fps，时长1.333s）为例，动画师在第`#14、#15、#20、#21、#26、#27`共6帧打上`triggerEvent`：

- `ComboSlash 1`调用`Tk2dPlayAnimationWithEvents("Combo Slash Triple")`，把`animationTriggerEvent`绑到`FINISHED`；
- 切到`ComboSlash 2`与`ComboSlash 3`后不再重播动画，而是改用`Tk2dWatchAnimationEvents`无缝续听同一段动画的下一次帧脉冲，同时并排监听`MULTI HIT CONNECT`，一旦抓中玩家瞬间转入多段结算。
- 判定层上，蕾丝11个`DamageHero`里有8个开启了`canClashTink: true`——`Combo Slash 1`（5.918×3.65 10顶点多边形）、`Combo Slash 2`（6.185×2.848 8顶点多边形）、`Charge Hit`、`Downstab Hit`、`MultiHit`、`MultiHit Air`、`Circle Slash Mutli`与`Thwip Slash`（1格伤害）——而本体碰撞`Lace Boss2 New`、抓人判定`Combo Slash BodyCatcher`与环境蒸汽`Steam Damage Collider`（`hazardType = 10`）则保持`canClashTink: false`，严格区分「兵器交锋可拼刀」与「躯干/环境不可拼刀」。

### 案例二：机枢舞者（`cog_dancers_boss` · `Cogwork Dancers`）

机枢舞者把一代螳螂领主的中央调度模式推向极致。场景原生包含115个FSM（去重后载入12台核心FSM、614态、995处跨机事件动作），两位舞者`Dancer A`与`Dancer B`各300 HP、各134态、各挂9个Global Events与`Check Corner`/`Check Height`小助手；但整场战斗真正的「大脑」是高达297态（329条局部转移、12个Global Events、15个随机态共23处`SendRandomEvent*`调用）的`Dancer Control::Control`总控机，外加`Music Control`（7态）、`Beat Control`（3态）与`needolin_capture_timer`（3态）共同把双人舞步锁死在音乐节拍上。

  
    并行拓扑
    机枢舞者（cog_dancers_boss）中央节拍编舞与双舞者回传闭环
    [在浏览器中展开拓扑 →](/ai-study/games/silksong/browser?actor=cog_dancers_boss&tab=parallel)
  

  
    
      
        
          Dancer Control::Control
          297 态 · 12 Globals · 15 随机态
        

        四幕编舞总控（`Pattern 1–4` / `OB Ptn 1–4`）：按`SendRandomEventV4`轮换`SEQUENCE A–E`，在双角站位（`$In Both Corners`）经`SendRandomEventV3ActiveBool`触发`COMBO`合击（`SPHERE` / `DIVE` 0.5:0.5）。

      

      
        
          节拍与彩蛋附属机
          7 + 3 + 3 态
        

        `Music Control`（7态）与`Beat Control`（3态）对齐音乐拍点；`needolin_capture_timer`（3态）用`CheckHeroPerformanceRegionV2`跨全房捕获织针琴触发`SING`。

      

    

    
      
        总控下发指令
        `GO ×228` `AIM ×214` `AIM ACROSS ×12` `CHECK CORNER ×8` `WINDUP ×7` `TELE OUT/IN` `BOW` `SPIN` `COMBO LOOK`
      

      
        舞者状态回传
        `DANCERS READY` `DANCER STUNNED` `DEATH BLOW` `ARENA IMPACT`
      

    

    
      
        
          Dancer A::Control
          300 HP · 134 态 · 9 Globals
        

        独立执行冲刺、下劈与落地校验（`CheckYPosition($Ground Y)`），同挂`Check Corner`与`Check Height`子机；4个刃击框均支持`canClashTink`拼刀。

      

      
        横向双人联动
        `FRIEND STUNNED`
        `FADE AWAY`
        `SURPRISE`
      

      
        
          Dancer B::Control
          300 HP · 134 态 · 9 Globals
        

        与A完全同构的134态独立舞者；任意一方失衡或归零立即向总控与搭档同步事件，切入独舞收尾与谢幕阶段。

      

    

  

看补充提取的判定与动画表同样有意思：`cog_dancers_boss`的6个`DamageHero`里，双舞者本体与`Dash Hit`、`Dash Hit Ground`、`Slash Hit`（宽达8.494×3.115的14顶点多边形）清一色造成2格伤害，且3个刀刃冲刺框加`hero damager`全部开启`canClashTink: true`；关键招式`Drop Slash`仅4帧 @ 18fps（0.222s），却在第`#1、#2、#3`帧连续埋下3个`tk2d`事件脉冲（可在[机枢舞者招式页](/ai-study/games/silksong/browser?actor=cog_dancers_boss&tab=moves)逐帧查看）。同源架构在翠庭[三叶草舞者（`clover_10`）](/ai-study/games/silksong/browser?actor=clover_10&tab=flow)中演进为298态`Dancer Control`总控配双134态舞者（8个可拼刀框）。

### 案例三：黑寡妇（`belltown_shrine` · `Widow` / `Spinner Boss`）

钟楼神龛的黑寡妇（360 HP，164态主控`Spinner Boss::Control`，248条局部转移、3条全局抢占`STUN`/`ZERO HP`/`FAKE DEATH`）展示了`SendRandomEventV4`在高频连招追击上的典型用法（直达[黑寡妇流图](/ai-study/games/silksong/browser?actor=belltown_shrine&tab=flow) / [参数索引](/ai-study/games/silksong/browser?actor=belltown_shrine&tab=params)）：

- 阶段与假死切换：与蕾丝的百分比计算不同，黑寡妇在变量表直接写死固定血线`$P2 HP = 250`与`$P3 HP = 150`，并外挂4态`Spinner Boss::Fake Death`子机承接`FAKE DEATH → Death Stagger F`假死转段演出。
- 16处随机选招织出三段追击链：`Move Choice P1`用`activeBool = $Did Attack`把「刚出完招」与「初次起手」拆成两套`SendRandomEventV4`池；进P2后扩充为五招等权的`Move Choice P2`（`CHASE SLAM`、`STRUM SHOT`、`SCUTTLE`、`SCREAM`、`DASH SLASH`全为`1:1:1:1:1`），再在出招收尾连续串起`Followup?`、`Followup? 2`、`Followup? 3`三道等权追击门槛（`CHASE SLAM / FINISHED / STRUM SHOT`各0.5，且`FINISHED`上限`max=1`防止连续熄火），辅以`Spinner BellShot`（`×2`）飞钟弹幕子机。
- 判定分化：42段`tk2dClips`（13段含事件帧）配合8个`DamageHero`——`Charge Slash`与`Land Slash`为2格伤害且可拼刀，`DashSlash Hit`与`NewCharge Hit`走`hornet_multi_wounder`（20态）且可拼刀，3组`Spike Collider`则不可拼刀。

### 案例四：多场景横向精选——终局战、共斗友军、重装兽系与圣堡群战

补充完42场核心Boss战的全量`tk2d`与`hitboxes`后，除上述三例外的终局与区域样本把《丝之歌》AI体系的横向宽度展现得淋漓尽致：

- 摇篮与记忆终局群像（`cradle_03`、`memory_ant_queen`与`memory_coral_tower`）：摇篮顶层的[崇高圣母灵丝（1204 HP）](/ai-study/games/silksong/browser?actor=cradle_03&tab=flow)采用与无上辐光呼应的多机并行拆解（73态`Attack Control` + 54态`Control` + 66态`Death Sequence`，配10个可拼刀框）；[歌姬卡梅丽塔（1500 HP）](/ai-study/games/silksong/browser?actor=memory_ant_queen&tab=flow)以146态主控驱动102段`tk2d`剪辑与36个可拼刀框；[壳王卡汗（1650 HP）](/ai-study/games/silksong/browser?actor=memory_coral_tower&tab=flow)场景原生高达614台FSM（去重后14台核心机、945态、41处随机态0盲区、167个2D判定框）。
- 荒沼翼主与友军共斗（`greymoor_08_boss` · `Moorwing` + `Garmond Fighter`）：600 HP空战Boss`Vampire Gnat::Control`（98态，P2红线`0.65 × HP = 390 HP`）在`Range Check`里依次经`Escape Range`（64.982×37.423多边形）与三段距离传感切入`Close / Mid / Far Range`，并通过`activeBool = $P2`在近中距离解锁`RAGE`；其招牌`Wild Slash`仅6帧 @ 16fps（0.375s），却在第`#1–#5`帧连续每帧触发事件，并对应`WildSlash Hero Damager 1–5`与`Clasher`共6个可拼刀判定框。更惊人的是同场助战的友军`Garmond Fighter::Control`竟然有123态（168条转移、7个Global Events含`TINK`/`WATER`/`LOST TARGET`/`HEAVY ROAR`），状态规模反而超过Boss本体（直达[荒沼翼主距离与传感视图](/ai-study/games/silksong/browser?actor=greymoor_08_boss&tab=distance)）。
- 残暴的兽蝇（`bone_east_08_boss_beastfly` · `Savage Beastfly`）：650 HP、86态主控，以`0.8 × HP`（520 HP）与`0.45 × HP`（292 HP）划出三阶段，利用`SendRandomEventV3ActiveBool`（开关`$Rematch`）在复战模式下切换选招权重，并受`$Enemy Remaining Max = 3`上限约束经`Summon Type`（`SINGLE / DOUBLE`）召唤41态`Bone Spitter`（30 HP，`×2`）；全场4个伤害框均为`canClashTink: false`（直达[兽蝇流图](/ai-study/games/silksong/browser?actor=bone_east_08_boss_beastfly&tab=flow)）。
- 钟道兽（`bone_05_boss`）与颅骨暴君（`bonetown_boss`）：前期150 HP钟道兽仅37态（`P2 = 0.8 × HP`即120 HP、`Rage = 0.5 × HP`即75 HP），但场景内全部11个`DamageHero`（含本体与8组落钟/攻钟）统一设为2格重伤，并联结11份去重后的`thick_silk_vine`（`×11`）与40态战后`Silk Heart::Control`；450 HP颅骨暴君（67态`Skull King::Behaviour`）则在`CHARGE / JUMP / STOMP`三招循环外联动47份落石克隆机（`Bone_Boulder SK (32) ×40` + `Nml ×7`，直达[暴君流图](/ai-study/games/silksong/browser?actor=bonetown_boss&tab=flow)）。
- 圣堡群战（`song_05` · 簧片战士与黑丝核心）：典型的高密群怪分层样本——64段`tk2dClips`（28段带事件，如`Whip` 8F @ 15fps连打`#1–#6`六帧事件）与80个2D碰撞体（39个伤害框 + 41个传感框，其中20个支持`canClashTink`拼刀），清晰呈现精英`Song Reed`（89态、`×5`、55 HP）、`Song Pilgrim 03::Attack`（84态、`×2`）、通用模板`pilgrim_behaviour`（60态）、多段判定`hornet_multi_wounder`（`×12`）与190 HP`Black_Thread_Core_Citadel`如何按分层模板同屏混跑（直达[圣堡群战招式表](/ai-study/games/silksong/browser?actor=song_05&tab=moves)）。
- 剧情演艺与记忆衔接（`coral_19` & `memory_silk_heart_lacetower`）：同一套PlayMaker底座在蚀阶断桥同时驱动22态`Lace NPC Blasted Bridge`过场与23态`Blade Spider`（25 HP，1个可拼刀`Blades`），并在蕾丝二战后经6台FSM（48态）承接灵丝之心记忆空间，使战斗AI与叙事演出无缝共用事件总线。

## 边界说明与诚实口径

* 边界说明：本文分析基于《空洞骑士：丝之歌》（Team Cherry · Unity `6000.0.61f1` PlayMaker）原生TypeTree只读拆包快照，收录全量42场核心Boss战场景（437台核心FSM、17,069态、638处随机选招态零`opaque`盲区）与15份共享`FsmTemplate`；时间、帧率与距离严格保持游戏原生单位（秒、`tk2d`帧/FPS、Unity 2D世界单位）不换算；完整帧事件轴与拼刀判定见[拆包浏览器 → 招式与拼刀](/ai-study/games/silksong/browser?actor=song_tower_01&tab=moves)。

1. 离线静态分析与双语工作台范围（精简档定位）：本作属本站精简档项目，仅交付离线静态分析与5页签双语交互图形工作台，不提供游戏内Mod、运行时干预与实机战报录制通道。
2. 快照覆盖范围与共享模板（42核心场景 / 662全作场景）：站点快照收录全量42场核心Boss战场景（覆盖序章、主线剑斗、双人编舞、空战共斗、重装冲撞、区域头目、记忆试炼与摇篮/深渊终局战）与15份共享`FsmTemplate`（取自全作662场景与229份共享模板，含终局`silk_boss_blade` 51态与`silk_boss_hand_control` 26态模板）。
3. 克隆去重与环境过滤口径（437核心 / 2,964原始FSM）：42个场景原始共2,964台`PlayMakerFSM`，为兼顾浏览器渲染与阅读信噪比，快照保留全部437台Boss主体、并行子机、协同总控与代表性判定/机关FSM，将1,849台同结构克隆实例（如40份`Bone_Boulder SK (32)`、12份`hornet_multi_wounder`、11份`thick_silk_vine`等）按`×N`折叠标注并略去678台纯环境/UI辅助机，顶栏统计浮层与列表始终如实标明「已载入 / 场景全量」。
4. tk2d与hitboxes静态边界（1,752剪辑 · 1,392碰撞体）：1,752段`tk2dClips`（665段含`eventFrames`、919个事件帧，叠加蕾丝库23段构成688段`tk2dEventClips`）按场景FSM引用的`clipName`静态匹配自62个`tk2danimations*.bundle`；1,392个`hitboxes`（847个`DamageHero`含283个`canClashTink`与1个`forceParry` + 545个2D传感框）仅收录静态挂载于场景包内的碰撞体，运行时经`SpawnObjectFromGlobalPool`/`Instantiate`动态生成的独立Prefab弹幕判定框不在场景静态表内。
5. 双语展示与原始数据核验（阅读注释与原生符号对照）：工作台默认「中文易读」模式下对状态名、事件名、全局事件与FSM名展示的中文标题及Action动作栈中文说明，均基于原始符号与参数语义整理，始终与原始PlayMaker英文类名、变量名及完整JSON并排展示并支持一键切换「原始符号」纯英文核对。
