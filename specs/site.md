> AI-Explorer网站层的硬约束、视觉与Theme设计系统（暗/亮双色令牌、单行三级Header、首页3屏过渡、公开发布与文案清单）
# 网站交互与视觉约束（`site/specs/site.md`）

> 服从仓库根目录`INTENT.md`。本页为网站主题的站内合集视图；源码按单主题拆分为`site/specs/site/`下5份短文件维护（`theme.md`、`shell.md`、`home.md`、`release.md`、`copy.md`），修改网站前先改对应子规范，改完逐条核验。

---

## 1. 视觉与 Theme 设计系统
所有色值与令牌的唯一代码真源位于`site/app/styles/tokens.css`（由文档站`custom.css`与全屏工作台`studio.css`共同引入），主题偏好共用`localStorage['game-ai-explorer-theme']`（默认`dark`，同步支持`light`）。新增页面或组件严禁散装硬编码强调色。

### 1.1 设计原则：苹果科技感 × Web App 效率

1. 克制的留白与层级：暗色采用纯黑/碳黑基底（`#000000` / `#0a0a0d` / `#141418`）配极细半透明描边，亮色采用极净雪白与微雾灰（`#ffffff` / `#f5f5f7`）配深墨文字（`#1d1d1f`）；靠明度台阶、细边框与间距分层，不堆砌花哨装饰。
2. 语义与交互严格分离：悬停、焦点与选中只用中性底板、细描边与克制电蓝信号色（`#2997ff` / `#0071e3`）；AI语法与节点语义色只表达内容角色，绝不混用。
3. 像 Web App 而非传统文档站：首页承载视觉第一印象与亮点速览，进入专题后保持56px单行顶栏 + 无独立二级栏、无左侧厚重文档树的专注空间，全屏工作台把绝大部分面积留给内容画布。

### 1.2 色彩系统与实时色卡

全站颜色分为表面层级与AI语义角色两组，暗/亮两套主题均校准至WCAG AA以上对比度（切换右上角主题，下方色卡实时联动）：

  
    

    Surface 0

    --surface-0

  

  
    

    Surface 1

    --surface-1

  

  
    

    电蓝焦点

    --accent

  

  
    

    状态 / 输入

    --node-state

  

  
    

    子表 / 正常结束

    --node-subtree

  

  
    

    权重 / 施工中

    --node-lot

  

  
    

    抢占 / 告警

    --node-event

  

  
    

    执行中 / 运行光晕

    --live-core

  

  
    

    断点命中 / 暂停

    --bp-hit

  

  
    

    黑板 / 冷却

    --ai-memory

  

表面与焦点令牌：

| 令牌 | 暗色值 | 亮色值 | 用途 |
| --- | --- | --- | --- |
| `--surface-0` | `#000000` | `#ffffff` | 页面主画布基底 |
| `--surface-1` | `#0a0a0d` | `#f5f5f7` | 次级区域、Footer、代码与微雾背景 |
| `--surface-2` | `#141418` | `#ffffff` | 卡片、浮层面板与工作台模块表面 |
| `--surface-glass` | `rgba(10,10,14,0.74)` | `rgba(255,255,255,0.78)` | 56px主Header与毛玻璃浮层 |
| `--accent` / `--cta-primary-bg` | `#2997ff` / `#0071e3` | `#0066cc` / `#0071e3` | 激活指示、链接与胶囊主按钮 |
| `--text-primary` / `--text-secondary` | `#f5f5f7` / `#a1a1a6` | `#1d1d1f` / `#424245` | 标题正文与辅助说明 |

AI语义角色令牌：

| 语义角色 | 暗色令牌值 | 亮色令牌值 | 在AI-Explorer中的内容语义 |
| --- | --- | --- | --- |
| `--node-state` | `#5ac8fa` | `#006c99` | 状态节点、输入层标识与源码对照链接 |
| `--node-subtree` | `#32d74b` | `#1b7f37` | 子表挂载、正常`finish`流转与已完成标识 |
| `--node-lot` | `#fb923c` | `#b05300` | `pick`配置权重、动作派发层与施工中标识 |
| `--node-event` | `#ff375f` | `#c9225e` | `watch`抢占条件、`Interrupt`中断与冲突告警 |
| `--ai-task` | `#f5c451` | `#a16207` | 动作指令、`do`字面参数与招式标识 |
| `--live-core` / `--live-ink` | `#ff6b90` / `#1a070e` | `#c9225e` / `#ffffff` | 执行中/当前运行节点、激活路径多层光晕与高对比徽章字色（遵循`graph.md`第6节Monokai Pro强调粉，不混用绿色`--node-subtree`） |
| `--bp-dot` / `--bp-hit` / `--bp-hit-ink` | `#f97316` / `#f59e0b` / `#1a1000` | `#c43e0a` / `#b05300` / `#ffffff` | 调试断点标记圆点、断点命中暂停高亮与高对比徽章字色（与粉色执行态清晰区分） |
| `--ai-memory` | `#bf5af2` | `#6d28d9` | `blackboard`数值、`timer`冷却与读写变量 |
| `--text-muted` | `#86868e` | `#6e6e73` | 次级说明与`//`注释行 |

> 颜色只作视觉辅助，不能代替明确文字标注：`opaque`、未验证边界与状态语义须始终配有清晰文案。

全站游戏拆包画布、Lua/HFSM代码编辑器与HFSM.TS在线IDE共用同一套Monokai Pro Classic暗/亮双色令牌（`--mp-*`），避免纯黑画布割裂与高饱和刺眼按钮，让「AI范例」与「动手试试」保持统一的哑光炭灰/暖纸工程质感：

| Monokai Pro 令牌 | 暗色值 | 亮色值 | 用途 |
| --- | --- | --- | --- |
| `--mp-bg` / `--mp-bar` | `#2d2a2e` / `#221f22` | `#f8f7f5` / `#efede9` | 流图画布基底、代码编辑区与画布顶条 |
| `--mp-card-bg` / `--mp-card-border` | `#363338` / `#555257` | `#ffffff` / `#cfcbc4` | 流图节点卡片表面与静默描边 |
| `--mp-label-bg` / `--mp-frame-border` | `#272429` / `#49464b` | `#ffffff` / `#d4d0c8` | 连线条件胶囊与区域分组框描边 |
| `--mp-fg-muted` / `--mp-dim` | `#a6a5a8` / `#939195` | `#6c686f` / `#747078` | 画布次级标注、代码行号与`//`注释 |
| `--mp-cyan` / `--mp-green` | `#78dce8` / `#a9dc76` | `#097283` / `#3f7e22` | 普通条件边/主操作按钮、`finish`正常流转/运行与展开主干 |
| `--mp-yellow` / `--mp-orange` | `#ebd07c` / `#dca76b` | `#a16207` / `#b35012` | 入口态与`do`动作、`after`超时与计时器冷却 |
| `--mp-pink` / `--mp-purple` | `#ff6b90` / `#ab9df2` | `#c9225e` / `#6c4ec4` | `event`抢占边/脉冲事件、黑板变量与`leave`收尾 |

### 1.3 排印层级与视觉不变量

- 无衬线正文体系：`-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Inter", "PingFang SC", "Microsoft YaHei UI", system-ui, sans-serif`。
- 等宽代码与数值体系：`"SF Mono", "JetBrains Mono", "Cascadia Code", "Sarasa Mono SC", Consolas, monospace`。
- 字号节律：首页海报主标题`clamp(34px, 4.4vw, 50px)`（字重`760`、字距`-0.04em`）；章节大标题`clamp(28px, 3.4vw, 42px)`（字重`740`、字距`-0.035em`）；阅读正文`15.5px`（行高`1.72–1.78`）；工作台与表格保持高密度可读（`12.5px–13.8px`）。
- 文档表格换行纪律：Markdown表格（`.vpTableWrap > table`）全列允许自然换行，禁止对`td:first-child`或含多标识符/长符号的`td code`硬加`white-space: nowrap`导致首列无限拉宽挤压或裁切后续列；两列键值表首列保持适度最小宽度防中文短标签折断，表格内短标识符优先整词保留、超长符号按需断行，外层保留横向滚动兜底。
- 视觉不变量：
  1. 语义色相只归内容角色；选中、悬停与焦点只通过中性底板、边框或电蓝指示条表达。
  2. 禁止把抢占/告警粉红（`--node-event`）当作全局品牌边框或通用按钮悬停色。
  3. 所有页面改动须经暗/亮双主题对照验收。

---

## 2. 顶栏 Header、阅读空间与全屏工作台
### 2.1 单行三级顶栏与 Apple 全幅幕布（56px）

- 桌面端单行精简，主导航从左到右为`[几何Logo + AI-Explorer]`、`[AI范例 ...]`、`[动手试试 ...]`、`[搜索]`、`[暗/亮切换]`、`[GitHub仓库]`（进入`/plan`或`/specs/*`时追加上下文入口`项目与维护 > 当前页`）；禁止重复导航或顶栏常驻计划表，搜索框不展示也不触发`Ctrl+K`；全站UI与VitePress搜索框、404与页脚等界面文案统一为中文，避免中英混杂；`>`分隔符需清晰醒目并留足间距。离线桌面壳（`data-desktop-shell="true"`）下隐藏系统标题栏，此56px顶栏直接兼作标题栏（空白区支持原生拖拽、贴边分屏与双击最大化/还原，最右侧贴边追加与顶栏等高的`56×56`正方形最小化/最大化/关闭按钮；普通浏览器访问不显示），文档滚动条仅从56px顶栏下方开始，并全局禁用网页元素拖曳与非输入区文字选中。
- 两大板块始终展开并经`sessionStorage`记忆最近访问：`AI范例`默认`怪物猎人：崛起`（首页`探索 AI范例 →`直达`/games/mhr/`，不做自动轮转）；`动手试试`默认`HelloWorld`。
- 不使用独立二级导航条：激活板块在一级单行顶栏展开`板块 > 对象 > 子页`三级路径（如`AI范例 > 怪物猎人：崛起 > 拆包浏览`、`动手试试 > HFSM.TS > 在线IDE`），未激活板块保持两级。
- Apple官网级全幅毛玻璃幕布与连通标签轮廓：
  - 意图防抖：闭态悬停`180ms`展开，展开态横切相邻板块`85ms`，离场缓冲`220ms`；点击、`Esc`与路由跳转零延迟响应。
  - 动效节律：幕布与连通顶栏标签同拍缓入/缓出（`280ms`入/`240ms`出），背景遮罩`320ms`虚化，内部各列延后`60ms`以`45ms`错峰轻移淡入（`prefers-reduced-motion`关闭位移）；高不透明无透字，连通标签以向上圆角+底部外展凹弧线与幕布无缝衔接。
  - `AI范例`分两列（数据源统一维护于`site/.vitepress/theme/navGames.ts`，全站统一展示中文游戏名、副标只写AI技术方案）：
    - 列1 `完整拆解学习项目`（2款：怪物猎人：崛起、只狼：影逝二度）：同一时刻最多展开1款的H3三段子页，展开幕布时自动展开当前路由/记忆项，悬停（`150ms`防抖）或聚焦/点击另一款时平滑切换。
    - 列2 `精简学习项目`（9款，两列行优先固定顺序为`影之刃零 | 鬼武者：剑之道`、`空洞骑士 | 忍者龙剑传4`、`空洞骑士：丝之歌 | 仁王3 Demo`、`哈迪斯 | 控制：共振`、`绝区零`）：仅保留H2单入口，无H3子菜单、不放总览大厅按钮。
  - `动手试试`分两列：`动手试试`（HelloWorld、进阶教程、在线IDE）与`参考与落地`（语法手册、API与运行参考、UE5实战）。
  - `/plan`与`/specs/*`上下文幕布列出`计划表`、`网站约束`、`AI范例约束`、`节点图规范`、`HFSM约束`；幕布面板限制最大视口高度并支持内部纵向滚动，焦点移出幕布与触发栏时自动收起，`≤ 920px`平板窄屏全部幕布分栏（含`动手试试`双列）统一收为单列。

### 2.2 阅读页与全屏工作台通用纪律

- 取消独立二级栏与VitePress传统左侧文档树；`:root`恒定暴露`--app-chrome-height: 56px`驱动全站高度。
- 阅读页采用居中单栏（正文`max-width: 920px`）+ 右侧全显不截断`本页目录`（`296px`，允许换行，禁用省略号截断）；正文行内代码用克制中性底板，不与超链接混色。
- 全屏工作台（`/games/*/browser`、`/games/*/debug`、`/hfsm/playground`）外层高度统一为`calc(100dvh - var(--app-chrome-height, 56px))`，无外层双滚，隐藏Footer；桌面端顶部工具条压至单行（`≤44px`），有效主画布占视口高度`≥82%`；窄屏与移动端（`≤900px`）顶栏自适应折为紧凑双行（首行保留对象选择器与`目录`/`详情`抽屉开关，次行横向滚动全量视图页签），侧栏默认自动收起把100%宽度留给主舞台，点开侧栏时以浮动抽屉叠层呈现而不挤压主画布至不可读。
- 通用交互红线：
  - 严禁在状态卡片、层级树或检视面板中放置带`↗`的箭头跳转按钮；层级与视图切换统一通过画布面包屑、双击复合节点或顶部模式切换栏完成。
  - 顶栏与画布工具条选择器统一复用`site/app/components/StudioDropdown.vue`（或场景专用`PlayMakerScenePicker`）等宽、双主题一致的自绘下拉菜单（附带完整`aria-label`与键盘/搜索支持），禁止在各游戏浏览器、调试台与HFSM流程图画布顶栏使用原生`<select>`；全部8套游戏拆包画布（含MHR与《只狼》）统一提供`中文易读 | 原始符号`切换开关。
  - 全部全屏工作台与重依赖（`elkjs`、`@vue-flow/core`、`@babel/parser`等）均经`` + `defineAsyncComponent`按需懒加载，普通文档页与首页首屏零重依赖（首页第3屏嵌入的HFSM.TS交互工作台亦仅在滚近第3屏时按需懒加载挂载）。
  - 在线IDE（`/hfsm/playground`）的编辑器+代码双编辑并列、常驻流程图与全位置断点细则见`site/specs/hfsm/ide.md`（网站[HFSM.TS实现规则](/ai-study/specs/hfsm#ide)）。

### 2.3 页脚 Footer（Apple 多列站点地图）

- 柔和灰/深碳灰表面（亮色`#f5f5f7`、暗色`#0b0b0e`）+ 顶部1px分割线，居中容器（`max-width: 1120px`）内分4组5栏：左侧`AI范例`占双列宽（内部2列直出全部11款游戏中文名入口，复用`navGames.ts`），右侧依次为`动手试试`、`参考与落地`与`项目与维护`（5项，不放GitHub仓库Star页签）。
- 底行左`© 2017-2026 设计者笔记 · 原创文稿、图表与HFSM.TS代码保留权利`，右`作者：jskyzero · 喜欢本项目？点个 Follow 吧！`（`点个 Follow`链接至`https://github.com/jskyzero`）；底行下方追加一行非商业教学与研究声明小字（含权利人异议联系邮箱`jskyzero@outlook.com`）；全屏工作台页隐藏Footer。

---

## 3. 首页：Apple 重动画 3 屏海报
首页位于`site/.vitepress/theme/HomeStage.vue`，全部可见文案集中维护于`site/.vitepress/theme/homeCopy.ts`（并与本文档第5节字段清单一一对应）；第1、2屏零重依赖，第3屏在滚近时按需懒加载独立演练模式的`HelloWorldWidget`（步骤3「招式与打断」实时交互台）。

### 3.1 第 1 屏：真实战斗短片 + 三拍跳变演变

- 接入同一场MHR原初形态爵银龙（`em132_05`）实机录屏裁剪的5秒开场接敌短片（`site/assets/media/hero-mhr-combat.mp4` + 封面`hero-mhr-combat-freeze.webp`）配点状SVG遮罩、电影滤镜与右侧深黑渐变遮罩，不放显式游戏切换按钮（代码保留多场景扩展位）。
- 左上角胶囊仅展示`怪物猎人：崛起 · 原初形态爵银龙实机`；画面内怪物与猎人标点随播放时间按关键帧插值实时追踪，跳变胶囊紧贴怪物左侧并连线指向右侧整块融合式深色玻璃MHR调试面板（顶部态势栏 + 中部`L0→L4`缩进调度树 + 底部最近转移流），低调诚实标注画面与战报同源。
- 两次真实AI跳变瞬间（`1.24s` Hook抢占`#15 非战斗 → #14 思考中断 / Garage后`；`2.34s`切入`#4 Ikaku`入战怒吼）视频定格约3.2秒，按顶部进度条连续演出三拍，严禁直接跳到结果：
  1. 变化前（0%–28%）：保持旧思考栈，即将弹栈/切出的节点亮起预警描边与离场标记；
  2. 变化中（28%–64%）：同屏呈现弹栈（`− POP`暗化划掉）、脉冲Hook抢占线与新栈压入（`+ PUSH`）或同层原地切换；
  3. 变化后（64%–100%）：落定新思考栈并标注已切入；暂停结束继续播放，播至`5.00s`无停顿循环重播，右上角3个阶段按钮支持随时重放。

### 3.2 真实文档流滚动跨屏过渡（P1 → P2 → P3）

- 严禁将3屏锁死在单个Sticky黑盒内原地换页；Section 1 / 2 / 3必须在正常纵向文档流中真实排布，随滚轮自然上下滚动，不画额外过渡插画。
- 第1→2屏（整体一分三）：右侧整块深色AI调试面板以`easeOutCubic`节奏尽早拉出三向差异，扇形分裂为3份完整深色面板（分别高亮`L0→L4`栈、实机HUD、`trace/0`转移流）；深色面板淡出（`t = 0.18–0.34`）后不留空壳与装饰角标，由三卡中央放大版编号与标题无缝滑落交接至各卡静态标题（`t = 0.42–0.70`），媒体框与正文同步淡入（`t = 0.46–0.72`）；飞行掠过第2屏章节标题期间标题隐藏防遮字，卡片清出标题区后（`t = 0.54–0.76`）平滑显现。3张卡片媒体框统一叠加同源点状SVG与电影遮罩：
  - `01 完整展示AI逻辑`（左）：`/games/mhr/browser` 9层展开巡航实录短片（`home-p2-browser-expand.mp4`）；
  - `02 整体方案`（中）：游戏内只读REFramework透明HUD实机跳变短片（`home-p2-mod-hud.mp4` + 封面）；
  - `03 支持调试`（右）：`/games/mhr/debug`四类结束溯源与2D距离环联动录屏（`home-p2-debug-demo.mp4` + 封面）；3张卡片的标题序号（`01`/`02`/`03`）在暗/亮双主题下统一使用主强调蓝`var(--accent)`。
- 第2→3屏：继续向下滚动时外侧两卡随Section 2滚走，居中的`02 整体方案`卡片脱离槽位向下飞滑并展宽，先像素级对齐落位到第3屏槽位后再交叉淡入交接给「亲自动手试试！」正常文档流内的真实HFSM.TS实时演练台（杜绝飞行中空框与演练台错位叠影）；第3屏复用`HelloWorldWidget`独立步骤3模式（`initial-step="interrupt"`、隐藏顶部三步切换标签与底部外链条、隐藏相对步骤2的`+`/`~`差异标记；左侧展示紧凑12行`03-finish-event.hfsm.ts`源码与运行行高亮及单行出刀阈值/斩击时长联动步进器，右侧展示紧凑三态SVG状态图、进度条与倒计时、`目标距离`滑块与`⚡ 触发受击`脉冲按钮，顶部仅留标题与单步/运行中/重置控制，进入视口自动运行并在离屏或手动暂停时停止）；掠过第3屏标题期间同样隐藏防遮字。
- 渲染、弱网MP4占位与移动端保真红线：不写自说自话的动效提示语；禁止直接给`<video>`叠CSS `filter`/`transform`（防Chromium圆角漏白，统一交独立遮罩层）；跨屏文字切换保持互斥透明度窗口防叠字；桌面宽屏（`>= 960px`）始终启用完整3屏跨屏飞行与实机短片回放（不因系统级`prefers-reduced-motion`误关桌面主舞台）；窄屏（`< 960px`）仅收拢为单列3屏纵向排布，完整保留第1屏实机短片、SVG标点追踪、三拍思考栈演进与阶段切换，以及第2屏3张卡片的内联静音循环短片回放；所有MP4舞台统一内嵌独立WebP高清封面占位层、微光扫掠与轻量角标缓冲环（首屏P1封面高优先级`fetchpriority="high"`，P2三段视频初始`preload="none"`让出首屏带宽，待P1就绪、空闲或用户起滚后再分阶段预载，真实视频出帧后平滑淡出封面层，卡顿超450ms时低调浮现缓冲环，杜绝黑框闪切）；若弱网或严格省电策略暂缓`<video>`起播，第1屏自动以合成时钟驱动标点与三拍思考栈循环演进并在`canplay`/首次交互时无缝接管真实视频帧。
- 首屏零FOUC、零布局跳变与弱网水合保滚纪律：首页样式统一由主题入口顶层静态直出（禁用组件级多级`@import`瀑布流），顶栏与首页覆盖层`<svg>`显式声明固有宽高属性防止样式未达前膨胀为默认`300×150`块；SSR首屏同时通过纯CSS `@media`立即择一呈现桌面流或`< 960px`静态流（隐藏分支初始`preload="none"`杜绝双`<video>`并发预请求，水合后再卸载隐藏分支，杜绝移动端首屏先渲染1440px桌面布局再闪切重排），第1屏滚出视口时自动暂停视频与RAF同步循环、滚回即恢复；文档坐标飞行层`<HomeMorphOverlay>`仅在客户端完成真实DOM几何测量（`hasMeasured`）后挂载；主题路由入口在首次水合阶段若无URL Hash且用户已在SSR页面向下滚动，须拦截VitePress初始`router.go()`触发的`window.scrollTo(0, 0)`，杜绝移动端弱网加载完JS后突然跳回顶端；VitePress `shouldPreload`禁止在首页与普通阅读页预加载未使用的重型工作台JS chunk，确保首屏样式与海报瞬间稳定落位。

---

## 4. 工程归口、在线精选发布与离线桌面包
- 路径兼容：全部图片与站内链接兼容子路径部署（默认外发`DOCS_BASE=/ai-study/`，亦兼容`/ai-explorer/`或根路径`/`），禁止裸绝对路径`href="/..."`；站内顶栏与移动端抽屉的GitHub仓库入口统一索引至公开外发仓库`https://github.com/act-wiki/ai-study`。
- 脚本与产物归口：站点在线发布构建、外发仓库同步与离线单文件打包脚本统一收归`site/scripts/release/`（与`hfsm.ts/scripts/`按包对称，不在仓库根目录另建`scripts/`）；构建与编译产物统一收归根目录`build/`（`build/site/`、`build/tmp/`、`build/rust/`、`build/app/`）。
- 根目录npm指令精简为5条核心入口：`npm run dev`（本地开发预览）、`npm run check`（全仓typecheck + 单测 + 本地构建）、`npm run web`（在线Web版精选样本构建与产物安全审计，默认`DOCS_BASE=/ai-study/`，同步生成`.nojekyll`与外发仓库`README.md`）、`npm run web:publish`（构建并审计Web产物后增量清理同步至同级`../ai-study`外发Git仓库并完成本地提交，不自动push）、`npm run app`（打包单文件离线桌面应用`build/app/ai-explorer.exe`）；文档生成与本地预览等内部动作不再暴露为顶层杂项脚本。
- 开发期按需二进制加载：MHR拆出轻量索引`index.json`与逐怪gzip二进制`actors/<id>.bin`，《只狼》预压缩为约1.9MB`.bin`（`application/octet-stream`），避免首屏下载单体并绕开`vitepress preview`对超大JSON的即时Brotli-11压缩阻塞。
- 在线Web版精选样本构建（`npm run web` / `PUBLIC_RELEASE=1`，全站保持统一工程品牌`AI-Explorer`与全11款游戏目录）：
  - 每款游戏精选保留2–3个高教学价值代表样本（清单维护于`site/scripts/release/pruners/curation.ts`的`PUBLIC_RELEASE_CURATION`，由`publicRelease.ts`统一导出），控制静态站资源体积：
    - `MHR`：`em132`（原初/爵银龙）、`em001`（雌火龙/金火龙）、`em032`（轰龙），同步精剪`origin`与`hit-tracks`；
    - `Sekiro`：`710000`（苇名弦一郎）、`506000`（巨型忍者枭）、`510000`（狮子猿），同步精剪`sources`、`think`、`moves`与`actor_roles`；
    - `Hades`：`Hades`、`Theseus`、`Minotaur`及实际引用武器；
    - `Hollow Knight`：`GG_Radiance`、`GG_Grimm_Nightmare`、`GG_Mantis_Lords`；
    - `Silksong`：`song_tower_01`、`cog_dancers_boss`、`belltown_shrine`；
    - `CONTROL Resonant`：`fsm_boss_telekinetic_states`、`bt_boss_telekinetic`、`bt_boss_telekinetic_final_phase`及代表性EQS`eq_stuck_teleport`；
    - `鬼武者：剑之道`：`em503_00`（多子体Boss）、`em507_01`（双形态Boss）、`em100_00`（64表人形标杆）；
    - `影之刃零`：`067_MoTian`（魔渊5策略/93BT）、`054_ZuoShang`（左殇）、`043_Scavenger`（清道夫）、精选角色引用的跨库公共战术子树及`statetrees`；
    - 3款宏观架构分析档（`nioh3-demo`、`ng4`、`zzz`）：保留架构层与规则组，`roster`各保留前3项。
  - 战报与MOD工具：完整拆解游戏各保留1份实机战报（`samples/mhr-em132-live.trace.bin`与`samples/sekiro-710000-live.trace.bin`）及配套只读观测Mod压缩包（`downloads/ai-explorer-mhr-mod.zip`与`downloads/ai-explorer-sekiro-mod.zip`）。
  - 紧凑二进制封包与产物审计：在线版`fixtures/`与战报统一以压缩混淆二进制`.bin`输出，自有业务、主题壳层与图布局引擎JS统一执行混淆并关闭`sourcemap`（跳过第三方`vendor-*`、`*.md.<hash>.js`/`lean.js`文档块与全文检索索引；若自有chunk超限须显式告警，禁止静默放行），同步输出`.nojekyll`与外发仓库`README.md`，并对公开版正文与`.md`镜像中指向非精选样本的工作台深链自动降级回该游戏精选默认入口；在JS混淆前先行扫描全部文本/脚本/配置中的私有源仓链接与敏感词条，在构建末尾对全量产物（含`.html`、`.md`、`/llms*.txt`、搜索索引、解码后`.bin`包及`downloads/*.zip`内的`.tsv`与`.dll`二进制字符串）做隐私与禁用词条复核，确保零本机路径与私有信息残留。
- AI-Ready与爬虫语义层（`site/scripts/release/aiReady.ts` + `aiReadyStories.ts`，本地`dev`中间件实时响应，`check`/`web`/`app`构建期自动输出）：
  - 站点级AI发现入口：输出`/llms.txt`（按板块列出全11款游戏拆解与HFSM.TS文档的纯净`.md`直链，链接前缀严格对齐`SITE_ORIGIN + DOCS_BASE`）与`/llms-hfsm.txt`（自动汇总`spec.md`核心规则、单帧5阶段顺序、`@hfsm/core` API签名与代表性可运行`.hfsm.ts`范例，供AI单链接直写合法HFSM.TS）。
  - 全站文档纯净`.md`镜像：为全部公开文档输出剥离Vue壳层与样式噪音的同名`.md`镜像（含`hfsm/ue5.md`、聚合后的4份`specs/*.md`、`<GameCtaCard>`工作台入口与页底边界脚注）；对采用``滚动叙事的MHR与《只狼》主文，直接从`mhrStoryData.ts`/`sekiroStoryData.ts`同源合成为6章结构化Markdown镜像（`/games/mhr/index.md`、`/games/sekiro/index.md`），避免AI抓到空壳HTML。
  - 协议与结构化元信息：自动输出`robots.txt`（放行文档与`/llms*.txt`，屏蔽`/fixtures/`、`/samples/`、`/downloads/`并声明`Sitemap`）与`sitemap.xml`（收录全部规范页面，域名默认按`GITHUB_REPOSITORY_OWNER`或`https://act-wiki.github.io`推导，支持`WEB_SITE_ORIGIN`覆写）；在页面`<head>`注入`<link rel="alternate" type="text/plain" href="...llms.txt">`、对应页的`<link rel="alternate" type="text/markdown">`（SPA拆包浏览器与调试台自动指向所属游戏的拆解`.md`镜像，在线IDE指向`llms-hfsm.txt`并标`noindex, follow`）、`canonical`、OpenGraph及`WebSite`/`TechArticle` JSON-LD；Web发布审计同步校验AI-Ready产物完整且链接前缀与`sitemap.xml`一致。
- 单文件离线桌面包（`npm run app` → `build/app/ai-explorer.exe`）：
  - 用于本地离线阅读与演示：文本资源及`.bin`快照统一以Brotli-9预压缩（`Content-Encoding: br`，由WebView2 Chromium原生解压，Rust壳零解压依赖）并采用按偏移可随机寻址的轻量流掩码封装（支持真`O(1)` `Range`分片与零解密`HEAD`响应），裁剪无用西里尔/希腊/越南语Inter字体子集并统一WebP封面与适度码率媒体，通过Rust `tao` + `wry`无黑框内置WebView2桌面壳（`site/scripts/release/offline-launcher/`，`#![windows_subsystem = "windows"]`、PE导入表零外部DLL依赖、`build.rs`直接复用站点`favicon.ico`注入多尺寸PE图标资源）编译为单文件`.exe`。
  - 原生无边框窗口与桌面安全边界：启用`with_decorations(false)`与Windows`with_undecorated_shadow(true)`（保留Win11原生阴影与圆角，并在客户区四周提供无边框缩放命中带），隐藏系统标题栏并由网站56px单行顶栏直接兼作标题栏（空白区与Logo拖拽区均采用`>=5px`位移阈值触发原生拖拽，完整保留贴边分屏与双击最大化/还原；桌面壳下56px顶栏跨缩放倍率恒定置顶固定，最右侧贴边追加`56×56`正方形最小化/最大化/关闭三个窗口按钮；普通浏览器访问时不显示）；启用Windows命名互斥体保证单实例运行并激活已有窗口，优先绑定固定本地回环端口保持Origin稳定以持久化主题等`localStorage`偏好；主WebView导航与新窗口请求统一锁定在单主窗口内（同源`Ctrl`/中键新窗口请求一律转为主窗口内跳转，外部`http/https`/`mailto`链接经严格字符白名单校验后由系统`ShellExecuteW`在默认浏览器安全打开，回环HTTP服务校验`Host`头并附带`CSP`、`X-Frame-Options: DENY`与私有静态缓存头，下载保留建议文件名并自动防同名覆盖）。
  - 双击直接以独立桌面窗口运行（经`127.0.0.1`随机端口提供含`Range`分片的本地只读服务，关窗即退）；支持`--check-webview2`、`--headless-server`与`--port <N>`冒烟测试，`pack-offline.ts`自动识别Windows MSVC/GNU工具链并支持`--smoke`/`--smoke-only`自动校验PE导入表、PE图标资源与回环HTTP/Range服务。
- GitHub Actions自动化（与根目录`check`/`web`/`app`三条核心入口对称）：
  - `.github/workflows/tests.yml`：最小化权限（`contents: read`），在PR与`main`推送上执行`check` Job——运行`npm run check`（已含根`tsc --noEmit`与全仓类型/单测/构建）、`games/*/tools/*.py`语法检查（`py_compile`）与Mod冒烟测试并配置超时。
  - `.github/workflows/build-web.yml`：最小化权限（`contents: read`），在PR、`main`推送与手动触发时运行`npm run web`（统一使用外发前缀`DOCS_BASE=/ai-study/`完成精选裁剪、混淆与全套安全审计）；不在本仓库执行Pages部署（公开站点独立托管于`act-wiki/ai-study`），仅将构建文件清单与体积统计写入Job Summary，并上传`build/site`产物（保留7天）。
  - `.github/workflows/build-app.yml`：提供在`windows-latest`上构建Windows单文件桌面包的CI验证流水线，统一设置`CARGO_TARGET_DIR=build/rust`并经`Swatinem/rust-cache@v2`映射到`build/rust`复用缓存，先运行`cargo test --manifest-path site/scripts/release/offline-launcher/Cargo.toml`，再执行`npm run app`（启用`AI_EXPLORER_SMOKE=1`冒烟校验），标签发布任务关闭并发抢占取消以保障Release上传完整。
- 验收基线：`npm run check`、`npm run web`（默认`DOCS_BASE=/ai-study/`）与根`npx tsc --noEmit`全过；仅在大改布局或明确要求时做无头Chrome视觉自检。

---

## 5. 全站页面标语与核心文案字段清单
> 本节集中列出全站页面的标题、副标题、导航项、首页文案与CTA按钮，便于作者独立审校与改词。修改此处字段后，按「对应文件」同步更新源码即可（首页字段集中在`site/.vitepress/theme/homeCopy.ts`）。

### 5.1 全站壳层（Meta · 顶栏 · 页脚）

| 字段键 | 对应文件 | 当前文案 |
| --- | --- | --- |
| `site.title` | `site/.vitepress/config.mts` | `AI-Explorer` |
| `site.description` | `site/.vitepress/config.mts` | `看懂动作游戏AI，亲手写一个：优秀动作游戏Boss AI原生拆解与轻量状态机语言HFSM.TS` |
| `nav.games.label` | `site/.vitepress/theme/AppNavBar.vue` | `AI范例` |
| `nav.games.mhr.zh` | `site/.vitepress/theme/navGames.ts` | `怪物猎人：崛起`（副标：`嵌套思考表 FSM`） |
| `nav.games.mhr.links[0]` | `site/.vitepress/theme/navGames.ts` | `AI 架构与深度拆解` / `滚动叙事拆解原初爵银龙思考栈、实机短战报与Mod下载` |
| `nav.games.mhr.links[1]` | `site/.vitepress/theme/navGames.ts` | `拆包 AI 配置浏览` / `全86怪流图原地展开 · 招式/距离/参数与RSZ源码` |
| `nav.games.mhr.links[2]` | `site/.vitepress/theme/navGames.ts` | `网站战报调试` / `AI主角时间轴 + 2D距离环佐证` |
| `nav.games.sekiro.zh` | `site/.vitepress/theme/navGames.ts` | `只狼：影逝二度`（副标：`Lua Goal栈 · 概率选招与中断`） |
| `nav.games.sekiro.links[0]` | `site/.vitepress/theme/navGames.ts` | `AI 架构与深度拆解` / `滚动叙事拆解苇名弦一郎40秒实机战报与录屏、剑戟拼刀/连防弹反与Mod下载` |
| `nav.games.sekiro.links[1]` | `site/.vitepress/theme/navGames.ts` | `拆包 AI 配置浏览` / `全131组Lua控制流画布 · 同画布原地展开、源码联动与2D扇区` |
| `nav.games.sekiro.links[2]` | `site/.vitepress/theme/navGames.ts` | `网站战报调试` / `1.6.0.0实机苇名弦一郎战报 · 23次实录招式 + Lua流图高亮与权重覆写对照` |
| `nav.games.lite` | `site/.vitepress/theme/navGames.ts` | 9款中文名 + 纯AI方案副标（固定2列行优先顺序）：`影之刃零`、`鬼武者：剑之道`、`空洞骑士`、`忍者龙剑传4`、`空洞骑士：丝之歌`、`仁王3 Demo`、`哈迪斯`、`控制：共振`、`绝区零` |
| `nav.hfsm.label` | `site/.vitepress/theme/AppNavBar.vue` | `动手试试` |
| `nav.hfsm.quick[0]` | `site/.vitepress/theme/nav/navData.ts` | `HelloWorld` / `从5行发呆起步，3步跑通状态与打断` |
| `nav.hfsm.quick[1]` | `site/.vitepress/theme/nav/navData.ts` | `进阶教程` / `逐点吃透L1–L2语法，拼出哨兵与雄火龙` |
| `nav.hfsm.quick[2]` | `site/.vitepress/theme/nav/navData.ts` | `在线IDE` / `编辑器与代码并列编辑、实时流程图与断点调试` |
| `nav.hfsm.deep[0]` | `site/.vitepress/theme/nav/navData.ts` | `语法手册` / `L0–L2速查表、核心公理与5阶段执行时序` |
| `nav.hfsm.deep[1]` | `site/.vitepress/theme/nav/navData.ts` | `API与运行参考` / `角色接口、原语签名、静态图与运行器API` |
| `nav.hfsm.deep[2]` | `site/.vitepress/theme/nav/navData.ts` | `UE5实战（占位）` / `远期引擎落地的轻方案思路` |
| `nav.project.label` | `site/.vitepress/theme/AppNavBar.vue` | `项目与维护` |
| `nav.project.links` | `site/.vitepress/theme/nav/navData.ts` | `计划表` / `网站约束` / `AI范例约束` / `节点图规范` / `HFSM约束` |
| `footer.copyright` | `site/.vitepress/theme/SiteFooter.vue` | `© 2017-2026 设计者笔记 · 原创文稿、图表与HFSM.TS代码保留权利` |
| `footer.poweredBy` | `site/.vitepress/theme/SiteFooter.vue` | `作者：jskyzero · 喜欢本项目？点个 Follow 吧！`（`点个 Follow`链接至`https://github.com/jskyzero`） |
| `footer.disclaimer` | `site/.vitepress/theme/SiteFooter.vue` | `非商业教学与研究声明：本站为独立动作游戏AI架构研究与HFSM.TS教学实践项目，非商业运营，与所涉游戏开发商及发行商无任何官方关联或背书。站内引用的商业游戏名称、商标、实机定帧及精选教学配置样本均归各自权利人所有，仅在评论与教学研究最小必要范围内使用；权利人如有异议请通过邮箱jskyzero@outlook.com联系，核实后将第一时间移除对应内容。` |

### 5.2 首页（`/` · `site/.vitepress/theme/homeCopy.ts`）

| 字段键 | 当前文案 |
| --- | --- |
| `home.meta.title` / `description` | `AI-Explorer` / `看懂动作游戏AI，亲手写一个：优秀动作游戏Boss AI原生拆解与轻量状态机语言HFSM.TS` |
| `home.p1.title` | `轻松看懂战斗AI，然后自己写一个。` |
| `home.p1.subtitle` | `用原生视角看透动作游戏 Boss AI 的真实结构，再把思路写成轻量、可视化、可随时试跑的 HFSM.TS。` |
| `home.p1.ctaPrimary` / `ctaSecondary` | `探索 AI范例 →` / `从 HelloWorld 开始` |
| `home.p1.scene.gameBadge` | `怪物猎人：崛起 · 原初形态爵银龙实机` |
| `home.p1.scene.bossLabel` / `hunterLabel` | `原初形态爵银龙` / `猎人` |
| `home.p1.scene.honestFootnote` | `画面与右侧思考栈均取自同一场 MHR 原初形态爵银龙（em132_05）实机录屏与 Mod 同步战报（t=54.52s–59.52s）` |
| `home.p1.scene.linkText` | `浏览原初形态爵银龙 1100 张原生表 →` |
| `home.p1.panel.stackTitle` / `logTitle` | `层级调度栈 · _PlayStateInfo` / `最近转移 · trace/0` |
| `home.p1.panel.stageLabels` | `变化前` / `变化中` / `变化后` |
| `home.p1.beats` | `01 发呆巡视` / `02 跳变·中断`（Hook抢占→`#5 Garage后`）/ `03 跳变·怒吼`（`L3 #5 Garage后 → #4 Ikaku`） |
| `home.p2.eyebrow` / `heading` | `02 · 核心能力` / `完整展示AI逻辑、整体方案、支持调试` |
| `home.p2.sub` | `从无损拆包浏览、局内只读透明HUD录战报，到战报溯源调试与亲手写AI，完整闭环看得见。` |
| `home.p2.cards[0]` | `完整展示AI逻辑` / `原生思考图 · 同画布展开` / `打开拆包AI浏览 →` |
| `home.p2.cards[1]` | `整体方案` / `局内只读Mod · 实机录战报` / `查看深度拆解与Mod →` |
| `home.p2.cards[2]` | `支持调试` / `双轨流图 · 四类结束溯源` / `打开战报调试台 →` |
| `home.p2.footPrimary` / `footSecondary` | `浏览 MHR 拆包流图 →` / `进入战报调试台` |
| `home.p23.crestKicker` | `02 整体方案 → 亲手编写调试` |
| `home.p23.crestTitle` / `crestSub` | `展开 HFSM.TS 实时交互舞台` / `12行状态机代码 · 实时状态图与倒计时 · 交互试跑` |
| `home.p3.eyebrow` / `heading` | `03 · HFSM.TS · 轻量 · 纯文本AI友好 · 可视化 · 能落地` / `看了范例？亲自动手试试！` |
| `home.p3.sub` | `12行状态机代码配实时状态图与运行倒计时——微调参数、拖动距离或点受击立刻试跑，进全屏IDE体验可视化编辑器与断点调试。` |
| `home.p3.footPrimary` / `Secondary` / `Ghost` | `从 HelloWorld 起步 →` / `打开全屏在线IDE` / `查看语法手册 →` |
| `home.chapterRail` | `MHR实机定格` / `三大核心亮点` / `亲自动手试试` |

### 5.3 AI范例、动手试试与项目与维护各页标题

| 路由 | 对应文件 | 标题 |
| --- | --- | --- |
| `/games/` | `site/games/index.md` | `AI范例` |
| `/games/mhr/` · `browser` · `debug` | `site/games/mhr/{index,browser,debug}.md` | `怪物猎人：崛起（MHR）AI架构与原初爵银龙深度拆解` / `MHR AI拆包浏览` / `MHR 战报调试` |
| `/games/sekiro/` · `browser` · `debug` | `site/games/sekiro/{index,browser,debug}.md` | `只狼：影逝二度（Sekiro）AI架构与苇名弦一郎深度拆解` / `只狼 AI拆包浏览` / `只狼 战报调试` |
| `/games/<lite>/` · `browser` | `site/games/<slug>/{index,browser}.md` | 精简档统一「`<中文游戏名>（<英文原名>）AI架构分析`」与「`<中文游戏名> AI拆包浏览`」 |
| `/hfsm/` · `tutorial` · `playground` | `site/hfsm/*.md` | `HelloWorld：从5行发呆跑通你的第一个AI` / `HFSM.TS进阶教程` / `HFSM.TS 在线IDE` |
| `/hfsm/spec` · `api` · `ue5` | `site/hfsm/{spec,api,ue5}.md` | `HFSM.TS语法手册` / `API与运行参考` / `UE5实战（占位）` |
| `/plan` | `site/plan.md` | `计划表` |
| `/specs/{site,games,graph,hfsm}` | `site/specs/*.md` | `网站交互与视觉约束` / `AI范例约束` / `节点图规范与通用引擎` / `HFSM.TS实现规则` |
