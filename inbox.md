# 待整理收集区（inbox）

新收集的 UI 提示词先放这里，注明来源和日期；整理（去重、定分类、补中文说明）后移入 prompts.json，并从这里删掉。

<!-- 格式：
## YYYY-MM-DD · 来源（一句话）
- 原文/链接：
- 初步分类：
- 备注：
-->

## 2026-11-17 · 抖音 @费纸张《5个小细节让AI设计的界面看着更舒服》
- 原文/链接：https://v.douyin.com/rL3vWzup154/（短链实际作品 id 7699104647889423667（用户消息里的直链 7695264996816620863 是另一个作品：SpicyTater《用大白话向AI描述后台菜单交互Skill》，与本条无关））
- 状态：2026-11-17 已核对（未登录、关闭弹窗后观看）：费纸张《AI设计技巧分享》第3集，2026-10-21 发布，42 秒。5 个细节已核实：①等宽数字 tabular-nums ②同心圆角 外层=内层+内边距 ③错开入场（片尾汇总间隔100ms）④平衡标题换行 text-wrap: balance ⑤阴影代替边框（多层柔和 box-shadow）。完整旁白未转录成功，要点以画面文字/字幕片段/文案为准；第5条阴影完整代码值未在画面中完全显示。
- 已处理：先原创收集「细节优化」类 10 条；核对后已补入原作版 5 条（合集1 + 等宽数字/同心圆角/错开入场/平衡换行 4 条单项，阴影代替边框与已有 detail-shadow-border 同主题、合集条目内含原作版表述）。本条目留档，不再待办。

## 2026-11-17 · 公开渠道收集（Questera / Superdesign / TemplatesCenter）
- 原文/链接：https://www.questera.ai/blogs/ai-prompts-beautiful-ui-designs（Bento 网格、瑞士极简模板，已打开核对）；https://superdesign.dev/blog/ui-design-prompts（定价页、设置页主从布局模板，已打开核对）；https://www.templatescenter.com/blogs/liquid-glass-ui-prompts-20-templates-that-work（液态玻璃五要素配方，已打开核对）
- 状态：2026-11-17 已核对上述三页正文，按统一格式改写整理，非逐字摘录；与现有 33 条去重（避开已有粗野主义、杂志编辑风、Linear 后台等同场景同风格条目）。
- 已处理：新增 5 条 — 其中 landing-bento-grid、saas-settings-master-detail 已移入 prompts.json；其余 3 条（landing-swiss-minimal、landing-pricing-saas、detail-liquid-glass）于 2026-11-20 本轮验证通过后移入 prompts.json 与对应分类 md。本条目留档，不再待办。

## 待验证区（2026-11-17 起执行新规：验证通过才进正式库）

以下条目已收集整理但尚未生成验证，暂存于此；逐条生成验证通过后才移入 prompts.json 并提交。

### 空间收集轮次新增（2026-11-17，同样待验证）

## 2026-11-17 晚 · 费纸张主页系统收集（用户登录抖音后逐条核对）

来源：费纸张抖音主页（抖音号 67394924732），作品 20 条，其中 17 条与 AI 设计/UI 相关，已逐条打开核对；3 条无关（Agent 省钱指南、实测 DeepSeek Flash 做视频、《看不见的城市》）只记标题跳过。用户已关注费纸张并授权持续收集其视频内容。

### 核心条目原文：第6集《四条规则去掉设计里的 AI 味儿》（2026-11-03，作品 7703624707744091446）

片尾提示词框（## 视觉规则）原文：配色：中性色为主，用明暗对比突出主要操作。强调色可选，最多一种。禁用渐变、发光和彩色阴影。／间距：仅用 4 8 12 16 24 32 px。组内间距小于组间间距。／圆角：仅用 6 10 16 px。嵌套圆角：外圆角 = 内圆角 + 内边距。／对齐：同一列元素共用左边缘。另第四条字幕：删掉表情符号、感叹号和装饰徽章。（评论区 WINDQIIIII 的「统一线性图标」是评论者补充，非视频原文，未计入。）

### 第3集《5个小细节》复核补充参数（作品 7699104647889423667）

等宽数字 font-variant-numeric: tabular-nums；同心圆角示例：外层 36 = 内层 20 + 内边距 16，border-radius: calc(20px + 16px)；错开入场时间轴 0 / 400ms / 800ms / 1.2s；平衡换行 h1 { text-wrap: balance; }；阴影代边框 box-shadow: 0 0 1px rgb(0 0 0 / .06), 0 1px 2px -1px rgb(0 0 0 / .06), 0 2px 4px rgb(0 0 0 / .04)。待验证区对应单条验证时按此参数核对。

### 只记录不立条目的两条

- 热成像文字特效（7694648035741044002）：44 行 SVG 滤镜代码画面字号过小未逐行抄录（节点含 feGaussianBlur/feColorMatrix/feBlend 等），无法忠实还原，不立条目。

- 一分钟入门字体设计（7694513054695869723）：字体分类知识（衬线/无衬线/几何/人文等），非生成提示词，只作知识记录，不立条目。

- 文字随音乐变色动效（7699531773557869865）：属产品发布视频文字动画，非 UI 提示词，不立条目。

### 本批新增待验证条目（13 条）

## 2026-11-17 夜 · SpicyTater 主页系统收集（用户指示关注并收集）

作者：SpicyTater（抖音号 xinxinyaokuaileo，湖南，独立开发者），作品 62 条，设计相关 38 条；已关注（粉丝 6056→6057）。其第22集《后台菜单交互》即 2026-11-17 用户最早分享的那条链接（7695264996816620863）。

**重要局限**：本次浏览器里视频无法播放（播放器一直 00:00 加载），要点来自页面文案 + 抖音「章节要点」AI 摘要，**不是视频逐字原文**；条目已在 source 里如实标注「章节摘录」。8 条无章节要点且文案为模板/错贴，未能提取：Vibe 第33集（查数据）、第27集粒子交互、第23集高级布局、第19集编辑工具、第18集任务反馈、第17集标题动效、第8集图表动画、第4集展开面板——只在来源档案中记录，暂不立条目，待能播放时补。另有 12 条已摘录但本批未立条目（图片材质、电影感、触感、5种导航、命令面板、脱模板方法论、官网滚动、加载7种、弹窗7种、术语库、设置页以外的 Vibe 集数等），要点已在本节档案中保留，可后续提升为条目。作者称其 Skills 已开源在 GitHub 仓库 `spt-ui-interaction-skills`（文案说法，本次未核到确切网址），若后续取得仓库原文，可据原文升级这些条目。

### 本批新增待验证条目（20 条）

#### SpicyTater：下拉组件 8 种选型 (`spt-dropdown-8`)

```json
{
  "id": "spt-dropdown-8",
  "title": "SpicyTater：下拉组件 8 种选型",
  "category": "细节优化",
  "styles": [
    "下拉",
    "组件选型",
    "章节摘录"
  ],
  "scenario": "做下拉选择，不知道用哪种下拉形态时",
  "prompt": "Pick the dropdown form by the job: plain Dropdown for choosing one from a few fixed options; grouped dropdown (bus/group headers) when options are many; Typeahead searchable dropdown filtering as you type; Split action button — main area runs the primary action, the drop zone offers related actions; Date range picker via calendar for start/end; Cascade select for parent-child options, choosing a level expands the next; Tag Picker for multi-select, keeping chosen tags visible; Mega Menu for content-rich sites with many sections in multiple columns. State the option count, grouping, search and action model when asking an AI to build one.",
  "prompt_zh": "SpicyTater 第7集（1057赞/1239收藏）：Dropdown/分组下拉/Typeahead/拆分按钮/日期范围/级连/Tag Picker/Mega Menu 8 种下拉，按数量、分组、搜索、操作选型。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7680742171204439296",
  "verify_note": "2026-11-24 尝试验证：浏览器实测来源视频可正常播放，内容与提示词要点逐条一致，但抖音网页未提供下载途径、无法取得视频文件或直接播放地址（Argus 签名拦截），无法截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：浮层 6 种选型与 3 个坑 (`spt-overlay-six`)

```json
{
  "id": "spt-overlay-six",
  "title": "SpicyTater：浮层 6 种选型与 3 个坑",
  "category": "细节优化",
  "styles": [
    "浮层",
    "弹窗选型",
    "章节摘录"
  ],
  "scenario": "纠结用弹窗、抽屉还是新页面时",
  "prompt": "Choose overlay components by weight: Tooltip — quietest, small text on hover, gone on leave; Toast — fleeting, for operation results; Alert — persistent, for important notices; Modal — for important decisions; plus Popconfirm for inline confirmation and Drawer for side content. Avoid three traps: don't close modals on backdrop click when there's unsaved input (add draft autosave instead); don't demand confirmation for deletable-and-undoable actions; write the action's result directly on the button. Long forms don't belong squeezed inside a small modal — use a drawer or a full page.",
  "prompt_zh": "SpicyTater 第28集（848赞/843收藏）：Tooltip/Toast/Alert/Modal/Popconfirm/Drawer 选型 + 三坑（蒙层误关配草稿保存、可撤销别弹窗确认、按钮直写结果）。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7699199951179418907",
  "verify_note": "2026-11-24 尝试验证：浏览器实测来源视频可正常播放，内容与提示词要点逐条一致，但抖音网页未提供下载途径、无法取得视频文件或直接播放地址（Argus 签名拦截），无法截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：交互质感 8 指令 (`spt-app-texture-8`)

```json
{
  "id": "spt-app-texture-8",
  "title": "SpicyTater：交互质感 8 指令",
  "category": "细节优化",
  "styles": [
    "动效",
    "质感",
    "章节摘录"
  ],
  "scenario": "想要 App 交互有物理质感、遵循统一运动规则时（动效类）",
  "prompt": "Give interface motion one consistent physics: magnetic snap — resistance while approaching a target, acceleration inside the snap range, elastic settle at the end; liquid deformation — dragged cards stretch at edges and recover with a rebound on release; 3D parallax — foreground moves most, midground less, background slightly; center focus — items near screen center scale up, leaving items shrink or fade in weight; liquid tab — the selected background stretches horizontally, contracts past the midpoint, then a slight rebound; image expansion — from thumbnail to fullscreen with continuous direction and position; gesture-driven transitions whose progress follows the finger and completes past a threshold; collision push — elements have different motion weights, pushing and rebounding on contact.",
  "prompt_zh": "SpicyTater 第10集（511赞）：磁吸/液态形变/3D视差/中心聚焦/液态tab/图片展开/手势转场/碰撞推挤 8 种质感指令，核心是全场遵循同一套运动规则。动效类，验证需 GIF。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7682010730085862696",
  "verify_note": "2026-11-24 尝试验证：浏览器实测来源视频可正常播放，内容与提示词要点逐条一致，但抖音网页未提供下载途径、无法取得视频文件或直接播放地址（Argus 签名拦截），无法截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：App 高级交互 7 指令 (`spt-app-gestures-7`)

```json
{
  "id": "spt-app-gestures-7",
  "title": "SpicyTater：App 高级交互 7 指令",
  "category": "细节优化",
  "styles": [
    "手势",
    "App交互",
    "章节摘录"
  ],
  "scenario": "做移动端手势交互、总觉得不跟手时",
  "prompt": "Implement these mobile gesture rules: edge-swipe back — drag from the screen edge pulls the previous page with the finger, release decides by distance, velocity and direction; press-and-slide-off cancel — pressing sinks the button, sliding out weakens the press state, releasing outside cancels the tap; partial text transition — when filters change, only the changed text transitions, unchanged text stays put; gesture direction lock — decide the direction at gesture start and never flip mid-gesture; interruptible animation takeover — a gesture can seize a running animation and continue from the element's current position; landing preview — while dragging a card horizontally, preview its predicted landing spot and land exactly there; boundary damping — pulling past the top keeps moving with increasing resistance, then springs back on release.",
  "prompt_zh": "SpicyTater 第11集（1225赞）：跟手返回/滑出取消/文字局部过渡/方向锁定/动画中途接管/落点预览/边界阻尼 7 条高级交互指令。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7682681851068026152",
  "verify_note": "2026-11-24 尝试验证：浏览器实测来源视频可正常播放，内容与提示词要点逐条一致，但抖音网页未提供下载途径、无法取得视频文件或直接播放地址（Argus 签名拦截），无法截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：展开动画 6 种 (`spt-expand-animations`)

```json
{
  "id": "spt-expand-animations",
  "title": "SpicyTater：展开动画 6 种",
  "category": "细节优化",
  "styles": [
    "动效",
    "展开",
    "章节摘录"
  ],
  "scenario": "小组件需要展开成大内容时（动效类）",
  "prompt": "Use these expansion patterns: dot-to-capsule — a circle expands into a capsule carrying a status or short message; capsule-to-card — a compact capsule expands into a full info card with more content and actions; compact-to-panel — the same feature appears compact first and expands into a full control panel when needed; radius morph — changing corner radius morphs one form smoothly into another; size morph — animate width and height so a small widget becomes a larger module; content reflow — after expanding, inner content rearranges, and collapsing retraces the same path back to the small entry. Always specify start state, end state, which properties change, and how it collapses back.",
  "prompt_zh": "SpicyTater 第6集（308赞）：圆点变胶囊/胶囊变信息卡/紧凑态展开/圆角形态过渡/尺寸变形/内容重排，描述时讲清起止状态、变化属性、收回方式。动效类，验证需 GIF。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7680037853694381327",
  "verify_note": "2026-11-26 复核：仍留待验证——与 2026-11-24 同批 4 条同一阻塞（抖音网页可播放、内容一致，但无下载途径、无法取得视频文件或直接播放地址，无法截取 GIF/关键帧）；本轮未重复尝试下载，待用户从手机抖音 App 保存视频文件后补验；不许用生成图冒充。"
}
```

#### SpicyTater：像产品不像作业的六步 (`spt-product-not-homework`)

```json
{
  "id": "spt-product-not-homework",
  "title": "SpicyTater：像产品不像作业的六步",
  "category": "细节优化",
  "styles": [
    "方法论",
    "产品级",
    "章节摘录"
  ],
  "scenario": "AI 做的页面总像模板作业、想做到产品级时",
  "prompt": "Take an AI-built page from homework to product in six steps: 1) design system first — unify fonts, colors, radii, spacing and component styles; 2) page structure — clarify navigation, content hierarchy and layouts across screen sizes; 3) interaction flows — define what happens on every click plus empty, loading, success and failure states; 4) concept image to confirm direction and visual focus; 5) real functionality — buttons, forms and data flows actually work; 6) detail pass — assets, responsive layout and interaction feedback.",
  "prompt_zh": "SpicyTater 第14集（271赞，12分钟）：先定规范→搭结构→补交互流程（含空/加载/成功/失败态）→概念图定方向→落地真实功能→打磨细节。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7687151464640220456",
  "verify_note": "2026-11-26 复核：仍留待验证——与 2026-11-24 同批 4 条同一阻塞（抖音网页可播放、内容一致，但无下载途径、无法取得视频文件或直接播放地址，无法截取 GIF/关键帧）；本轮未重复尝试下载，待用户从手机抖音 App 保存视频文件后补验；不许用生成图冒充。"
}
```

#### SpicyTater：导航组件 7 种选型 (`spt-nav-7`)

```json
{
  "id": "spt-nav-7",
  "title": "SpicyTater：导航组件 7 种选型",
  "category": "细节优化",
  "styles": [
    "导航",
    "组件选型",
    "章节摘录"
  ],
  "scenario": "给页面选导航组件时",
  "prompt": "Choose navigation components precisely: Tabs for switching parallel content within one page; Segmented Control for fast switching between 2-3 views (fewer options, tighter layout); Breadcrumb for deep hierarchies, showing current position and quick return; Pagination for browsing large content by page; Stepper for process progress, showing done and remaining steps; Sidebar for feature-rich backends/desktops, fixed main entries with the current page highlighted; Bottom Navigation for mobile, 3-5 frequent entries fixed at the bottom. When asking an AI, name the component, its placement, what it switches and what gets highlighted.",
  "prompt_zh": "SpicyTater 第3集（227赞）：Tabs/Segment Control/Breadcrumb/Pagination/Stepper/Sidebar/Bottom Navigation 7 种导航的适用与描述要点。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7678886080376098086",
  "verify_note": "2026-11-26 复核：仍留待验证——与 2026-11-24 同批 4 条同一阻塞（抖音网页可播放、内容一致，但无下载途径、无法取得视频文件或直接播放地址，无法截取 GIF/关键帧）；本轮未重复尝试下载，待用户从手机抖音 App 保存视频文件后补验；不许用生成图冒充。"
}
```

#### SpicyTater：拖拽动效 6 种 (`spt-drag-6`)

```json
{
  "id": "spt-drag-6",
  "title": "SpicyTater：拖拽动效 6 种",
  "category": "细节优化",
  "styles": [
    "拖拽",
    "动效",
    "章节摘录"
  ],
  "scenario": "界面需要拖拽类交互时",
  "prompt": "Implement the right drag pattern for the job: drag-and-drop — drag an object to a target zone, release to place or move; drag-to-sort — drag a list item while others auto-shift, save the new order on release; slider drag — drag a thumb to adjust a value, progress or option; drag-to-resize — drag an edge or corner to change width/height; drag-to-select — drag on empty space to draw a selection box over multiple objects; drag-to-upload — drag files into a marked zone with clear feedback. Each needs its drag direction, draggable area, target and release feedback spelled out.",
  "prompt_zh": "SpicyTater 第5集（192赞）：拖放/拖拽排序/滑块拖动/拖拽调整大小/拖拽框选/拖拽上传 6 种，描述须含方向、区域、目标与松手反馈。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7679648378807979305",
  "verify_note": "2026-11-26 复核：仍留待验证——与 2026-11-24 同批 4 条同一阻塞（抖音网页可播放、内容一致，但无下载途径、无法取得视频文件或直接播放地址，无法截取 GIF/关键帧）；本轮未重复尝试下载，待用户从手机抖音 App 保存视频文件后补验；不许用生成图冒充。"
}
```

#### SpicyTater：空间卡片编排 6 种 (`spt-card-arrangements`)

```json
{
  "id": "spt-card-arrangements",
  "title": "SpicyTater：空间卡片编排 6 种",
  "category": "细节优化",
  "styles": [
    "卡片编排",
    "展示",
    "章节摘录"
  ],
  "scenario": "作品集/相册想要非常规的卡片展示方式时",
  "prompt": "Arrange showcase cards spatially: fan spread — cards fan around a pivot like playing cards, clicking one lifts it (covers, collections); depth stack — cards offset along depth for browsing one by one; cylinder ring — cards wrap a cylinder, drag to rotate (portfolios, albums, projects); sphere layout — cards distributed on a sphere for exploring photos/inspiration; spiral layout — cards along a spiral path (project stages, timelines); wave matrix — a tidy grid where neighbours offset in rhythm (photo walls, overviews). When asking an AI, specify the arrangement, the browsing method, how selection is shown and where cards return on close.",
  "prompt_zh": "SpicyTater 第15集（171赞）：扇形展开/纵深叠排/圆柱环绕/球面排布/螺旋排布/波浪矩阵 6 种空间卡片编排及适用场景。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7687510825015315712",
  "verify_note": "2026-11-27 尝试验证：浏览器实测来源视频可正常播放（第15集 03:26），扇形展开/纵深叠排/圆柱环绕/球面排布/螺旋排布/波浪矩阵 6 种与提示词逐条一致；但抖音网页未提供下载途径（播放器无下载按钮、分享按钮点不开面板、右键被拦截、DOM 无 <video> 元素、页面无视频直链），无法取得视频文件截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：点击区域与反馈五查 (`spt-tap-feedback`)

```json
{
  "id": "spt-tap-feedback",
  "title": "SpicyTater：点击区域与反馈五查",
  "category": "细节优化",
  "styles": [
    "点击热区",
    "反馈",
    "章节摘录"
  ],
  "scenario": "界面精致但点不动、点不准时",
  "prompt": "Audit tap usability: hit area — icons may be small but buttons must not shrink with them; size touch targets in CSS pixels adjusted per platform; hot-zone conflicts — fix overlaps by adjusting spacing and layout; distinguish tap from drag so gestures never misfire; feedback must be explicit — pressed state change, submitting state, and failure notice. When briefing an AI, always check: hit areas, hot-zone conflicts, links, tap-vs-drag distinction, and feedback states.",
  "prompt_zh": "SpicyTater 第32集：点击范围（图标小按钮不能小）/热区冲突/区分点击与拖动/点击反馈明确（按下变化、提交状态、失败提示）五查。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7705257186435403058",
  "verify_note": "2026-11-27 尝试验证：浏览器实测来源视频可正常播放（第32集 01:52），点击范围/热区冲突/点击与拖动区分/点击反馈（按下变化、提交状态、失败提示）与提示词一致；“五查”第 5 项“链接”只在总结章（01:27）出现，未单独成章，提示词所列五查与总结章一致，无实质出入；但抖音网页未提供下载途径（同批 4 条页面结构相同，无下载按钮、无视频直链），无法取得视频文件截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：卡片/列表/表格按任务选型 (`spt-layout-by-task`)

```json
{
  "id": "spt-layout-by-task",
  "title": "SpicyTater：卡片/列表/表格按任务选型",
  "category": "细节优化",
  "styles": [
    "布局选型",
    "数据展示",
    "章节摘录"
  ],
  "scenario": "挑图片、找文件、比数据不知道用卡片还是列表时",
  "prompt": "Match data layout to the task: cards for browsing visual items (photos, furniture) — big image first, name in one line; lists for finding a known file — small thumbnail aside, full name expanded; tables for comparing data — show name, dimensions, format with the same data aligned in columns. When switching layouts, preserve the search conditions and selection state so the user never has to redo their work.",
  "prompt_zh": "SpicyTater 第29集：卡片适合展示、列表适合查找、表格适合比数据；切换布局保留搜索条件与勾选状态。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7699718828174937379",
  "verify_note": "2026-11-27 尝试验证：浏览器实测来源视频可正常播放（第29集 01:21），卡片适合展示/列表适合查找/表格适合比数据（以“挑出宽度最大的图，用表格展示名称、尺寸、格式，同种数据上下对齐”为例）/切换布局保留搜索条件与勾选状态，与提示词逐条一致；但抖音网页未提供下载途径（同批 4 条页面结构相同，无下载按钮、无视频直链），无法取得视频文件截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：选择器与菜单别混用 (`spt-picker-menu`)

```json
{
  "id": "spt-picker-menu",
  "title": "SpicyTater：选择器与菜单别混用",
  "category": "细节优化",
  "styles": [
    "下拉",
    "选型",
    "章节摘录"
  ],
  "scenario": "跟 AI 说做个下拉框总不好用时",
  "prompt": "Distinguish pickers from menus: a picker selects a value, a menu issues an action. Few options can be shown directly; when they don't fit, use a picker; two options are not automatically a toggle switch. Many options need grouping and a scrollable list that never overflows the screen. Familiar values can be typed directly; when space is tight, flip the opening direction. When briefing an AI, state: what is being chosen, what happens after choosing, and where the result stays. A music app's 'pick a song and keep browsing' is not the same as 'choose an action and dismiss'.",
  "prompt_zh": "SpicyTater 第31集：选择器用于选择、菜单用于操作；选项少直展、多则分组滚动；明确选什么、选完做什么、结果留在哪。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7701961806482279715",
  "verify_note": "2026-11-27 尝试验证：浏览器实测来源视频可正常播放（第31集 01:04），选择器用于选择/菜单用于操作、选项少直展、选项多分组滚动、与 AI 沟通要点（选什么、选完做什么、结果留在哪）与提示词逐条一致；视频另有一节“输入框的使用”（00:42，熟悉信息可直接输入），提示词未列出，不冲突；但抖音网页未提供下载途径（同批 4 条页面结构相同，无下载按钮、无视频直链），无法取得视频文件截取 GIF/关键帧，故留待验证；不许用生成图冒充。"
}
```

#### SpicyTater：底部浮层 5 种区分 (`spt-bottom-layers`)

```json
{
  "id": "spt-bottom-layers",
  "title": "SpicyTater：底部浮层 5 种区分",
  "category": "移动端App",
  "styles": [
    "底部浮层",
    "组件选型",
    "章节摘录"
  ],
  "scenario": "移动端底部弹出的东西分不清该用哪种时",
  "prompt": "Tell bottom layers apart: Action Sheet — bottom action panel, dismisses right after choosing; Bottom Sheet — expandable sheet that stays where released, its inner content can scroll (e.g. keep browsing songs); Snack Bar — bottom notice whose height follows content and screen, never full-screen by default; Tour — guided walkthrough that skips steps the user already knows; Lightbox — image viewer for detail, without leaving the page; plus inline validation — show the error where it happened.",
  "prompt_zh": "SpicyTater 第30集：Action Sheet/Bottom Sheet/Snack Bar/Tour/Lightbox 五种底部浮层的区别与行内验错。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7701274323436227880",
  "verify_note": "2026-11-28 备注：与 2026-11-24/11-27 各批同一阻塞（抖音网页无下载途径，无法取得视频文件截取 GIF/关键帧），本轮未重复尝试下载，留待验证；待用户从手机抖音 App 保存视频文件后补验，不许用生成图冒充。"
}
```

#### SpicyTater：多语言按钮防挤爆 (`spt-i18n-overflow`)

```json
{
  "id": "spt-i18n-overflow",
  "title": "SpicyTater：多语言按钮防挤爆",
  "category": "细节优化",
  "styles": [
    "国际化",
    "响应式",
    "文案摘录"
  ],
  "scenario": "界面切换语言后按钮被长译文挤爆时",
  "prompt": "Design buttons for long translations: never shrink the font to force-fit long text; let buttons grow with content, allow the action bar to wrap, or switch to full-width taller buttons; then verify with real translations, narrow windows and larger font sizes, checking for clipping, collisions and horizontal overflow.",
  "prompt_zh": "SpicyTater 第35集：长译文别缩字硬塞；让按钮增长、操作栏换行或全宽增高；用真实译文+窄窗口+大字号查裁切/碰撞/横向溢出。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7707974421738278187",
  "verify_note": "2026-11-28 备注：与 2026-11-24/11-27 各批同一阻塞（抖音网页无下载途径，无法取得视频文件截取 GIF/关键帧），本轮未重复尝试下载，留待验证；待用户从手机抖音 App 保存视频文件后补验，不许用生成图冒充。"
}
```

#### SpicyTater：圆角看整体轮廓 (`spt-radius-contour`)

```json
{
  "id": "spt-radius-contour",
  "title": "SpicyTater：圆角看整体轮廓",
  "category": "细节优化",
  "styles": [
    "圆角",
    "轮廓",
    "文案摘录"
  ],
  "scenario": "圆角越调越大还是不像设计稿时",
  "prompt": "Fix corner radius as a whole contour, not a number: stop only increasing the radius; lock the element's size and layout first, then compare the corner transition curve; make image clipping, strokes and shadows all follow the same contour; finally re-check at normal size and in narrow cards for show-through gaps and squeezed text.",
  "prompt_zh": "SpicyTater 第34集：别只改半径；锁尺寸布局、比转弯过渡、让裁切/描边/阴影沿用同一轮廓、回正常与窄卡片查露底挤字。与已验证的同心圆角互补。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7707970051038645546",
  "verify_note": "2026-11-28 备注：与 2026-11-24/11-27 各批同一阻塞（抖音网页无下载途径，无法取得视频文件截取 GIF/关键帧），本轮未重复尝试下载，留待验证；待用户从手机抖音 App 保存视频文件后补验，不许用生成图冒充。"
}
```

#### SpicyTater：聊天页滚动位置锚定 (`spt-chat-scroll-anchor`)

```json
{
  "id": "spt-chat-scroll-anchor",
  "title": "SpicyTater：聊天页滚动位置锚定",
  "category": "AI产品",
  "styles": [
    "聊天界面",
    "滚动",
    "文案摘录"
  ],
  "scenario": "聊天页新消息一来就把用户拽走时",
  "prompt": "Anchor chat scrolling to the reader: new messages may keep streaming in, but never decide for the user where they are reading; when the user scrolls up, pause auto-follow; resume following when they return to the bottom; when loading history above, keep the currently read message exactly in place.",
  "prompt_zh": "SpicyTater 第36集（2026-11-17 当天新作）：上翻暂停跟随、回到底部恢复、加载历史保住当前消息位置。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7707976118627798312",
  "verify_note": "2026-11-28 备注：与 2026-11-24/11-27 各批同一阻塞（抖音网页无下载途径，无法取得视频文件截取 GIF/关键帧），本轮未重复尝试下载，留待验证；待用户从手机抖音 App 保存视频文件后补验，不许用生成图冒充。"
}
```

#### SpicyTater：图片交互 7 种 (`spt-image-interactions-7`)

```json
{
  "id": "spt-image-interactions-7",
  "title": "SpicyTater：图片交互 7 种",
  "category": "细节优化",
  "styles": [
    "图片交互",
    "动效",
    "章节摘录"
  ],
  "scenario": "给图片展示加高级交互时（多为动效类）",
  "prompt": "Add advanced image interactions: before-after slider — drag a divider to change the revealed range; mask reveal — pointer or finger movement uncovers the image; pixel transition — pixel blocks cover the frame then dissolve to reveal the next image; ripple distortion — ripples follow the pointer and decay after it stops; sticker peel — the image peels from a corner like a sticker, revealing content beneath; image trail — images spawn along the pointer path and shrink/fade after a pause; glare hover — a highlight follows the pointer across the card.",
  "prompt_zh": "SpicyTater 图片交互篇：前后对比滑块/遮罩揭示/像素转场/水波扭曲/贴纸揭起/图片拖尾/悬停反光 7 种。动效类，验证需 GIF。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7682679805443149108",
  "verify_note": "2026-11-29 复核：仍留待验证——与 2026-11-24/11-27 各批同一阻塞（抖音网页无下载途径，无法取得视频文件截取 GIF/关键帧；本轮未重复尝试下载）；待用户从手机抖音 App 保存视频文件后补验；不许用生成图冒充。"
}
```

#### SpicyTater：无限画布 5 指令 (`spt-infinite-canvas`)

```json
{
  "id": "spt-infinite-canvas",
  "title": "SpicyTater：无限画布 5 指令",
  "category": "细节优化",
  "styles": [
    "无限画布",
    "协作工具",
    "章节摘录"
  ],
  "scenario": "做白板/无限画布类产品时",
  "prompt": "Build infinite-canvas interactions: pan & zoom — zoom around the pointer position, drag empty space to pan, cards keep relative positions; multi-selection & grouping — rubber-band select and group, moving a group keeps internal distances; connector binding — connectors bind to cards and anchor points, paths update while dragging, support reconnect and delete; auto layout — arrange by content type while preserving connectors and groups, with undo; minimap navigation — minimap shows content distribution and the current viewport, click to jump, drag the viewport box.",
  "prompt_zh": "SpicyTater 第13集：缩放中心/框选成组/连线绑定/自动布局/小地图导航 5 条无限画布指令。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-11-17T23:11:51+08:00",
  "source": "SpicyTater 抖音（2026-11-17 收集；视频未能播放，要点据页面文案与抖音章节要点摘录，非逐字原文）",
  "source_video": "https://www.douyin.com/video/7684165291919543586",
  "verify_note": "2026-11-29 复核：仍留待验证——与 2026-11-24/11-27 各批同一阻塞（抖音网页无下载途径，无法取得视频文件截取 GIF/关键帧；本轮未重复尝试下载）；待用户从手机抖音 App 保存视频文件后补验；不许用生成图冒充。"
}
```

## 2026-11-18 · 公开渠道收集（StyleKit / ByteMint / Superdesign / YouTube 车机教程）

来源核对：新拟态提示词见 Vibe Coder《Web Design Guide》1.2 节（搜索结果原文）；孟菲斯/包豪斯风格定义见 StyleKit 151 风格库与 ByteMint UI 提示词库（搜索结果原文），提示词按风格定义原创改写；交易邮件提示词见 Superdesign《UI Design Prompts》(2026) 第 8 节（已打开页面核对原文）；车机提示词据 YouTube《How to Vibe Code a Car Dashboard with Claude》简介中的计划提示词摘要改写。以上 5 条均为库里没有的风格/场景（新拟态、孟菲斯、包豪斯、车机 UI、邮件模板），只进待验证区。

## 2026-11-18 · 公开渠道收集（第二轮：旅行/引导/智能家居/仪表盘可读性/播客）

来源：HitPaw《GPT Image 2 Prompts for UI Design》旅行与智能家居节、Lovable UI prompts（新手引导流程、空/加载状态）、Medium《Dashboard UI Design: 12 Real App Examples》（仪表盘可读性九项检查）、Design Lounge《Slow Archive podcast player》（章节波形播客播放器）、UXCharan《216 AI Prompts for UX/UI Designers》（新手引导文案）。以上均为搜索结果原文核对；提示词按主题原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 29 条 + 待验证区去重：空/加载状态与正式库 detail-states-complete 同主题已跳过，深色渐变落地页与 landing-ai-product（深色科技渐变 variant）同风格已跳过。

## 2026-11-19 · 公开渠道收集（Visualizee.ai 游戏 UI / Carat 简历设计）

来源：Visualizee.ai《Game UI Design with AI: Interface Mockups Fast》（HUD、主菜单、背包三节）、Carat《Resume Design Prompts》（极简双栏、信息图简历两条）。以上均为已打开页面核对原文，提示词为原文摘录；库里此前没有游戏 UI 与简历/文档类条目，已与正式库 37 条 + 待验证区去重，无重复。

## 2026-11-19 · 公开渠道收集（登录页/日历/结账/个人主页）

来源核对：登录页见 Superdesign 登录页提示词库（搜索结果原文：社交登录优先、单密码框、单主按钮、找回链接、具体报错）；日历/日程与个人主页见 Techpresso《30 Claude Prompts That Design UI Screens》对应节（搜索结果原文）；结账见 Techpresso《30 Claude Prompts That Build Checkout Pages》购物车到支付节（搜索结果原文）。以上 4 条均为库里没有的页面类型（登录页、日历、结账、个人主页），只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」。




## 2026-11-19 · 公开渠道收集（第二轮：404/通知中心/搜索筛选/学习仪表盘/博客阅读/活动票务）

来源核对：404 错误页见 Medium《Top 10 Easy Prompts for Professional UI Design with designer-skill》（第 10 条，搜索结果原文）与 Liniqo《404 page and error page design》（AI 生成器提示词与插画尺寸要点，搜索结果原文）；通知中心见 design.dev《Toast Notification Stack》提示词模板（四种类型、自动消失进度条）与 JSBits《Design a Notification Center & Toast System》（Toast + 持久通知中心双面结构，搜索结果原文）；搜索筛选见 21st.dev《Filter Menu》与《Search Results》组件说明（分组筛选、可移除 chips、清空全部、键盘导航，搜索结果原文）；学习仪表盘见 danbyers.ai《Build a Learning Dashboard with AI》（顶部四张数据卡+课程/项目进度+深色主题，搜索结果原文）；博客阅读页见同一 Medium 文第 6 条博客主页提示词与 NotVibesCoded UI 提示词库博客类（单栏阅读视图、吸顶目录，搜索结果原文）；活动票务见 Ticko 票务 App 案例研究（发现→详情→选座→结账→票据流程、分区配色选座）与 Showpass 选座地图指南（按票种分区定价、最佳座位推荐，搜索结果原文）。以上 6 条均为库里没有的页面/功能类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 41 条 + 待验证区 49 条去重：404 与 detail-states-complete（通用空/加载/错误态）不同，是带品牌插画与找回路径的整页；通知中心与 spt-overlay-six（浮层选型）不同，是持久通知列表+Toast 双面系统；学习仪表盘与 saas-dashboard-linear（通用 SaaS 仪表盘）不同，是课程进度/连胜/学习时长场景；博客阅读页与 landing-editorial（杂志风落地页）不同，是长文阅读页而非营销落地页；活动票务与 ecom-checkout-flow（购物车到支付）不同，是选座地图+票种分区流程。



## 2026-11-20 · 公开渠道新收集（5 条）

来源核对：5 条原文均已打开核对，按要点改写（非逐字摘录）；与正式库 45 条 + 待验证区 51 条逐一去重，无重复。added_at 统一记本轮时间 2026-11-20T08:10:00+08:00。






## 2026-11-20 · 公开渠道收集（Achraf Arabi 22 风格库 / Medium 加载态实测 / n8n 工作流画布）

来源核对：黏土拟态、Y2K、像素风三条模板已打开 Achraf Arabi《22 website style prompts》原文核对（2026-11-20），按模板要点改写为库内统一格式，非逐字摘录；骨架屏条目据 Medium《Loading Screen UI for AI Builders and Vibe Coders》eBay 骨架屏示例原文提示词核对改写；工作流画布条目据 n8n 官方文档与 Neuraui Flow 组件文档搜索结果核对节点模型，提示词原创，标注「同类收集，非原作摘录」。以上 5 条均为库里没有的风格/场景（黏土拟态、Y2K、像素风、骨架屏加载、智能体工作流画布），其中 3 条落地页风格按 2026-11-17 定规并入已有 landing-styles 风格组作新 variant，只进待验证区。

### 本批新增待验证条目（5 条）






## 2026-11-21 · 公开渠道收集（番茄钟/习惯打卡/睡眠呼吸/智能手表表盘）


## 2026-11-21 · 公开渠道收集（第二轮：菜谱详情/订阅追踪/三栏收件箱/先定设计方向/数据表格）

来源核对：菜谱详情、订阅管理、数据表格见 GenDesigns《The Ultimate AI Design Prompt Library: 100+ Copy-Paste Prompts》（2026-11-21 已打开全文核对，#98 菜谱详情、#38 订阅管理、#58 数据表格）；个人订阅追踪见 Medium《Build your subscription tracker with AI in First.new》（搜索结果原文核对：循环付款、续费日历、费用汇总）；三栏收件箱见 Techpresso《30 Claude Prompts That Design UI Screens》Inbox / Messaging 节（搜索结果原文核对）；先定设计方向见 Nebula《Frontend prompt library》所摘 Anthropic 官方 frontend-design Skill（搜索结果原文核对）。以上 5 条均为库里没有的场景/角度（外卖点餐 mobile-food 是下单不是菜谱；mobile-fintech 是通用金融 App 不是订阅追踪；ai-chat-app 是 AI 对话不是三栏收件箱；detail-feizhang-deai-four 是视觉规则、先定方向是生成前的规划步骤；saas-admin-light 是整体管理系统不是数据表格单屏），提示词均按主题原创改写，标注「同类收集，非原作摘录」，只进待验证区。

## 2026-11-22 · 公开渠道收集（打车/天气/新闻/冥想/求职）

来源核对：打车三态见 Design Lounge《Phone ride request》、天气 App 见 Vibecode《Apple Weather Clone》、新闻头版见 Design Lounge《PWA news reader》、冥想 App 见 floow.design《Meditation App Design》、求职首页见 Brainy《Job Search App Design: Home Screen Before and After》，5 个来源页面均于 2026-11-22 已打开全文核对；提示词均按主题原创改写，标注「同类收集，非原作摘录」，只进待验证区。去重说明：记账/预算与正式库 mobile-fintech（钱包/记账/理财 App 首页）同场景已跳过；民宿预订与待验证区 mobile-travel-booking（旅行预订）场景相近已跳过；新闻头版与待验证区 content-blog-reading（单篇博客阅读页）场景不同、睡眠呼吸单屏与冥想 App 全套流程场景不同，均保留。


来源核对：语言学习见 Medium Ezzaky Ab.《I vibe coded my own Duolingo with one prompt》、充电桩查找见 Anna Foltman《EV Charging Finder》、咖啡点单见 Brainy《Coffee App Design》、在线会议见 PureCode《Online Meeting Tool》、深色模式见 Superdesign《Dark Mode UI》，5 个来源页面均于 2026-11-22 已打开全文核对；提示词均按主题原创改写，标注「同类收集，非原作摘录」，只进待验证区。去重说明：咖啡点单与正式库 mobile-food（外卖 App）场景不同（自提咖啡点单 vs 外卖点餐）保留；语言学习与正式库 edu-course-lesson-player（课程播放器）场景不同保留；深色模式与正式库 detail-contrast-a11y（对比度与可读性）角度不同（token 系统 vs 单项对比度）保留；充电桩与在线会议在正式库与待验证区均无同场景条目。

## 2026-11-23 · 公开渠道收集（交友滑动/在线考试/生鲜配送/家政预约/共享单车）

来源核对：交友滑动见 Design Lounge 卡片滑动简报、在线考试见 Kaushik Sarkar 转引 prompts.chat 的 QuizFlix 全文提示词、生鲜配送见 Whimsical Instacart 15 屏线框图、家政预约见 MyPrompt 冬季保洁预约提示词原文、共享单车见 Gistly 单车用户旅程深挖，5 个来源页面均于 2026-11-23 已打开全文核对；提示词均按主题原创改写，标注「同类收集，非原作摘录」，只进待验证区。去重说明：交友滑动与待验证区 mobile-pet-adoption-swipe 同为滑动卡片但场景不同（交友 vs 宠物领养）保留；在线考试与正式库 edu-course-lesson-player（课程播放页）场景不同保留；生鲜配送与正式库 mobile-food（外卖点餐）场景不同（多店生鲜采购 vs 单店外卖）保留；家政预约与共享单车在正式库与待验证区均无同场景条目。

## 2026-11-23 · 公开渠道收集（第二轮：停车找位/航班动态/用药提醒/商品详情页/语音助手/团队权限）

来源核对：停车找位见 Lovable Prompts 智能停车预约系统提示词（搜索/筛选/地图/预约/二维码通行）与 Pramod Mani《Smart Parking Solution》iPARK 案例（搜索结果原文核对）；航班动态见 webdevpuneet《Flight Status Tracker》卡片片段附带的“Prompt to recreate it”原文（航班号/航线/状态 pill/计划与实际时间/航站楼登机口座位、data-status 单一状态源，搜索结果原文核对）与 DesignCode 登机牌模块说明；用药提醒见 mejba.me《Claude/ChatGPT Prompt to Design a Medication Reminder App UI》全文模板（今日时间线/一键确认/余量追踪/照护者视图，搜索结果原文核对）；商品详情页见 aiwebstyle《Product Detail Page》配方（八段顺序、诚实占位规则，搜索结果原文核对）；语音助手见 mobileappdesign.io《Voice assistant UI: how 19 AI apps put a microphone on the chat screen》（19 款 App 三层语音结构，搜索结果原文核对）+ shadcn.io AI 语音助手块（四态 Idle/Listening/Thinking/Speaking、波形只在聆听/说话时动）+ Stream 语音代理视觉指南；团队权限见 justfigma《Team Roles & Permissions UI》与 Humbleteam《B2B SaaS roles and permissions UX》（成员列表/邀请流程/权限矩阵/自定义角色，搜索结果原文核对）。以上 6 条均为库里没有的场景（停车找位与 mobile-ride-hailing-night 打车场景不同；航班动态与 mobile-travel-booking 预订流程不同，是出行当天的状态与登机牌；用药提醒与 mobile-health 日常活动圆环不同，是按时服药管理；商品详情页与 ecom-checkout-flow 结账、ecom-ar-tryon-product 试穿不同，是购买决策页本身；语音助手与 ai-chat-app 文字对话不同，是语音四态界面；团队权限与 saas-settings-master-detail 设置页布局不同，是成员/角色/权限管理功能），提示词均按主题原创改写，标注「同类收集，非原作摘录」，只进待验证区。已与正式库 57 条 + 待验证区 73 条去重，无重复。


## 2026-11-24 · 公开渠道收集（协作文档/电子签名/餐厅扫码点单/表单构建器/播客后期）

来源核对：5 条原文均已打开核对、提示词按要点原创改写（同类收集，非原作摘录）；与正式库 57 条 + 待验证区 79 条逐一去重，无重复（协作文档编辑器与三栏收件箱/数据表格场景不同；电子签名与简历模板场景不同，是签署流程本身；餐厅扫码点单与外卖点餐场景不同，是到店扫码+同桌合单+分账；表单构建器与数据表格/设置页场景不同，是拖拽搭建表单；播客后期制作与播客播放器场景不同，是录音剪辑/去填充词/响度归一/出片流程）。added_at 统一记本轮时间 2026-11-24T08:10:00+08:00。






## 2026-11-24 · 公开渠道收集（AI With Ghost / Lovable Prompts）

来源：两页原文均已打开核对，按统一格式改写，非逐字摘录；与正式库 61 条及待验证区去重（避开已有空状态/骨架屏、设置页、数据看板、登录页、AI 聊天等同场景条目）。本批 5 条先进待验证区，验证通过才进正式库。



## 2026-11-25 · 公开渠道收集（Lovable Prompts / VibeFather / DocsBot / Taskade / Vibecode）

来源：五页原文均已打开核对，按统一格式改写，非逐字摘录；与正式库 65 条及待验证区去重（客服工单、婚礼邀请、儿童早教、面试安排、学生规划均为库里没有的新场景；学生规划与待验证区单日程/单番茄钟条目场景不同，已在来源行注明）。本批 5 条先进待验证区，验证通过才进正式库。





## 2026-11-25 · 公开渠道收集（直播电商/医生预约/投资组合/外卖追踪/心情日记）

来源核对：直播电商见 Vibefather《Live Shopping Stream Page》模板简报与 GPT Image Hub 直播间 UI 提示词（搜索结果原文）；医生预约见 GenDesigns《The Ultimate AI Design Prompt Library》第 90 条（搜索结果原文）；投资组合见 Design Lounge《Portfolio dashboard》构建简报（搜索结果原文）；外卖追踪见 Design Lounge《Phone order tracking》构建简报（搜索结果原文）；心情日记见 Mejba《Claude Prompt to Design a Mood & Diary Journal App Interface》（搜索结果原文）。以上 5 条均为库里没有的场景（直播带货、医生挂号、投资组合仪表盘、外卖订单追踪、私密心情日记），只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 65 条 + 待验证区去重：医生预约与 mobile-health（运动记录/健康数据）不同，是选科室-医生-时段的挂号流程；外卖追踪与 mobile-food（点餐首页）不同，是下单后的地图+ETA 追踪屏；投资组合与 mobile-fintech（钱包/记账首页）及 banking-web（银行门户）不同，是持仓/配置/调仓的券商仪表盘；心情日记与 mobile-meditation-app（冥想）不同，是情绪记录+日历+趋势洞察。






## 2026-11-26 · 公开渠道收集（跑步追踪/DAW/视频剪辑/设计系统文档站/保险理赔）

来源核对：跑步追踪见 Firevibe《Running Tracker》模板页（已打开原文核对：6 屏结构、深色+珊瑚橙 #FF5733、Barlow Condensed 数字、路线自绘动效）+ Vibecode Strava 克隆提示词；DAW 见 FlowState《Interface Overview》（已打开原文核对：走带条/音轨列表/时间线/底部四面板）+ audio-ui.dev DAW 组件库；视频剪辑见 JSBits《Design a Video Trimmer / Timeline Editor》（已打开原文核对：预览+胶片条时间线+入出点手柄+缩放+J/K/L/逐帧+多轨分割重排+导出）+ CapCut 官方 AI 视频工作流；设计系统文档站见 DesignZig《UI Design System & Component Library Generator》（已打开原文核对：原则/token/组件结构/文档要求/技术规范/治理五节模板，改写为文档站 UI 生成提示词）+ Lenka Studio Storybook 8 搭建；保险理赔见 webdevpuneet《Insurance Claim Status Card》（已打开原文核对：四步 stepper 三态区分、可折叠时间线、金额置顶）+ Topcoder Firefly 理赔门户与 State Farm 理赔追踪改版案例。以上 5 条均为库里没有的场景（跑步追踪/音乐制作/视频剪辑/设计系统文档站/保险理赔），只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」。设计系统文档站为新分类「设计系统」。已与正式库 69 条 + 待验证区去重无重复（跑步追踪与 mobile-health 的通用健康总览、DAW 与 music-player 的播放器、视频剪辑与播客后期的纯音频剪辑、设计系统文档站与 detail-* 单条规则、保险理赔与 banking-web/mobile-fintech 的银行/钱包首页场景均不同）。






## 2026-11-26 · 公开渠道收集（空间 09:12 轮次：徒步路线/甘特图/退货售后/植物养护/帮助中心）

来源核对：徒步路线见 Brainy《Hiking Trail App Design: Trail Page Before and After》（三数分栏、海拔填色、路况一行、48px 开始按钮）与 open-design.ai《Offline Hiking Journal》提示词（搜索结果原文核对）；甘特图见 Routine《5 Prompts to Build a Gantt Chart With AI》（五条分工提示词）与 Techpresso《30 Claude Prompts That Build Gantt Charts》（搜索结果原文核对）；退货售后见 Snill《Build a Returns and RMA App》（六态生命周期、原因即数据）与 webdevpuneet《Return Label Generator》（两态卡片、原因下拉+按件勾选、确认页下一步，搜索结果原文核对）；植物养护见 blog.vibecoder.me《Build a Plant Watering Schedule App With AI》（四功能区四条提示词）与 MyPrompt 植物养护提醒 App UI 提示词、Crisp Leafwise 模板（搜索结果原文核对）；帮助中心见 VibeFather《Help Center Knowledge Base》模板（搜索优先首页+六分类+文章页目录/投票/相关文章）与 VibeWeek《In-Product Help Center & Knowledge Base》（搜索结果原文核对）。以上 5 条均为库里没有的页面/功能类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 69 条 + 待验证区 92 条逐一去重：徒步路线与 mobile-running-tracker（跑步运动数据追踪）不同，是路线发现+海拔剖面+当日路况的出门前决策页；甘特图与 saas-kanban（看板列间拖拽）不同，是时间线+依赖+里程碑+关键路径视图；退货售后与 ecom-checkout-flow（下单到支付）不同，是售后退货流程；植物养护与 mobile-medication-reminder（用药提醒）同为提醒模式但场景不同（植物档案/浇水周期/养护日志/生长照片）；帮助中心与 saas-support-ticketing（工单人工处理）不同，是自助文档+AI 问答+转人工的帮助中心。



#
#
#
## 2026-11-27 · Motion Library 试收（8 候选，7 条进待验证区，1 条去重未收）

来源核对：Motion Library（https://kittenjam-motion-library.vercel.app/，2026-11-26 已批准为常驻收集来源）站上 8 个候选均已找到对应卡片并点「複製 AI 提示詞」取原文；提示词原文均为繁体中文，照录未改写。去重：按 id 与「场景+风格」与正式库 73 条 + 待验证区 93 条逐一比对——柔和上浮 Gentle Fade Up（No.125）与正式库 detail-staggered-entrance（错开入场：区块元素依次淡入上浮、间隔约 100ms、无弹跳）同场景同风格，仅参数级差异，按规则不重复收；其余 7 条无重复。7 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满（日历/结账/个人主页/404），7 条留待后续轮次验证。

#
#
#
#
#
#### Motion Library：液态玻璃翻牌 Liquid Glass Flip Card (`ml-liquid-glass-flip-card`)



#### Motion Library：逐字升起 Split Rise (`ml-split-rise`)



## 2026-11-27 · 公开渠道收集（空间轮次：流媒体浏览/赛博朋克落地页/按钮层级/航班值机/团课预约）

来源核对：5 条来源页面均已打开全文核对，提示词按要点原创改写（同类收集，非原作摘录），不冒充原作逐字摘录；与正式库 73 条 + 待验证区 100 条逐一去重，无重复（航班值机与 mobile-flight-status 航班状态查询不同，是值机选座+登机牌流程；团课预约与 mobile-gym-workout-logger 健身记录打卡不同，是课表占位+名额/候补规则；流媒体浏览与 music-player 音乐播放器、video-editor-timeline 剪辑时间线场景不同）。只进待验证区，added_at 统一记本轮时间 2026-11-27T09:12:00+08:00。

#### 流媒体视频浏览页：深色影院风横排片库 (`content-streaming-browse`)



#### 赛博朋克风落地页：霓虹终端 HUD (`landing-cyberpunk`)






## 2026-11-28 · Motion Library 收集（5 候选，4 条进待验证区，1 条去重未收）

来源核对：Motion Library（https://kittenjam-motion-library.vercel.app/，常驻收集来源）站上 5 个候选均已打开详情页点「複製 AI 提示詞」取原文；提示词原文均为繁体中文，照录未改写。去重：按 id 与「场景+风格」与正式库 77 条 + 待验证区 101 条逐一比对——骨架载入 Skeleton Shimmer（No.114）与待验证区 detail-skeleton-loading（骨架屏加载占位：与真实内容同尺寸同间距的灰块占位、1.4 秒柔和微光按列错峰扫过、数据一到逐块替换）同场景同风格，仅载体（整页 vs 单卡片）与入场细节级差异，按规则不重复收；其余 4 条无重复。4 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满（通知中心/搜索筛选/学习仪表盘/博客阅读），4 条留待后续轮次验证。通知堆叠与正式库 saas-notification-center（通知双面系统整页）场景不同：前者是 Toast 进退场动效，后者是通知系统页面，保留。





## 2026-11-28 · 公开渠道收集（空间自动收集轮次）

来源：web 搜索公开渠道的 UI 提示词/组件说明页，均只看到搜索结果页正文片段，未逐字抄录原文；以下 5 条按主题原创改写成统一格式，标注「同类收集，非原作摘录」。与正式库及待验证区去重：计费页区别于已有 saas-settings-master-detail（设置主从布局）与 landing-pricing-saas（对外定价页）；命令面板、动态时间线、客服聊天窗、心愿单网格均无同场景同风格条目。






## 2026-11-29 · Motion Library 收集（5 条进待验证区）

来源：Motion Library 详情页点「複製 AI 提示詞」取原文（原文繁体中文照录；站上注明复制时会自动附加「依照網站既有主題色搭配」说明，该附加句未在页面显示；该站无源码与授权说明，只当收集来源与参考）。与正式库 81 条 + 待验证区 106 条逐一去重：弹出视窗与待验证区 saas-modal-dialog-system（弹窗系统：三种尺寸底座+确认框+焦点/关闭/未保存规则）角度不同（前者是单弹窗开合动效，后者是全应用弹窗系统规范）保留；其余 4 条无同场景同风格条目。5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，5 条留待后续轮次。added_at 统一记本轮时间 2026-11-29T08:05:00+08:00。






## 2026-11-29 · 公开渠道收集（空间自动收集轮次，第二轮）

来源核对：持久设计指令见 Livery《How to Make Lovable, Bolt and v0 Apps Look Custom》（2026-11-26 更新，搜索结果原文）与 Sam Vllaco《Lovable App Looks Generic? 7 Fixes to Paste In》（搜索结果原文）；SaaS 新手引导清单见 mejba.me《B2B Onboarding Flow Designer》模板要点与 yeshbe《In-Product Tours and Onboarding Checklists Guide》首跑清单模式（搜索结果原文）；表单行内校验见 reform.app《How Inline Validation Improves Form UX》与 fatcow《How to Design Inline Form Validation That Helps Users Instead of Frustrating Them》（搜索结果原文）；落地页证言区见 VibeCodingEngineer《AI Prompts for Cleaner UI Generation》Hero + proof + CTA 配方（搜索结果原文）；空状态插画见 GenPrompto《12 Midjourney Prompts for UI Design Concepts》第 10 条（搜索结果原文）。以上 5 条提示词均按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。Designify Associates《UI Design Prompts for v0 and Lovable: 30 That Produce Better Layouts》一文因域名 DNS 无法解析（浏览器 2026-11-29 09:12–09:13 多次尝试均 name_not_resolved），未读到原文，未采用该文内容。

已与正式库 81 条 + 待验证区 111 条逐一去重，无重复：持久设计指令与 detail-design-direction-first（一次性定方向简报）不同，是写进项目指令、每轮生成都生效的规则块；新手引导清单与 mobile-onboarding-flow（移动端 4 步滑动引导）不同，是 Web SaaS 常驻任务清单；表单校验与 saas-form-builder（表单搭建器）不同，是校验时机、文案与无障碍规则；证言区与 landing-ai-product（hero 内 logo 墙）不同，是带引言卡的独立社会证明区；空状态插画与 detail-states-complete（空状态整屏布局）不同，是插画资产生成提示词。

### 本批新增待验证条目（5 条）




#### 落地页证言区：引言卡+评分+客户墙 (`landing-testimonial-proof`)


#### 空状态插画三件套：收件箱/无结果/已完成 (`detail-empty-state-illustration`)


## 2026-11-30 · Motion Library 收集（5 条进待验证区）

来源：Motion Library 详情页点「複製 AI 提示詞」取原文（原文繁体中文照录；站上注明复制时会自动附加「依照網站既有主題色搭配」说明）；与正式库 85 条 + 待验证区 112 条逐一去重：数字累加与正式库 detail-tabular-nums（等宽数字静态规则）不同（前者是数字滚动累加+进度条同步的动效）；其余 4 条无同场景同风格条目。5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，5 条留待后续轮次。added_at 统一记本轮时间 2026-11-30T08:05:00+08:00。

#### Motion Library：數字累加 Number Counter (`ml-number-counter`)


#### Motion Library：螢光筆 Highlight Text (`ml-highlight-text`)





## 2026-11-30 · 公开渠道收集（加密钱包/排行榜/限时闪购/AI 创意工作室/短视频信息流）

来源核对：加密钱包见 0xminds《Build Web3 dApp UI with AI: Prompts That Work》钱包连接/代币仪表盘/交易记录三节与 God of Prompt 加密钱包 App 模板（搜索结果原文）；排行榜见 Embeddable《How to Build a Leaderboard Widget》、VisiblePage《Build a Leaderboard With AI》与 UI Name Zukan《Leaderboard / Ranking List》提示词（搜索结果原文）；限时闪购见 Fudge《AI Flash Sale Landing Page Builder for Shopify》扩展提示词与页面结构（搜索结果原文）；AI 创意工作室见 Griffin Wooldridge《AI Creative Studio》完整搭建提示词与 ReactFrame《AI Image Generation Grid》组件说明（搜索结果原文）；短视频信息流见 VibeFather《Short Video Feed App》模板提示词（设计系统：暖炭底+藏红花强调色、4px 基准间距，搜索结果原文）。以上 5 条均为库里没有的页面/功能类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 85 条 + 待验证区 117 条去重：AI 创意工作室与正式库 ai-image-tool（单一绘图工具界面）不同，是图/视频双模式+多模型切换+按次计费的工作台；短视频信息流与 social-feed（通用图片社交流）不同，是竖屏滑动故事+右侧操作栏+评论抽屉；排行榜与 saas-data-table（通用数据表）不同，是带奖牌/名次变化动效/“我的位置”的竞赛榜；加密钱包与 fin-portfolio-dashboard（传统投资组合）不同，是钱包连接状态+链/网络感知+代币持仓；限时闪购与 landing-pricing-saas（定价页）不同，是倒计时+库存紧迫感+售罄替换的整页促销。

### 本批新增待验证条目（5 条）





## 2026-12-01 · Motion Library 收集（5 条进待验证区）






## 2026-12-01 · 公开渠道收集（StyleKit Dashboard Prompts / Vibe Coding Engineer）

- 原文/链接：https://www.stylekit.top/en/dashboard-prompts（8 条仪表盘提示词页，2026-12-01 已打开核对）；https://vibecodingengineer.com/ai-prompts-for-ui-generation/（Recipe B 仪表盘提示词，2026-12-01 已打开核对）
- 状态：2026-12-01 已核对上述两页正文，按统一格式改写整理，非逐字摘录；与现有库去重（避开已有 Linear 后台、数据可读性仪表盘、投资组合仪表盘、设置页主从布局/三步设置等同场景同风格条目）。
- 说明：本批 5 条均为待验证候选，未进 prompts.json 正式库；验证通过后由验证流程转入并补 verified 与 previews 效果图。

### 本批新增待验证条目（5 条）






## 2026-12-02 · Motion Library 收集（5 条进待验证区）

- 原文/链接：https://kittenjam-motion-library.vercel.app/fx/99/、/fx/100/、/fx/106/、/fx/107/、/fx/108/（2026-12-02 已打开详情页核对原文）
- 状态：2026-12-02 已核对上述五页正文，点「複製 AI 提示詞」取原文（原文繁体中文照录）；与现有库去重（避开已有霓虹呼吸按钮光晕、打字机/逐字升起等同场景同风格条目）。
- 说明：本批 5 条均为待验证候选，未进 prompts.json 正式库；5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，留待后续轮次。

### 本批新增待验证条目（5 条）






## 2026-12-02 · 公开渠道收集（提示词工作台/地图导航/AI 角色聊天/酒店预订/设计交付）

- 原文/链接：提示词工作台见 m3forge《Prompt Playground》与 Opik《Prompt Playground》文档（变量自动识别、模型选择、并排对比、测试集评分，2026-12-02 搜索结果原文核对）；地图导航见 VibeFather《City Transit & Route Planner App》模板（底部四栏/分屏地图/最快或最少换乘排序，2026-12-02 搜索结果原文核对）与 Google《Design for Driving》Navigation 模板（路线卡片、ETA 卡片，搜索结果原文核对）；AI 角色聊天见 DocsBot《AI Persona Chat MVP Design》（选人设/WhatsApp 式聊天/人设风格回复与免责声明，搜索结果原文核对）与 Neura《Interactive Persona-Based Chat UI》（聊天中切换人设、历史不断线，搜索结果原文核对）；酒店预订见 TopFreePrompts《Travel Booking App Template》（发现页/酒店详情/结账/行程四屏，搜索结果原文核对）与 Appetite UI《Booking app UI kit》（11 屏预订流程：搜索/结果地图价格钉/日期/人数/价格明细/确认，搜索结果原文核对）；设计交付见 CodexSkills《Design Handoff Skill》（Token 标注红线、状态矩阵、响应式规则、验收标准，搜索结果原文核对）与 DesignZig《UI Design Developer Handoff Documentation Generator》（标注/视觉标准/组件状态/切图包，搜索结果原文核对）。
- 状态：2026-12-02 已核对上述各页搜索结果原文，按统一格式改写整理，非逐字摘录，标注「同类收集，非原作摘录」；与正式库 93 条 + 待验证区 129 条去重：地图导航与 mobile-ride-hailing-night（夜间打车下单）不同，是进行中的逐向导航屏；酒店预订与 mobile-travel-booking（旅行预订总流程）不同，是酒店详情+房型+价格明细单屏；AI 角色聊天与 ai-chat-app（通用 AI 对话助手）不同，是选人设/换人设的角色聊天；设计交付与 design-system-docs-site（设计系统文档站）不同，是单屏交付标注页；提示词工作台是库里没有的新场景。
- 说明：本批 5 条均为待验证候选，未进 prompts.json 正式库；验证通过后由验证流程转入并补 verified 与 previews 效果图。

### 本批新增待验证条目（5 条）


## 2026-12-03 · Motion Library 收集（5 条进待验证区）
- 原文/链接：https://kittenjam-motion-library.vercel.app/fx/82/、/fx/69/、/fx/56/、/fx/54/、/fx/53/（2026-12-03 已打开详情页核对原文）
- 状态：2026-12-03 已核对上述五页正文，点「複製 AI 提示詞」取原文（原文繁体中文照录）；与正式库 97 条 + 待验证区 130 条逐一去重：格狀擴散与正式库 detail-staggered-entrance（错开入场：区块元素依次淡入上浮）不同，是同一字符排成 10×5 格子、中心向外波纹缩放旋转；空心字与待验证区 ml-highlight-text（荧光笔扫过）不同，是空心描边字逐行填色；直書三層与待验证区 ml-split-rise（逐字升起）不同，是三层直排竖字视差流动；其余 2 条无重复。No.069/056/054/053 四页注明参考来源 @ai_tjb「文字動態效果」（Threads），已记入条目来源。
- 说明：本批 5 条均为待验证候选，未进 prompts.json 正式库；5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，留待后续轮次。

### 本批新增待验证条目（5 条）





#### Motion Library：直書三層 Parallax Columns (`ml-parallax-columns`)

```json
{
 "id": "ml-parallax-columns",
 "title": "Motion Library：直書三層 Parallax Columns",
 "category": "细节优化",
 "styles": [
  "直書三層",
  "动效",
  "视差"
 ],
 "scenario": "想做夜晚东方感的标题/背景，三层直排竖字以不同速度与透明度流动、形成景深视差时",
 "prompt": "三層直排文字直向流動：最後層字小、很淡、速度快；中間層半透明、中速；最前層字大、不透明、速度慢，形成景深視差，明體字。夜晚東方感。",
 "prompt_zh": "直書三層：三层直排竖字纵向流动，后层字小很淡速度快、中层半透明中速、前层字大不透明速度慢，景深视差、明体字，夜晚东方感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-03T08:05:00+08:00",
 "source": "Motion Library No.053 直書三層 Parallax Columns（https://kittenjam-motion-library.vercel.app/fx/53/，2026-12-03 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-03 · Motion Library 收集（4 条进待验证区）
- 原文/链接：https://kittenjam-motion-library.vercel.app/en/fx/346/、/en/fx/272/、/en/fx/264/、/en/fx/117/（2026-12-03 已打开英文详情页核对原文）
- 状态：2026-12-03 已核对上述四页正文，点「Copy AI prompt」取原文（英文原文照录）；与正式库 97 条 + 待验证区逐一去重：按住录音与待验证区 ml-slide-to-confirm（滑块确认按钮）不同，是聊天语音消息的按住录音/左滑取消/上滑锁定手势；穿字缩放与待验证区 ml-split-rise（逐字升起）不同，是滚动时大标题加速放大、镜头穿过字母间隙切到下一屏；悬停播放与正式库 content-short-video-feed（短视频信息流）不同，是视频缩略图悬停即播+进度条；收缩吸顶导航与正式库 saas-responsive-navbar（响应式导航栏）不同，是滚动后导航变矮、logo 缩小、毛玻璃浮现。其余无重复。
- 说明：本批 4 条均为待验证候选，未进 prompts.json 正式库；4 条均为动效/交互类、无来源视频，按旧法生成验证；留待后续轮次。

### 本批新增待验证条目（4 条）

#### Motion Library：按住录音 Hold to Record (`ml-hold-to-record`)

```json
{
 "id": "ml-hold-to-record",
 "title": "Motion Library：按住录音 Hold to Record",
 "category": "细节优化",
 "styles": [
  "语音消息",
  "手势拖拽",
  "聊天输入栏"
 ],
 "scenario": "聊天窗口要做微信式语音消息：按住录音、左滑取消、上滑锁定免提时",
 "prompt": "The input bar at the bottom of a chat window: a text field on the left and a round microphone button on the right, with a few chat bubbles above. Holding the mic: the button springs up to about 1.55x and switches to the accent color, with a glow around it pulsing with the volume; the text field fades out and becomes a recording strip (a blinking red dot, a timer counting from 0:00 and a shimmering 'Slide to cancel' hint in the middle), and a lock pill with an up arrow floats above the button. Dragging left moves the button and hint left as the hint fades; past a set distance it cancels: a red trash can pops up on the left, its lid opens, a small microphone hops into it along an arc, the lid closes and the can shrinks away. Dragging up moves the lock pill up; past a set distance it locks: the shackle closes, the mic turns into a send button and you can let go and keep recording, then tap send. Releasing during recording sends it: the input bar returns and a voice message bubble (play button, bars of varying height, duration) springs up from the bottom right of the chat. When idle it takes turns demonstrating send, slide to cancel and lock. (GSAP: dragging follows one axis only, horizontal distance decides cancel and vertical distance decides lock; the trash can is one timeline: pop in, open lid, tween the mic's left while y goes up then down for an arc, close lid, shrink)",
 "prompt_zh": "按住录音：聊天输入栏按住麦克风放大变色录音，左滑丢进垃圾桶取消、上滑锁定免提，松手发送语音气泡。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-03T09:12:00+08:00",
 "source": "Motion Library No.346 Hold to Record（https://kittenjam-motion-library.vercel.app/en/fx/346/，2026-12-03 打开英文详情页点「Copy AI prompt」取原文；英文原文照录；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：穿字缩放 Zoom Through Text (`ml-zoom-through-text`)

```json
{
 "id": "ml-zoom-through-text",
 "title": "Motion Library：穿字缩放 Zoom Through Text",
 "category": "细节优化",
 "styles": [
  "滚动缩放",
  "大标题",
  "场景过渡"
 ],
 "scenario": "落地页 hero 大标题想在滚动时加速放大、镜头穿过字母间隙切到下一屏时",
 "prompt": "A giant headline (e.g. ZOOM) sits in the center; as the user scrolls down it starts to grow, faster and faster (an accelerating curve), until it's dozens of times larger and the camera seems to pass through the gap in a letter; once the letters fill the screen it gives way to the next section (which fades in behind and grows from 0.8x to 1x). (GSAP ScrollTrigger scrub: fromTo scale 1 to 38 inside a sticky section, ease power2.in, with transform-origin aimed at the letter gap to pass through; the next section fades in after 70% progress)",
 "prompt_zh": "穿字缩放：滚动时中央巨型标题加速放大至数十倍，镜头穿过字母间隙，下一屏淡入接上。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-03T09:12:00+08:00",
 "source": "Motion Library No.272 Zoom Through Text（https://kittenjam-motion-library.vercel.app/en/fx/272/，2026-12-03 打开英文详情页点「Copy AI prompt」取原文；英文原文照录；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：悬停播放 Hover to Play Video (`ml-hover-play-video`)

```json
{
 "id": "ml-hover-play-video",
 "title": "Motion Library：悬停播放 Hover to Play Video",
 "category": "细节优化",
 "styles": [
  "悬停播放",
  "视频缩略图",
  "进度条"
 ],
 "scenario": "视频列表/作品集里想让缩略图悬停即播、离开暂停并回到静帧时",
 "prompt": "A video thumbnail card: normally slightly dark and still, with a round play button in the middle and the duration at the bottom right; on hover the play button shrinks and fades, the picture brightens and starts playing (shown here with a slow push-in), and a progress bar appears at the bottom and starts moving; leaving pauses it and returns to the still state. (Implementation: call video.play() on hover and pause() on leave, resetting currentTime to 0; the play button transitions scale and opacity; the video needs muted and playsinline to autoplay)",
 "prompt_zh": "悬停播放：视频缩略图平时微暗静止带播放钮，悬停时播放钮缩小消失、画面变亮开播并出现进度条，离开暂停回静帧。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-03T09:12:00+08:00",
 "source": "Motion Library No.264 Hover to Play Video（https://kittenjam-motion-library.vercel.app/en/fx/264/，2026-12-03 打开英文详情页点「Copy AI prompt」取原文；英文原文照录；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：收缩吸顶导航 Shrinking Sticky Header (`ml-shrinking-sticky-header`)

```json
{
 "id": "ml-shrinking-sticky-header",
 "title": "Motion Library：收缩吸顶导航 Shrinking Sticky Header",
 "category": "细节优化",
 "styles": [
  "吸顶导航",
  "滚动收缩",
  "毛玻璃"
 ],
 "scenario": "页面顶部导航想在滚动后变矮、logo 缩小并浮现毛玻璃背景时",
 "prompt": "The header nav is fixed at the top (sticky). At the top of the page it is taller with a larger logo and a transparent background; once you scroll down a little, it smoothly gets shorter, the logo shrinks, and a semi-transparent frosted-glass background with a faint shadow appears, restoring when you scroll back to the top. About a 0.35s transition. (How: listen to scroll and add a .shrink class when scrollY passes a threshold; CSS transitions padding, font-size, background and box-shadow, with backdrop-filter: blur for the background)",
 "prompt_zh": "收缩吸顶导航：页面顶部导航滚动后变矮、logo 缩小，浮现半透明毛玻璃背景与淡阴影，约 0.35 秒过渡。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-03T09:12:00+08:00",
 "source": "Motion Library No.117 Shrinking Sticky Header（https://kittenjam-motion-library.vercel.app/en/fx/117/，2026-12-03 打开英文详情页点「Copy AI prompt」取原文；英文原文照录；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-04 · Motion Library 收集（5 条进待验证区）
- 原文/链接：https://kittenjam-motion-library.vercel.app/fx/52/、/fx/51/、/fx/50/、/fx/49/、/fx/48/（2026-12-04 已打开详情页核对原文）
- 状态：2026-12-04 已核对上述五页正文，点「複製 AI 提示詞」取原文（原文繁体中文照录）；与正式库 101 条 + 待验证区 135 条逐一去重：跑馬燈与待验证区 ml-velocity-marquee（滾輪加速跑馬燈）不同，是四条字体/字级/速度/方向各异的横向带子叠加、街头公告看板感；緞帶与待验证区 ml-text-corridor（文字走廊）不同，是单条半透明波浪缎带、文字沿波浪曲线流动；斜線帶与待验证区 ml-tape-cross（封鎖膠帶）不同，前者是两条斜放带子交错、不同底色、俏皮转场感，后者是 X 形交叉警示胶带、警告封锁感；直書逆走与待验证区 ml-parallax-columns（直書三層）不同，前者是多栏直排粗细交错、相邻栏反向流动，后者是三层视差纵向流动；巨字滑過与待验证区 ml-zoom-through-text（穿字縮放）不同，前者是超大字持续横越+底部反向细带，后者是滚动驱动放大穿过字母间隙。No.052/051/050/049/048 五页均注明参考来源 @ai_tjb「文字動態效果」（Threads），已记入条目来源。

### 本批新增待验证条目（5 条）

#### Motion Library：跑馬燈 Marquee (`ml-marquee`)

```json
{
 "id": "ml-marquee",
 "title": "Motion Library：跑馬燈 Marquee",
 "category": "细节优化",
 "styles": [
  "跑馬燈",
  "动效",
  "背景氛圍"
 ],
 "scenario": "页面想用街头公告感的横向跑马灯作标题/背景装饰，多条带子字体速度各异时",
 "prompt": "四條橫向跑馬燈疊在一起，每條字體、字級、速度、方向都不同，帶子之間有細分隔線。速度 5–11 秒一輪不等，像街頭公告看板。",
 "prompt_zh": "跑馬燈：四条横向跑马灯叠在一起，每条字体/字级/速度/方向都不同，带子间细分隔线，5–11 秒一轮，街头公告看板感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-04T08:05:00+08:00",
 "source": "Motion Library No.052 跑馬燈 Marquee（https://kittenjam-motion-library.vercel.app/fx/52/，2026-12-04 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：緞帶 Text Ribbon (`ml-text-ribbon`)

```json
{
 "id": "ml-text-ribbon",
 "title": "Motion Library：緞帶 Text Ribbon",
 "category": "细节优化",
 "styles": [
  "緞帶",
  "动效",
  "背景氛圍"
 ],
 "scenario": "想给页面加一条波浪缎带、文字沿波浪曲线流动的配乐感装饰时",
 "prompt": "一條寬的半透明波浪緞帶橫過畫面，文字沿著波浪曲線持續流動前進。約 2.4 秒流過一段，有配樂律動的裝飾感。",
 "prompt_zh": "緞帶：一条宽半透明波浪缎带横过画面，文字沿波浪曲线持续流动前进，约 2.4 秒流过一段，配乐律动装饰感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-04T08:05:00+08:00",
 "source": "Motion Library No.051 緞帶 Text Ribbon（https://kittenjam-motion-library.vercel.app/fx/51/，2026-12-04 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：斜線帶 Diagonal Text Bands (`ml-diagonal-bands`)

```json
{
 "id": "ml-diagonal-bands",
 "title": "Motion Library：斜線帶 Diagonal Text Bands",
 "category": "细节优化",
 "styles": [
  "斜線帶",
  "动效",
  "转场"
 ],
 "scenario": "想用两条斜放文字带交错穿过画面、作俏皮转场或分隔装饰时",
 "prompt": "兩條斜放的文字帶子交錯穿過畫面，兩條帶子用不同底色區分，帶上的重複文字往相反方向持續滑動，帶子有陰影。約 7–9 秒一輪，俏皮轉場感。",
 "prompt_zh": "斜線帶：两条斜放文字带交错穿过画面，不同底色区分，带上重复文字往相反方向持续滑动带阴影，约 7–9 秒一轮，俏皮转场感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-04T08:05:00+08:00",
 "source": "Motion Library No.050 斜線帶 Diagonal Text Bands（https://kittenjam-motion-library.vercel.app/fx/50/，2026-12-04 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：直書逆走 Vertical Typography (`ml-vertical-reverse`)

```json
{
 "id": "ml-vertical-reverse",
 "title": "Motion Library：直書逆走 Vertical Typography",
 "category": "细节优化",
 "styles": [
  "直書逆走",
  "动效",
  "东方"
 ],
 "scenario": "想做东方感标题/背景，多栏直排文字粗细交错、相邻栏反向流动时",
 "prompt": "多欄直排文字，粗欄與細欄交錯，相鄰欄位一欄往上、一欄往下反方向流動，明體字。大欄慢（約 11 秒）、小欄快（約 6 秒），東方靜與動。",
 "prompt_zh": "直書逆走：多栏直排文字粗细栏交错，相邻栏一栏往上、一栏往下反向流动，明体字，大栏慢约 11 秒、小栏快约 6 秒，东方静与动。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-04T08:05:00+08:00",
 "source": "Motion Library No.049 直書逆走 Vertical Typography（https://kittenjam-motion-library.vercel.app/fx/49/，2026-12-04 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：巨字滑過 Huge Text Scroll (`ml-huge-text-scroll`)

```json
{
 "id": "ml-huge-text-scroll",
 "title": "Motion Library：巨字滑過 Huge Text Scroll",
 "category": "细节优化",
 "styles": [
  "巨字滑過",
  "动效",
  "背景氛圍"
 ],
 "scenario": "想用超大字横越画面作远景背景、底部再配一条反向细带时",
 "prompt": "超大字級的文字（比畫面還大）持續由右往左慢慢橫越，底部另有一條細帶，帶上的小字以較快速度反方向滑動。大字約 9 秒一輪，遠景背景感。",
 "prompt_zh": "巨字滑過：超大字级文字（比画面还大）持续由右往左慢慢横越，底部细带上小字以较快速度反向滑动，大字约 9 秒一轮，远景背景感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-04T08:05:00+08:00",
 "source": "Motion Library No.048 巨字滑過 Huge Text Scroll（https://kittenjam-motion-library.vercel.app/fx/48/，2026-12-04 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-04 · 公开渠道收集（BackTier 高级提示词库 + Vibran 去 AI 味 8 修复，6 条进待验证区）
- 原文/链接：https://seoaeo.lovable.app/prompts（2026-12-04 已打开全文核对，§01 设计系统/§02 3D 与动效的英文提示词为站上公开的 copy-ready 原文，本轮按统一格式整理、个别处略作收敛）；https://vibran.dev/en/blog/make-lovable-site-look-good/（2026-12-04 已打开全文核对，第 8 条「Fewer cards」修复提示词原文）
- 状态：2026-12-04 已核对上述两页正文，与正式库 101 条 + 待验证区逐一去重：设计 token 审计与现有 detail-dark-mode-tokens/detail-color-restraint 不同，是全站语义 token 体系化审计（含 oklch、暗色变体、硬编码清理、动效 token）；Awwwards 级 Hero 精修与现有 landing-* 各条不同，是针对已有 Hero 的不对称/纵深/磁吸 CTA/<600ms 编排式入场精修而非整页风格；粗野编辑混搭与正式库 landing-brutalist 同页型异风格（现有为白底亮色撞色，本条为墨黑底+暖米字+衬线大标题+数字标号），按库规作为 landing-styles 风格组的新 variant（variant_label「粗野编辑混搭」）而非独立堆量；R3F 3D Hero 与现有 ml-aurora-gradient（CSS 极光背景）不同，是具体 3D 场景规格（4 个扭曲二十面体+200 粒子+日落环境光）；GSAP 滚动叙事与现有 ml-* 动效条目不同，是钉住 Hero+镜头推近+横向 scrub+滚动进度线的整页编排；去卡片化分区与正式库 detail-card-three-fixes 不同，后者是改良单张数据卡片，本条是把服务区改成列表、卡片只留定价区。BackTier §03 SEO/AEO 与 §04/§05 后端/元提示词不在本库收录范围（非 UI 视觉提示词），未收。

### 本批新增待验证条目（6 条）

#### BackTier：建立真正的设计系统 Design Token Audit (`detail-design-token-audit`)

```json
{
 "id": "detail-design-token-audit",
 "title": "BackTier：建立真正的设计系统 Design Token Audit",
 "category": "细节优化",
 "styles": [
  "设计系统",
  "设计 token",
  "一致性"
 ],
 "scenario": "AI 生成的界面到处是随手写的颜色/字号/圆角，看着不统一，想先立一套语义 token 再改组件时",
 "prompt": "Audit the entire app for visual consistency. Then: 1. Define a complete semantic token set in src/styles.css using oklch — background, foreground, primary, primary-foreground, secondary, muted, accent, destructive, border, ring, plus gradients and shadows. Include a dark mode variant. 2. Remove every hardcoded color class from components (text-white, bg-black, text-gray-500, etc.) and replace with semantic tokens. 3. Define a type scale (display, h1–h4, body, caption) as Tailwind utilities or a Typography component. 4. Define motion tokens (duration-fast/normal/slow, ease-out-expo) and use them via CVA variants on Button, Card, Dialog. 5. Print a short report of every token added and every component refactored. Do not introduce new colors outside the token set. Do not skip the audit.",
 "prompt_zh": "设计系统审计：用 oklch 立一套完整语义 token（含暗色变体），清掉全部硬编码颜色，定字阶与动效 token，改完出清单报告，全站从此只用 token 不用散色。",
 "tools": [
  "Lovable",
  "v0",
  "Cursor"
 ],
 "added_at": "2026-12-04T09:15:00+08:00",
 "source": "BackTier《Advanced Lovable Prompt Library 2026》§01「Establish a real design system」（https://seoaeo.lovable.app/prompts，2026-12-04 打开全文核对；站上公开的 copy-ready 英文提示词原文，按统一格式整理）"
}
```

#### BackTier：Awwwards 级 Hero 精修 (`landing-awwwards-hero-refine`)

```json
{
 "id": "landing-awwwards-hero-refine",
 "title": "BackTier：Awwwards 级 Hero 精修",
 "category": "落地页官网",
 "styles": [
  "Awwwards",
  "Hero",
  "不对称"
 ],
 "scenario": "落地页 Hero 还是默认的居中标题+按钮，想精修到获奖级质感但不换文案时",
 "prompt": "Refine the hero section to Awwwards-grade quality. Use these moves: - Asymmetric layout with at least one element breaking the grid. - Real depth: layered gradients, soft noise texture, a 3D or canvas element behind the headline. - Variable-weight typography with one oversized display character or ligature as a graphic. - Micro-interaction: cursor-reactive parallax on the background, magnetic CTA button. - Entry animation choreographed in <600ms — text mask reveal, then CTA fade, then peripheral elements. Constraints: no stock illustrations, no centered hero, no gradient text on top of gradient backgrounds. Keep the existing copy.",
 "prompt_zh": "Awwwards 级 Hero 精修：不对称破格布局+分层渐变噪点纵深+超大字形作图形+光标视差与磁吸 CTA，600ms 内编排式入场，不换文案、不用俗套居中 Hero。",
 "tools": [
  "Lovable",
  "v0"
 ],
 "added_at": "2026-12-04T09:15:00+08:00",
 "source": "BackTier《Advanced Lovable Prompt Library 2026》§01「Awwwards-grade hero refinement」（https://seoaeo.lovable.app/prompts，2026-12-04 打开全文核对；站上公开的 copy-ready 英文提示词原文，按统一格式整理）"
}
```

#### BackTier：粗野编辑混搭 Brutalist + Editorial Hybrid (`landing-brutalist-editorial`)

```json
{
 "id": "landing-brutalist-editorial",
 "title": "BackTier：粗野编辑混搭 Brutalist + Editorial Hybrid",
 "category": "落地页官网",
 "styles": [
  "粗野主义",
  "编辑杂志",
  "深色"
 ],
 "scenario": "品牌落地页想高级又不想撞脸每个 SaaS 站，用粗野主义+编辑杂志的混搭风格整体重塑时",
 "prompt": "Rebuild the landing page in a brutalist-editorial hybrid: - Off-black background (#0d0d0d), warm cream text (#f5f0e0), one saturated accent. - Heavy display serif for H1 (Instrument Serif or DM Serif Display), mono for labels, neutral sans for body. - Hard 1px borders, no rounded corners above 4px, generous negative space. - Editorial grid: 12-col with at least 3 spans breaking convention (e.g. text in col 2-5, image in col 7-12). - Replace all icons with numeric labels (01, 02, 03) in monospace. Keep all existing routes and content. Only restyle.",
 "prompt_zh": "粗野编辑混搭：墨黑底+暖米字+一枚饱和强调色，衬线大标题+等宽标号代替图标，硬 1px 边框、12 栏破格编辑网格，只换风格不改内容。",
 "tools": [
  "Lovable",
  "v0",
  "Bolt"
 ],
 "group": {"id": "landing-styles", "name": "落地页官网 · 风格组"},
 "variant_label": "粗野编辑混搭",
 "added_at": "2026-12-04T09:15:00+08:00",
 "source": "BackTier《Advanced Lovable Prompt Library 2026》§01「Brutalist + editorial hybrid」（https://seoaeo.lovable.app/prompts，2026-12-04 打开全文核对；站上公开的 copy-ready 英文提示词原文，按统一格式整理；与正式库 landing-brutalist 同页型异风格，按库规作为 landing-styles 组新 variant）"
}
```

#### BackTier：React Three Fiber 交互 3D Hero (`ml-r3f-hero-scene`)

```json
{
 "id": "ml-r3f-hero-scene",
 "title": "BackTier：React Three Fiber 交互 3D Hero",
 "category": "细节优化",
 "styles": [
  "3D",
  "WebGL",
  "Hero 动效"
 ],
 "scenario": "想给 Hero 加一个真正的交互 3D 场景，而不是默认的静态球体/模糊色块时",
 "prompt": "Add an interactive 3D hero behind the headline using @react-three/fiber and @react-three/drei. Scene spec: - 4 floating distorted icosahedrons in brand colors (orange, hot pink, electric blue, violet), each with MeshDistortMaterial. - ~200 additive-blended particles drifting in the background. - Sunset Environment preset for reflections. - Two directional lights + one rim point light in the brand accent. - Float wrapper for organic motion, Suspense + lazy import, ClientOnly wrapper to avoid SSR window errors. - Canvas dpr=[1,2], antialias on, high-performance powerPreference. - Keep the existing hero image as a poster underneath for LCP and as a fallback. Do not use OrbitControls. Do not add a loading spinner. Do not exceed 60fps cost on a mid-tier laptop.",
 "prompt_zh": "R3F 交互 3D Hero：4 个品牌色扭曲二十面体+约 200 粒子+日落环境光，漂浮律动、懒加载防 SSR 报错，原图作海报兜底，性能控制在中端本 60fps 内。",
 "tools": [
  "Lovable",
  "Cursor",
  "v0"
 ],
 "added_at": "2026-12-04T09:15:00+08:00",
 "source": "BackTier《Advanced Lovable Prompt Library 2026》§02「React Three Fiber hero scene」（https://seoaeo.lovable.app/prompts，2026-12-04 打开全文核对；站上公开的 copy-ready 英文提示词原文，按统一格式整理）"
}
```

#### BackTier：GSAP 滚动叙事 Scroll Storytelling (`ml-gsap-scroll-story`)

```json
{
 "id": "ml-gsap-scroll-story",
 "title": "BackTier：GSAP 滚动叙事 Scroll Storytelling",
 "category": "细节优化",
 "styles": [
  "滚动叙事",
  "GSAP",
  "动效编排"
 ],
 "scenario": "想让整页滚动变成一段有编排的叙事，而不是每个区块各自淡入时",
 "prompt": "Install gsap and @gsap/react. Build a scroll-triggered narrative for the page: 1. Pin the hero for one viewport height; animate the 3D scene's camera dolly-in as the user scrolls. 2. On release, the first section's heading enters with a SplitText character mask from below. 3. Each subsequent section pins briefly and reveals its content as a horizontal scrub. 4. A persistent progress indicator (1px line, brand accent) tracks scroll progress at the top. Use useGSAP for cleanup. Disable all scroll animations on prefers-reduced-motion. Do not animate layout-shifting properties (width/height) — only transform and opacity.",
 "prompt_zh": "GSAP 滚动叙事：钉住 Hero 推近镜头、标题逐字遮罩入场、后续章节横向 scrub 展开、顶部 1px 品牌色进度线，只动 transform/透明度并尊重减弱动效设置。",
 "tools": [
  "Cursor",
  "Lovable"
 ],
 "added_at": "2026-12-04T09:15:00+08:00",
 "source": "BackTier《Advanced Lovable Prompt Library 2026》§02「GSAP scroll-triggered storytelling」（https://seoaeo.lovable.app/prompts，2026-12-04 打开全文核对；站上公开的 copy-ready 英文提示词原文，按统一格式整理）"
}
```

#### Vibran：去卡片化分区 Fewer Cards (`detail-decard-sections`)

```json
{
 "id": "detail-decard-sections",
 "title": "Vibran：去卡片化分区 Fewer Cards",
 "category": "细节优化",
 "styles": [
  "去卡片化",
  "列表",
  "克制"
 ],
 "scenario": "页面到处是三张一模一样的卡片、一看就是 AI 生成的模板，想让分区看起来像有人做过取舍时",
 "prompt": "Turn the services section into a list with the name, one line of description and the price, with no cards and no icons. Keep cards only in the pricing section. Remove the shadow from blocks that aren't clickable. A card is for making one item stand out — lists, tables and plain text handle most sections and look like someone made a decision.",
 "prompt_zh": "去卡片化分区：服务区改成名称+一句话描述+价格的纯列表、去掉图标，卡片只留给真正需要突出的定价区，不可点的区块去掉阴影。",
 "tools": [
  "Lovable",
  "v0",
  "Cursor"
 ],
 "added_at": "2026-12-04T09:15:00+08:00",
 "source": "Vibran《How to make your Lovable site look good (and not AI-generated)》第 8 条「Fewer cards」（https://vibran.dev/en/blog/make-lovable-site-look-good/，2026-11-28 发布，2026-12-04 打开全文核对；站上公开的修复提示词原文，按统一格式整理；与正式库 detail-card-three-fixes 不同，后者是改良单张数据卡片）"
}
```

## 2026-12-05 · Motion Library 收集（5 条进待验证区）
- 原文/链接：https://kittenjam-motion-library.vercel.app/fx/47/、/fx/46/、/fx/45/、/fx/44/、/fx/42/（2026-12-05 已打开详情页核对原文）
- 状态：2026-12-05 已核对上述五页正文，点「複製 AI 提示詞」取原文（原文繁体中文照录）；与正式库 105 条 + 待验证区 142 条逐一去重：穿越放大与待验证区 ml-zoom-through-text（穿字縮放）不同，后者是滚动驱动放大穿过字母间隙，前者是自动定时逐词放大冲进画面再淡出；逐字敲擊与待验证区 ml-split-rise（逐字升起）不同，前者是逐字从上方砸下、落下压缩再回弹，后者是逐字从下方升起；衝擊放大与待验证区 ml-text-stamp（印章）不同，前者是从深处冲出带 4 层残影，后者是盖下定格；擠壓彈跳与待验证区 ml-jelly-button（果冻弹跳按钮）不同，前者是文字压扁弹起切换，后者是按钮本体弹跳；動態堆疊与正式库 detail-staggered-entrance（错开入场）不同，前者是三行词从左/右/下方旋转飞入叠成居中排版、中间行强调色。No.047/046/045/044/042 五页均注明参考来源 @ai_tjb「文字動態效果」（Threads），已记入条目来源。候选：No.041 文字爆開留待下轮。

### 本批新增待验证条目（5 条）

#### Motion Library：擠壓彈跳 Text Squeeze (`ml-text-squeeze`)

```json
{
 "id": "ml-text-squeeze",
 "title": "Motion Library：擠壓彈跳 Text Squeeze",
 "category": "细节优化",
 "styles": [
  "擠壓彈跳",
  "动效",
  "文字切换"
 ],
 "scenario": "想让标题词像橡皮一样压扁再弹起切换，带弹性节奏感时",
 "prompt": "文字像橡皮一樣被壓扁成一條線，再彈起拉高、回彈定位，停住後又壓扁，壓到最扁時換成下一個詞。約 1.5 秒一輪，彈性切換。",
 "prompt_zh": "擠壓彈跳：文字像橡皮一样压扁成一条线，再弹起拉高、回弹定位，停住后又压扁，压到最扁时换成下一个词，约 1.5 秒一轮，弹性切换。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T08:05:00+08:00",
 "source": "Motion Library No.047 擠壓彈跳 Text Squeeze（https://kittenjam-motion-library.vercel.app/fx/47/，2026-12-05 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：穿越放大 Text Zoom Through (`ml-text-zoom-through`)

```json
{
 "id": "ml-text-zoom-through",
 "title": "Motion Library：穿越放大 Text Zoom Through",
 "category": "细节优化",
 "styles": [
  "穿越放大",
  "动效",
  "文字切换"
 ],
 "scenario": "想让标题词逐个放大冲进画面再淡出、像镜头冲进字里时",
 "prompt": "詞彙從小放大到正常尺寸，接著加速放大到填滿畫面並淡出，像鏡頭衝進字裡，下一個詞隨即從遠處出現接上。每個詞約 1.2 秒。",
 "prompt_zh": "穿越放大：词从小放大到正常尺寸，再加速放大填满画面淡出，像镜头冲进字里，下一个词随即从远处出现接上，每个词约 1.2 秒。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T08:05:00+08:00",
 "source": "Motion Library No.046 穿越放大 Text Zoom Through（https://kittenjam-motion-library.vercel.app/fx/46/，2026-12-05 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：動態堆疊 Kinetic Stack (`ml-kinetic-stack`)

```json
{
 "id": "ml-kinetic-stack",
 "title": "Motion Library：動態堆疊 Kinetic Stack",
 "category": "细节优化",
 "styles": [
  "動態堆疊",
  "动效",
  "文字进场"
 ],
 "scenario": "想让三行标题词从不同方向旋转飞入、叠成一组居中排版，带 MV 歌词感时",
 "prompt": "三行詞彙分別從左、右、下方旋轉飛入，依序疊成一組置中排版，每行字級不同、中間那行用強調色，停留後一起淡出。約 3.4 秒一輪，MV 歌詞感。",
 "prompt_zh": "動態堆疊：三行词分别从左、右、下方旋转飞入，依序叠成一组居中排版，每行字级不同、中间行用强调色，停留后一起淡出，约 3.4 秒一轮，MV 歌词感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T08:05:00+08:00",
 "source": "Motion Library No.045 動態堆疊 Kinetic Stack（https://kittenjam-motion-library.vercel.app/fx/45/，2026-12-05 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：衝擊放大 Punch Zoom (`ml-punch-zoom`)

```json
{
 "id": "ml-punch-zoom",
 "title": "Motion Library：衝擊放大 Punch Zoom",
 "category": "细节优化",
 "styles": [
  "衝擊放大",
  "动效",
  "文字进场"
 ],
 "scenario": "想让标题从画面深处高速冲出、拖着残影回弹定位，作开场强调时",
 "prompt": "文字從畫面深處（極小、模糊）高速衝向前方並略微放大過頭再回彈定位，後方拖著 4 層半透明殘影。約 2.2 秒一輪，開場強調感。",
 "prompt_zh": "衝擊放大：文字从画面深处（极小、模糊）高速冲向前方，略微放大过头再回弹定位，后方拖着 4 层半透明残影，约 2.2 秒一轮，开场强调感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T08:05:00+08:00",
 "source": "Motion Library No.044 衝擊放大 Punch Zoom（https://kittenjam-motion-library.vercel.app/fx/44/，2026-12-05 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：逐字敲擊 Letter Sequence (`ml-letter-sequence`)

```json
{
 "id": "ml-letter-sequence",
 "title": "Motion Library：逐字敲擊 Letter Sequence",
 "category": "细节优化",
 "styles": [
  "逐字敲擊",
  "动效",
  "文字进场"
 ],
 "scenario": "想让标题一个字一个字从上方砸下来定位，带敲击节奏感时",
 "prompt": "文字一個字一個字從上方大尺寸砸下來定位，每個字落下時略微壓縮再回彈，依序間隔約 0.2 秒，全部出現後一起淡出。約 3 秒一輪。",
 "prompt_zh": "逐字敲擊：文字一个字一个字从上方大尺寸砸下来定位，每个字落下时略微压缩再回弹，依序间隔约 0.2 秒，全部出现后一起淡出，约 3 秒一轮。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T08:05:00+08:00",
 "source": "Motion Library No.042 逐字敲擊 Letter Sequence（https://kittenjam-motion-library.vercel.app/fx/42/，2026-12-05 打开详情页点「複製 AI 提示詞」取原文；原文为繁体中文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```


## 2026-12-05 · Motion Library 收集（5 条进待验证区）
- 原文/链接：https://motion.kittenjam.com/en/fx/41/、/fx/40/、/fx/39/、/fx/38/、/fx/37/（2026-12-05 已打开详情页核对 AI prompt 英文原文）
- 状态：2026-12-05 已核对上述五页正文，AI prompt 英文原文照录；与正式库 105 条 + 待验证区 147 条逐一去重：文字爆開与待验证区 ml-punch-zoom（衝擊放大）不同，前者是 0→1.25 倍回落加一圈短线从中心迸发，后者是从深处冲出带 4 层残影；輕柔漂浮与库内无同类缓慢漂移待机循环条目；崩塌墜落与待验证区 ml-letter-sequence（逐字敲擊）不同，前者是退场向（逐字倾斜、重力下坠旋转淡出再落回重组），后者是入场向（从上方砸下、压缩回弹）；字體拼貼与待验证区 ml-grid-stagger（格狀擴散）不同，前者是 8 字 4×2 格、每字一种字体逐格反色点亮，后者是同一字符 10×5 格、中心向外波纹缩放旋转；字母聚合与待验证区 ml-split-rise（逐字升起）不同，前者是字母从四周旋转飞入、模糊放大落位、停顿后又散开，后者是逐字从下方升起。No.041 注明参考来源 @ai_tjb「文字動態效果」（Threads），No.040/039/038/037 注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），已记入条目来源。候选：No.036 留待下轮。

### 本批新增待验证条目（5 条）

#### Motion Library：文字爆開 Word Burst (`ml-word-burst`)

```json
{
 "id": "ml-word-burst",
 "title": "Motion Library：文字爆開 Word Burst",
 "category": "细节优化",
 "styles": [
  "文字爆開",
  "动效",
  "强调"
 ],
 "scenario": "想让标题词带一声“砰”的强调感、突出关键词时",
 "prompt": "The text pops from 0 up to 1.25× and settles back to normal size, while a ring of short lines bursts out from the center and fades away. About 1.8 s per loop, for emphasis and highlights.",
 "prompt_zh": "文字爆開：文字从 0 弹到 1.25 倍再回落定型，同时一圈短线从中心迸发散开淡出，约 1.8 秒一轮，用于强调与高亮。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T09:12:00+08:00",
 "source": "Motion Library No.041 文字爆開 Word Burst（https://motion.kittenjam.com/en/fx/41/，2026-12-05 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_tjb「文字動態效果」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：輕柔漂浮 Float Drift (`ml-float-drift`)

```json
{
 "id": "ml-float-drift",
 "title": "Motion Library：輕柔漂浮 Float Drift",
 "category": "细节优化",
 "styles": [
  "輕柔漂浮",
  "动效",
  "氛围"
 ],
 "scenario": "想让标题字像羽毛一样轻柔漂浮、营造舒缓梦幻氛围时",
 "prompt": "Each letter drifts slowly up, down and sideways at its own speed with a slight rotation and a soft glow, light as a feather. About 3–4.5 s per loop per letter, soothing and dreamy.",
 "prompt_zh": "輕柔漂浮：每个字母以各自速度缓慢上下左右漂移、带轻微旋转与柔光，像羽毛一样轻，单字母约 3–4.5 秒一轮，舒缓梦幻。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T09:12:00+08:00",
 "source": "Motion Library No.040 輕柔漂浮 Float Drift（https://motion.kittenjam.com/en/fx/40/，2026-12-05 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：崩塌墜落 Crumble Down (`ml-crumble-down`)

```json
{
 "id": "ml-crumble-down",
 "title": "Motion Library：崩塌墜落 Crumble Down",
 "category": "细节优化",
 "styles": [
  "崩塌墜落",
  "动效",
  "退场"
 ],
 "scenario": "想让标题字逐字倾斜崩塌坠落、收尾带转折感时",
 "prompt": "Each letter first tilts slightly, then one after another they collapse, accelerating downward under gravity while spinning and fading out, and later drop back into place from above to reassemble. About 3.4 s per loop, an ending feel.",
 "prompt_zh": "崩塌墜落：字母先微微倾斜，再逐个在重力下加速下坠、旋转淡出，随后从上方落回原位重组，约 3.4 秒一轮，收尾感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T09:12:00+08:00",
 "source": "Motion Library No.039 崩塌墜落 Crumble Down（https://motion.kittenjam.com/en/fx/39/，2026-12-05 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：字體拼貼 Text Mosaic (`ml-text-mosaic`)

```json
{
 "id": "ml-text-mosaic",
 "title": "Motion Library：字體拼貼 Text Mosaic",
 "category": "细节优化",
 "styles": [
  "字體拼貼",
  "动效",
  "字体展示"
 ],
 "scenario": "想用不同字体轮流点亮、做字体样品式展示时",
 "prompt": "8 characters in a 4×2 grid, each in a different typeface (sans, serif, bitmap, rounded, brush, etc.), light up inverted one cell at a time with a slight scale-up, then dim again. About 3.2 s per loop.",
 "prompt_zh": "字體拼貼：8 个字符排成 4×2 格，每字一种字体（无衬线/衬线/点阵/圆体/手写等），逐格反色点亮微放大再暗下，约 3.2 秒一轮。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T09:12:00+08:00",
 "source": "Motion Library No.038 字體拼貼 Text Mosaic（https://motion.kittenjam.com/en/fx/38/，2026-12-05 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：字母聚合 Letter Assemble (`ml-letter-assemble`)

```json
{
 "id": "ml-letter-assemble",
 "title": "Motion Library：字母聚合 Letter Assemble",
 "category": "细节优化",
 "styles": [
  "字母聚合",
  "动效",
  "标题入场"
 ],
 "scenario": "想让标题字母从四周旋转飞入聚合、做开场标题时",
 "prompt": "Each letter flies in from around the screen, spinning, blurred and enlarged, and one by one settles into place and sharpens; after a pause they scatter again. About 3.2 s per loop, a headline intro.",
 "prompt_zh": "字母聚合：字母从屏幕四周旋转飞入、带模糊与放大，逐个落位变清晰，停顿后又散开，约 3.2 秒一轮，标题开场。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-05T09:12:00+08:00",
 "source": "Motion Library No.037 字母聚合 Letter Assemble（https://motion.kittenjam.com/en/fx/37/，2026-12-05 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```


## 2026-12-06 · Motion Library 收集（5 条进待验证区）
- 原文/链接：https://motion.kittenjam.com/en/fx/36/、/fx/35/、/fx/34/、/fx/33/、/fx/32/（2026-12-06 已打开详情页核对 AI prompt 英文原文）
- 状态：2026-12-06 已核对上述五页正文，AI prompt 英文原文照录；与正式库 105 条 + 待验证区 152 条逐一去重：墨水暈染与待验证区 ml-text-stamp（印章，盖下定格）不同，前者是墨渍模糊洇开再收紧成清晰字形、停留后又洇开消失；彈性波浪拉伸与待验证区 ml-split-rise（逐字升起）不同，前者是字母纵向拉伸到约 1.7 倍再横向收窄回弹的波浪循环，后者是逐字从下方升起；抖動平復与正式库 detail-tabular-nums（等宽数字防抖动静态规则）角度不同；文字螺旋与待验证区 spt-card-arrangements（空间卡片编排，含卡片螺旋排布）不同，前者是文字沿螺旋线排布旋转，后者是卡片沿螺旋路径排布；字母洗牌与待验证区 ml-letter-sequence（逐字敲擊）不同，前者是字母原地随机互换再复位，后者是逐字从上方砸下。五页均注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），已记入条目来源。候选：No.031 留待下轮。

### 本批新增待验证条目（5 条）

#### Motion Library：墨水暈染 Ink Bleed (`ml-ink-bleed`)

```json
{
 "id": "ml-ink-bleed",
 "title": "Motion Library：墨水暈染 Ink Bleed",
 "category": "细节优化",
 "styles": [
  "墨水暈染",
  "动效",
  "文字进场"
 ],
 "scenario": "想让标题像毛笔字一样洇开显现、带日式手写感时",
 "prompt": "Like ink dropped on paper, each letter starts as a blurry, spreading blot and gradually tightens into a sharp, clear shape, holds, then bleeds out and disappears, with letters staggered. About 3.4 s per loop, a Japanese brush-written feel.",
 "prompt_zh": "墨水暈染：字母先是一团模糊洇开的墨渍，逐渐收紧成清晰锐利的字形，停留后又洇开消失，逐字错开，约 3.4 秒一轮，日式毛笔手写感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T08:05:00+08:00",
 "source": "Motion Library No.036 墨水暈染 Ink Bleed（https://motion.kittenjam.com/en/fx/36/，2026-12-06 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：彈性波浪拉伸 Elastic Wave Stretch (`ml-elastic-wave`)

```json
{
 "id": "ml-elastic-wave",
 "title": "Motion Library：彈性波浪拉伸 Elastic Wave Stretch",
 "category": "细节优化",
 "styles": [
  "彈性波浪拉伸",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题字母像波浪一样依次拉伸回弹、带流行音乐节奏感时",
 "prompt": "Anchored at the bottom, letters stretch vertically to about 1.7× in sequence and spring back while narrowing horizontally, forming an elastic wave; the last letter uses the accent color. About 1.3 s per wave, a pop-music feel.",
 "prompt_zh": "彈性波浪拉伸：字母底部固定、依次纵向拉伸到约 1.7 倍再横向收窄回弹，形成一道弹性波浪，末字母用强调色，约 1.3 秒一波，流行音乐感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T08:05:00+08:00",
 "source": "Motion Library No.035 彈性波浪拉伸 Elastic Wave Stretch（https://motion.kittenjam.com/en/fx/35/，2026-12-06 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：抖動平復 Jitter Settle (`ml-jitter-settle`)

```json
{
 "id": "ml-jitter-settle",
 "title": "Motion Library：抖動平復 Jitter Settle",
 "category": "细节优化",
 "styles": [
  "抖動平復",
  "动效",
  "强调"
 ],
 "scenario": "想让标题先剧烈抖动再慢慢平复、制造受惊紧张感时",
 "prompt": "The text starts shaking violently up, down and sideways with some rotation; the shaking gradually dies down until it settles, holds for a moment, then trembles again. About 2.4 s per loop, a startled, tense feel.",
 "prompt_zh": "抖動平復：文字先上下左右剧烈抖动带旋转，抖动逐渐衰减直至静止，停留片刻后再颤动，约 2.4 秒一轮，受惊紧张感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T08:05:00+08:00",
 "source": "Motion Library No.034 抖動平復 Jitter Settle（https://motion.kittenjam.com/en/fx/34/，2026-12-06 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：文字螺旋 Text Spiral (`ml-text-spiral`)

```json
{
 "id": "ml-text-spiral",
 "title": "Motion Library：文字螺旋 Text Spiral",
 "category": "细节优化",
 "styles": [
  "文字螺旋",
  "动效",
  "背景装饰"
 ],
 "scenario": "想让文字沿螺旋排布旋转、营造奇幻吸入感时（背景装饰/转场）",
 "prompt": "Text is laid out along a spiral, small at the center and growing larger outward; the whole spiral keeps rotating while the letters' opacity pulses in turn. About 9 s per rotation, a fantasy feel of being drawn in.",
 "prompt_zh": "文字螺旋：文字沿螺旋线排布、中心小、外圈大，整个螺旋持续旋转、字母透明度依次脉动，约 9 秒一转，奇幻吸入感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T08:05:00+08:00",
 "source": "Motion Library No.033 文字螺旋 Text Spiral（https://motion.kittenjam.com/en/fx/33/，2026-12-06 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：字母洗牌 Shuffle Letters (`ml-shuffle-letters`)

```json
{
 "id": "ml-shuffle-letters",
 "title": "Motion Library：字母洗牌 Shuffle Letters",
 "category": "细节优化",
 "styles": [
  "字母洗牌",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题字母像洗牌一样随机互换再归位、带游戏解谜感时",
 "prompt": "The letters swap places at random with a bit of bounce and tilt, shuffle a few times in a row, then settle back into order; after a pause the shuffling starts again. About 0.6 s per swap, a game / puzzle feel.",
 "prompt_zh": "字母洗牌：字母随机互换位置、带弹跳与倾斜，连续洗几次后复位归序，停顿后再洗，单次互换约 0.6 秒，游戏/解谜感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T08:05:00+08:00",
 "source": "Motion Library No.032 字母洗牌 Shuffle Letters（https://motion.kittenjam.com/en/fx/32/，2026-12-06 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-06 · 公开渠道收集（BrowserMoon Lovable 提示词库 / The Surface Book 风格手册）

- 原文/链接：https://www.browsermoon.com/lovable-prompts（2026-12-06 打开核对：等候名单/作品集/应用落地页三节的页面构成与全站通用设计规则已核实；各节完整提示词原文在站内模板授权后，不可见，按主题原创同类收集）；https://playful-mermaid-5051e5.netlify.app/（2026-12-06 打开核对：十风格对照表、Golden Prompt Formula 八要素、风格混搭 70/30 规则已核实；各风格章节的可粘贴提示词原文未在抓取文本中显示，按主题原创同类收集）
- 状态：本轮 5 条均为「同类收集，非原作摘录」；与正式库 109 条及待验证区去重（避开已有的 AI 产品落地页、SaaS 定价页、拟态音乐播放器、黏土拟态落地页等同场景同风格条目；fin-portfolio-dashboard 是金融投资组合仪表盘，与设计师作品集网站场景不同）
- 已处理：5 条进待验证区，待生成验证通过后才移入 prompts.json

#### 等候名单落地页 (`landing-waitlist`)

```json
{
 "id": "landing-waitlist",
 "title": "等候名单落地页",
 "category": "落地页官网",
 "styles": [
  "等候名单",
  "上线预热",
  "邮件收集"
 ],
 "scenario": "产品上线前要收等候名单、带推荐分享插队时",
 "prompt": "Build a pre-launch waitlist landing page for [product name], launching [launch date]. Sections in order: 1) Hero with product name, one-line value proposition, launch date and an email capture form with a single input and button; 2) Product preview — one screenshot or short loop showing the core screen; 3) Three benefits, one line each; 4) Referral block: after signup show the user's queue position and a shareable referral link that moves them up the list; 5) Minimal footer. Design rules: one accent color only, generous white space, body text at least 15px, layout works at 375px wide with no horizontal scroll. Build in React with Tailwind CSS, store each signup (email, source page, signup date) in Supabase. Build the first version now, then wait for my feedback. Do not add pages I did not ask for.",
 "prompt_zh": "等候名单落地页：Hero 一句话价值主张 + 上线日期 + 邮箱收集表单，产品预览、三条卖点、注册后显示排队名次与推荐链接（分享可插队），单强调色、留白充足、375px 不横向滚动，表单接 Supabase 存邮箱/来源/日期。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T09:15:00+08:00",
 "source": "BrowserMoon《Best Lovable Prompts》Waitlist landing page 一节（https://www.browsermoon.com/lovable-prompts，2026-12-06 打开核对页面构成：email capture、product preview、referral share link，以及全站通用规则：单强调色、正文至少 15px、375px 不横向滚动、React + Tailwind + Supabase 存邮箱/来源/日期；完整提示词原文在站内模板授权后、未见原文，同类收集，非原作摘录）"
}
```

#### 设计师作品集网站 (`landing-portfolio-designer`)

```json
{
 "id": "landing-portfolio-designer",
 "title": "设计师作品集网站",
 "category": "落地页官网",
 "styles": [
  "作品集",
  "个人品牌",
  "案例展示"
 ],
 "scenario": "设计师/开发者要做带案例详情页的个人作品集站时",
 "prompt": "Build a portfolio website for [name], a [role] who wants [type of client or job]. Sections in order: 1) Hero with name, role in one line, and two CTAs — View work and Contact; 2) Selected work grid of 6 projects, each card with cover image, title, one-line outcome and tags; 3) Case study template: clicking a project opens a detail page with problem, process, outcome and 3–5 visuals; 4) About section with photo, short bio and tool stack; 5) Contact section with form (name, email, project type, message) and social links. Design rules: one accent color, generous white space, body text at least 15px, works at 375px wide with no horizontal scroll. Build in React with Tailwind CSS. Build the first version now, then wait for my feedback. Do not add pages I did not ask for.",
 "prompt_zh": "设计师作品集站：Hero 姓名 + 一句话定位 + 双 CTA，6 个项目网格（封面 + 成果一句话 + 标签），点进案例详情页（问题/过程/成果 + 配图），关于 + 工具栈、联系表单，单强调色、375px 不横向滚动。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T09:15:00+08:00",
 "source": "BrowserMoon《Best Lovable Prompts》Portfolio website 一节（https://www.browsermoon.com/lovable-prompts，2026-12-06 打开核对页面构成：project grid、case study pages、about section、contact form；完整提示词原文在站内模板授权后、未见原文，同类收集，非原作摘录）"
}
```

#### 移动应用落地页·3D 手机样机 (`landing-app-3d-mockup`)

```json
{
 "id": "landing-app-3d-mockup",
 "title": "移动应用落地页·3D 手机样机",
 "category": "落地页官网",
 "styles": [
  "应用落地页",
  "3D 样机",
  "App Store"
 ],
 "scenario": "要给移动 App 做带 3D 手机样机的下载落地页时",
 "prompt": "Build a landing page for [app name], a mobile app that helps [audience] [main outcome]. Sections in order: 1) Hero with app name, one-line benefit, App Store and Google Play buttons, and a 3D phone mockup floating at a slight angle showing the app's main screen; 2) Feature screens: 3 phone mockups in a row, each with a caption naming one feature; 3) How it works in 3 steps; 4) Reviews: 3 short quotes with names and star ratings; 5) Final download band repeating both store buttons. Design rules: one accent color, generous white space, body text at least 15px, works at 375px wide with no horizontal scroll. Build in React with Tailwind CSS. Build the first version now, then wait for my feedback. Do not add pages I did not ask for.",
 "prompt_zh": "移动应用落地页：Hero 一句话卖点 + 双商店按钮 + 斜置 3D 手机样机展示主界面，三屏功能展示、三步使用流程、三条带星级评价、结尾下载带，单强调色、375px 不横向滚动。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T09:15:00+08:00",
 "source": "BrowserMoon《Best Lovable Prompts》App landing page 一节（https://www.browsermoon.com/lovable-prompts，2026-12-06 打开核对页面构成：3D phone mockups、feature screens、reviews、App Store and Google Play buttons；完整提示词原文在站内模板授权后、未见原文，同类收集，非原作摘录）"
}
```

#### 拟物风落地页 (`style-skeuomorphism`)

```json
{
 "id": "style-skeuomorphism",
 "title": "拟物风落地页",
 "category": "落地页官网",
 "styles": [
  "拟物风",
  "复古",
  "质感"
 ],
 "scenario": "想给音频工具/计算器/复古手作品牌做逼真质感页面时",
 "prompt": "You are a senior UI/UX designer and frontend developer. Build a landing page for [product] in a skeuomorphic style: controls and surfaces should look like real physical objects — brushed metal, stitched leather, wood grain, glass dials and chunky toggle switches with real shadows and highlights. Colors: a warm, material palette drawn from the object itself (e.g. dark walnut #3B2A20, brushed steel #9AA3AD, brass accent #C9A227), no flat purple-blue gradient. Typography: one sturdy serif or humanist sans for headings, one readable sans for body. Sections: hero, features, pricing, testimonials, CTA, footer. Interactions: buttons press down with an inset shadow, knobs and dials rotate on drag, cards lift 6px on hover with a 250ms ease. Build textures from CSS gradients and SVG, not heavy images. Output: single HTML file, mobile-first, WCAG AA contrast, respect prefers-reduced-motion. Best for audio apps, calculators, retro and craft brands, and games.",
 "prompt_zh": "拟物风落地页：按钮/旋钮/开关做成逼真实物（拉丝金属、缝线皮革、木纹、玻璃表盘），带真实阴影高光，按下有内陷阴影、旋钮可拖动旋转，纹理用 CSS 渐变与 SVG 做、不用重图片，暖色材质配色，适合音频工具、计算器、复古手作品牌与游戏。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T09:15:00+08:00",
 "source": "The Surface Book《The Surface Book》（https://playful-mermaid-5051e5.netlify.app/，2026-12-06 打开核对：十风格对照表拟物风定义（Real, tactile, nostalgic；Audio apps, calculators, retro and craft brands, games）、Golden Prompt Formula 八要素、纹理用 CSS 渐变与 SVG 的性能规则已核实；各风格章节的可粘贴提示词原文未在抓取文本中显示，同类收集，非原作摘录）"
}
```

#### 极繁主义落地页 (`style-maximalism`)

```json
{
 "id": "style-maximalism",
 "title": "极繁主义落地页",
 "category": "落地页官网",
 "styles": [
  "极繁主义",
  "撞色",
  "大胆"
 ],
 "scenario": "想给时装/音乐节/娱乐工作室做高能量 loud 页面时",
 "prompt": "You are a senior UI/UX designer and frontend developer. Build a landing page for [product] in a maximalist style: loud and energetic — clashing saturated colors, oversized display type, layered patterns, stickers, marquees and overlapping collage imagery filling every corner. Colors: three or four saturated hues from one bold palette (e.g. hot pink #FF2E88, acid yellow #FFE600, electric blue #2B4CFF on near-black #111111), no muted neutrals. Typography: one extra-bold display face for huge headlines, one plain sans for body, with solid backing panels behind every block of text so it stays readable. Sections: hero, features, pricing, testimonials, CTA, footer. Interactions: a slow marquee strip, hover states that swap colors, stickers that tilt on hover. Keep layers fewer on mobile and check contrast. Output: single HTML file, mobile-first, WCAG AA contrast, respect prefers-reduced-motion. Best for fashion, festivals, entertainment and studios.",
 "prompt_zh": "极繁主义落地页：高饱和撞色、超大标题字、层叠图案贴纸、跑马灯与拼贴图塞满画面，每段文字下垫实色底板保证可读，移动端减层，适合时装、音乐节、娱乐工作室。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-06T09:15:00+08:00",
 "source": "The Surface Book《The Surface Book》（https://playful-mermaid-5051e5.netlify.app/，2026-12-06 打开核对：十风格对照表极繁主义定义（Loud, energetic；Fashion, festivals, entertainment, studios）、文字下垫实色底板与移动端减层的无障碍规则、Golden Prompt Formula 八要素已核实；各风格章节的可粘贴提示词原文未在抓取文本中显示，同类收集，非原作摘录）"
}
```
#### Motion Library：∞ 軌道 Roller Path (`ml-roller-path`)

```json
{
 "id": "ml-roller-path",
 "title": "Motion Library：∞ 軌道 Roller Path",
 "category": "细节优化",
 "styles": [
  "∞ 軌道",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题文字沿无限符号轨道首尾相接奔跑、营造欢乐疾走感时（背景装饰/循环待机）",
 "prompt": "Letters run one after another along a dashed “∞”-shaped track, turning to face their direction of travel, nose to tail like a little convoy. About 4.5 s per lap, fun and fast.",
 "prompt_zh": "∞ 轨道：每个字沿 ∞ 形虚线轨道依序奔跑、随行进方向转向、首尾相接如小车队，约 4.5 秒绕一圈，欢乐疾走感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-07T08:05:00+08:00",
 "source": "Motion Library No.031 ∞ 軌道 Roller Path（https://motion.kittenjam.com/en/fx/31/，2026-12-07 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：棋盤翻轉 Checker Words (`ml-checker-words`)

```json
{
 "id": "ml-checker-words",
 "title": "Motion Library：棋盤翻轉 Checker Words",
 "category": "细节优化",
 "styles": [
  "棋盤翻轉",
  "动效",
  "背景装饰"
 ],
 "scenario": "想用棋盘格翻牌波浪做花纹背景、带节奏感时（背景装饰/循环待机）",
 "prompt": "The same character fills a 10×4 checkerboard of alternating dark and light squares, flipping around the Y axis from top-left to bottom-right to form a diagonal wave of flipping tiles. About 2.6 s per loop, a patterned background.",
 "prompt_zh": "棋盘翻转：同一字排成 10×4 棋盘格、深浅方块交错，自左上至右下依 Y 轴翻转、形成斜向翻牌波浪，约 2.6 秒一轮，花纹背景感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-07T08:05:00+08:00",
 "source": "Motion Library No.030 棋盤翻轉 Checker Words（https://motion.kittenjam.com/en/fx/30/，2026-12-07 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：殘影疾走 Blur Trail (`ml-blur-trail`)

```json
{
 "id": "ml-blur-trail",
 "title": "Motion Library：殘影疾走 Blur Trail",
 "category": "细节优化",
 "styles": [
  "殘影疾走",
  "动效",
  "文字进场"
 ],
 "scenario": "想让标题带残影高速冲进冲出、营造速度感时（文字进场/转场切换）",
 "prompt": "The text races in from off-screen left to the center with an italic slant, stops briefly, then dashes out to the right, trailing 4 semi-transparent blurred afterimages while horizontal speed lines flash in the background. About 2.6 s per loop, a sense of speed.",
 "prompt_zh": "残影疾走：文字自画面左外高速冲进中央带斜体倾斜、短暂停住后冲出右侧，后方拖 4 层半透明模糊残影、背景闪过横向速度线，约 2.6 秒一轮，疾走感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-07T08:05:00+08:00",
 "source": "Motion Library No.029 殘影疾走 Blur Trail（https://motion.kittenjam.com/en/fx/29/，2026-12-07 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：圓環換字 Rotating Words (`ml-rotating-words`)

```json
{
 "id": "ml-rotating-words",
 "title": "Motion Library：圓環換字 Rotating Words",
 "category": "细节优化",
 "styles": [
  "圓環換字",
  "动效",
  "文字切换"
 ],
 "scenario": "想在圆环中循环切换单字（如四季/数字/品牌词）时（文字切换/品牌展示）",
 "prompt": "The character in a central rounded square switches in sequence (e.g. spring → summer → autumn → winter), flipping vertically on each switch, while a ring of text slowly rotates around it. Switches about every 1.3 s.",
 "prompt_zh": "圆环换字：中央圆角方块内的字依序切换（春→夏→秋→冬）、每次切换上下翻转，周围一圈文字环持续慢转，约 1.3 秒切换一次。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-07T08:05:00+08:00",
 "source": "Motion Library No.028 圓環換字 Rotating Words（https://motion.kittenjam.com/en/fx/28/，2026-12-07 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：像素溶解 Pixel Dissolve (`ml-pixel-dissolve`)

```json
{
 "id": "ml-pixel-dissolve",
 "title": "Motion Library：像素溶解 Pixel Dissolve",
 "category": "细节优化",
 "styles": [
  "像素溶解",
  "动效",
  "文字退场"
 ],
 "scenario": "想让文字化成方块溶解消失再复原、带数位感时（文字退场/转场切换）",
 "prompt": "Small squares cover the text, appearing one by one at random to hide it, then disappearing one by one to reveal it again, with a few accent-colored squares mixed in, like a pixel dissolve. About 3 s per loop, digital.",
 "prompt_zh": "像素溶解：文字上方覆盖小方格、随机一格格出现把文字遮掉、再一格格消失让文字回来，夹杂少数强调色方块，像像素溶解，约 3 秒一轮，数位感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-07T08:05:00+08:00",
 "source": "Motion Library No.027 像素溶解 Pixel Dissolve（https://motion.kittenjam.com/en/fx/27/，2026-12-07 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-07 · 公开渠道收集（DEV.to 步行导览完整提示词 + Codex Design 落地页提示词组）

- 原文/链接：https://dev.to/pixilens_photography_9050/draw-a-route-line-on-scroll-build-this-walking-tours-site-with-ai-3880（2026-12-07 打开核对：Websiteprompts.ai 原发布步行导览站完整提示词，设计系统色值、字体层级、11 节构成、滚动路线线动效与响应式规则已核实）；https://codexdesign.io/prompts/landing-page（2026-12-07 打开核对：8 条 Codex 落地页提示词，Hero 三方向、功能区真实内容、390px 移动检查、去模板化审稿四节原文已核实）
- 状态：本轮 5 条均为按统一格式改写整理，非逐字摘录；与正式库 113 条及待验证区逐一去重：滚动路线线与现有落地页条目均不同（唯一用滚动绘线代替地图的签名动效）；Hero 三方向是“同文案三风格并排比选”的方法类提示词，与 landing-ai-product（单 Hero 生成）不同；功能区真实内容是改写类提示词（具体标题+数字+产品小图、禁用彩色圆圈图标），与 landing-bento-grid（版式）不同；390px 移动检查是定稿后检查类提示词，库内无同类；去模板化审稿是“找出 AI 味并修最明显的五处”的审稿类提示词，与 detail-feizhang-deai-four（四条设计规则）角度不同。定价页月/年切换未收：正式库 landing-pricing-saas 已含同款切换与 Most Popular 高亮。
- 已处理：5 条进待验证区，待生成验证通过后才移入 prompts.json

#### 滚动路线线步行导览站 (`landing-scroll-route-line`)

```json
{
 "id": "landing-scroll-route-line",
 "title": "滚动路线线步行导览站",
 "category": "落地页官网",
 "styles": [
  "滚动路线线",
  "编辑风",
  "陶土色"
 ],
 "scenario": "本地步行导览/城市漫步类网站，想用随滚动绘出的路线线代替地图展示行程时",
 "prompt": "Build a single-page walking tours website for a small local tour company in React + Vite + TypeScript + Tailwind CSS + Framer Motion, no component libraries, no map library, no carousel. Design tokens: paper #FAFAF7, ink #1D1B19, one terracotta accent #A6481F, limestone surface #EFE9E2, muted #5C554F; every text color at least 4.5:1 contrast, nothing under 14px; photos 8px radius, nothing else rounded. Typography: Epilogue 800 display clamp(48px, 8vw, 132px) line-height 0.95, Figtree 400 body 18px line-height 1.6. No filled buttons or pills: every call to action is an underlined text link with a 3px terracotta underline and an arrow that moves 4px right on hover. Sections in order: sticky 72px navbar, asymmetric hero with a tall photo covering the right 58% and the display headline overlapping its left edge on a paper background, one big idea sentence with one word in terracotta, three alternating walk rows, then the signature route section: seven stops in a single column with a dotted terracotta line that draws itself down the left as you scroll, a small terracotta circle filling at each stop — it replaces a map. Then a full terracotta meeting-point section with white text, three guide portraits, a staggered four-photo gallery, three stacked quotes, good-to-know facts, and a one-row footer. Motion: hero lines slide up 24px and fade in 0.6s staggered 0.1s, photos fade up 20px on entering view, and respect prefers-reduced-motion by showing the route line complete. Mobile under 768px: hero photo full width first with the heading overlapping its bottom edge by 48px, walk rows stack, guides scroll sideways, gallery becomes one column. Never use gradients, glow, glassmorphism, icon grids, star ratings, or lorem ipsum.",
 "prompt_zh": "滚动路线线步行导览站：米白纸面 + 炭黑墨色 + 单一陶土强调色，无填充按钮全用下划线文字链接，不对称 Hero 大图占右 58%，七站行程单列排布、左侧一条陶土虚线随滚动自绘、每站圆点逐个点亮代替地图，移动端 Hero 图置顶、标题压图底 48px。",
 "tools": [
  "v0",
  "Lovable",
  "Bolt"
 ],
 "added_at": "2026-12-07T09:20:00+08:00",
 "source": "DEV.to《Draw a Route Line on Scroll: Build This Walking Tours Site with AI》（https://dev.to/pixilens_photography_9050/draw-a-route-line-on-scroll-build-this-walking-tours-site-with-ai-3880，2026-12-07 打开核对全文：原发布于 Websiteprompts.ai 的 Ginnel and Gate 步行导览站完整提示词，设计系统色值、字体层级、11 节构成、滚动路线线动效与响应式规则已核实；本条按统一格式改写整理，非逐字摘录）"
}
```

#### Hero 三方向并排比选 (`landing-hero-three-directions`)

```json
{
 "id": "landing-hero-three-directions",
 "title": "Hero 三方向并排比选",
 "category": "落地页官网",
 "styles": [
  "Hero 三方向",
  "风格对比",
  "方案比选"
 ],
 "scenario": "落地页 Hero 定稿前，想用同一份文案并排比较三种风格方向再选其一时",
 "prompt": "Design the hero section in three directions, each as its own self-contained HTML file at 1440x900 with inline CSS and system fonts: A — warm and editorial, with a serif headline; B — bold and dark, with one bright accent color and big numbers; C — soft and friendly, with rounded cards and a light gradient. Use the same headline, subheading, and call to action in all three, so you are comparing style rather than copy. Draw any product visuals with HTML and CSS; no external images.",
 "prompt_zh": "Hero 三方向并排比选：同一份标题、副标题与 CTA，做暖色编辑风、深色大字单强调色、柔和圆角浅渐变三个 1440×900 独立版本，产品图只用 HTML/CSS 手绘、不引外部图片，只比风格不比文案。",
 "tools": [
  "Codex",
  "ChatGPT"
 ],
 "added_at": "2026-12-07T09:20:00+08:00",
 "source": "Codex Design《AI Landing Page Design Prompts for Codex》（https://codexdesign.io/prompts/landing-page，2026-12-07 打开核对：Explore three hero directions 一节原文已核实；按统一格式改写整理）"
}
```

#### 功能区真实内容改写 (`landing-features-real-content`)

```json
{
 "id": "landing-features-real-content",
 "title": "功能区真实内容改写",
 "category": "落地页官网",
 "styles": [
  "功能区改写",
  "真实内容",
  "去模板化"
 ],
 "scenario": "功能区全是“快速、安全、简单”这类空话、想改成有具体细节和产品示意时",
 "prompt": "Rewrite the features section. Each feature needs a concrete headline that says what the user gets, one sentence with a specific detail or number, and a small UI visual drawn in HTML that shows the feature in use. No icons in colored circles, no one-word headlines.",
 "prompt_zh": "功能区真实内容改写：每个功能配一句讲清用户所得的具体标题、一句带细节或数字的说明、一个用 HTML 画的产品使用小图；不用彩色圆圈图标、不用单字标题。",
 "tools": [
  "Codex",
  "ChatGPT"
 ],
 "added_at": "2026-12-07T09:20:00+08:00",
 "source": "Codex Design《AI Landing Page Design Prompts for Codex》（https://codexdesign.io/prompts/landing-page，2026-12-07 打开核对：Write a features section with real content 一节原文已核实；按统一格式改写整理）"
}
```

#### 落地页 390px 移动端检查 (`landing-mobile-check-390`)

```json
{
 "id": "landing-mobile-check-390",
 "title": "落地页 390px 移动端检查",
 "category": "落地页官网",
 "styles": [
  "移动端检查",
  "390px",
  "首屏 CTA"
 ],
 "scenario": "落地页桌面版定稿后、要检查 390px 手机版布局是否可用时",
 "prompt": "Make a 390px-wide version of this page as a separate file. Stack sections in a sensible order, keep the call to action visible without scrolling on the first screen, make every tap target at least 44px tall, and tell me which desktop elements you dropped or simplified and why.",
 "prompt_zh": "落地页 390px 移动端检查：另存一份 390px 宽版本，章节合理堆叠、首屏不滚动即可看到 CTA、每个可点目标至少 44px 高，并列出删掉或简化了哪些桌面元素及原因。",
 "tools": [
  "Codex",
  "ChatGPT"
 ],
 "added_at": "2026-12-07T09:20:00+08:00",
 "source": "Codex Design《AI Landing Page Design Prompts for Codex》（https://codexdesign.io/prompts/landing-page，2026-12-07 打开核对：Check it on a phone 一节原文已核实；按统一格式改写整理）"
}
```

#### 去模板化审稿改版 (`detail-deai-review-fix`)

```json
{
 "id": "detail-deai-review-fix",
 "title": "去模板化审稿改版",
 "category": "细节优化",
 "styles": [
  "去 AI 味",
  "审稿改版",
  "模板化修复"
 ],
 "scenario": "AI 生成的落地页看着模板化、想找出问题并只修最明显的几处时",
 "prompt": "Review this page for things that make it look AI-generated or templated: centered everything, gradient blobs, identical card grids, vague copy, too many accent colors. List what you find, then fix the five most noticeable issues and keep everything else the same.",
 "prompt_zh": "去模板化审稿改版：审一遍页面，找出显 AI 味/模板化的地方（全居中、渐变色块、千篇一律的卡片网格、空洞文案、强调色太多），列出清单后只修最明显的五处、其余保持不动。",
 "tools": [
  "Codex",
  "ChatGPT"
 ],
 "added_at": "2026-12-07T09:20:00+08:00",
 "source": "Codex Design《AI Landing Page Design Prompts for Codex》（https://codexdesign.io/prompts/landing-page，2026-12-07 打开核对：Make it look less templated 一节原文已核实；按统一格式改写整理）"
}
```

## 2026-12-08 · Motion Library 收集（5 条进待验证区）

### 本批新增待验证条目（5 条）

#### Motion Library：鐘擺搖晃 Swing Letters (`ml-swing-letters`)

```json
{
 "id": "ml-swing-letters",
 "title": "Motion Library：鐘擺搖晃 Swing Letters",
 "category": "细节优化",
 "styles": [
  "鐘擺搖晃",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题字母像钟摆一样左右摇晃、营造慵懒可爱感时（循环待机/品牌标题）",
 "prompt": "A small dot sits on top of each letter, and the letter swings left and right about ±14° from that point like a pendulum, with letters out of step. About 1.7 s per swing, lazy and cute.",
 "prompt_zh": "鐘擺搖晃：每个字母顶上一个小点，字母绕点左右摆动约 ±14°、各字母不同步，约 1.7 秒一摆，慵懒可爱。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T08:05:00+08:00",
 "source": "Motion Library No.026 鐘擺搖晃 Swing Letters（https://motion.kittenjam.com/en/fx/26/，2026-12-08 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：卡拉OK小球 Karaoke Ball (`ml-karaoke-ball`)

```json
{
 "id": "ml-karaoke-ball",
 "title": "Motion Library：卡拉OK小球 Karaoke Ball",
 "category": "细节优化",
 "styles": [
  "卡拉OK小球",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题像卡拉 OK 字幕一样被光球逐字点亮时（歌词/字幕/强调标题）",
 "prompt": "A small glowing ball hops along the top of the text to the right, one letter at a time; each letter it lands on lights up from dim with a glow, like karaoke subtitles. About 0.38 s per letter, restarting after the whole line.",
 "prompt_zh": "卡拉OK小球：发光小球在文字上方逐字往右跳，落到的字从暗淡亮起带光晕，像卡拉 OK 字幕，每字约 0.38 秒，整句跳完重来。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T08:05:00+08:00",
 "source": "Motion Library No.025 卡拉OK小球 Karaoke Ball（https://motion.kittenjam.com/en/fx/25/，2026-12-08 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：文字扇 Text Fan (`ml-text-fan`)

```json
{
 "id": "ml-text-fan",
 "title": "Motion Library：文字扇 Text Fan",
 "category": "细节优化",
 "styles": [
  "文字扇",
  "动效",
  "文字进场"
 ],
 "scenario": "想让标题字像扇子一样展开登场、带和风感时（Hero 标题/品牌字）",
 "prompt": "The same character is copied 7 times and stacked, then fans out around a pivot below the character, holds, and folds back. The middle copy is opaque and the others semi-transparent. About 3 s per loop, a Japanese-style entrance.",
 "prompt_zh": "文字扇：同一字复制 7 份叠在一起，以字下方为轴心扇形展开、停留后再收合，中央不透明、其余半透明，约 3 秒一轮，和风登场感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T08:05:00+08:00",
 "source": "Motion Library No.024 文字扇 Text Fan（https://motion.kittenjam.com/en/fx/24/，2026-12-08 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：字重變粗 Weight Grow (`ml-weight-grow`)

```json
{
 "id": "ml-weight-grow",
 "title": "Motion Library：字重變粗 Weight Grow",
 "category": "细节优化",
 "styles": [
  "字重變粗",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题字重由细渐粗再变回、强调变化感时（循环待机/强调标题）",
 "prompt": "The text slowly goes from the thinnest font weight to the heaviest, holds, then thins back out (requires a variable font). About 3 s per loop, emphasizing change.",
 "prompt_zh": "字重變粗：文字从极细字重慢慢变到最粗，停留后再变回细字（需可变字重字体），约 3 秒一轮，强调变化感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T08:05:00+08:00",
 "source": "Motion Library No.023 字重變粗 Weight Grow（https://motion.kittenjam.com/en/fx/23/，2026-12-08 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：脈動格子 Word Pulse Grid (`ml-pulse-grid`)

```json
{
 "id": "ml-pulse-grid",
 "title": "Motion Library：脈動格子 Word Pulse Grid",
 "category": "细节优化",
 "styles": [
  "脈動格子",
  "动效",
  "背景装饰"
 ],
 "scenario": "想让背景文字格随波纹一圈圈脉动起伏时（背景装饰/节奏氛围）",
 "prompt": "The same character is arranged in an 8×4 grid; ring by ring from the center outward, characters grow and brighten, then shrink and dim, forming a pulsing ripple. About 1.8 s per wave, a rhythmic background.",
 "prompt_zh": "脈動格子：同一字排成 8×4 格子，从中心往外一圈圈依序放大变亮再缩小变暗，形成脉动波纹，约 1.8 秒一个波，节奏背景感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T08:05:00+08:00",
 "source": "Motion Library No.022 脈動格子 Word Pulse Grid（https://motion.kittenjam.com/en/fx/22/，2026-12-08 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

来源核对：5 条来源页面均已打开详情页核对 AI prompt 英文原文，照录；五页均注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；与正式库 117 条 + 待验证区逐一去重：鐘擺搖晃与待验证区 ml-split-rise（逐字升起）、ml-letter-sequence（逐字敲擊）不同，是字母绕顶端点钟摆式摇晃；卡拉OK小球与待验证区 ml-highlight-text（荧光笔）不同，是光球逐字跳动点亮；文字扇与待验证区 ml-kinetic-stack（動態堆疊）不同，是同一字 7 份叠合后扇形展开收合；字重變粗与正式库 detail-tabular-nums（等宽数字防抖动静态规则）角度不同，是可变字重循环粗细变化；脈動格子与待验证区 ml-grid-stagger（格狀擴散，10×5 格子中心向外波纹缩放旋转）不同，是 8×4 格子按圈放大变亮再缩小变暗的脉动波纹、无旋转、作节奏背景。5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，5 条留待后续轮次。

## 2026-12-08 · 空间收集轮次（股票交易/AA 分账/旅行行程/营养追踪/更新日志）

来源核对：5 条来源页面均于 2026-12-08 直接打开核对原文；提示词均按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录；只进待验证区。去重说明：股票交易 App 与正式库 fin-portfolio-dashboard（Web 持仓总览仪表盘）不同，是移动端交易（可 scrub 走势图+K 线+买入流程），与 fin-crypto-wallet-dashboard（加密钱包）资产与流程也不同；AA 分账与正式库 mobile-fintech（通用钱包/记账/理财首页）不同，是群组账本+最少笔数结清，与 mobile-subscription-tracker（订阅续费）也不同；旅行行程与正式库 mobile-travel-booking（预订流程）不同，是逐日规划+路线地图+行李清单，与 mobile-flight-status（航班动态）不同；营养追踪与正式库 mobile-health（日常活动圆环）不同，是饮食记录+宏量目标，与 mobile-recipe-detail（菜谱页）、mobile-gym-workout-logger（训练记录）均不同；更新日志页与正式库 design-system-docs-site（设计系统文档站）是不同页面类型。added_at 统一记本轮时间 2026-12-08T09:13:00+08:00。

#### 股票交易 App (`fin-stock-trading-app`)

```json
{
 "id": "fin-stock-trading-app",
 "title": "股票交易 App",
 "category": "金融",
 "styles": [
  "股票交易",
  "深色",
  "数据密集"
 ],
 "scenario": "做股票交易/投资 App，要可 scrub 的走势图、K 线与买入流程时",
 "prompt": "Design a Robinhood-style stock trading app: a big portfolio value over an animated line chart you can scrub with your finger — value and date update live as you drag, with 1D/1W/1M/1Y/ALL range buttons that morph the chart line smoothly, green when up and red when down. Below it, a Stocks list and a Watchlist with sparklines and colored price pills. A stock detail page shows candlesticks and key stats; hide the bottom tab bar there so a Buy bar is the only thing pinned at the bottom. The buy flow runs through an amount pad, an order review and a slide-to-buy confirmation. Dark terminal theme: near-black #0B0E14 background, up green #16C784, down red #EA3943, tabular numerals for all prices, and a single accent blue #3B82F6 for actions. Seed it with realistic sample data so it opens straight into the main experience — no login, onboarding or empty state on first launch.",
 "prompt_zh": "股票交易 App：可手指 scrub 的资产曲线（数值日期实时跟手、涨绿跌红）、持仓与自选列表带迷你走势、个股 K 线+关键数据、底部只留 Buy 买入条、金额键盘+滑动确认买入，深色终端配色、等宽数字价格。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T09:13:00+08:00",
 "source": "Vibecode Ticker 模板（https://www.vibecodeapp.com/templates/ticker，2026-12-08 打开页面核对 172 词完整提示词原文；另见 VibeFather 股票交易仪表盘设计 token：深色 #0B0E14、涨绿 #16C784、跌红 #EA3943，https://vibefather.ai/templates/stock-trading-dashboard）；提示词按来源要点原创改写，标注「同类收集，非原作摘录」"
}
```

#### AA 制分账 App (`mobile-bill-splitter`)

```json
{
 "id": "mobile-bill-splitter",
 "title": "AA 制分账 App",
 "category": "移动端App",
 "styles": [
  "分账",
  "AA制",
  "记账"
 ],
 "scenario": "和朋友/室友分摊开销，要算清谁欠谁、最少几笔结清时",
 "prompt": "Build a bill-splitting app for trips and housemates (Splitwise-style): groups with named members; add an expense with who paid, the amount, and a split rule — equally, by exact amounts, or by percentage — with live validation that the shares sum exactly to the total. Store every amount as integer cents so rounding never drifts; equal splits that don't divide evenly hand the leftover cents out one at a time. A group balance screen shows who is owed and who owes, and a settle-up screen lists the fewest transfers needed to clear all balances; record repayments against them. Add a copy-summary button that produces plain text — each person's balance and the transfer list — to paste into the group chat. Mobile-first at 375px, large tap targets for adding an expense at a restaurant table, and a calm, utility-first look: one accent color, tabular numerals for money, balances always summing to exactly zero.",
 "prompt_zh": "AA 制分账 App：建群组+成员、记账选均分/按金额/按比例（分币用整数分存储、余分逐个补）、余额页+最少笔数结清清单、一键复制纯文本账单发群聊，375px 移动端优先、大点击区。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T09:13:00+08:00",
 "source": "Can I Build《Can AI build a bill-splitting app like Splitwise?》（https://canaibuild.com/build/splitwise-alternative/，2026-12-08 打开页面核对 starter prompt 全文；另见 ShipNative 费用分摊 App 提示词）；提示词按来源要点原创改写，标注「同类收集，非原作摘录」"
}
```

#### 旅行行程规划 App (`mobile-travel-itinerary`)

```json
{
 "id": "mobile-travel-itinerary",
 "title": "旅行行程规划 App",
 "category": "移动端App",
 "styles": [
  "旅行行程",
  "时间线",
  "地图"
 ],
 "scenario": "规划多日旅行，要逐日时间线、路线地图、预算与行李清单合在一起时",
 "prompt": "Build a travel itinerary planner app: a day-by-day schedule timeline (Day 1–Day 5 pills) where each stop shows time, place, a short description and an expandable booking detail with confirmation reference; travelers can add, edit and reorder stops. Beside the timeline, a route map with markers that highlight in sync when hovering or tapping a stop. Four tabs — Itinerary, Budget, Packing, Places — with a live multi-currency budget tracker against the trip budget and a categorized packing checklist with a progress bar. Sunlit editorial look: warm paper #FDFBF7, deep ocean ink #0F2537, teal #0D9488 for active days and route lines, coral #F97316 for booking badges; serif display type for place names, tabular numerals for times, prices and counts. Mobile uses a fixed bottom tab bar; desktop expands to a sidebar plus split timeline and map.",
 "prompt_zh": "旅行行程 App：逐日时间线（可增删改排序站点、展开看预订信息）+同步高亮的路线地图、行程/预算/行李/收藏四栏、多币种预算与打包进度条，暖纸+深海墨+青绿的阳光编辑风。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T09:13:00+08:00",
 "source": "VibeFather《Travel Itinerary & Packing App》（https://vibefather.ai/templates/travel-itinerary-packing-app，2026-12-08 打开页面核对设计系统原文；完整提示词为 Pro 付费内容，只按公开设计系统与要点原创改写，标注「同类收集，非原作摘录」；另见 GitHub Gist《Master Prompt for AI Travel Agent》行程左右分栏要点）"
}
```

#### 营养/热量追踪 App (`mobile-nutrition-tracker`)

```json
{
 "id": "mobile-nutrition-tracker",
 "title": "营养/热量追踪 App",
 "category": "移动端App",
 "styles": [
  "营养追踪",
  "热量",
  "健康"
 ],
 "scenario": "记录每天吃了什么、对照热量与三大营养素目标时",
 "prompt": "Design a nutrition and macro tracking app where logging is fast and today's number is glanceable. Home hero is one combined card: calories remaining as the big number (goal − food + exercise = remaining), a ring for calories and three macro bars — protein, carbs, fat — as eaten / target grams, each macro one fixed color app-wide. A compact day strip (M T W T F S S) sits above the dashboard. A persistent camera-first '+' button logs food by photo, barcode, text or voice; every AI or barcode estimate opens a review screen to confirm or edit items and servings before saving — never auto-save an estimate. Below, the food diary groups compact rows by meal (Breakfast / Lunch / Dinner / Snacks) with per-meal subtotals and swipe-to-delete or copy-to-another-day; after each log, return to the dashboard with the ring and bars visibly animated to their new values.",
 "prompt_zh": "营养追踪 App：剩余热量大数字+热量环+蛋白/碳水/脂肪三条宏量条合一卡、顶部星期条、拍照/扫码/语音多方式记餐（估算须先确认再保存）、按餐分组的食物日记与滑动操作，记完回首页数字动画更新。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T09:13:00+08:00",
 "source": "Decimal.ai《Macro / food-tracking app UI patterns》（https://app.decimal.ai/skills/jpoindexter-macro-food-app-ui，2026-12-08 打开页面核对模式原文；另见 Can I Build《Can AI build a calorie tracker app like Cal AI?》starter prompt）；提示词按来源要点原创改写，标注「同类收集，非原作摘录」"
}
```

#### 产品更新日志页 (`landing-changelog`)

```json
{
 "id": "landing-changelog",
 "title": "产品更新日志页",
 "category": "落地页官网",
 "styles": [
  "更新日志",
  "编辑风",
  "深色"
 ],
 "scenario": "给产品做公开更新日志页，要版本时间线、每条配前后对比小图时",
 "prompt": "Design a public changelog page for a product: a dark editorial page with a thin vertical version timeline, newest first, each entry carrying its version number, date, one-line title and a short plain-language line. Beside each entry, a small framed vignette of the real UI change that plays a before-and-after wipe: a divider sweeps left to right, revealing the after state, with BEFORE / AFTER tags riding the divider. The latest entry gets a filled accent node and a LATEST tag; older entries use outlined nodes. Serif type for entry titles, monospace for versions and dates, one accent color only (lime on a dark ink-green page), no emoji, no confetti, no 'New!' badges. Include a 'Subscribe to updates' button in the header and an 'Older releases · N in total' footer line.",
 "prompt_zh": "更新日志页：深色编辑风、版本时间线倒序、每条配一张真实改动的前后对比小图（分隔线扫过显现新版）、最新版实心节点+LATEST 标记，衬线标题+等宽版本号，单强调色、无 emoji。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-08T09:13:00+08:00",
 "source": "AI CSS Animations《Changelog Release Notes》（https://www.aicssanimations.com/directory/Motion-Prompts/changelog-release-notes，2026-12-08 打开页面核对完整提示词原文，CC0；原提示词为 10 秒动效序列，本条改写为静态更新日志页面提示词，标注「同类收集，非原作摘录」）"
}
```

## 2026-12-09 · Motion Library 新收 5 条（No.021–017）

来源核对：5 条来源页面均于 2026-12-09 打开英文详情页核对 AI prompt 原文，照录；五页均注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考。去重：磁鐵吸附与待验证区 ml-split-rise（逐字升起）、ml-text-squeeze（文字擠壓）不同，是散开模糊后向中心吸附定格；重力翻轉与 ml-swing-letters（鐘擺搖晃）不同，是向上坠落翻面再落回；文字旗幟与 ml-text-ribbon（文字緞帶）不同，是带旗杆的旗面波浪；字母彈跳与 ml-karaoke-ball（卡拉OK小球）不同，是字母本身逐个压扁弹起；水面倒影与正式库/待验证区既有文字动效均不同，是倒影涟漪。5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，留待后续轮次。added_at 统一记本轮时间 2026-12-09T08:05:00+08:00。

#### Motion Library：磁鐵吸附 Magnet Pull (`ml-magnet-pull`)

```json
{
 "id": "ml-magnet-pull",
 "title": "Motion Library：磁鐵吸附 Magnet Pull",
 "category": "细节优化",
 "styles": [
  "磁鐵吸附",
  "动效",
  "文字循环"
 ],
 "scenario": "想让散开的标题字母像被磁铁吸住一样聚拢定格时（Logo/主标题入场）",
 "prompt": "The text starts widely spread out, blurred and semi-transparent, then accelerates toward the center as if pulled by a magnet, overshoots slightly and snaps into place; it holds, then spreads out again. The last two letters use the accent color. About 2.8 s per loop.",
 "prompt_zh": "磁鐵吸附：文字先大幅散开、模糊半透明，再像被磁铁拉向中心加速聚拢、轻微过冲后啪地定格，停留后再次散开；最后两个字母用强调色，约 2.8 秒一循环。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T08:05:00+08:00",
 "source": "Motion Library No.021 磁鐵吸附（https://motion.kittenjam.com/en/fx/21/，2026-12-09 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：重力翻轉 Gravity Flip (`ml-gravity-flip`)

```json
{
 "id": "ml-gravity-flip",
 "title": "Motion Library：重力翻轉 Gravity Flip",
 "category": "细节优化",
 "styles": [
  "重力翻轉",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题字母像重力反转一样向上坠落翻面、带科幻惊喜感时",
 "prompt": "Each letter accelerates as it “falls” upward and flips upside down; after a pause it falls back into place, flips upright and bounces slightly on landing, with letters staggered. About 3 s per loop.",
 "prompt_zh": "重力翻轉：每个字母加速「向上坠落」并翻成倒置，停顿后落回原位、翻正并在落地时轻弹，字母错开，约 3 秒一循环。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T08:05:00+08:00",
 "source": "Motion Library No.020 重力翻轉（https://motion.kittenjam.com/en/fx/20/，2026-12-09 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：文字旗幟 Text Flag (`ml-text-flag`)

```json
{
 "id": "ml-text-flag",
 "title": "Motion Library：文字旗幟 Text Flag",
 "category": "细节优化",
 "styles": [
  "文字旗幟",
  "动效",
  "文字循环"
 ],
 "scenario": "想让口号文字像旗帜在风中飘扬、营造助威气势时",
 "prompt": "A flagpole stands to the left of the text; letters turn and skew in 3D one after another, forming the wave of a flag in the wind. About 1.3 s per wave, energetic and rallying.",
 "prompt_zh": "文字旗幟：文字左侧一根旗杆，字母依次 3D 转动倾斜，形成旗帜迎风飘扬的波浪，约 1.3 秒一波，热烈助威。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T08:05:00+08:00",
 "source": "Motion Library No.019 文字旗幟（https://motion.kittenjam.com/en/fx/19/，2026-12-09 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：字母彈跳 Letter Bounce (`ml-letter-bounce`)

```json
{
 "id": "ml-letter-bounce",
 "title": "Motion Library：字母彈跳 Letter Bounce",
 "category": "细节优化",
 "styles": [
  "字母彈跳",
  "动效",
  "文字循环"
 ],
 "scenario": "想让标题字母逐个像皮球一样压扁弹起、可爱 MV 感时",
 "prompt": "One letter at a time squashes, springs up, lands and squashes again, with ball-like squash and stretch. About 2.2 s per loop, a cute music-video feel.",
 "prompt_zh": "字母彈跳：一次一个字母压扁、弹起、落地再压扁，带皮球式挤压拉伸，约 2.2 秒一循环，可爱 MV 感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T08:05:00+08:00",
 "source": "Motion Library No.018 字母彈跳（https://motion.kittenjam.com/en/fx/18/，2026-12-09 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：水面倒影 Water Reflection (`ml-water-reflection`)

```json
{
 "id": "ml-water-reflection",
 "title": "Motion Library：水面倒影 Water Reflection",
 "category": "细节优化",
 "styles": [
  "水面倒影",
  "动效",
  "文字循环"
 ],
 "scenario": "想给夜色标题加水面倒影涟漪、安静氛围时",
 "prompt": "A thin horizontal line sits under the text, with an upside-down reflection below it; the reflection is semi-transparent, fades downward and keeps skewing side to side like ripples, while the text above floats gently. A calm night-scene feel.",
 "prompt_zh": "水面倒影：文字下方一条细横线，线下是倒置倒影，半透明向下渐隐、持续左右倾斜如涟漪，上方文字轻轻漂浮，安静夜色感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T08:05:00+08:00",
 "source": "Motion Library No.017 水面倒影（https://motion.kittenjam.com/en/fx/17/，2026-12-09 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-09 · 空间收集轮次新增（公开渠道核对改写，待验证）

来源：Mejba 兽医预约提示词、Taskade 诊所分诊队列、Digital Alchemy GigBook 示例、Gappsy 预订提示词第 7 条、Lovable Prompts 阅读清单条目，均已打开原文核对后按统一格式改写（阅读清单页只给摘要，正文为同类原创收集，非原作摘录）。与现有正式库及待验证区去重：避开已有宠物领养、医生预约、会议/看板等同场景条目。本轮 5 条先进待验证区，未验证，不进 prompts.json。

#### 宠物医院预约与远程问诊：宠物档案锚点+疫苗倒计时 (`mobile-vet-booking-telemedicine`)

```json
{
 "id": "mobile-vet-booking-telemedicine",
 "title": "宠物医院预约与远程问诊：宠物档案锚点+疫苗倒计时",
 "category": "移动端App",
 "styles": [
  "暖大地色",
  "圆润字体",
  "宠物友好"
 ],
 "scenario": "多门店宠物医院给焦虑的宠物主人用的预约/问诊 App",
 "prompt": "Design a mobile app for a multi-location veterinary clinic where the pet profile is the navigation anchor, not a calendar. Home screen: a large pet card at top (photo, name, breed, age, weight, vaccination status pill), a switcher for multi-pet households, and below it three clear actions — Book a visit, Video vet, Vaccines. Booking flow: pick a reason for visit first, then a vet, then available slots with the estimated duration shown on each slot. Telemedicine screen: video call area, a pre-call symptom questionnaire with photo upload for symptoms, and plain-language explanations next to any medical term. Vaccination tracker: due and overdue badges, a countdown to the next due date, reminder toggles and a certificate download button. An emergency banner with the 24-hour hotline and nearest open clinic stays visible on every screen and is never buried in a menu. Warm earth tones — terracotta, forest green, soft gold — on a warm cream background, never clinical white; rounded friendly type at generous sizes, big tap targets, paw-print progress indicators used sparingly. It must feel caring and calm, not like a human medical portal.",
 "prompt_zh": "宠物医院 App：以宠物档案卡为首页锚点，先选就诊原因再选医生时段，远程问诊带症状问卷与照片上传，疫苗页有到期倒计时与逾期徽章，24 小时急诊横幅常驻；陶土/森绿/柔金暖大地色配圆润字体，不做冷冰冰的人类医疗门户感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T09:12:00+08:00",
 "source": "Mejba《Claude/ChatGPT Prompt to Build a Veterinary Booking & Telemedicine UI》原文核对改写（宠物档案锚点、暖大地色、疫苗倒计时、常驻急诊横幅，2026-12-09）；https://www.mejba.me/prompts/veterinary-booking-telemedicine-ui"
}
```

#### 诊所预约分诊队列：按紧急度排序+建议时长 (`saas-clinic-triage-queue`)

```json
{
 "id": "saas-clinic-triage-queue",
 "title": "诊所预约分诊队列：按紧急度排序+建议时长",
 "category": "SaaS后台",
 "styles": [
  "冷静医疗",
  "队列看板",
  "状态色克制"
 ],
 "scenario": "诊所/治疗机构前台处理预约申请、人工分诊排程",
 "prompt": "Design a clinic appointment triage console for front-desk staff, built around one shared request queue instead of a plain calendar. Each incoming request shows contact details, the reason for the visit in the patient's own words, preferred times, an urgency flag, and a suggested appointment type with its duration (for example 20-minute review vs 60-minute first consultation) that a human confirms or overrides — the system suggests, a person decides. The queue sorts urgent requests to the top and shows wait time per request, with a small stat strip for median wait by urgency category so a quietly growing routine queue is visible. Provide three views of the same data: a board (New, Triaged, Booked, Seen), a table sorted by urgency with reason and wait time, and a week calendar filtered by clinician. Confirming a booking sends preparation instructions tied to the appointment type (fasting notes, what to bring, arrival time), plus a day-before reminder; a recall list surfaces patients due for review. The request form itself states plainly where to go for anything genuinely urgent — this queue is not an emergency channel. Calm clinical UI: white and soft gray surfaces, one teal accent, urgency shown with small colored dots and text labels (never color alone), tabular numbers for times and waits, dense but readable rows.",
 "prompt_zh": "诊所分诊后台：所有预约申请进一条共享队列，按紧急度排序并显示等待时长，系统按就诊原因建议预约类型与时长、由人确认；看板/表格/按医生周历三视图，确认时自动带就诊前准备说明与复诊召回名单，白灰+一抹青绿、紧急度用色点加文字双编码。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T09:12:00+08:00",
 "source": "Taskade《Sort Clinic Appointment Requests by Urgency》原文核对改写（紧急度队列、建议类型与时长、三视图、准备说明、召回名单，2026-12-09）；https://www.taskade.com/prompts/booking-and-scheduling/clinic-appointment-request-scheduler"
}
```

#### 独立乐手 GigBook：演出/收款/歌单深色账本 (`mobile-gigbook-musician`)

```json
{
 "id": "mobile-gigbook-musician",
 "title": "独立乐手 GigBook：演出/收款/歌单深色账本",
 "category": "移动端App",
 "styles": [
  "深色",
  "高对比",
  "移动优先"
 ],
 "scenario": "每月演 4–10 场的独立乐手在手机上管演出与收入",
 "prompt": "Design a mobile-first gig tracker for independent musicians who play 4 to 10 shows a month. Screens: Dashboard, Gig list, Gig detail, Setlists, Settings. The dashboard leads with this month's total earnings in one huge number, then the next gig card (venue, date, load-in time, pay) and a short list of unpaid gigs with a one-tap Mark paid action. Each gig has venue, date, pay, and a status (Confirmed, Played, Paid, Cancelled) shown as a small pill; the gig list groups by month with a monthly subtotal. Setlists are ordered song lists that can be attached to a gig, with drag handles and total runtime. Bold dark mode: near-black background, one bright accent color used only for the primary action and the earnings number, strong condensed headings, high-contrast text, tabular numbers for all money. Every screen must work at 375px wide with no sideways scrolling and tap targets at least 44px, then scale up to desktop. Include honest empty states (No gigs yet — add your first show), consistent buttons, cards and form fields across screens, and no fake testimonials, fake user counts or lorem ipsum.",
 "prompt_zh": "乐手演出账本：仪表盘以本月总收入大数字领衔，下一场演出卡与未收款一键标记，演出按月分组带小计，歌单可拖拽排序并挂到演出上；近黑深色+单一亮色强调、等宽金额数字，375px 移动优先、大触控目标。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T09:12:00+08:00",
 "source": "Digital Alchemy Lovable Prompt Generator 示例 GigBook 原文核对改写（演出/收款/歌单、深色、375px 移动优先、空状态，2026-12-09）；https://digitalalchemy.dev/tools/lovable-prompt-generator"
}
```

#### 共享办公会议室：日视图网格+会员额度 (`saas-coworking-meeting-rooms`)

```json
{
 "id": "saas-coworking-meeting-rooms",
 "title": "共享办公会议室：日视图网格+会员额度",
 "category": "SaaS后台",
 "styles": [
  "日历网格",
  "会员额度",
  "清爽商务"
 ],
 "scenario": "共享办公空间 3 间会议室（4/8/12 人）会员与访客预订",
 "prompt": "Design a meeting-room booking app for a coworking space with three rooms seating 4, 8 and 12 people. The main screen is a day-view grid: one column per room with its capacity in the column header, half-hour rows from 8:00 to 20:00, existing bookings filled in with the organiser name and meeting title, and free slots clearly tappable. Booking is by the half hour; selecting a range opens a small panel showing duration, who it is for, and the price logic spelled out before confirming — members get 4 free hours a month, then $15/hour, non-members pay $25/hour by card — with the member's remaining free allowance shown as a progress bar (for example 2.5 of 4 hours used). Members can cancel up to one hour before; after that the cancel button explains why it is disabled instead of just greying out. A date strip on top switches days, and a My bookings list shows upcoming reservations with room, time and cost. Clean business style: white background, hairline grid lines, one indigo accent for the selected range and primary button, booked blocks in soft gray with the organiser's initials, tabular numbers for times and prices, and a compact layout that still works on a phone at the room door.",
 "prompt_zh": "共享办公会议室预订：日视图网格三列对应 4/8/12 人会议室、半小时一行，已订块显示组织者，选时段时先讲清会员每月 4 小时免费额度（带用量进度条）与访客价，提前 1 小时可取消；白底细网格线+单一靛蓝强调、等宽时间价格。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T09:12:00+08:00",
 "source": "Gappsy《Booking App Prompts》第 7 条 Meeting room hire at a coworking space 原文核对改写（3 间会议室、会员额度、日视图网格、取消规则，2026-12-09）；https://www.gappsy.com/prompts/booking-app/"
}
```

#### 私人阅读清单：粘贴链接收藏+放弃状态+每周重温 (`content-reading-list-tracker`)

```json
{
 "id": "content-reading-list-tracker",
 "title": "私人阅读清单：粘贴链接收藏+放弃状态+每周重温",
 "category": "效率工具",
 "styles": [
  "极简",
  "编辑风",
  "单栏列表"
 ],
 "scenario": "个人稍后读清单，想对抗囤积不读",
 "prompt": "Design a private reading-list tracker that fights hoarding instead of encouraging it. Adding is one field: paste a URL and the title, site name and estimated read time fill in automatically. The list is a single calm column grouped by status — To read, Reading, Finished, Abandoned — where Abandoned is a first-class, guilt-free status with its own quiet section, not a delete. Finishing an item asks for one line: your takeaway, shown under the title in italic. Once a week a Weekly pick card at the top resurfaces 3 stale items (saved over a month ago, still unread) with Read now or Let it go actions, so old saves get a decision instead of sinking. Each row shows title, source, read time, saved date and a subtle age indicator that warms as an item gets stale; search and a source filter sit above the list. Editorial minimal style: warm paper background, serif display for titles, small caps muted labels for metadata, hairline dividers instead of cards, one restrained accent for the weekly pick, generous line height, and a small stats line (finished this month, average days to finish) in tabular numbers. No streaks, no badges, no social feed — it is a private tool.",
 "prompt_zh": "私人阅读清单：粘贴链接自动补标题/来源/阅读时长，按待读/在读/读完/放弃分组且放弃是无负担的正式状态，读完要写一句收获，每周卡片捞回 3 篇积压旧文逼你做决定；暖纸底+衬线标题+细分隔线的编辑极简风，无打卡无徽章。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-09T09:12:00+08:00",
 "source": "Lovable Prompts《App Builder Prompts》Reading List Tracker 条目核对改写（粘贴 URL 抓标题、放弃状态、读完写收获、每周捞 3 篇积压，2026-12-09；页面只给条目摘要，提示词正文为同类原创收集，非原作摘录）；https://lovable-prompts.com/prompts/app-builder"
}
```

## 2026-12-10 · Motion Library 收集（5 条进待验证区）

来源：Motion Library 英文详情页（https://motion.kittenjam.com/en/fx/16/、/fx/15/、/fx/14/、/fx/13/、/fx/12/，2026-12-10 打开详情页核对 AI prompt 英文原文，照录；五页均注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理，预览为复刻；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）。与正式库 125 条 + 待验证区逐一去重：環形文字与 ml-rotating-words 圓環換字不同（双环整圈旋转 vs 圆环内换词）、漸層流動与 ml-aurora-gradient 流動光暈不同（字内渐变流动 vs 背景光晕）、亂碼解碼与 ml-shuffle-letters 字母洗牌不同（乱码解码成正文 vs 字母重排）、放大鏡与 ml-spotlight-grid 聚光網格不同（镜内放大变色 vs 聚光照亮网格），多米諾骨牌字无同类。5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，5 条留待后续轮次。added_at 统一记本轮时间 2026-12-10T08:05:00+08:00。候选：No.011 留待下轮。

#### Motion Library：環形文字 Circle Text (`ml-circle-text`)

```json
{
 "id": "ml-circle-text",
 "title": "Motion Library：環形文字 Circle Text",
 "category": "细节优化",
 "styles": [
  "动效",
  "文字",
  "循环"
 ],
 "scenario": "Logo/品牌装饰：双环文字反向旋转",
 "prompt": "Two rings of text: the outer ring turns slowly clockwise and the inner ring faster counterclockwise, each in a different tone. About 9 s per turn for the outer ring and 6 s for the inner, a hypnotic logo feel.",
 "prompt_zh": "双环文字：外环约 9 秒一圈顺时针慢转、内环约 6 秒一圈逆时针快转，两环不同色调，催眠感的 Logo 氛围。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T08:05:00+08:00",
 "source": "Motion Library No.016（https://motion.kittenjam.com/en/fx/16/，2026-12-10 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：漸層流動 Gradient Flow (`ml-gradient-flow`)

```json
{
 "id": "ml-gradient-flow",
 "title": "Motion Library：漸層流動 Gradient Flow",
 "category": "细节优化",
 "styles": [
  "动效",
  "文字",
  "渐变"
 ],
 "scenario": "大标题/Hero：渐变在字内流动",
 "prompt": "The text is filled with a multi-color gradient that keeps flowing from left to right inside the letters. Big bold type, about 3 s per cycle, a stylish headline.",
 "prompt_zh": "文字填充多色渐变并在字内持续从左向右流动，大号粗体、约 3 秒一个循环，时髦大标题感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T08:05:00+08:00",
 "source": "Motion Library No.015（https://motion.kittenjam.com/en/fx/15/，2026-12-10 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：多米諾骨牌字 Domino Letters (`ml-domino-letters`)

```json
{
 "id": "ml-domino-letters",
 "title": "Motion Library：多米諾骨牌字 Domino Letters",
 "category": "细节优化",
 "styles": [
  "动效",
  "文字",
  "幽默"
 ],
 "scenario": "强调/退场：字母像骨牌依次倒下",
 "prompt": "Pivoting on their bottom-right corner, letters fall to the right one after another by about 72°, toppling like dominoes, then stand back up together after a pause. A floor line sits under the text. About 3.2 s per loop.",
 "prompt_zh": "字母以右下角为轴依次向右倒约 72°，像多米诺骨牌连锁倒下，停顿后一起站回；文字下方有一条地面线，约 3.2 秒一个循环。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T08:05:00+08:00",
 "source": "Motion Library No.014（https://motion.kittenjam.com/en/fx/14/，2026-12-10 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：亂碼解碼 Scramble Decode (`ml-scramble-decode`)

```json
{
 "id": "ml-scramble-decode",
 "title": "Motion Library：亂碼解碼 Scramble Decode",
 "category": "细节优化",
 "styles": [
  "动效",
  "文字",
  "科幻"
 ],
 "scenario": "大标题/数据入场：乱码逐字解码成正文",
 "prompt": "The text starts as constantly changing gibberish (katakana, symbols, numbers), then decodes letter by letter from left to right into the real text in the accent color; it holds, then starts over. Pixel bitmap font, a hacker sci-fi feel.",
 "prompt_zh": "文字先是不断变化的乱码（片假名/符号/数字），再从左到右逐字解码成强调色的正文，停留后重来；像素点阵字体，黑客科幻感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T08:05:00+08:00",
 "source": "Motion Library No.013（https://motion.kittenjam.com/en/fx/13/，2026-12-10 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

#### Motion Library：放大鏡 Magnifier Lens (`ml-magnifier-lens`)

```json
{
 "id": "ml-magnifier-lens",
 "title": "Motion Library：放大鏡 Magnifier Lens",
 "category": "细节优化",
 "styles": [
  "动效",
  "文字",
  "强调"
 ],
 "scenario": "讲解/发现感：放大镜在文字上来回扫",
 "prompt": "A round magnifying glass with a handle moves back and forth over the text; inside the lens the text is enlarged about 1.5× and switches to the accent color, while text outside the lens is faded. About 6 s back and forth, an explainer / discovery feel.",
 "prompt_zh": "带柄圆形放大镜在文字上来回移动，镜内文字放大约 1.5 倍并变强调色，镜外文字淡化；约 6 秒往返，讲解/发现感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T08:05:00+08:00",
 "source": "Motion Library No.012（https://motion.kittenjam.com/en/fx/12/，2026-12-10 打开详情页核对 AI prompt 英文原文，照录；页面注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考）"
}
```

## 2026-12-10 · 空间收集轮次新增（公开渠道同类收集，待验证）

来源核对：6 条均于 2026-12-10 经 web 搜索核对公开渠道主题要点（VibeFather/Nasaq 功能开关、JustFigma/Levelrail 状态页、Mythex/VibeFather 闪卡、Irshad/Behance 洗衣取送、OpenDesign 展览微站、Skill.Fish/Persona 焦点无障碍），只按主题原创改写，标注「同类收集，非原作摘录」，未逐字摘录来源提示词。去重：与正式库及待验证区既有 id/场景+风格均不重复（功能开关/状态页为库内未有 SaaS 场景；闪卡区别于语言学习与课程播放；洗衣区别于家政预约与外卖配送；展览微站区别于作品集与婚礼 RSVP；键盘焦点区别于对比度无障碍 detail-contrast-a11y，是焦点环与焦点管理专项）。6 条均无来源视频，按旧法生成验证；本轮只进待验证区，不写 prompts.json。added_at 统一记本轮时间 2026-12-10T09:12:17+08:00。

#### 功能开关灰度发布控制台 (`saas-feature-flag-console`)

```json
{
 "id": "saas-feature-flag-console",
 "title": "功能开关灰度发布控制台",
 "category": "SaaS后台",
 "styles": [
  "开发者工具",
  "高密度",
  "深色侧边栏"
 ],
 "scenario": "发布工程：按环境灰度、定向规则与一键熔断",
 "prompt": "Design a feature-flag rollout console for a release-engineering team, 1440px desktop. Dark obsidian left rail (Flags, Segments, Audit, Settings); main area splits into a flag inventory list and a rollout inspector. Each flag row: monospace key chip (e.g. checkout_v2), environment badges color-coded by risk (Production crimson, Staging amber, Development indigo), rollout percentage bar with tabular numbers, a 14-day evaluation sparkline, last-changed-by avatar and time. Inspector tabs: Environments (one switch + percentage slider per environment, slider commits on release, not on every drag step), Targeting (ordered rule builder — region / plan tier / beta cohort, first match wins, each rule serves a named variant), Variants (weights that must sum to 100%, with a live split bar), History (audit timeline). A guarded Kill switch button in the header: clicking opens a confirmation modal requiring a reason, then a danger banner with Restore replaces it. Production toggles always confirm before applying. Light canvas #F4F6FA, white panels, 8px card radius, indigo #4F46E5 primary, JetBrains Mono for keys/percentages/JSON, Inter for UI text, an SDK evaluation sandbox panel showing syntax-tinted JSON resolution trace. No gradients, no decorative illustration.",
 "prompt_zh": "发布工程控制台：深色侧栏+开关清单/灰度检查器双栏，环境按风险配色、百分比滑杆松手才生效、定向规则首条命中、变体权重和为100%、熔断需填原因并可恢复。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T09:12:17+08:00",
 "source": "同类收集，非原作摘录：VibeFather《Feature Flag Rollout Control Console》模板页与 Nasaq FeatureFlagDetail 文档（环境开关/滑杆、定向规则、变体权重、熔断填原因、审计历史，2026-12-10 搜索核对主题要点后原创改写）；https://vibefather.ai/templates/feature-flag-rollout-control-console ；https://docs.nasaqui.com/components/feature-flag-detail"
}
```

#### 公开服务状态页（事故时间线） (`saas-status-page-public`)

```json
{
 "id": "saas-status-page-public",
 "title": "公开服务状态页（事故时间线）",
 "category": "SaaS后台",
 "styles": [
  "极简",
  "可信赖",
  "状态色"
 ],
 "scenario": "SaaS 对外状态页：组件健康、90 天可用率与事故更新",
 "prompt": "Design a public status page for a SaaS product, single column max-width 880px, calm and trustworthy, works in light and dark mode. Top: product logo left, Subscribe button right (email / RSS / webhook choices in a small popover). Below, one overall banner whose color and wording reflect the worst component state — 'All systems operational' green, degraded amber, partial outage orange, major outage red, maintenance blue — and it must never claim all-clear while an incident is open. Component groups (API, Dashboard, Webhooks, File exports) each row: name, current status written as text next to its colored dot (never color alone), 90 daily uptime bars (one bar per day, worst-incident color that day, blue for maintenance, grey for no data) with hover tooltip showing date and level, and the 90-day uptime percentage in tabular numbers underneath. Active incident card: title, impact badge, started time and live duration, then a vertical timeline of updates in order — Investigating, Identified, Monitoring, Resolved — each timestamped in UTC with relative time. Scheduled maintenance gets its own separate section so planned work never reads as an outage. Footer: past-incidents archive link, RSS and status.json links. Semantic status color tokens, 1px borders instead of shadows, generous whitespace, no marketing copy, no charts beyond the uptime bars.",
 "prompt_zh": "对外状态页：顶部订阅入口、最差组件决定横幅文案、组件行带90天可用率条（状态必有文字不只靠颜色）、事故按排查→定位→监控→恢复时间线、维护单独分区。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T09:12:17+08:00",
 "source": "同类收集，非原作摘录：JustFigma《Customer Incident Status Page UI》与 Levelrail 公开状态页文档（组件分组、90 天条、事故四阶段、维护分区、状态文字+颜色双编码，2026-12-10 搜索核对主题要点后原创改写）；https://justfigma.com/designing-customer-incident-status-page-and-communication-ui-in-figma/ ；https://docs.levelrail.com/status-page"
}
```

#### 间隔重复闪卡复习 (`edu-flashcard-review`)

```json
{
 "id": "edu-flashcard-review",
 "title": "间隔重复闪卡复习",
 "category": "在线教育",
 "styles": [
  "纸卡质感",
  "暖色",
  "专注"
 ],
 "scenario": "背单词/备考：翻卡自评四档与今日到期队列",
 "prompt": "Design a spaced-repetition flashcard review app, phone-first (390px) with a warm paper-card feel: cream canvas #FAF9F5, white cards, one terracotta accent, Fraunces for card fronts and Plus Jakarta Sans for UI. Home: deck list where each deck shows cards due today as a bold count, a daily-goal progress ring, and a 28-day consistency heatmap. Review screen is the hero: a large card that flips in 3D (preserve-3d, backface-visibility) on tap or Spacebar — front shows the word/question with a small pronunciation speaker button, back shows answer, example sentence and a muted hint line. Before flipping, only one 'Show answer' button; after flipping, four big rating buttons in a row — Again / Hard / Good / Easy — each labeled with the real next interval it will schedule (e.g. <10m, 1d, 3d, 7d) computed from SM-2-style rules, color-coded from red to green but always with text labels. Top bar: session progress (12/40), remaining new vs review counts, close button. Keyboard: 1-4 rate, Space flips. Under prefers-reduced-motion the flip becomes an instant crossfade. Empty state when nothing is due: calm illustration-free message with tomorrow's due count and a 'study ahead' secondary button. No fake phone frame, no gamified confetti.",
 "prompt_zh": "暖纸卡风闪卡复习：牌组列表带今日到期数与目标环，3D翻卡后四档自评按钮各自标真实下次间隔，键盘1-4评分，减少动效时翻卡改淡入淡出。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Mythex《How to Build a Flashcard App》与 VibeFather《Flashcard Language Learning App》模板页（四档评分与间隔、到期队列、3D 翻卡、目标环/热力图、reduced-motion 降级，2026-12-10 搜索核对主题要点后原创改写）；https://mythex.ai/guides/how-to-build-a-flashcard-app ；https://vibefather.ai/templates/flashcard-language-learning-app"
}
```

#### 洗衣上门取送 App (`mobile-laundry-pickup`)

```json
{
 "id": "mobile-laundry-pickup",
 "title": "洗衣上门取送 App",
 "category": "移动端App",
 "styles": [
  "清新蓝",
  "圆角卡片",
  "服务型"
 ],
 "scenario": "O2O 洗衣：选服务、按件计价、预约取送时段",
 "prompt": "Design a laundry pickup-and-delivery app home + booking flow, 390px mobile, fresh service look: clear blue #51A7D9 primary, warm yellow #FFCA42 only for offers/badges, pale blue-white surfaces #F4FBFF, Poppins, rounded 16px cards, generous whitespace. Home: greeting + current address row, a live order status card when an order is in progress (Picked up → Washing → Out for delivery stepper with ETA), service category tiles (Wash & Fold per-kg, Dry Clean per-item, Ironing, Shoe Care) each with starting price, and nearby providers with rating, turnaround time and distance. Booking is one decision per step with a persistent progress header (Service → Items → Schedule → Pay): item picker with quantity steppers and per-item prices (shirt, suit, dress, duvet), a sticky basket bar showing item count and running total in tabular numbers; schedule step offers pickup and delivery date chips plus 2-hour time-slot grid, with unavailable slots visibly disabled and a note when express 24h is chosen (+40% fee shown inline); special-instructions field with quick chips (stain treatment, fragrance-free, fold vs hang). Price summary always itemized — service, express fee, delivery, discount — never a single mystery total. Bottom tab bar: Home, Orders, Offers, Profile. Every primary action is one full-width button; no carousel banners.",
 "prompt_zh": "清新蓝洗衣取送：首页带在途订单步进卡与服务类目价，预约四步一屏一决策，按件计价+常驻购物篮总价，取送时段网格、加急费明示、费用逐项拆分。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor",
  "即梦"
 ],
 "added_at": "2026-12-10T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Irshad《Laundry App》案例页与 Behance《Laundry Service App UI Design》（服务/按件/取送/支付分步、蓝黄配色、状态追踪、特殊说明，2026-12-10 搜索核对主题要点后原创改写）；https://www.byirshad.com/case-study/laundry-app-design.html ；https://www.behance.net/gallery/170819147/Laundry-Service-App-UI-Design"
}
```

#### 美术馆展览微站 (`landing-exhibition-microsite`)

```json
{
 "id": "landing-exhibition-microsite",
 "title": "美术馆展览微站",
 "category": "落地页官网",
 "styles": [
  "编辑排版",
  "暖奶油色",
  "安静"
 ],
 "scenario": "展览专题页：策展叙事、重点作品与参观信息",
 "prompt": "Design an exhibition microsite for a small museum show, editorial and quiet: warm cream background, muted olive and terracotta accents, a serif display face for the exhibition title paired with a neutral sans for captions, calm vertical rhythm with large section spacing. Hero: exhibition title set huge across two lines, dates and venue in a small caps meta row, one full-bleed artwork image with its caption and credit line attached directly beneath (title, artist, year, medium) — credits never separated from images. Then a short curatorial statement in a narrow 640px column, visually distinct from factual details. Featured works: an asymmetric grid keeping each photograph at its original aspect ratio (no forced cropping), each with title/year/medium caption and a one-line curatorial note in italic. Visiting section as a plain fact table: opening hours, ticket prices, address, transport, accessibility notes, last-entry time — scannable in five seconds. A curator credits block and a simple 'Plan your visit' button that scrolls to the visiting table. No autoplay video, no parallax, no ticket-sales urgency badges; images carry descriptive alt text and captions stay readable at 390px.",
 "prompt_zh": "安静编辑风展览微站：奶油底+橄榄/陶土色，巨字标题配全幅作品且图注署名紧贴图片，作品网格保留原比例，参观信息做成五秒可扫的事实表。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-10T09:12:17+08:00",
 "source": "同类收集，非原作摘录：OpenDesign《Exhibition Microsite Design Prompt》（展览概念/重点作品/参观信息/策展署名、暖奶油+橄榄+陶土、图注与版权紧贴作品，2026-12-10 搜索核对主题要点后原创改写）；https://open-design.ai/prompts/exhibition-microsite/"
}
```

#### 键盘焦点环细节（focus-visible） (`detail-keyboard-focus-visible`)

```json
{
 "id": "detail-keyboard-focus-visible",
 "title": "键盘焦点环细节（focus-visible）",
 "category": "细节优化",
 "styles": [
  "无障碍",
  "细节",
  "系统级"
 ],
 "scenario": "给已有界面补齐键盘导航：焦点可见、顺序合理、关闭回焦",
 "prompt": "Refine this interface for keyboard users without changing its visual design. Define the focus indicator once, globally: every focusable element gets the same :focus-visible style — a 2px solid outline in the accent color with 2px offset, following the element's border-radius, never removed for cleanliness and never shown on mouse click. Audit the tab order so it follows the visual reading order; add a skip-to-content link as the first tab stop. Menus, listboxes and tab bars: arrow keys move within the widget, Home/End jump to first/last, Escape closes the top layer, and closing any menu, dialog or sheet returns focus to the element that opened it. Modal dialogs trap focus while open; non-modal panels must not. Sticky headers must never obscure the focused element (scroll-margin-top on focus targets). Touch targets at least 44x44px on mobile and 24px minimum on desktop — expand the hit area invisibly when the visual control is smaller. Tooltips and popovers open on focus, not hover only; nothing essential is hover-only. Respect prefers-reduced-motion: transitions collapse to instant state changes at the token level, keeping every state change but removing travel. Verify with a keyboard-only pass through the main task and report any stop where focus is invisible, trapped or lost.",
 "prompt_zh": "不改视觉只补键盘体验：全局统一2px焦点环（仅键盘触发）、Tab顺序贴合视觉、菜单方向键与Esc、弹窗关后回焦、粘性头不遮焦点、触控区≥44px、减少动效时只留状态变化。",
 "tools": [
  "Cursor",
  "v0",
  "Lovable"
 ],
 "added_at": "2026-12-10T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Skill.Fish《UI/UX Accessibility & Performance Guidelines》与 Persona Design System 无障碍页（focus-visible 全局定义、焦点管理/回焦、目标尺寸、reduced-motion 令牌级降级，2026-12-10 搜索核对主题要点后原创改写）；https://www.skill.fish/skill/ui-ux-accessibility-performance-guidelines ；https://pds.withpersona.com/foundations/accessibility"
}
```

## 2026-12-11 · Motion Library 收集（5 条进待验证区）

来源：Motion Library 英文详情页（https://motion.kittenjam.com/en/fx/11/、/fx/10/、/fx/9/、/fx/7/、/fx/6/，2026-12-11 打开详情页核对 AI prompt 英文原文，照录；五页均注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads），名称与描述来自原作者整理，预览为复刻；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；中文详情页 /zh/fx/N/ 均返回 404，本批标题为英文名直译）。与正式库 129 条 + 待验证区逐一去重：字母雨与正式库 wearable-watchface-matrix（Matrix 数字雨表盘）不同（整块背景假名雨柱、无表盘信息）、定格抖動与待验证区 ml-jitter-settle（抖動平復，抖动后落定的入场）不同（本条为持续逐帧跳变的 idle loop）、波浪字与待验证区 ml-elastic-wave（彈性波浪拉伸，文字整体拉伸）不同（本条逐字依次起伏+左右轻摆、双色交替）、萬花筒文字与待验证区 ml-text-spiral（文字螺旋）不同（本条同一词 12 份放射状花形排列、整体慢转+各自呼吸）、心跳脈衝与待验证区 ml-pulse-grid（脈動格子，8×4 格子脉动）不同（本条为文字本身心跳式两次缩放+同心涟漪）；另 No.008 倒數砸落 Number Slam 已于 2026-11-30 收过（ml-number-slam），本轮跳过、改收 No.006。5 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，5 条留待后续轮次。added_at 统一记本轮时间 2026-12-11T08:05:00+08:00。候选：No.005 留待下轮。

#### Motion Library：字母雨 Letter Rain (`ml-letter-rain`)

```json
{
 "id": "ml-letter-rain",
 "title": "Motion Library：字母雨 Letter Rain",
 "category": "细节优化",
 "styles": [
  "背景",
  "动效",
  "幻想"
 ],
 "scenario": "页面需要幻想氛围背景装饰、整块假名雨持续下落时",
 "prompt": "The whole block's background is filled with vertical columns of kana characters falling continuously like rain, each column at its own speed (about 3–5 s to fall); a few columns use the accent color and the rest a low-contrast tone. A fantasy background.",
 "prompt_zh": "字母雨：整块背景竖排假名雨柱持续下落、各列速度不同、少数强调色、约 3–5 秒一落，幻想氛围背景。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T08:05:00+08:00",
 "source": "Motion Library No.011 字母雨 Letter Rain（https://motion.kittenjam.com/en/fx/11/，2026-12-11 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；中文详情页 /zh/fx/11/ 返回 404，标题为英文名直译）"
}
```

#### Motion Library：定格抖動 Stop Motion (`ml-stop-motion`)

```json
{
 "id": "ml-stop-motion",
 "title": "Motion Library：定格抖動 Stop Motion",
 "category": "细节优化",
 "styles": [
  "文字",
  "动效",
  "手作"
 ],
 "scenario": "标题想带手作玩具感的逐帧抖动时",
 "prompt": "Each letter jitters and rotates slightly at random in discrete frame-by-frame jumps (like stop-motion, no smooth transitions), each on its own rhythm. About a 0.9 s loop, handmade and toy-like.",
 "prompt_zh": "定格抖動：每个字母以离散逐帧跳变随机轻微抖动旋转、无平滑过渡、各字母节奏不同，约 0.9 秒循环、手作玩具感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T08:05:00+08:00",
 "source": "Motion Library No.010 定格抖動 Stop Motion（https://motion.kittenjam.com/en/fx/10/，2026-12-11 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；中文详情页 /zh/fx/10/ 返回 404，标题为英文名直译）"
}
```

#### Motion Library：波浪字 Wave Letters (`ml-wave-letters`)

```json
{
 "id": "ml-wave-letters",
 "title": "Motion Library：波浪字 Wave Letters",
 "category": "细节优化",
 "styles": [
  "文字",
  "动效",
  "标题"
 ],
 "scenario": "Hero 大标题想要轻松夏日感的波浪起伏时",
 "prompt": "Letters rise and fall in sequence with a slight side-to-side sway, forming a continuous flowing wave; letters can alternate between two tones. About 1.4 s per wave, relaxed and summery.",
 "prompt_zh": "波浪字：字母依次起伏、轻微左右摇摆、连成流动波浪，可双色交替，约 1.4 秒一波、轻松夏日感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T08:05:00+08:00",
 "source": "Motion Library No.009 波浪字 Wave Letters（https://motion.kittenjam.com/en/fx/9/，2026-12-11 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；中文详情页 /zh/fx/9/ 返回 404，标题为英文名直译）"
}
```

#### Motion Library：萬花筒文字 Text Kaleido (`ml-text-kaleido`)

```json
{
 "id": "ml-text-kaleido",
 "title": "Motion Library：萬花筒文字 Text Kaleido",
 "category": "细节优化",
 "styles": [
  "文字",
  "动效",
  "品牌"
 ],
 "scenario": "品牌词/Logo 想做旋转万花筒装饰时",
 "prompt": "The same word is copied 12 times and arranged radially around the center like a flower; the whole thing rotates slowly while each copy breathes in and out, creating a kaleidoscope. Neighboring copies alternate between a darker and a lighter tone. About 7 s per rotation.",
 "prompt_zh": "萬花筒文字：同一词复制 12 份放射状排成花形、整体慢转、每份呼吸缩放、相邻深浅交替，约 7 秒一转。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T08:05:00+08:00",
 "source": "Motion Library No.007 萬花筒文字 Text Kaleido（https://motion.kittenjam.com/en/fx/7/，2026-12-11 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；中文详情页 /zh/fx/7/ 返回 404，标题为英文名直译）"
}
```

#### Motion Library：心跳脈衝 Heartbeat Zoom (`ml-heartbeat-zoom`)

```json
{
 "id": "ml-heartbeat-zoom",
 "title": "Motion Library：心跳脈衝 Heartbeat Zoom",
 "category": "细节优化",
 "styles": [
  "文字",
  "动效",
  "强调"
 ],
 "scenario": "想让关键词像心跳一样搏动强调时",
 "prompt": "Like a heartbeat, the text scales up twice in a quick “ba-dum” and returns to size; each beat sends out two circular ripples from the center that fade away. About 1.3 s per beat.",
 "prompt_zh": "心跳脈衝：文字像心跳般快速两次放大回弹、每跳自中心扩散两圈渐隐涟漪，约 1.3 秒一跳。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T08:05:00+08:00",
 "source": "Motion Library No.006 心跳脈衝 Heartbeat Zoom（https://motion.kittenjam.com/en/fx/6/，2026-12-11 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；中文详情页 /zh/fx/6/ 返回 404，标题为英文名直译）"
}
```

## 2026-12-11 · 空间收集轮次新增（公开渠道同类收集，待验证）

来源核对：6 条均于 2026-12-11 经 web 搜索核对公开渠道主题要点（Lovable Academy/RapidDev 销售线索看板、Devpost AI Wrong-Answer Notebook 与 Missnote/SuturedNotes 错题复习、design.dev 与 aiwebstyle 会议活动落地页、RapidDev v0 众筹模板与 IAS 众筹页设计、Sleek Tally 时间追踪与 OpenDesign 工时报表、aicssanimations 智能手表活动表盘与 Arc UI 活动圆环组件），只按主题原创改写，标注「同类收集，非原作摘录」，未逐字摘录来源提示词。去重：与正式库及待验证区既有 id/场景+风格均不重复（CRM 看板区别于通用 saas-kanban，是销售阶段/金额/成交日期专项；错题本区别于 edu-flashcard-review 闪卡，是按知识点归因+1/3/7/15 天间隔复习；会议落地页区别于 landing-exhibition-microsite 展览微站，是演讲者/日程/票档海报风；众筹页为库内未有场景；时间追踪区别于 mobile-pomodoro-timer 番茄钟，是计费工时+周工时表+审批；活动圆环表盘区别于 wearable-watchface-matrix 数字雨表盘）。6 条均无来源视频，按旧法生成验证；本轮只进待验证区，不写 prompts.json。added_at 统一记本轮时间 2026-12-11T09:12:17+08:00。

#### 销售线索跟进看板（CRM Pipeline） (`saas-crm-pipeline-kanban`)

```json
{
 "id": "saas-crm-pipeline-kanban",
 "title": "销售线索跟进看板（CRM Pipeline）",
 "category": "SaaS后台",
 "styles": [
  "极简",
  "高密度",
  "专业"
 ],
 "scenario": "销售团队：按阶段拖动商机、盯紧本月成交",
 "prompt": "Design a CRM pipeline tracker for a small sales team, 1440px desktop, light minimalist theme. Top summary bar: total pipeline value, number of open deals, weighted forecast and deals closing this month, all in tabular numbers. Below, a Kanban board with five columns — Lead, Qualified, Proposal, Negotiation, Closed Won / Lost — each column header showing stage count and summed deal value. Deal cards show company name, contact avatar, deal value in bold, expected close date (red when overdue), stage badge and a small probability bar; drag a card between columns to change stage with an optimistic snap. Clicking a card opens a right-side detail sheet: contact info, linked deals, and a chronological activity feed (calls, emails, meetings, notes) with a quick log-a-call box at the bottom. Left sidebar: Pipeline, Contacts, Activities, Reports. Inter font, white cards on a #F4F6FA canvas, 8px radius, indigo #4F46E5 primary, green for won, grey-red for lost, subtle 1px borders instead of shadows, no decorative illustration.",
 "prompt_zh": "销售线索看板：顶部总商机/加权预测/本月成交汇总，五阶段看板拖卡改阶段，卡片带金额/预计成交日/概率条，点开右侧抽屉看联系人、关联商机与跟进时间线。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Lovable Academy《CRM & pipeline tracker》与 RapidDev《Build a CRM System in Lovable》（看板五阶段、商机卡金额/成交日、右侧联系人抽屉+跟进时间线、顶部汇总条，2026-12-11 搜索核对主题要点后原创改写）；https://academy.lovable.app/academy/what-to-build/crm-and-pipeline-tracker ；https://rapidevelopers.com/how-to-build-lovable/crm-system"
}
```

#### AI 错题本：按知识点归因+间隔复习 (`edu-wrong-question-notebook`)

```json
{
 "id": "edu-wrong-question-notebook",
 "title": "AI 错题本：按知识点归因+间隔复习",
 "category": "在线教育",
 "styles": [
  "纸感",
  "暖色",
  "专注"
 ],
 "scenario": "备考学生：把做错的题收进一本会自动提醒复习的错题本",
 "prompt": "Design a wrong-answer notebook app for exam-prep students, mobile-first 390px, warm paper-like theme. Home shows today's review queue as a count ring ('12 due today') above a subject breakdown (Math 5, Physics 4, English 3). Each mistake card: the question (photo or text), the student's wrong answer struck through next to the correct answer, a short step-by-step explanation of why it was wrong, and a mistake-type tag — didn't know, calculation slip, careless, ran out of time. Review flow: one question per screen, answer again on a blank ruled page, then rate yourself; correct three times in a row retires the question, a wrong answer restarts it tomorrow on a 1 / 3 / 7 / 15-day spaced schedule. Stats page: open vs learned counts per subject and a bar chart of mistake types so the student sees what keeps tripping them up. Add-question flow: snap a photo of the test paper, drag the frame to fit the question, pick subject and mark the correct answer. Warm cream #FAF6EF background, ink #1E1B16 text, one coral #E85D3D accent for due items, serif headings with a clean sans body, 12px card radius, no gradients, no gamified badges.",
 "prompt_zh": "备考错题本：今日待复习计数环+分科统计，错题卡并排错答与正解并标错因类型，答对三次才毕业、答错次日重来、1/3/7/15 天间隔推送，拍照框选即可收题。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Devpost《AI Wrong-Answer Notebook》（按知识点分类、1/3/7/15 天间隔、错因分步讲解）与 Missnote / SuturedNotes 错题队列（拍照收题、三次答对毕业、按科目与错因统计，2026-12-11 搜索核对主题要点后原创改写）；https://devpost.com/software/ai-wrong-answer-notebook ；https://suturednotes.com/features/mistake-review-queue ；https://apps.apple.com/mu/app/missnote-mistake-journal/id6755079356"
}
```

#### 会议活动落地页（海报风） (`landing-conference-event`)

```json
{
 "id": "landing-conference-event",
 "title": "会议活动落地页（海报风）",
 "category": "落地页官网",
 "styles": [
  "海报风",
  "大字排版",
  "撞色"
 ],
 "scenario": "两日单轨技术会议：首屏四要素+演讲者+日程+票档",
 "prompt": "Design a loud poster-style landing page for 'Signal 27', a two-day single-track front-end conference in Lisbon, desktop-first responsive. Full-bleed color bands, no gradients: cobalt #1F3BFF, cream #F4F1EA, ink #0E0E10, coral #FF7A59 accent. Hero: the four facts above the fold at 16px or larger — event name, date with timezone, city and venue, one sentence on what happens — plus a live countdown to doors-open, a solid cream pill 'Get tickets' button, and a rotating circular sticker ('ONE TRACK · 24 TALKS · 600 PEOPLE'). Speakers section: 8 speakers in a 4-column grid, square portrait blocks with initials, name and role underneath. Schedule: day tabs (Day 1 / Day 2), each talk row with start time in venue timezone, duration, title and speaker, scannable in under 30 seconds. Tickets: three tiers with price, what is included and remaining quantity, sold-out tier shown struck through, not hidden. Then sponsors logo cloud and an FAQ covering cost, refunds, recording, accessibility and remote attendance. Enormous uppercase display type (condensed, tight tracking), square corners everywhere, 2px solid ink rules, mono font for every date and price, register button repeated three times — hero, after schedule, footer. No stock photos, no SaaS-style feature grid.",
 "prompt_zh": "会议海报风落地页：钴蓝+奶油+墨色全幅色块，首屏四要素+实时倒计时+旋转贴纸，8 位演讲者网格、两日日程标签页、三档票价（含售罄划线），报名按钮出现三次。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T09:12:17+08:00",
 "source": "同类收集，非原作摘录：design.dev《Event Landing Page》（Signal 27  gig 海报风、倒计时、日程标签、票档）与 aiwebstyle《Launch / Event Page》配方（首屏四要素、三次报名、带时区日程、五问 FAQ，2026-12-11 搜索核对主题要点后原创改写）；https://design.dev/templates/landing-pages/event-landing-page/ ；https://www.aiwebstyle.com/recipes/launch-page.html"
}
```

#### 众筹 campaign 页：目标进度+回报档位 (`landing-crowdfunding-campaign`)

```json
{
 "id": "landing-crowdfunding-campaign",
 "title": "众筹 campaign 页：目标进度+回报档位",
 "category": "落地页官网",
 "styles": [
  "信任感",
  "暖色",
  "单列叙事"
 ],
 "scenario": "创作者众筹新产品：先证明可交付，再请人支持",
 "prompt": "Design a rewards crowdfunding campaign page for a maker's new hardware product, mobile-first single column (most backers read on a phone, one hand). Order is the argument, top to bottom: hero image plus a one-sentence definition of what it is; a short product video placed high; the problem in the backer's own words; three benefits, each with its own image or 3-second GIF loop, never a bullet list; how it works with an exploded or cutaway view; specs with real numbers, weights, materials and a scale reference; a comparison against the alternatives including doing nothing. Funding card pinned near the top on desktop and as a sticky bottom bar on mobile: animated progress bar of amount raised vs goal, backers count, days remaining, percent funded in tabular numbers, and a clear all-or-nothing line above the Back button. Reward tiers as visual cards (max six): a small thank-you tier, the main product tier labelled Best Value, a bundle tier and one high anchor tier that makes the main tier look reasonable — each with price, what is in the box as an image, quantity limit and estimated delivery month. Then a production timeline, the team with faces and names, an honest Risks and challenges section naming real risks and how each is managed, FAQ answering the real objections, and a Recent backers feed (avatar, name, pledge amount). Warm neutral canvas, one confident accent, generous whitespace, no text baked into images, thumb-sized tap targets on every tier card.",
 "prompt_zh": "众筹销售信式长页：首屏一句话定义+视频，三大卖点各配图或动图、规格给真数，筹款卡带进度条/人数/剩余天数与全有或全无说明，回报档卡片化、主档标最值，风险与交付时间线写实在。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T09:12:17+08:00",
 "source": "同类收集，非原作摘录：RapidDev《V0 Crowdfunding Page Template》（CampaignHero/筹款进度条/回报档卡/最新支持者/FAQ）与 IAS《How to Design a Kickstarter Page That Sells》（销售信式章节顺序、单列拇指阅读、回报档设计、风险作信任资产，2026-12-11 搜索核对主题要点后原创改写）；http://rapidevelopers.com/v0-template/community-crowdfunding ；https://iascreative.com/blog/kickstarter-campaign-page-design"
}
```

#### 自由职业时间追踪：计时+周工时表+审批 (`efficiency-time-tracker`)

```json
{
 "id": "efficiency-time-tracker",
 "title": "自由职业时间追踪：计时+周工时表+审批",
 "category": "效率工具",
 "styles": [
  "账本风",
  "等宽数字",
  "高密度"
 ],
 "scenario": "按小时计费的自由职业者：记时、算钱、交工时表",
 "prompt": "Design a time tracking app for freelancers billing by the hour, mobile-first 390px, graph-paper ledger aesthetic. Timer home: a giant monospace running counter, project selector, and a signature running-clock pill docked at the top — pulsing lime dot, active project name, ticking counter. Entries log: date-grouped tracked blocks with project tags and durations right-aligned in a tabular column, daily total per day. Projects view: active clients with hours logged against each budget as thin horizontal bars. Reports: total tracked and billable hours on top, a per-day bar chart with today highlighted, and a billable vs non-billable split with percentages. Timesheet: a weekly grid of projects against days with hours in each cell, daily total row and week navigation arrows; submitting the week locks editing, and a reviewer returning it must give a reason before it unlocks. Profile: hourly rate, currency and rounding rule fields, integration toggles for Linear, Notion and QuickBooks. Warm white #FAF8F3 background, ink #1A1C1E text, one lime #C4F042 accent, JetBrains Mono for all numbers and times, Inter for labels, hairline grid lines, 8px radius, no gradients, no decorative illustration.",
 "prompt_zh": "自由职业计时账本：顶部运行中时钟胶囊+巨型等宽计时器，按日分组的工时记录、客户预算条、计费/非计费拆分报表，周工时表提交即锁定、退回须填理由。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Sleek《Time Tracking App UI Design Template》（Tally：计时首页/工时记录/客户预算条/报表/周工时表六屏、账本风配色）与 uicookies《Hourledger》（工时表提交锁定、退回须填理由、审批快照，2026-12-11 搜索核对主题要点后原创改写）；https://sleek.design/templates/time-tracking-app ；https://uicookies.com/downloads/hourledger/"
}
```

#### 智能手表活动圆环表盘 (`wearable-activity-rings-face`)

```json
{
 "id": "wearable-activity-rings-face",
 "title": "智能手表活动圆环表盘",
 "category": "智能穿戴",
 "styles": [
  "深色",
  "OLED",
  "极简"
 ],
 "scenario": "智能手表表盘：一眼看清今日活动三环与心率",
 "prompt": "Design a smartwatch activity face for a 700×860 OLED display, pure black #000000 canvas — black pixels stay off, saturated color carries the information. Top: huge condensed time with seconds beside it in fixed-width cells, date and weekday, weather and a battery arc. Middle: three concentric activity rings (outer radius 170, 40px wide, 6px gaps, round caps) — Energy rose #FF4F6D, Workout amber #FFB020, Steps periwinkle #7B8CFF, each over a faint 18% track of its hue — filling clockwise from 12 o'clock, each ring closing exactly on 100% with a single soft ripple; beside them, readouts in matching ring colors with current vs goal values (e.g. 402 / 540 kcal). Bottom: a heart panel with a drawn heart, current bpm in large numerals, and the last minute of readings as a scrolling rose line. Values count up together with their rings, never spinning; seconds tick once per second; bpm updates every 0.8s and the heart pulses at the current rate in scale only, never brightness. Always-on rest state at 45% brightness with seconds and trace hidden; waking is a 0.4s brightness ramp with a 2% scale-up. Every number also exists as text next to its ring for screen readers (SVG marked aria-hidden). No gradients, no watch-case chrome, no extra complications.",
 "prompt_zh": "OLED 纯黑表盘：大号凝缩时间+秒数，红/琥珀/蓝紫三环自 12 点顺时针闭合、达标时泛一圈涟漪，旁附数值与目标，底部心率折线随心跳缩放，常亮态 45% 亮度、抬腕 0.4 秒唤醒。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-11T09:12:17+08:00",
 "source": "同类收集，非原作摘录：aicssanimations《Smartwatch Activity Face》（纯黑 OLED、三环闭合涟漪、心率折线、常亮唤醒）与 Arc UI《Activity rings》（同心环超 100% 第二圈、周切换、图例切换，2026-12-11 搜索核对主题要点后原创改写）；https://www.aicssanimations.com/directory/Motion-Prompts/smartwatch-activity-face ；https://uiarc.dev/components/activity-rings"
}
```

## 2026-12-12 · Motion Library 收集（4 条进待验证区）

来源：Motion Library 英文详情页（https://motion.kittenjam.com/en/fx/5/、/fx/4/、/fx/3/、/fx/2/，2026-12-12 打开详情页核对 AI prompt 英文原文，照录；四页均注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；标题为英文名直译）。去重：与正式库及待验证区逐一比对，崩解（粒子飘散）与 ml-pixel-dissolve 像素溶解、ml-crumble-down 崩塌不同，爆炸飞散与 ml-word-burst 词爆不同，硬币翻跳与 ml-letter-bounce 字母弹跳不同，激光切字无同类；No.001 Lightning Strike 已收过（ml-lightning-strike），本轮跳过。4 条均为动效类、无来源视频，按旧法生成验证；本轮验证额度已用满，留待后续。added_at 统一记 2026-12-12T08:05:00+08:00。

#### Motion Library：文字崩解 Disintegrate (`ml-disintegrate`)

```json
{
 "id": "ml-disintegrate",
 "title": "Motion Library：文字崩解 Disintegrate",
 "category": "细节优化",
 "styles": [
  "文字动效",
  "退场",
  "粒子"
 ],
 "scenario": "标题需要戏剧化消失退场、逐字化为粒子飘散时",
 "prompt": "Letter by letter from left to right, the text blurs, drifts up and to the right and fades out, while lots of small square particles float away around it; after it disappears it fades back in. About 3 s per loop, dramatic.",
 "prompt_zh": "文字崩解：逐字从左到右模糊、向右上漂移淡出，周围大量小方形粒子飘散，消失后淡回，约3秒循环，戏剧感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T08:05:00+08:00",
 "source": "Motion Library No.005 文字崩解 Disintegrate（https://motion.kittenjam.com/en/fx/5/，2026-12-12 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；标题为英文名直译）"
}
```

#### Motion Library：文字爆炸飞散 Explode Out (`ml-explode-out`)

```json
{
 "id": "ml-explode-out",
 "title": "Motion Library：文字爆炸飞散 Explode Out",
 "category": "细节优化",
 "styles": [
  "文字动效",
  "退场",
  "冲击"
 ],
 "scenario": "标题需要高冲击爆炸退场、字母四散再重组时",
 "prompt": "The text swells slightly to build up energy, then each letter flies off in a random direction, spinning, shrinking and fading out; after a pause they fly back and reassemble. Letters can alternate between the main and accent colors. About 2.8 s per loop, high impact.",
 "prompt_zh": "文字爆炸飞散：先微微膨胀蓄力，字母随机方向飞散旋转缩小淡出，停顿后飞回重组，主色与强调色交替，约2.8秒循环。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T08:05:00+08:00",
 "source": "Motion Library No.004 文字爆炸飞散 Explode Out（https://motion.kittenjam.com/en/fx/4/，2026-12-12 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；标题为英文名直译）"
}
```

#### Motion Library：硬币翻跳 Coin Flip (`ml-coin-flip`)

```json
{
 "id": "ml-coin-flip",
 "title": "Motion Library：硬币翻跳 Coin Flip",
 "category": "细节优化",
 "styles": [
  "文字动效",
  "待机循环",
  "游戏化"
 ],
 "scenario": "标题需要轻快游戏化待机动效、字母像硬币翻跳时",
 "prompt": "Each letter flips twice around the Y axis like a coin while jumping up, then bounces once more after landing, with a delay of about 0.14 s between letters. About 2.4 s per loop, light and playful.",
 "prompt_zh": "硬币翻跳：逐字绕Y轴翻转两次并跳起、落地再弹一次，字母间延迟约0.14秒，约2.4秒循环，轻快俏皮。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T08:05:00+08:00",
 "source": "Motion Library No.003 硬币翻跳 Coin Flip（https://motion.kittenjam.com/en/fx/3/，2026-12-12 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；标题为英文名直译）"
}
```

#### Motion Library：激光切字 Laser Cut (`ml-laser-cut`)

```json
{
 "id": "ml-laser-cut",
 "title": "Motion Library：激光切字 Laser Cut",
 "category": "细节优化",
 "styles": [
  "文字动效",
  "科幻",
  "标题"
 ],
 "scenario": "科幻标题需要激光横切、上下半错位再合拢时",
 "prompt": "A glowing laser line sweeps quickly from left to right across the middle of the text; once it passes, the top half shifts up-left and the bottom half down-right with a slight tilt, holds for a moment, then rejoins. About 2.6 s per loop, crisp and sci-fi.",
 "prompt_zh": "激光切字：发光激光线自左向右横扫文字中线，上半向左上、下半向右下微倾错位，停顿后合拢，约2.6秒循环，科幻利落。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T08:05:00+08:00",
 "source": "Motion Library No.002 激光切字 Laser Cut（https://motion.kittenjam.com/en/fx/2/，2026-12-12 打开英文详情页核对 AI prompt 英文原文，照录；该页注明参考来源 @ai_yunon_ai「40 text motion effects」（Threads）；站上注明复制时会自动附加「依照網站既有主題色搭配」说明；该站无源码与授权说明，只当收集来源与参考；标题为英文名直译）"
}
```

## 2026-12-12 · 公开渠道同类收集（5 条进待验证区）

来源：公开渠道主题页（API 密钥管理、RAG 引用 UX、尺码合身工具、公交实时发车、家庭能源流向，2026-12-12 搜索核对主题要点后原创改写，均为同类收集、非原作摘录；各条 source 内附链接）。去重：与正式库及待验证区逐一比对，API 密钥台与 saas-team-roles/saas-settings 等设置类不同，RAG 引用证据与 ai-chat-app/ai-prompt-playground 不同，尺码合身与 ecom-product-detail 的尺码 chips、ecom-returns-refund 不同，公交发车牌与 mobile-map-navigation/mobile-flight-status 不同，能源流向与 smart-home-dashboard 的房间设备总控不同。5 条均无来源视频，按旧法生成验证；本轮只收集，留待后续验证。added_at 统一记 2026-12-12T09:12:17+08:00。

#### API 密钥管理台：只显示一次的密钥与权限范围 (`saas-api-keys-console`)

```json
{
 "id": "saas-api-keys-console",
 "title": "API 密钥管理台：只显示一次的密钥与权限范围",
 "category": "SaaS后台",
 "styles": [
  "开发者工具",
  "安全",
  "浅色",
  "等宽字体"
 ],
 "scenario": "SaaS 设置页：创建、轮换、吊销 API 密钥而不泄露密钥",
 "prompt": "Design an API keys settings page for a developer SaaS, 1280px desktop, light canvas #F7F8FA with white panels, 8px radius, Inter for UI and JetBrains Mono for every key string. Header: title 'API keys', one line 'Keys give your code access to this workspace. Keep them out of the browser.', and a primary Create key button that disables with a reason when the plan cap of 10 active keys is reached. The list is scannable rows, not cards: name (Production server, Staging, Analytics export), masked key chip like sk_live_••••4f2a, scope badges (Read, Write), created date, last used as relative time ('3 hours ago', 'Never' in amber), expiry, and a row menu with Roll, Rename, Revoke. Create opens an inline row at the top of the list (rows below glide down): name field, scope toggles with plain-language explanations ('Read — list and fetch records', 'Write — create and change records, spends credits'), at least one scope required, expiry choices 30 / 90 / 365 days / never. On create, the full secret rises in once inside that same row, pre-selected, with a Copy button and the warning 'Copy it now — you will not see it again'; Done folds the secret away leaving only the masked chip, and the secret never appears in a toast, URL or storage. Rolling opens the new secret in the same row while the old key stays listed underneath counting down its 24-hour grace expiry. Revoke asks for confirmation naming the key and warning that running integrations will fail on the next request, in red; a failed create keeps the typed name and scopes and shows the server message inline. Empty state: 'No keys yet. Create one to call the API from your server.' No gradients, no decorative illustration.",
 "prompt_zh": "API 密钥台：行式列表带掩码芯片、权限徽标与最近使用时间，创建时选权限范围与有效期，完整密钥只在原行显示一次、复制后折叠成掩码，轮换保留旧钥匙 24 小时倒计时，吊销需点名确认。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Hairline UI《Free API keys screen for React and shadcn/ui》（密钥只显示一次、折叠成掩码芯片、创建时选 scopes、轮换无空档、吊销先确认）与 Wingo UI《API Key Management UI: Create, Show Once, Roll, Revoke》（可扫读列表、一次性揭示、限额警告，2026-12-12 搜索核对主题要点后原创改写）；https://hairlineui.com/ui/api-keys ；https://wingo-ui.com/blog/api-key-management-ui"
}
```

#### RAG 引用证据面板：逐句出处与原文高亮 (`ai-rag-citation-evidence`)

```json
{
 "id": "ai-rag-citation-evidence",
 "title": "RAG 引用证据面板：逐句出处与原文高亮",
 "category": "AI产品",
 "styles": [
  "可信",
  "文档阅读",
  "浅色",
  "双栏"
 ],
 "scenario": "知识库问答：每句结论都能点开核对原文出处",
 "prompt": "Design a grounded AI answer screen for an internal knowledge base, desktop two columns: answer on the left (max 720px reading width), evidence panel on the right (380px, sticky). Every generated sentence that came from a retrieved passage ends with a small numbered citation chip; chip color encodes retrieval confidence — green high, amber borderline — but always paired with the number so color is never the only signal. Sentences with no source get a faint dashed underline and a 'No source' tag, never a fake chip. Clicking a chip highlights the sentence, scrolls the evidence panel to that source card, and flashes the exact cited span highlighted inside a short excerpt of surrounding text; each card shows document name, section, last-edited date, owner, and a freshness banner when the document has not been edited in 18 months or its owner has left. The same document cited four times is one card with four highlighted spans, not four cards. Above the answer: a source-count line ('Based on 6 sources · 2 borderline') and filters for All / Borderline only / Freshness-flagged / Uncited. Hovering a chip shows a fast preview card (title + cited span) without a click; copying the answer keeps citations as bracketed numbers in the copied text. Calm document look: warm white ground, serif answer body at 17px/1.65, one deep-teal accent, hairline dividers instead of card shadows, visible focus rings, full keyboard path from chip to evidence card and back.",
 "prompt_zh": "RAG 引用证据：逐句编号芯片按置信度着色、无出处句子虚线下划线，点开右侧证据卡高亮原文片段并标新鲜度，同文档多处引用合并成一张卡，可按存疑/过期/无出处筛选。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T09:12:17+08:00",
 "source": "同类收集，非原作摘录：AYDesign《AI RAG citation UX design patterns for 2026》（行内引用标记、侧栏来源面板、信任/新鲜度徽标、深链到原文段落）与 PursuitAgent《Citation UI: three designs we tried, two we kept》（逐句芯片置信度色带、证据卡按文档分组、新鲜度横幅、复制保留引用，2026-12-12 搜索核对主题要点后原创改写）；https://www.aydesign.ai/blog/ai-rag-citation-ux-design-patterns-2026 ；https://www.pursuitagent.com/resources/blog/citation-ui-case-studies"
}
```

#### 尺码合身推荐：贴着尺码选择器的三问向导 (`ecom-size-fit-finder`)

```json
{
 "id": "ecom-size-fit-finder",
 "title": "尺码合身推荐：贴着尺码选择器的三问向导",
 "category": "电商零售",
 "styles": [
  "时尚电商",
  "转化优化",
  "浅色",
  "移动优先"
 ],
 "scenario": "服装商品页选尺码时：用最少输入给出可信的尺码建议",
 "prompt": "Design a size fit finder embedded in a fashion product page, mobile-first 390px, placed directly beside the size selector — never hidden in a help page or footer link. Entry is one quiet line under the size chips: 'Not sure? Find your size in 20 seconds'. Tapping opens a bottom sheet with at most three questions, one per step, each skippable with a visible Skip: usual size in this brand, height, and fit preference (Slim / Regular / Relaxed as three tappable silhouettes); every field explains in one line why it is asked and the result still appears if steps are skipped. The result leads with the answer, not the form: a large recommended size ('Size M'), a confidence indicator in words plus a segmented bar (High / Medium / Low, never a bare percentage alone), and two or three plain fit notes localized to the body ('True at the waist, generous at the bust', 'Sleeves run long'). Back it with proof: '82% of shoppers with your profile kept size M' with the sample size shown, plus a 'Why this size?' expander revealing the inputs used and the garment's key measurements for M vs L side by side. The recommended size chip on the product page gets a small 'Recommended' marker but stays fully changeable; choosing a different size shows one gentle line ('Between sizes — L gives a relaxed fit') and never blocks checkout. No photo upload required, no account wall, measurements editable and deletable in one tap with a privacy note. Clean retail look: white ground, black text, one warm accent only for the recommendation, tabular numerals for measurements, 44px touch targets.",
 "prompt_zh": "尺码合身推荐：入口贴在尺码 chips 旁，三问底部弹层可跳过，结果先给大号推荐尺码+文字置信度+局部合身说明，附同类买家留存率与「为什么」展开，改选其他尺码只轻提示不拦截。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Ecom Design Pro《Fit Finder UX to Reduce Returns》（工具贴近尺码选择器、最少输入且可跳过、用评价与买家画像作证）与 Cleverence《Cut E-commerce Returns with AI Fit Visualization》（推荐尺码+置信区间+局部合身热区说明、无照片路径，2026-12-12 搜索核对主题要点后原创改写）；https://ecomdesignpro.com/fit-finder-ux/ ；https://www.cleverence.com/articles/business-blogs/reducing-high-return-rates-with-ai-fit-visualization-2719/"
}
```

#### 公共交通实时发车牌：倒计时与延误警示 (`mobile-transit-departures`)

```json
{
 "id": "mobile-transit-departures",
 "title": "公共交通实时发车牌：倒计时与延误警示",
 "category": "移动端App",
 "styles": [
  "出行",
  "深色",
  "大字号",
  "实时数据"
 ],
 "scenario": "通勤查车：打开就看到下一班还有几分钟、是否延误",
 "prompt": "Design a public-transit live departures app, 390px mobile, dark station-board look: near-black #101216 ground, off-white text, one amber accent reserved for alerts, tabular numerals everywhere so countdowns never jitter. Home answers one question first: the nearest stop name with walking minutes, then its next departures as large rows — line badge in the line's own color, destination, and time shown as a countdown for the next 10 minutes ('3 min', pulsing dot when live GPS-based) switching to clock time beyond that ('08:42'), with platform/bay on the right. Delayed rows show the scheduled time struck through beside the revised time and a '+6 min' tag; cancelled rows stay visible, dimmed, labeled Cancelled — never silently removed. A disruption banner sits above the list only when it affects a shown line, one sentence plus 'See alternatives' that swaps in the next workable connection with its transfer walking time. Saved trips pin to the top with per-trip alert settings (days, minutes-before, delay threshold) edited in one sheet; favorite stops and lines are one tap from any row. Data honesty: a small 'Updated 12s ago' line, and when the feed is stale over 2 minutes the countdowns freeze, turn grey and read 'Live times unavailable — showing timetable'. Bottom tabs: Departures, Trips, Lines, Alerts. Minimum 16px body text, 44px rows, works one-handed with gloves: no swipe-only actions, every action also a visible button.",
 "prompt_zh": "公交实时发车牌：深色站牌风，首屏即最近站点下一班倒计时（10 分钟内分钟数、以外钟点），延误划掉原时刻、取消不消失，扰动横幅给替代换乘，数据过期自动冻结并声明改看时刻表。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T09:12:17+08:00",
 "source": "同类收集，非原作摘录：PlaySignage《Public Transport Departure Board》（实时时刻、延误与取消、分钟倒计时与钟点切换、站台显示）与 Mobilitéit app 介绍（收藏行程、按天/提前量/延误阈值的扰动提醒）及 Publit 开源公交 App（附近站点实时分钟、换乘余量提醒，2026-12-12 搜索核对主题要点后原创改写）；https://playsignage.com/support/public-transport/ ；https://www.mobiliteit.lu/en/fares-and-practical-information/the-mobiliteit-app/ ；https://github.com/elija-7580/Publit"
}
```

#### 家庭能源流向：光伏、电池、电网与用电一屏看清 (`smart-home-energy-flow`)

```json
{
 "id": "smart-home-energy-flow",
 "title": "家庭能源流向：光伏、电池、电网与用电一屏看清",
 "category": "智能家居",
 "styles": [
  "数据可视化",
  "深色",
  "墙面屏",
  "实时"
 ],
 "scenario": "带光伏与储能的家庭：电从哪来、往哪去、还剩多少",
 "prompt": "Design a home energy flow dashboard for a house with rooftop solar and a battery, usable on a wall panel (1280px) and collapsing to a phone column. Put the home at the center, not the equipment: a house node in the middle with four satellite nodes — Solar (top), Battery (bottom), Grid (left), EV charger (right) — connected by flow lines whose animated dashes move in the actual direction of power and whose thickness scales with kW; each line is labeled with its current value in tabular numerals (e.g. Solar → Home 3.2 kW, Grid → Home 0.4 kW) so direction never depends on animation alone. The battery node shows state of charge as a ring plus 'full by 15:40' or 'empty by 23:10' at the current rate; the grid node flips its label between Importing and Exporting with today's bought vs sold kWh. One plain-language status sentence headlines the screen ('Solar is covering the house and charging the battery'), derived from the real flow state, with an honest 'Energy flow unavailable' state when meter data is missing instead of a frozen pretty picture. Below: today's totals strip (generated, consumed, self-sufficiency %), a 24-hour stacked area chart of solar vs consumption with battery charge shading, and at most three contextual saving suggestions tied to live data ('Run the dishwasher now — surplus solar for the next 2 hours') each with Dismiss. Dark slate ground #12161C, solar amber, battery green, grid blue, home white; color always paired with labels and arrows. Respect prefers-reduced-motion by freezing dash animation while keeping arrows and values.",
 "prompt_zh": "家庭能源流向：以家为中心，光伏/电池/电网/充电桩四节点连线方向与粗细随实时功率，电池环显电量与充满/耗尽时刻，顶部一句人话状态，数据缺失如实报不可用，下附今日总量、24 小时图与至多三条省电建议。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-12T09:12:17+08:00",
 "source": "同类收集，非原作摘录：Cathy Peng《Home Energy Management System》案例（以家为中心的实时流向、八种能源流状态、2–3 条情境化省电建议）与 PicoPixel《Energy Flow Dashboard》模板（电网—逆变器—家庭负载流向线、电池电量、汇总条，2026-12-12 搜索核对主题要点后原创改写）；https://cathypeng.me/case-6 ；https://picopixel.io/templates/energy-flow-dashboard/"
}
```

## 2026-12-13 · 公开渠道收集（Avalonia / Superdesign / Mejba / agskills）

来源核对：充电桩触屏见 Avalonia《Volthavn · EV Charging Kiosk》一句话提示词案例；收据邮件见 Superdesign《Editorial Serif Receipt Email》与 we.inc 订单确认清单；发票生成器见 Mejba《Invoice & Billing Tool Interface Generator》与 VibeFather 模板说明；赛车车库见 agskills《Build a custom car garage》。以上 4 条均为库里没有的场景（站端充电触屏、订单收据邮件、开票工具、赛车改装车库），只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 137 条 + 待验证区去重：充电桩触屏与 mobile-ev-charging-finder（找桩）不同，收据邮件与 email-transactional（欢迎/验证）不同。

### 公共充电桩触屏：双枪选择+电池环+充电曲线 (`car-ev-charging-kiosk`)

```json
{
 "id": "car-ev-charging-kiosk",
 "title": "公共充电桩触屏：双枪选择+电池环+充电曲线",
 "category": "车机出行",
 "styles": [
  "充电桩",
  "公共触屏",
  "斯堪的纳维亚"
 ],
 "scenario": "做公共充电站自助触屏，需要选枪、付款、看充电进度时",
 "prompt": "Design a public EV charging kiosk touchscreen, not a dashboard: saturated ultramarine ground, warm cream type, acid-green accents, oversized geometric shapes and heavy sans headlines with tabular numerals, Scandinavian industrial feel. Welcome screen shows station availability, current price per kWh and one huge 'Start charging' invitation beside an illustrated station with two independently selectable connectors, each labeled Available, Occupied or Unavailable in words as well as color. Guide the driver step by step — connector, plug in, charge limit and payment — with one instruction and one giant touch target per screen, never a sidebar or card grid. The live charging screen centers an enormous battery ring around a top-down car silhouette whose battery segments light up as charge rises; around it, in asymmetric poster type rather than cards: percent, current kW, kWh delivered, minutes remaining, cost so far and estimated range added. An expandable charging curve shows power over the session with a tappable readout. End state: a receipt screen with total energy, total cost, duration and a 'Done' that resets to welcome for the next driver. Every state must be readable from two meters away in daylight.",
 "prompt_zh": "公共充电桩触屏：群青底+奶油字+酸绿强调的斯堪的纳维亚海报风，欢迎屏双枪状态一目了然，引导式选枪/插枪/限额/付款一步一屏，充电屏以俯视车身外的大电池环为中心，功率/电量/剩余时间/费用/续航用大字排布，附可展开充电曲线与结束小票。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Avalonia《Volthavn · EV Charging Kiosk》一句话提示词案例（群青/奶油/酸绿、双枪可选、电池环绕俯视车身、充电曲线，2026-12-13 搜索核对要点后原创改写）；https://avaloniaui.net/ai/one-shots/ev-charging-kiosk — 与正式库 mobile-ev-charging-finder（找桩 App）不同，本条为站端自助触屏"
}
```

### 编辑风订单收据邮件：衬线标题+点线价格行 (`email-receipt-editorial`)

```json
{
 "id": "email-receipt-editorial",
 "title": "编辑风订单收据邮件：衬线标题+点线价格行",
 "category": "邮件模板",
 "styles": [
  "交易邮件",
  "编辑风",
  "衬线"
 ],
 "scenario": "做电商订单确认/收据邮件，想摆脱默认模板感时",
 "prompt": "Design a premium editorial order-confirmation receipt email in a centered 600px column on warm paper, ink text with a single deep-navy accent, condensed all-caps wordmark and a small order number at the top. A serif 'Thank you for your order' headline and one short greeting line, then a button pair: solid navy 'View your order' and outline 'Visit our store'. Order summary section with a serif ship-status subhead ('Preparing to ship — arrives Friday'), itemized rows each with a bordered thumbnail, product name, variant and quantity line, and a dotted leader line running to a right-aligned price; then a right-aligned subtotal / shipping / large Total block where the total is the biggest number in the email. Below, a two-column shipping and billing address grid, a shipping-method line, and an italic 'Have a question?' help prompt with a contact link. Footer with a serif tagline, two link columns and fine print. No promotional banners, no countdowns — it is a receipt first; every price right-aligned in tabular figures, subject line carries the order number.",
 "prompt_zh": "编辑风收据邮件：600px 居中栏、暖纸底+深海军蓝单强调，压缩大写字标+订单号、衬线感谢标题、实心/描边双按钮，商品行缩略图+点线引到右对齐价格，小计/运费/大号总计，收货与账单地址双栏，页脚衬线标语；无促销横幅，收据优先。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Superdesign《Editorial Serif Receipt Email》（600px 栏、衬线标题、点线价格行、地址双栏）与 we.inc 订单确认邮件清单（订单号/明细/总计/地址/求助入口、交易邮件不放促销，2026-12-13 搜索核对要点后原创改写）；https://superdesign.dev/library/editorial-serif-receipt-email ；https://we.inc/guides/order-confirmation-email-template — 与正式库 email-transactional（欢迎/验证）不同，本条为订单收据"
}
```

### 发票生成器：左编辑右实时预览+状态色 (`doc-invoice-generator`)

```json
{
 "id": "doc-invoice-generator",
 "title": "发票生成器：左编辑右实时预览+状态色",
 "category": "效率工具",
 "styles": [
  "发票",
  "自由职业",
  "实时预览"
 ],
 "scenario": "给自由职业者做开票工具，需要编辑与打印预览同屏时",
 "prompt": "Design a single-page invoice generator for freelancers, no account wall and no marketing hero — the invoice itself is the first-screen anchor. Left column is one scrollable editor: issuer and client details, invoice number, issue and due dates, line items that can be added, removed and drag-reordered (description, quantity, rate), tax and a fixed-or-percentage discount, notes and payment instructions. Right column is a live A4-like document preview on crisp white over a warm grey canvas; every keystroke updates line totals, subtotal, tax and grand total in place, amounts in tabular monospace, document headings in a quiet serif. A status system runs through list and document alike: draft blue, sent amber, paid green, overdue red, always labeled in words. Include a currency selector that reformats amounts without pretending to convert them, saved clients for reuse, local draft persistence, and print styles that isolate the invoice sheet for PDF. On mobile the two columns become Edit / Preview tabs. Never hide the tax calculation, never split creation into a wizard, never require a client record before the first invoice can exist.",
 "prompt_zh": "发票生成器：左栏一页滚完的编辑器（开票方/客户/明细可拖拽排序/税/折扣/付款说明），右栏 A4 实时预览逐字更新金额，状态色草稿蓝/已发琥珀/已付绿/逾期红且带文字，币种只换格式不假装换算，本地存草稿与客户，打印只出票面；手机端编辑/预览双 tab。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Mejba《Invoice & Billing Tool Interface Generator》（状态色、单页表单、实时总计、反模式清单）与 VibeFather《Invoice Generator Tool》（左编辑右预览、暖灰画布+白票面、币种不换算，2026-12-13 搜索核对要点后原创改写）；https://www.mejba.me/prompts/invoice-billing-tool-interface-generator"
}
```

### 赛车游戏车库：喷漆/轮毂改装+应用取消回滚 (`game-racing-garage`)

```json
{
 "id": "game-racing-garage",
 "title": "赛车游戏车库：喷漆/轮毂改装+应用取消回滚",
 "category": "游戏娱乐",
 "styles": [
  "赛车游戏",
  "改装",
  "车库"
 ],
 "scenario": "做赛车游戏车库改装界面，需要预览、应用与回滚时",
 "prompt": "Design an in-game racing garage customization screen: one car center-stage in a lit paint bay under a broad overhead strip light, fitted entirely in frame with its contact shadow, slowly turntable-rotating with a visible stop control. Left rail lists part categories — Paint, Wheels, Accessories — showing only parts compatible with this car; selecting Paint opens finish swatches (solid, metallic, satin, pearl) each previewed live on the car under fixed exposure so finishes compare honestly, with the finish name and price on the swatch. Wheels show two or more rim designs as thumbnails; swapping preserves ride height and the inspector camera aims at the selected axle, then restores the previous view on close. A spec strip under the car updates top speed, acceleration, grip and weight as parts change, deltas shown in green or red with signs. Draft state is explicit: changes stage on the visible car but nothing is saved until Apply; Cancel restores the exact saved loadout, Factory resets to model defaults, and the player's currency balance and total build cost stay pinned top-right. Dark neutral bay, one accent color, big controller-friendly focus states.",
 "prompt_zh": "赛车车库改装：车在喷漆间灯带下居中转台展示（可停），左栏只列兼容部件，喷漆四种质感固定曝光实时预览、轮毂切换保持车高并切到轮轴视角，底部性能条随改装增减变色；改动先暂存，Apply 才保存、Cancel 回滚、Factory 恢复原厂，余额与总价常驻右上。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T08:10:00+08:00",
 "source": "同类收集，非原作摘录：agskills《Build a custom car garage》（兼容部件、质感固定曝光对比、轮毂保持车高、暂存/应用/取消/原厂回滚，2026-12-13 搜索核对要点后原创改写）；https://www.agskills.dev/MengTo/Skills/build-custom-car-garages"
}
```

## 2026-12-13 第二轮 · 公开渠道收集（VP0/CodeAustral / ZTABS/Wareflux / FOTOhub/BeartIMAGE / Sofia·Pittsburgh FIDS / UIReady/Neural Studio Lab）

来源核对：后厨 KDS、仓储拣货手持端、照片调色面板、机场航班大屏、报销审批 5 个场景均为库里没有的类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 137 条 + 待验证区去重：KDS 与客人扫码点单不同，调色与视频时间线不同，FIDS 与手机查航班不同。

### 后厨出餐屏 KDS：票据老化变色+全天汇总+误触召回 (`saas-kitchen-display-kds`)

```json
{
 "id": "saas-kitchen-display-kds",
 "title": "后厨出餐屏 KDS：票据老化变色+全天汇总+误触召回",
 "category": "SaaS后台",
 "styles": [
  "后厨",
  "大字号",
  "实时票据",
  "高对比"
 ],
 "scenario": "餐厅后厨/出餐口：戴手套、油手、余光扫屏时按单出餐",
 "prompt": "Design a restaurant kitchen display system (KDS) for a wall-mounted 1920x1080 screen read from two meters by gloved cooks, dark charcoal ground, huge grotesque type, no decoration. Tickets run left to right in firing order as tall columns, each headed by order number, table or channel (Dine-in T12 / Takeaway / Delivery), covers and an age timer in tabular numerals. Color encodes time only: neutral under 8 minutes, amber header from 8, red header plus the word LATE past the 12-minute target — never color alone. Inside a ticket, items are grouped by course; modifiers are louder than items ('NO onion', 'extra spicy') and allergy lines sit in a red band under the header that cannot be dismissed or truncated. Tapping an item row strikes it done; tapping the ticket header bumps the whole ticket, with an 8-second Undo banner and a Recall list for the shift's bumped tickets. A right rail shows all-day counts aggregated across open tickets ('8x fries', '5x burger') updating live as items bump, so a station cook batches from one number. The expo view is a toggle: one card per order showing each station's part (Grill done, Fry waiting, Salad done) and turning Ready only when the last part bumps. Voided items after firing stay visible struck through with a double-tone alert the cook must acknowledge before the ticket can bump. Course 2 stays locked with its fire time until course 1 is bumped. Every touch target is a whole row or header, minimum 64px tall; a reconnecting banner appears instead of silently freezing when the feed drops.",
 "prompt_zh": "后厨 KDS：票据按开火顺序排成高列，计时到点整票头变琥珀/红并写 LATE，过敏行红带不可关、备注比菜名更醒目，点行划掉、点头出单带 8 秒撤销与召回，右栏全天汇总数（8x 薯条），出餐口视图看各站进度全齐才 Ready，退菜划线加双音提醒须确认。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T09:12:16+08:00",
 "source": "同类收集，非原作摘录：VP0《Restaurant Kitchen Display System (KDS) UI Guide》（余光可读、整票变色、全天汇总、备注最醒目）与 CodeAustral《Kitchen Display Systems: Architecture and UX for Speed》（bump/recall 词表、两米可读、颜色只表时间）及 ordered.work KDS 页（Due/Late 文字+颜色、退菜确认、出餐口一单多站，2026-12-13 搜索核对要点后原创改写）；https://vp0.com/blogs/restaurant-kitchen-display-system-kds-ui ；https://codeaustral.com/blog/kitchen-display-system-kds-guide ；https://www.ordered.work/apps/kds.html — 与 ecom-restaurant-qr-order（客人扫码点单）不同，本条为后厨出餐屏"
}
```

### 仓储拣货手持端：一屏一任务+扫码确认+异常分流 (`mobile-warehouse-picking-handheld`)

```json
{
 "id": "mobile-warehouse-picking-handheld",
 "title": "仓储拣货手持端：一屏一任务+扫码确认+异常分流",
 "category": "移动端App",
 "styles": [
  "仓储",
  "手持终端",
  "扫码",
  "高对比"
 ],
 "scenario": "仓库拣货员戴手套持 PDA：走到货位、扫码、确认数量、处理缺货",
 "prompt": "Design a warehouse picking app for a 5-inch rugged handheld scanner used one-handed with gloves under bright warehouse light: white ground, near-black text, one safety-orange accent, minimum 56px touch targets, no hover-only or swipe-only actions. One task per screen, answering one question: a giant location code first ('Aisle 07 · Rack B · Bin 14' in 40px tabular type), then the item photo, name, SKU and the quantity to pick as the second-largest number. The flow is scan-gated in order — scan the bin, then scan the item — and the Confirm pick button stays disabled with its reason ('Scan the bin label first') until both scans match; a wrong scan blocks progress with a full-width red banner naming what was scanned versus what was expected, plus a distinct error buzz, never a silent beep. Quantity confirmation uses a big stepper prefilled with the required count; picking fewer opens the short-pick path in place: pick the rest from another bin, split the order, or raise an exception. A persistent Exception button in the footer offers empty bin, damaged item, wrong item in bin — each a dedicated recovery screen that tells the picker what happens next and who resolves it (shift lead), then loads the next task instead of dead-ending. A slim top bar shows progress ('Task 14 of 38'), the tote/container to drop into, and connectivity: when Wi-Fi drops, a banner says work is cached on device and will sync, with the unsynced count. Success, warning and error each have a different tone and vibration pattern; manual code entry exists only as a controlled fallback behind a long-press. The next stop's location previews at the bottom so the picker starts walking while confirming.",
 "prompt_zh": "仓储拣货手持端：一屏一任务，货位码 40px 最大、数量次大，先扫货位再扫商品才解锁确认，扫错全宽红幅写清扫到了什么对期望什么，少拣就地分流（换位/拆单/报异常），页脚常驻异常入口（空位/破损/错货）并说明谁处理，断网明示本地缓存待同步数，底部预告下一站。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T09:12:16+08:00",
 "source": "同类收集，非原作摘录：ZTABS《UI/UX Design for Warehousing & Fulfillment》（一屏一问一确认、异常恢复、戴手套约束）与 Wareflux 手持 WMS 页（扫码才可确认、44px 目标、成功/警告/错误不同声振、断网缓存）及 Pocket App《Warehouse Picking App Features》（扫货位再扫商品、少拣分流、异常清单，2026-12-13 搜索核对要点后原创改写）；https://ztabs.co/services/ui-ux-design-for-warehousing-fulfillment ；https://www.wareflux.net/mobile-app.html ；https://blog.pocketapp.co.uk/blog/warehouse-picking-app-features"
}
```

### 照片调色面板：直方图+曲线+HSL 八色与前后对比 (`tool-photo-color-grading`)

```json
{
 "id": "tool-photo-color-grading",
 "title": "照片调色面板：直方图+曲线+HSL 八色与前后对比",
 "category": "效率工具",
 "styles": [
  "照片编辑",
  "深色",
  "专业工具",
  "滑杆面板"
 ],
 "scenario": "做网页照片编辑器调色页：曝光、白平衡、曲线与单色调整同屏",
 "prompt": "Design a photo color-grading workspace, desktop 1440px, neutral dark grey chrome (#1E1E1E panels on #141414) so the photo is the only saturated thing on screen. Center canvas holds the photo on a checker-free matte with zoom percentage and a hold-to-compare original (hold the eye button or press backslash; a split-compare slider is the alternative). The right panel is 320px and starts with a live RGB histogram with clipping indicators — triangles that light up when highlights or shadows clip, clickable to overlay the clipped areas in red/blue on the photo. Below, grouped sliders with numeric fields: Light (Exposure, Contrast, Highlights, Shadows, Whites, Blacks), Color (Temp with a blue-to-amber track, Tint green-to-magenta, Vibrance, Saturation), each slider showing a center detent at zero, double-click or clicking its value resets it, and a dot marks any group containing changes. A Curves section shows a square tone-curve graph over a faint histogram with Master / Red / Green / Blue channel tabs; click adds a point, drag reshapes, double-click removes, endpoints stay pinned horizontally but can lift for a faded-film black. An HSL mixer offers eight color bands (Red, Orange, Yellow, Green, Aqua, Blue, Purple, Magenta) as a row of swatches; selecting one reveals its Hue / Saturation / Luminance sliders and holding Alt isolates that hue in color against greyscale. A preset strip of thumbnail looks applies at adjustable strength, and every change previews live but only commits on Apply, which adds a History step; Reset returns the panel, not the whole photo. Top bar: file name, undo/redo, before/after, Export. On mobile the right panel becomes a bottom sheet with the photo pinned above it. No gradients in the chrome, no decorative color — color belongs to the image.",
 "prompt_zh": "照片调色台：中性深灰外壳只让照片有颜色，右栏 320px 先放带裁切警告的 RGB 直方图（点亮可叠加显示过曝/死黑区域），光线/色彩滑杆带中点吸附与双击复位，曲线图叠淡直方图可切 RGB 通道加点拖拽，HSL 八色带选一色调色相/饱和/明度，预设可调强度，改动实时预览、Apply 才进历史，按住看原图或分割对比。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T09:12:16+08:00",
 "source": "同类收集，非原作摘录：FOTOhub《Photo editor: colour, filters, text and export》（直方图置顶、Light/Color/Detail 分组、HSL 八色、预览后 Apply、点值复位）与 BeartIMAGE Creative Studio 说明（按住眼睛/分割对比、双击滑杆复位、曲线加点拖拽、移动端底部弹层，2026-12-13 搜索核对要点后原创改写）；https://www.fotohub.app/fh/guide/photo-editor-adjustments-and-export ；https://www.beartimage.com/how-to-use/ — 与 video-editor-timeline（视频时间线）不同，本条为静态照片调色"
}
```

### 机场航班大屏 FIDS：状态优先+计划/预计双时刻 (`datav-airport-fids-board`)

```json
{
 "id": "datav-airport-fids-board",
 "title": "机场航班大屏 FIDS：状态优先+计划/预计双时刻",
 "category": "数据大屏",
 "styles": [
  "公共大屏",
  "远距离可读",
  "深色",
  "实时数据"
 ],
 "scenario": "航站楼出发大屏：旅客走动中一眼找到航班、登机口与状态",
 "prompt": "Design an airport departures flight information display (FIDS) for a 1920x1080 terminal screen read while walking, deep navy-black ground, off-white text, tabular numerals, one row per flight with generous row height and hairline dividers — a calm table, not a card grid. Sort by departure time, not destination. Each row leads with destination in the largest type, then flight number with a small stylized airline tailfin mark, scheduled time, gate in a fixed right-side column that never moves or shrinks, and a status label in a consistent position: On time (quiet), Boarding (green), Final call (amber), Delayed (amber with the revised expected time beside the struck-through scheduled time — both shown only when they differ), Cancelled (red, row stays visible and dimmed, never removed), Gate changed (the new gate flashes once, then holds, with 'was B12' in small type). Color supports the status but the word always carries it, safe for color-vision deficiency and glare. Add a 'minutes to boarding' figure for flights within the hour, since that is what passengers actually need. Header: 'Departures', terminal, a live clock, and page indicator when the list paginates — paging is predictable and calm, rows never reflow or resize when a status changes, updates fade in place without flashing or jumping. A single alert strip appears above the list only for terminal-wide disruptions, one sentence, no scrolling ticker. Include the arrivals variant logic in the same system: origin, scheduled vs expected, baggage belt column. Minimum type size stays legible at ten meters; no advertising, no weather widget, no decorative imagery.",
 "prompt_zh": "机场出发大屏：按出发时刻排序的安静表格，目的地最大、登机口固定右列永不缩，状态词永远在场（颜色只辅助），延误时计划时刻划线与预计时刻并排、取消行保留变暗、换登机口闪一次并注原口，一小时内显示距登机分钟数，分页可预期、更新原地淡入不跳行，顶部仅全楼扰动时出现一句警示条。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T09:12:16+08:00",
 "source": "同类收集，非原作摘录：Sofia Airport FIDS 设计案例（目的地与状态优先、计划/预计仅不同时并排、颜色辅助文字承载）与 Pittsburgh Airport FIDS 案例（按出发时刻排序、尾翼标记、距登机分钟数、平静过渡，2026-12-13 搜索核对要点后原创改写）；https://www.churkov.bg/sofia-airport-fids ；https://www.mombartz.com/projects/pittsburgh-airport — 与 mobile-flight-status（个人手机查航班）不同，本条为航站楼公共大屏"
}
```

### 报销审批：票据原件与 OCR 字段并排+政策违规分级 (`saas-expense-approval`)

```json
{
 "id": "saas-expense-approval",
 "title": "报销审批：票据原件与 OCR 字段并排+政策违规分级",
 "category": "SaaS后台",
 "styles": [
  "财务审批",
  "OCR",
  "双栏核对",
  "浅色"
 ],
 "scenario": "员工报销与主管审批：核对票据、政策违规与金额来源",
 "prompt": "Design an expense report approval screen for a company finance tool, desktop 1280px, light canvas, white panels, tabular numerals for every amount. Left column is the report: submitter, period, total as the largest number, and line items as rows (date, merchant, category, amount, receipt thumbnail). Selecting a line opens the evidence view on the right: the original receipt image large, with the extracted fields beside it — merchant, date, total, tax, currency — each field tagged with its provenance: 'Read from receipt' with a confidence level, or 'Typed by employee', and clicking a field highlights the exact region of the receipt it was read from. If OCR and the employee disagree (receipt reads 48.20, employee typed 43.20), both values show side by side with the receipt region highlighted; the employee's value is never silently overwritten by a later extraction. Policy checks run as a visible list, not a hidden gate: passed checks collapse to one quiet line, violations are graded — hard blocks (over absolute cap, missing receipt above threshold) in red that prevent submission with the rule quoted, soft warnings (over per-item limit, older than 60 days, possible duplicate with vendor+amount+date match) in amber that the approver can override with a written reason. The approval chain is a horizontal stepper (Manager, then Finance above a threshold) showing who approved, when, and their note. Approver actions are Approve, Reject with required note, and Ask a question, which returns the report to the submitter with the question attached to the specific line. Draft state is labeled honestly: 'Saved on this device' versus 'Submitted for approval' are different banners, and an offline draft survives a weak connection without duplicating on retry. No decorative illustration, no green checkmark confetti — it is an audit surface.",
 "prompt_zh": "报销审批：左栏报告与明细行、总计最大，右栏票据原件大图与 OCR 字段并排，每字段标来源（票据识别带置信度/员工手填）且可点亮票据对应区域，识别与手填不一致时双值并列不静默覆盖；政策检查分级，硬拦截红字引规则、软警告琥珀可由审批人写理由放行，审批链步进条显谁批何时，驳回必填备注、提问挂到具体明细行，草稿与已提交横幅严格区分。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-13T09:12:16+08:00",
 "source": "同类收集，非原作摘录：UIReady《Design an Expense-Management Interface》（票据是证据、提取是建议、字段来源、离线草稿与已提交措辞区分）与 Neural Studio Lab 报销工作流参考设计（原件与提取值并排、政策清单、批准/驳回/提问）及 raghavgarg 报销 API 文（用户值可覆盖 OCR、OCR 永不覆盖用户值，2026-12-13 搜索核对要点后原创改写）；https://uiready.dev/system-design/expense-management-interface ；https://neuralstudiolab.com/resources/teardown-expense-reports.html ；https://www.raghavgarg.dev/blog/designing-an-expense-api-provenance/"
}
```

## 2026-12-14 · 公开渠道收集（BridgeRx/UX Signal / Librarika/Engineering Atlas / VibeFather/Linkbase / Gen UI Kit/Concur）

来源核对：药房续方、公共图书馆借阅预约、博物馆特展分时票、火车选座 4 个场景均为库里没有的类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 141 条 + 待验证区去重：续方与服药提醒不同，博物馆与会议活动落地页不同，火车选座与航班值机不同。

### 药房续方 App：先说清能不能续+状态代替电话 (`mobile-pharmacy-refill`)

```json
{
 "id": "mobile-pharmacy-refill",
 "title": "药房续方 App：先说清能不能续+状态代替电话",
 "category": "移动端App",
 "styles": [
  "药房",
  "续方",
  "大字号",
  "状态色"
 ],
 "scenario": "长期服药患者在手机上续方：先确认资格与阻塞原因，再选自提/配送并跟踪进度",
 "prompt": "Design a pharmacy prescription-refill app for older patients on a phone, quiet off-white ground, deep green ink, nothing meaningful below 15pt, touch targets 48pt or larger. Home leads with what matters today — a prescription ready for pickup, with pharmacy name, closing time and how long it will be held — then large shortcuts for Refills and Message pharmacy. The prescriptions list separates three jobs most apps mash together: the inventory (medicine, strength, for whom, days of supply left as an absolute day count with a supply bar that turns amber-red at 10 days or less), eligibility right now, and order progress. Every card states its eligibility in plain words before any Refill button appears: 'Ready to request', 'Too early — can request from 12 Dec', 'Needs a new prescription from your clinician' with a message-the-clinician action, 'Out of stock here — estimated Thursday, or transfer to a named nearby store', or 'Insurance issue' with a short reason; duplicate requests and no-refills-left are blocked before they reach the pharmacy, never after. Status replaces the phone call: never a bare 'In progress' — each state says what happened, what happens next and whether the patient must act (request received with expected review time, insurance check, waiting on clinician, out of stock with transfer option, ready for pickup with location/hours/hold-until, cancelled with one next step). Colour always means the same thing: green ready, purple refill in progress, coral needs attention, grey done — and the word always carries it too. The refill button shows its real state (idle, sending, confirmed) and the refills-left count only decrements after the pharmacy confirms. Family accounts are switchable, controlled medicines note the ID check at pickup, and notifications never put medicine names on the lock screen.",
 "prompt_zh": "药房续方 App：首页先放今天最重要的事（可取药+保留到几点），处方卡把库存/现在能不能续/订单进度三件事分开，续方按钮出现前先用大白话写清资格（可续/太早到几号/需医生新处方/缺货可转店/保险问题），状态永不只写“处理中”而是写发生了什么+下一步+要不要你动手，颜色全 App 同义（绿可取/紫进行中/珊瑚需注意/灰完成）且文字同步承载，余量用绝对天数+低余量变色条，按钮三态真实反映发送与确认。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-14T08:10:00+08:00",
 "source": "同类收集，非原作摘录：BridgeRx Patient App 案例（颜色即状态、大字号、Ready/Refills/Picked Up 三页签、重复与无剩余续方提前拦截）与 UX Signal Studio《Pharmacy Refill UX》（按钮前先说阻塞、状态代替电话、缺货诚实）及 webdevpuneet 续方卡（余量绝对天数、按钮三态、确认后才扣次数，2026-12-14 搜索核对要点后原创改写）；https://www.elizabethsokolova.com/portfolio/bridgerx ；https://www.uxsignalstudio.com/blog/pharmacy-refill-ux ；https://webdevpuneet.com/ui-snippets/prescription-refill-card/ — 与 mobile-medication-reminder（服药提醒）不同，本条为药房续方资格与进度"
}
```

### 公共图书馆 App：书目与副本分开+预约队列位置 (`mobile-library-holds`)

```json
{
 "id": "mobile-library-holds",
 "title": "公共图书馆 App：书目与副本分开+预约队列位置",
 "category": "移动端App",
 "styles": [
  "图书馆",
  "借阅",
  "预约队列",
  "纸感"
 ],
 "scenario": "读者查馆藏、预约热门书、看借阅到期与取书期限时",
 "prompt": "Design a public library member app that keeps the title and the copy visibly separate, because readers wait for a title but borrow a physical copy. Home shows four honest numbers first — active checkouts, overdue items, holds ready for pickup, balance due — with ready holds above everything else, each naming the pickup shelf and the exact collect-by date, and what happens if it passes (the copy goes to the next reader). Catalogue search by title, author or ISBN; a title page lists its copies one by one with barcode-level state in words: 'On shelf · Central, Fiction FIC-3', 'On loan · due 28 Dec', 'On hold shelf for another reader', 'In repair' — availability is counted from copies, never a single boolean on the book. Placing a hold joins the title's first-come queue and immediately shows your position ('You are 3rd of 5') with an honest estimate basis, plus suspend-until for holidays so a ready hold does not expire while you travel. My Loans lists each loan with due date in large type, renewals used of the limit, and a Renew button that explains itself when refused: 'Cannot renew — another reader is waiting' or 'Overdue — return or pay the capped fine first', never a dead grey button. Fines show the daily rate, the cap, and the borrowing-block threshold before they bite. Scan-barcode self-checkout, branch switcher, and notifications for hold-ready and due-soon; warm paper ground, ink navy text, one library-red accent reserved for overdue and collect-by urgency, serif display for titles with a clean sans for data, tabular numerals for every date and amount.",
 "prompt_zh": "公共图书馆 App：把书目与实体副本分开呈现，首页先给在借/逾期/待取/欠费四个实数，待取预约置顶并写清取书架与最晚取书日（过期给下一位），书目页逐副本列状态（在架位置/借出到期/为他人保留/维修中），预约即显示队列位置并可暂停到某日，续借被拒时写明原因（有人在等/已逾期），罚款写清日费率、封顶与停借门槛，纸感底+墨蓝+图书馆红只标逾期与取书紧迫。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-14T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Librarika 会员 App 手册（首页四数、Ready for Pickup、目录/我的借阅/预约队列位置/暂停预约）与 Engineering Atlas 图书馆流通系统（书目与副本分离、预约取书窗口过期顺延、有人等待不可续借、罚款封顶与停借门槛，2026-12-14 搜索核对要点后原创改写）；https://docs.librarika.com/en/latest/app-members/ ；https://engineering-atlas.hogivano.dev/l/lld/design-library-management-system/"
}
```

### 博物馆特展页：展品先行+分时票余量说清 (`landing-museum-timed-ticket`)

```json
{
 "id": "landing-museum-timed-ticket",
 "title": "博物馆特展页：展品先行+分时票余量说清",
 "category": "落地页官网",
 "styles": [
  "博物馆",
  "画廊白",
  "衬线大标题",
  "分时预约"
 ],
 "scenario": "博物馆/美术馆特展官网：先看展品，再订分时入场票",
 "prompt": "Design a one-page museum exhibition site, gallery-white ground (#FAF8F3), near-black ink, hairline rules, one museum-blue accent, an oversized serif show title over one striking object photograph, mono type for times and labels. Slow the visitor down first: six object highlights on neutral grey backdrops with soft museum light, each opening an inline inspection view where the image zooms and pans by dragging, with zoom controls and reset, and a caption that says what to look for rather than repeating the label. Then the visit block in the order of the visit itself: today's opening hours with an 'open now / last entry 45 minutes before closing' line, how long a visit takes, step-free entrance and getting here, and only then booking. The timed-ticket picker shows weekday chips and entry slots with honest availability states in words — Available, Limited, Sold out — never colour alone; each slot states whether you may stay beyond the entry window, ticket types carry their age rules beside the price (adult, concession, child with the age range), and the total updates before any payment step. A sold-out slot offers the nearest alternatives instead of a dead end. Below: a four-event programme (talks, late opening, family workshop) each with its own booking link so visitors never re-choose what they already picked, and a small shop teaser. Unhurried reveals, no carousel autoplay, no pop-up newsletter before the ticket picker, and the booking button always says exactly what it opens: 'Book a time to visit'.",
 "prompt_zh": "博物馆特展单页：画廊白+超大衬线展名+单件展品主图，六件展品可点开拖拽缩放细看并配“看什么”说明，参观信息按到访顺序排（今日开放/最晚入场/时长/无障碍入口/交通），分时票用星期 chips+时段并以文字写清余量（有票/少量/售罄，不只靠颜色）、能否久留、票种年龄规则与总价在付款前可见，售罄给最近替代时段，活动各自带订票链接。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-14T08:10:00+08:00",
 "source": "同类收集，非原作摘录：VibeFather《Museum Exhibition Website》模板（画廊白、衬线大标题、展品缩放细看、分时票 picker、活动与商店）与 Linkbase 博物馆参观信息页（按到访顺序、展览卡各自订票链接）及 Webnus 分时入场表单（余量状态、票种年龄规则、到达与久留说明，2026-12-14 搜索核对要点后原创改写）；https://vibefather.ai/templates/museum-exhibition-website ；https://linkbase.fyi/blog/museum-visitor-information ；https://webnus.net/wordpress-booking-form-examples/ — 与 landing-conference-event（会议活动落地页）不同，本条为展品细看+分时入场"
}
```

### 火车选座：真实车厢图+同行人逐个落座 (`mobile-train-seat-booking`)

```json
{
 "id": "mobile-train-seat-booking",
 "title": "火车选座：真实车厢图+同行人逐个落座",
 "category": "移动端App",
 "styles": [
  "火车",
  "选座",
  "车厢图",
  "深色"
 ],
 "scenario": "手机订火车票选座：看车厢布局、给同行人逐个选座、确认加价",
 "prompt": "Design a mobile train seat-booking flow (393x852) built on the real carriage layout, never an invented grid. The seat map is the carriage seen from above: direction of travel marked at the top, rows front to back, seats left to right with the aisle as a true gap so columns line up, coach chips to jump between cars while keeping picks, and a legend with only the states this train needs — available, taken (disabled, faded, state in the seat's name), blocked, your current pick. Tapping a free seat pins it and a bottom sheet shows its features and price before commitment: window or aisle, forward or backward facing, table bay, power socket, near luggage rack or quiet coach, and any extra charge in the same line as the seat number. With several passengers, passenger buttons in the footer show who you are picking for and each person's seat; a pick advances to the next passenger without a seat, tapping another passenger's seat swaps the two, and the footer states the chosen seats large, the total extra charge, and one quiet line on whether you are together in one row. Filters come before the map for people who cannot use it spatially — window, forward-facing, table, step-free access — and the same seats are fully keyboard and screen-reader navigable as a grid, moving between available seats and skipping aisles and taken seats, with picks announced. Availability carries a fetched-at time and goes stale honestly ('Seat map updated 2 min ago — rechecking before payment'), and payment is never taken before the final seat list and total are confirmed. Deep near-black surfaces, one lime accent for the train mode and selected seats, frosted sheet over the map, tabular numerals for times, prices and seat numbers.",
 "prompt_zh": "火车选座：按真实车厢俯视图选座（行进方向在上、过道为真间隔、车厢 chips 切换保留已选），点座先在底部弹层看清靠窗/朝向/桌位/电源/行李架与加价再确认，多人时页脚乘客按钮逐个落座、可互换并明示是否同排与加价合计，空间图之外给靠窗/朝前/桌位/无障碍筛选且座位图键盘与读屏可达，余座数据带更新时间、过期明说，付款前再确认座位清单与总价。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-14T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Gen UI Kit Seat Map 组件（真实布局、过道 gap、同行人逐个落座与互换、图例、键盘网格与读屏、数据新鲜度）与 SAP Concur 无障碍铁路订票案例（空间图+渐进详情、筛选优先）及 Wayline 旅行订票套件（真实座位图、深色+模式强调色，2026-12-14 搜索核对要点后原创改写）；https://gen-ui-kit.vercel.app/docs/components/seat-map ；https://tadnatsuhara.com/case-rail-booking.html ；https://themeforest.net/item/wayline-bus-train-and-flight-booking-app-ui-kit-figma-template/66227815 — 与 mobile-flight-checkin（航班值机选座）不同，本条为火车车厢图与同行人落座"
}
```

## 2026-12-14 · 公开渠道收集第二轮（Sekin/OneUptime / Pixel Aware/Huxly / Lucy Jonas/Mein Blut / Converterer/Accessible Data Interfaces / Tendwell/Agnotic）

来源核对：故障指挥、租客报修、献血资格、打印报表排版、托育日报 5 个场景均为库里没有的类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」，不冒充原作逐字摘录。已与正式库 141 条 + 待验证区去重：故障指挥与对外状态页/实时运维大盘不同，献血与医生预约不同，打印排版与数据报告页不同，托育日报与儿童早教不同。

### 故障指挥台：事实/假设分开+首15分钟决策 (`saas-incident-command`)

```json
{
 "added_at": "2026-12-14T09:12:16+08:00",
 "category": "SaaS后台",
 "id": "saas-incident-command",
 "prompt": "Design an incident command workspace for an on-call responder, desktop 1440px, dark slate surfaces, one red reserved for confirmed user impact, amber for hypotheses, tabular numerals and absolute timestamps with timezone on every panel. A pinned header answers without scrolling: what is affected, severity, who holds incident command, when it began, current status, and the one pending decision. The first screen is ordered as decisions, not metrics: user impact first (error ratio and affected journeys/regions/tenants), then scope split by region, operation and stable-vs-canary revision on one shared time range so panels cannot fake correlations, then what changed near onset — deploys, flag flips and config changes as markers linking to immutable revision, actor and rollback owner — then direct dependency health ordered by critical journey, each row naming its owner and escalation path. Four kinds of statement get four visual treatments everywhere and are never mixed: observed facts link to the metric/log/trace behind them, AI hypotheses are labelled 'Possible cause' with supporting and contrary evidence plus verification steps, historical incidents are marked 'not the current incident', and proposed actions state what they change, the evidence, the required approver and status; anything that changes production needs an explicit authorization step. 'No data', 'zero traffic' and 'zero errors' are three different states, never one blank chart. A runbook rail is a decision procedure for 3 a.m.: what this alert means in user terms, two or three confirm checks with copy-paste queries, safe reversible mitigations in preference order (roll back, shift traffic, kill-switch flag, scale out), and escalation rules with clocks ('15 min without a cause -> platform on-call', 'suspected data loss -> stop writes, page database owner'). Acknowledge, escalate and declare-resolved are distinct actions with who/when recorded into a timeline that becomes the postmortem draft. No wall of every metric, no decorative glow.",
 "prompt_zh": "故障指挥台：置顶头先答影响什么/严重度/指挥者/开始时间/状态/待决事项，首屏按决策顺序排（用户影响→范围拆分同时间轴→发病前变更标记链回滚负责人→依赖健康带升级路径），事实/假设/历史/拟议动作四种说法四种视觉且永不混排，假设标“可能原因”带正反证据与验证步，改生产需显式授权，无数据/零流量/零错误三态分开，右侧 runbook 是凌晨3点决策程序（含义/确认检查/可逆缓解顺序/带时钟的升级规则）。",
 "scenario": "线上故障值班：先判用户影响与范围，再决定回滚/扩容/升级",
 "source": "同类收集，非原作摘录：Sekin《Designing an AI Incident Monitoring UI》（事实/假设/历史/拟议动作四分、置顶头六问、改生产需授权）与 OneUptime《First-15-Minutes Incident Dashboard》（影响/范围/变更/依赖/安全下一步的决策顺序、同时间范围、无数据≠零）及 Engineering Atlas 值班 runbook（决策程序、可逆缓解、带时限升级，2026-12-14 搜索核对要点后原创改写）；https://sekin.in/building-the-opssentry-frontend-designing-an-ai-incident-monitoring-interface-with-hindsight-memory/ ；https://oneuptime.com/blog/post/2026-08-06-first-15-minutes-incident-dashboard/view ；https://engineering-atlas.hogivano.dev/l/sd/dashboards-runbooks/ — 与 saas-status-page-public（对外状态页）/saas-realtime-ops-dashboard（实时运维大盘）不同，本条为故障指挥决策面",
 "styles": [
  "故障响应",
  "值班",
  "深色",
  "时间线"
 ],
 "title": "故障指挥台：事实/假设分开+首15分钟决策",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 租客报修 App：先拍照选房间+状态卡不消失 (`mobile-tenant-maintenance`)

```json
{
 "added_at": "2026-12-14T09:12:16+08:00",
 "category": "移动端App",
 "id": "mobile-tenant-maintenance",
 "prompt": "Design a tenant maintenance-request app (390x844) that feels like sending a text, not filling a database, warm off-white ground, ink navy text, one trustworthy teal accent, large tap targets. Reporting takes under a minute in four steps: tap the room on a simple unit map (Kitchen, Bathroom, Living room, Bedroom) instead of choosing from 20+ category dropdowns, say what is wrong in your own words with photo or video first and text optional, answer permission to enter as a required yes/no (no opens a calendar for a visit window), then a tap-to-answer safety check — pets in the unit, children present, water or electrical hazard — before submit. The unit is pre-filled from the tenancy ('Unit 2A · Active' tag on every step), never re-asked. A visible emergency phone link sits outside the ordinary queue for flooding, no heat in winter or a security risk, labelled as emergencies only. After submitting, the tenant lands on a live status card that never disappears: request id, plain-language state, who owns the next step and what they are waiting for — New (manager triaging), Waiting for you (needs access details), Assigned, Scheduled with date and time window and who will attend, Waiting for parts with an updated estimate, Completed awaiting your confirmation — each state explains why it is waiting, not just a coloured label, and shows the expected next update time. Photos are labelled by stage (your photo of the problem vs the vendor's completion photo) with retake and upload-retry, internal notes are never shown to the tenant, everyone on the lease sees the same ticket so nobody double-reports, and a finished repair can be reopened with history intact instead of starting over. Notifications say what changed, not everything that happened.",
 "prompt_zh": "租客报修 App：四步一分钟内报完（点户型图选房间代替20+下拉分类、拍照优先+自己话描述、是否允许入户必填且选否开日历选时段、提交前点选宠物/儿童/水电隐患），户号自动带入每步可见，紧急电话与普通队列分开，提交后落到不消失的实时状态卡（每状态写清谁负责下一步、在等什么、预计下次更新），照片按阶段标注（你拍的问题/师傅的完工照），同租约人共享同一工单防重复报，完工可带历史重开。",
 "scenario": "租客在手机上报漏水/电器故障，并跟踪维修进度与上门时间",
 "source": "同类收集，非原作摘录：Pixel Aware Resident Portal 案例（房间网格、用自己的话、照片/视频、实时状态卡、入户许可与安全点选、紧急电话）与 Huxly《How to Build a Maintenance Request App》（状态模型写清谁负责下一步、等件状态、照片按阶段与受众标注、内部备注不外露）及 Mohammed Shiroz 报修系统文（拍照优先、图标分类、状态机时间线、完工确认/重开，2026-12-14 搜索核对要点后原创改写）；https://www.pixelaware.design/work/resident-portal ；https://www.huxly.app/blog/build-maintenance-request-app-property-managers ；https://www.mohammedshiroz.com/blog/designing-a-maintenance-request-system-tenants-actually-use",
 "styles": [
  "报修",
  "租客",
  "状态卡",
  "照片优先"
 ],
 "title": "租客报修 App：先拍照选房间+状态卡不消失",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 献血 App：先筛资格再约时段+延期说清日期 (`mobile-blood-donation-eligibility`)

```json
{
 "added_at": "2026-12-14T09:12:16+08:00",
 "category": "移动端App",
 "id": "mobile-blood-donation-eligibility",
 "prompt": "Design a blood-donation app (390x844) whose first job is preventing a wasted journey: donors find out before travelling whether they can give, clean white ground, deep red used sparingly for the donation action and low-stock notices, generous type, nothing alarmist. Home leads with your status in one line — eligible now, or 'You can give again from 14 Feb' computed from your last donation type (whole blood, plasma and platelets have different intervals, so the date is derived, never a flat rule) — plus any genuinely low blood-group stock near you stated plainly, not as a guilt banner. The eligibility check is one question per screen with large yes/no buttons and a progress count, covering age, weight, recent tattoo or piercing, travel in the relevant window, medication, recent illness or procedures, and pregnancy-related questions only where relevant; answers are mandatory, editable before submit, and sensitive answers stay private. The result is honest in three grades: likely eligible (book a slot), needs a conversation with staff (say which answer triggered it), or deferred until a named date with the reason in plain words and a reminder set for when eligibility returns — never a bare 'not eligible'. Booking follows eligibility, not before it: donation type with honest duration (whole blood about 45 minutes, plasma longer, platelets longest), nearby centres and slots, and a confirmation that says how to prepare (eat, hydrate, bring ID). A pre-donation questionnaire completed in the app is valid for a stated window (e.g. 48 hours) and presented at the centre as a QR code so staff review answers instead of re-asking; after donating, the record shows donation history, next eligible date, and lab results when ready with an expected timeframe. No streaks, no leaderboard pressure, no sharing prompts on medical results.",
 "prompt_zh": "献血 App：首要任务是防白跑——首页一行说清现在能不能献或“2月14日起可再献”（按上次献血类型推算间隔，全血/血浆/血小板各不同），资格自查一屏一题大按钮（年龄/体重/纹身/旅行窗口/用药/近期手术，相关才问孕产题），结果分三档（大概率可献去约时段/需与工作人员谈并指明哪题触发/延期到具体日期+原因+到期提醒），先筛资格再选类型（标真实时长）与时段，问卷48小时有效以二维码到场出示免重问，献后看记录/下次可献日/检验结果预计时间。",
 "scenario": "献血者预约前先自查资格，避免到现场被延期白跑一趟",
 "source": "同类收集，非原作摘录：Lucy Jonas NHS GiveBlood 改版案例（防白跑、资格预筛、预约前几天自动核查、一屏一题）与 Mein Blut 献血 App 研究（问卷48小时有效+二维码出示、献后检验结果与献血证）及 Kell BioTech 献血者管理（按献血类型推算下次可献日、临时延期写明可返回日期、一屏一题大按钮、敏感题隐私，2026-12-14 搜索核对要点后原创改写）；https://www.lucyjonas.com/post/cutting-down-wasted-journeys ；https://d-nb.info/1314239309/34 ；https://kellbiotech.com/donor-management-software — 与 mobile-doctor-appointment（医生预约）不同，本条为献血资格筛查与延期管理",
 "styles": [
  "献血",
  "资格筛查",
  "问卷",
  "克制红"
 ],
 "title": "献血 App：先筛资格再约时段+延期说清日期",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 细节优化：打印/导出报表排版（分页与表头重复） (`detail-print-report-layout`)

```json
{
 "added_at": "2026-12-14T09:12:16+08:00",
 "category": "细节优化",
 "id": "detail-print-report-layout",
 "prompt": "Refine this dashboard/report page so its printed and PDF form looks designed, not like a screenshot of the screen. Add a print stylesheet: set @page to A4 with real margins and a running header/footer in the margin area (report title, period, generated-at time, page context); hide all interactive chrome in print — nav, toolbars, filters, pagination, row actions, chat widgets, hover-only controls. Control fragmentation deliberately: each major section starts on a new page, headings never orphan at a page bottom (break-after: avoid), chart-plus-caption and table rows never split across pages (break-inside: avoid), paragraphs keep at least three lines together (orphans/widows). Long tables repeat their header row on every page via a real thead with display: table-header-group, and totals live in tfoot; if the screen table was restyled with flex/block for responsiveness, restore native table display types inside @media print or pagination silently breaks. Undo screen scroll containers so every row prints, not just the visible slice, and never print a virtualized grid as-is — render all rows for print or route to a print-optimised view. Status must survive losing background colour: browsers drop backgrounds by default, so every status also carries its word and a border, never colour alone. Expand link URLs after the link text where the destination matters on paper, right-align numerals with tabular figures, drop to an ink-friendly palette (black on white, hairline rules, one accent kept only where it carries meaning with print-color-adjust: exact), and add a print-only caption line stating what this printout is, its filters and sort order, hidden on screen. Verify in print preview: no clipped right edge on wide tables (switch those sections to landscape), no stranded heading, header row present on page two.",
 "prompt_zh": "打印报表细节：@page 定 A4 边距与页边运行头（标题/周期/生成时间），打印时隐藏导航/工具栏/筛选/行操作等交互件，分页刻意控制（大节新起一页、标题不孤悬页底、图表与表格行不跨页劈开、段落至少留三行），长表用真 thead 每页重复表头、合计进 tfoot，响应式改过 display 的表格在打印里恢复原生表格语义，解开滚动容器让所有行都印（虚拟列表不直接印），状态不靠底色（浏览器默认丢背景）必须带文字+边框，链接在纸面展开 URL，数字右对齐等宽，另加仅打印可见的说明行（这是什么报表/筛选/排序），宽表转横向防右缘裁切。",
 "scenario": "后台报表/对账单需要打印或导出 PDF 时，让纸面版是设计过的而不是截图",
 "source": "同类收集，非原作摘录：Converterer《Styling pages for PDF output》（隐藏交互件、break 控制、thead 重复、@page 边距、孤行控制）与 Accessible Data Interfaces 打印表格指南（状态不靠颜色、解开滚动容器、虚拟网格不直接印、仅打印说明行）及 HTML PATH 打印表格（恢复原生表格 display 否则分页失效、链接 URL 展开，2026-12-14 搜索核对要点后原创改写）；https://www.converterer.com/docs/website-capture/styling-for-pdf/ ；https://www.accessible-data-interfaces.com/accessible-data-tables-grid-systems/data-export-and-print/print-stylesheets-for-data-tables/ ；https://htmlpath.com/04-tables/chapter-18/print-friendly-tables.html — 与 datav-report（数据报告页）不同，本条为同一页面的纸面/PDF 形态细节",
 "styles": [
  "打印样式",
  "分页",
  "表格",
  "PDF导出"
 ],
 "title": "细节优化：打印/导出报表排版（分页与表头重复）",
 "tools": [
  "Cursor",
  "v0",
  "Lovable"
 ]
}
```

### 托育家长端：今日日报+接送授权硬拦截 (`mobile-childcare-daily-report`)

```json
{
 "added_at": "2026-12-14T09:12:16+08:00",
 "category": "移动端App",
 "id": "mobile-childcare-daily-report",
 "prompt": "Design a childcare parent app (390x844) paired with one-tap staff logging, soft warm ground, rounded type, calm green accent, photos large but never a social feed. The parent's home answers 'how is my child today' in seconds: checked in at what time and by whom, then a chronological day timeline built from events staff record once — meals with how much was eaten (all / some / none) against the posted menu with allergens tagged, nap start and end with total duration, diaper or potty changes, activities, and a short teacher note — ending in a daily report at pickup with consented photos. Supplies run as quiet counts (diapers, wipes, spare clothes, formula) with a low-supply message before they run out, not after. Allergy and medical notes are pinned where staff log meals, and a child with a matching allergy is flagged at logging time, not in a settings page. Pickup is the highest-risk moment and is designed as a hard stop, not a dismissible warning: every arrival and departure is a signed, timestamped event tied to a named adult, release checks run against the child's authorized pickup list, an adult not on the list stops the release and alerts the director, and custody restrictions are visible only to staff who release children. Photos are tagged to the children in them and shared only with families of tagged children whose consent covers sharing; a group photo never reaches a family whose child is not in it. Everything staff log works offline at the 8 a.m. door rush and syncs later, with allergies and pickup lists readable offline; incident reports are read and signed by families in the app. Parents can message the room, report an absence and request schedule changes, with a clear line between what is instant and what needs staff approval. No public likes, no streaks, no child data in notifications beyond 'daily report ready'.",
 "prompt_zh": "托育家长端：首页秒答“孩子今天怎么样”（几点谁送入园），老师一次记录生成全天时间线（餐食吃多少对照带过敏原标注的菜单、午睡起止与总时长、换尿布/如厕、活动、老师一句话），接园时汇总成带授权照片的日报；用品余量（尿布/湿巾/备用衣/奶粉）低量提前提醒，过敏信息钉在记餐处当场标红；接送是硬拦截（每次接送绑定具名成人签名留痕、对照授权名单、名单外成人停止放行并通知园长、监护限制仅放行老师可见），照片按入镜儿童打标仅分享给已授权家庭，晨间高峰离线可记后同步，事故报告家长在 App 内阅读签署。",
 "scenario": "家长看孩子在园一天的吃睡与照片，老师一键记录、接送核验授权",
 "source": "同类收集，非原作摘录：Tendwell Care 托育 App（一键记录吃睡换尿布、菜单过敏原标红、用品余量、日报+照片、离线记录）与 Agnotic 托育软件文（接送签名留痕、授权名单硬拦截通知园长、照片按儿童打标与授权分享、记录一次生成日报）及 Koder 托育 App 指南（即时操作与需审批的界线、角色权限，2026-12-14 搜索核对要点后原创改写）；https://tendwellcare.app ；https://www.agnotic.com/blogs/childcare-apps ；https://koder.ai/blog/create-mobile-app-childcare-scheduling-updates — 与 mobile-kids-learning（儿童早教学习）不同，本条为托育在园日报与接送授权",
 "styles": [
  "托育",
  "家长端",
  "日报",
  "接送授权"
 ],
 "title": "托育家长端：今日日报+接送授权硬拦截",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

## 2026-12-15 收集（公开渠道同类收集，待验证）

### 仓储循环盘点：盲盘扫码+差异复核 (`saas-warehouse-cycle-count`)

```json
{
 "added_at": "2026-12-15T08:10:00+08:00",
 "category": "SaaS后台",
 "id": "saas-warehouse-cycle-count",
 "prompt": "Design a warehouse cycle-counting app (tablet/handheld first): a count task list by zone and bin (e.g. B-04-02) with progress per zone; the counting screen is blind by default — expected quantities stay hidden while counting so the counter records what is actually there, not what the system says. One scan screen handles camera or Bluetooth/HID scanner input with torch toggle, continuous scanning, beep/haptic confirmation, and pack-level barcodes (scanning a 24-unit case adds 24, with the pack size shown before it posts). Current item, bin, counted quantity and session total stay visible, with undo for the last scan and quantity edit for damaged units; unknown barcodes go to a review queue instead of vanishing. Everything works offline with a visible pending/acknowledged/rejected sync queue and a stable transaction id per count event so retries never double-post. Finishing a bin shows counted vs expected only then, variances above a threshold require a recount or supervisor approval with a reason code before any stock adjustment posts — a count is evidence, not an automatic overwrite. Large tap targets, high contrast for warehouse light, sound and vibration feedback, screen stays awake during a session.",
 "prompt_zh": "仓储循环盘点：按区/库位派任务、默认盲盘（盘点时隐藏系统数，防照抄）、一屏扫码兼容相机与蓝牙枪+整箱码按包装数累加+未知码进复核队列、全程离线带待同步/已确认/被拒队列与防重复提交的事务号、盘完才揭示差异且超阈值须复盘或主管带原因码审批才调整库存。",
 "scenario": "仓管按库位循环盘点，扫码计数后由主管复核差异再调整库存",
 "source": "同类收集，非原作摘录：Actiknow 仓储扫码与 ERP 集成文（扫码是观察、过账才改库存、盲盘与差异审批、离线队列与事务号防重、当前物料/库位/累计数常显+撤销）与 Netiva 条码库存（整箱码按 units-per-scan 累加、未知码队列、库位标签）及 Stock Count 应用（盲盘隐藏预期数、连续扫描+手电、蓝牙扫描枪、声音震动反馈，2026-12-15 搜索核对要点后原创改写）；https://developerlabs.actiknow.com/custom-software-development/barcode-inventory-app-erp-integration/ ；https://netiva.ai/build/barcode-inventory-app-builder ；https://apps.apple.com/in/app/stock-count-barcode-counter/id6811347918 — 与 mobile-warehouse-picking-handheld（拣货）不同，本条为盘点与差异复核",
 "styles": [
  "盘点",
  "扫码",
  "离线",
  "盲盘"
 ],
 "title": "仓储循环盘点：盲盘扫码+差异复核",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 电车车队场站：今晚充电计划对发车时刻 (`saas-ev-fleet-depot`)

```json
{
 "added_at": "2026-12-15T08:10:00+08:00",
 "category": "SaaS后台",
 "id": "saas-ev-fleet-depot",
 "prompt": "Design a depot command centre for an electric delivery fleet (desktop 1440, office-light with a dark ops mode for the live map): the unit of the interface is a van with a departure time, not a charger. The core screen is tonight's charging plan as a Gantt — one row per van, charging sessions as bars against each van's departure marker, a now-line, peak-tariff hours shaded, and the site grid cap (e.g. 900 kW) drawn as a load curve that must stay under the cap line. A subtitle answers the night in one line ('9 of 10 vans reach target'), with late-risk and no-free-bay vans flagged in place, not buried in a report. Charger bays mirror the physical depot (depot → zone → charger) with one consistent status colour set — available, charging, faulted, not connected — across map, layout and list; drilling into a charger shows connectors, sessions, logs and diagnostics. KPI row in big numerals: charging now, starting at, late risk, faults, available bays; a selected van tooltip shows return state-of-charge, target SoC and energy cost per delivery. Load management proposes schedule shifts when the cap would break, stating which van moves and what it costs. Vector-drawn map and charts only, no stock photos; charge green for actions, lime only for data.",
 "prompt_zh": "电车车队场站指挥台：界面单位是“带发车时刻的车”不是充电桩，核心屏是今晚充电甘特（每车一行、充电条对发车标记、当前时刻线、峰时电价阴影、电网容量上限画成负荷曲线不得越线），副标题一句话答今晚（9/10 台达标）且迟到风险/无桩车辆原地标红，桩位按场站→区→桩镜像物理布局且状态色全站一致，超容时给出挪哪台车、代价多少的调度建议。",
 "scenario": "夜班主管排 40 台电车在 12 个充电桩上的充电顺序，保证每台按时发车且不超电网容量",
 "source": "同类收集，非原作摘录：Omnisense Voltyard 案例（单位是带发车时刻的车、今晚计划甘特对发车标记、峰时阴影+电网容量线、一句话副标题与风险原地标记、每单能耗成本）与 Tirex Fleet CSMS（场站→区→桩空间层级、状态色一致、负荷管理保容量、告警优先，2026-12-15 搜索核对要点后原创改写）；https://www.omnisense.dev/case/voltyard/ ；https://ananyapurohit.framer.website/works/tirex-fleet-csms — 与 car-ev-charging-kiosk（公共充电桩触屏）/mobile-ev-charging-finder（找桩）不同，本条为车队场站调度",
 "styles": [
  "车队",
  "充电调度",
  "甘特",
  "场站"
 ],
 "title": "电车车队场站：今晚充电计划对发车时刻",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 装修追踪：预算三拆+照片时间线+报价对比 (`mobile-home-renovation-tracker`)

```json
{
 "added_at": "2026-12-15T08:10:00+08:00",
 "category": "移动端App",
 "id": "mobile-home-renovation-tracker",
 "prompt": "Design a home-renovation tracker app (390x844) for an owner mid-renovation, warm paper ground, ink text, one clay accent, photos large. A project opens with the running total against budget on day one — budget vs actual as one bar with on-track / using-reserve / over-budget stated in words, and every payment split into materials, labour and contractor so the three never blur. Work is grouped by phase and room (demolition, electrics before plaster, kitchen, bathroom) with tasks in dependency order, percent done per phase, and the next five deadlines with overdue counted. A dated photo timeline is pinned to the project — before, during, and behind-the-wall shots — with side-by-side before/after comparison, captured in the room and filed to the phase it belongs to. Quotes compare side by side (price, deposit, warranty, expiry with an 'expiring soon' badge); accepting a quote adds its cost straight into the budget. Items and shopping lists carry price and shop and feed the running total; contracts, receipts and paint codes live as documents on the project, not in a drawer. Share the project with a partner or contractor so everyone sees the same tasks, costs and photos; export a polished PDF report with a cover photo. Works fully offline on site.",
 "prompt_zh": "装修追踪 App：项目一开就是预算对实际的运行总额（状态用文字说清在轨/动用预备金/超支），每笔付款拆材料/人工/承包商三账不混，工序按阶段与房间依赖排序（水电在抹灰前）带各阶段进度与下五个截止日，照片按日期钉进时间线（施工前/中/墙内）可前后对比，报价并排比（价/定金/保修/到期提醒）接受即入预算，合同收据油漆色号都挂在项目上，可共享给家人或工长并导出带封面照的 PDF。",
 "scenario": "业主自己盯装修：钱花到哪、工期到哪步、报价选哪家",
 "source": "同类收集，非原作摘录：Home Stories 装修追踪（运行总额三拆材料/人工/承包商、阶段任务依赖顺序、照片时间线与前后对比、共享与 PDF 导出、离线）与 Home Renovation Planner（预算预估/约定/实际/已付四数、预备金状态、报价并排比与接受入预算、到期提醒，2026-12-15 搜索核对要点后原创改写）；https://home-stories.12f.dk/ ；https://www.etsy.com/listing/4596774682/home-renovation-planner-app-remodel — 与 mobile-tenant-maintenance（租客报修）不同，本条为业主自装全程追踪",
 "styles": [
  "装修",
  "预算",
  "照片时间线",
  "报价"
 ],
 "title": "装修追踪：预算三拆+照片时间线+报价对比",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 社区工具借阅：可用日历+押金+逾期费明算 (`mobile-tool-library-lending`)

```json
{
 "added_at": "2026-12-15T08:10:00+08:00",
 "category": "移动端App",
 "id": "mobile-tool-library-lending",
 "prompt": "Design a community tool-lending app (390x844), off-white ground, workshop orange accent, dark graphite text, utilitarian icons. The catalogue answers 'is it free when I need it' before anyone travels: each tool (drill, ladder, pressure washer, garden tools) shows photo, specs, deposit and daily late fee up front, with live availability — available, reserved, out — as labelled pills, never colour alone. Opening a tool shows its availability calendar with reserved ranges blocked; picking free dates is a conflict-checked reservation (one tool, one borrower at a time) and the confirmation states pickup window, deposit and due date in plain words. My loans track the full lifecycle with timestamps — reserved, picked up, due, returned, inspected — counting down to the due date, with reminders before, not only after. At pickup a volunteer records the deposit and a condition note with photos; on return the tool is inspected against those photos, the deposit released, and any late fee computed automatically and shown as days × daily rate, not a mystery total. Requested dates stay visibly separate from accepted bookings, and a member-reported return stays separate from owner-confirmed return. Empty states suggest the nearest available alternative tool or date.",
 "prompt_zh": "社区工具借阅 App：目录先答“你要的那天有没有”再让人出门，每件工具明示押金与日逾期费、可用状态带文字标签，详情页可用日历封锁已订区间且预约做冲突校验（一工具一借用人），我的借阅走完预约→取走→到期→归还→验收五态带时间戳与到期倒计时，取走时志愿者记押金与带照片的状况、归还对照验收退押金，逾期费按天数×日费明算展示，申请日期与已确认预约、会员自报归还与馆方确认归还分开显示。",
 "scenario": "社区居民借电钻梯子等偶尔用一次的工具，先看哪天有再预约",
 "source": "同类收集，非原作摘录：Projectech 社区工具借阅（可用日历封锁已订区间、冲突校验预约、五态借阅生命周期、押金与逾期费明示自动计算、取还状况记录）与 OpenDesign 工具借阅提示词（申请与确认分开、自报归还与确认归还分开、米白+工坊橙+石墨配色，2026-12-15 搜索核对要点后原创改写）；https://projectech.in/projects/community-tool-lending-library-portal/ ；https://open-design.ai/prompts/community-tool-lending-app/ — 与 mobile-library-holds（公共图书馆图书预约）不同，本条为实物工具借阅",
 "styles": [
  "工具借阅",
  "日历",
  "押金",
  "社区"
 ],
 "title": "社区工具借阅：可用日历+押金+逾期费明算",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```


## 2026-12-15 收集（公开渠道同类收集，待验证，第二轮）

### 滑雪场雪况：海拔三档+缆车状态带时间戳 (`mobile-ski-resort-conditions`)

```json
{
 "added_at": "2026-12-15T09:12:00+08:00",
 "category": "移动端App",
 "id": "mobile-ski-resort-conditions",
 "prompt": "Design a ski resort conditions app (390x844) that answers 'is today worth it, and which part of the mountain' before any scrolling: the resort opens on its real mountain photo with live lift status and the operator's own timestamp ('updated 08:42 by resort ops', never a silent stale number), summit snowfall for Today / 3 days / 7 days as three big numerals, then a Base / Mid / Summit elevation switcher that re-reads temperature, wind and new snow per elevation with visual snowfall bars. Below, lifts and pistes list with open / on-hold / closed as labelled pills (never colour alone), each lift showing wait time and each piste its difficulty, grooming state (groomed last night / ungroomed) and surface condition in words (powder, packed, icy). Add a one-tap on-mountain mode: oversized temperature, sky condition and resort local time over a high-contrast deep-navy canvas, giant tap targets usable with gloves, next-hours wind and temperature at a glance, direct buttons to Lifts and Pistes. Light mode must stay legible in bright snow glare; dark mode uses deep navy, not pure black, for checking the snow report before sunrise. Closed terrain is visibly hatched on the trail map, not just greyed.",
 "prompt_zh": "滑雪场雪况 App：打开先答今天值不值得去——雪场实景大图+缆车实时状态带运营方时间戳（不给无声的过期数字）、山顶今日/3天/7天降雪三数、山脚/山腰/山顶海拔切换重读温度风速新雪，缆车与雪道开/暂缓/关带文字标签并标排队时长、压雪状态与雪面（粉雪/压实/冰面），一键山上模式大字高对比、手套可点，浅色防雪地眩光、深色用深海军蓝不刺眼，关闭区域在雪道图上打斜纹而非仅变灰。",
 "scenario": "滑雪者出门前判断今天值不值得上山、山上哪段能滑时",
 "source": "同类收集，非原作摘录：Skinow 改版文（雪场实景图开场、缆车状态带运营方时间戳、今日/3天/7天山顶降雪、海拔切换与降雪条、Ski mode 大字高对比+大点按区、浅色防眩光/深海军蓝深色）与 nxtConcepts 雪道图（雪道缆车动态状态、悬停提示含雪面与压雪状态、缆车排队时长）及 Slopes（实时缆车雪道状态、雪况，2026-12-15 搜索核对要点后原创改写）；https://skinow.au/blog/a-new-skinow-apps-and-web-beta ；https://nxtconcepts.com/services/our-software/interactive-trail-map ；https://apps.apple.com/us/app/slopes-ski-snowboard/id643351983?platform=ipad — 与 mobile-hiking-trail（徒步路线详情）/mobile-weather-app（通用天气）不同，本条为雪场运营状态",
 "styles": [
  "滑雪",
  "雪况",
  "缆车状态",
  "户外"
 ],
 "title": "滑雪场雪况：海拔三档+缆车状态带时间戳",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 减少动效：位移换淡入、反馈不消失 (`detail-reduced-motion`)

```json
{
 "added_at": "2026-12-15T09:12:00+08:00",
 "category": "细节优化",
 "id": "detail-reduced-motion",
 "prompt": "Refine this interface's motion for people who asked their OS for reduced motion, without removing feedback. Treat reduced as the baseline: write the calm version first and layer richer animation only inside @media (prefers-reduced-motion: no-preference), so a forgotten rule fails safe (no animation) instead of harming. In the reduced variant, replace displacement, scaling, rotation and parallax with cross-fades and colour changes that carry the same information — a panel that slid in from the right now fades in, a deleted row fades and collapses its height briefly instead of vanishing, page transitions become 150-200ms opacity swaps. Shorten durations rather than zeroing them, and keep a near-zero (0.01ms) global safety net only as a backstop so transitionend listeners still fire. Auto-playing carousels, marquees, hero videos and skeleton shimmer stop or become static under reduce, and anything moving longer than 5 seconds gets a visible pause/stop control regardless of the OS setting; nothing flashes more than three times per second, ever. Smooth scrolling becomes instant jumps. Add an in-page motion toggle (Full / Reduced) that overrides the OS signal both ways and persists. Verify by toggling the OS setting and walking the main task: every state change must still be perceivable, nothing may jump-cut without explanation.",
 "prompt_zh": "减少动效改造：以平静版为基线、丰富动效只写进 no-preference 媒体查询（漏写时失效方向是无动效而非伤人），减少模式下位移/缩放/旋转/视差换成交叉淡入与颜色变化传达同一信息、时长缩短不归零、全局 0.01ms 兜底保证 transitionend 仍触发，自动轮播/跑马灯/骨架闪光停下或静止、超 5 秒的运动给可见暂停钮、闪烁永不超过每秒三次，平滑滚动变瞬跳，并加站内动效开关可双向覆盖系统设置。",
 "scenario": "给已有动效的界面补减少动效模式，又不想把反馈一起删掉时",
 "source": "同类收集，非原作摘录：Code Sprout《Accessible Motion》（前庭与闪烁风险、WCAG 2.2.2/2.3.1/2.3.3、位移换淡入、两种组织方式与全局兜底）与 Modern Framework Accessibility《Reduced Motion》（motion-safe 默认、交叉淡入变体保留反馈、驯服自动轮播视差骨架）及 Tidewave 指南（0.01ms 安全网会误删有益反馈、reduce 不是 no motion，2026-12-15 搜索核对要点后原创改写）；https://code-sprout.laxmi.solutions/css/css-accessible-motion ；https://www.modern-framework-accessibility.com/core-accessibility-principles-for-modern-frameworks/reduced-motion-and-animation-accessibility ；https://tidewave.net/blog/how-to-respect-prefers-reduced-motion-for-accessible-animations — 与 detail-motion-four（动效技巧）/detail-micro-interaction（微交互）不同，本条为动效的无障碍降级规则",
 "styles": [
  "无障碍",
  "动效",
  "prefers-reduced-motion",
  "WCAG"
 ],
 "title": "减少动效：位移换淡入、反馈不消失",
 "tools": [
  "Cursor",
  "v0",
  "Lovable"
 ]
}
```

### 工地协同：RFI 球在谁手里+缺陷清单验收关单 (`saas-construction-rfi-punchlist`)

```json
{
 "added_at": "2026-12-15T09:12:00+08:00",
 "category": "SaaS后台",
 "id": "saas-construction-rfi-punchlist",
 "prompt": "Design a construction project workspace (desktop 1440 + field tablet) where paperwork lives with the drawings it is about. Three registers share one shell: RFIs (numbered RFI-001 with no gaps, each pinned to the exact drawing sheet it questions), Submittals (numbered by spec section, e.g. 09 91 23) and Punch list (each item a defect at a location on a plan, created in seconds on a walkthrough: title, location, photo, done — no draft ceremony). Every item shows a 'ball in court' column naming whose action is pending right now — assignee while open, author once answered — plus owner, due date and overdue highlighting; the log header carries average response time so slow answerers are visible. Submittals move open → under review → approved / approved as noted / revise & resubmit / rejected, with automatic revision numbering per resubmission cycle. A punch item the responsible trade marks complete does NOT close: it moves to ready-for-review and only closes when the inspecting team verifies it against the original photo. Field capture is offline-first with glare-readable type and glove-sized targets; sync states (draft on device / submitted / acknowledged) stay visibly separate from approval states. Filter the punch list by trade and export that trade's PDF to hand over; safety-priority items sort above cosmetic ones so they never hide.",
 "prompt_zh": "工地协同工作台：文书长在它所指的图纸上，RFI（连续编号、钉到具体图纸页）、送审（按规范章节编号）、缺陷清单（平面图上某位置的缺陷、巡场几秒记一条）三本台账共用一壳，每条都有“球在谁手里”列明示当前等谁动作+责任人+到期日+逾期高亮、台账头显示平均响应时长，送审走批准/带意见批准/修改重报/驳回并自动编修订号，缺陷由责任方标完成不等于关单、须验收方对照原照片核实才关闭，现场离线优先、强光可读、手套可点，同步状态与审批状态分开显示，可按工种筛选导出 PDF、安全类永远排在观感类前面。",
 "scenario": "总包与分包在图纸上提问题、记缺陷，需要看清每件事卡在谁手里时",
 "source": "同类收集，非原作摘录：ArchiveView RFI/送审/缺陷清单发布文（文书与图纸同处、RFI 连续编号与 ball-in-court、送审按规范章节编号与四态审批+修订号、缺陷快速记录与验收才关单、按工种导出 PDF、安全优先）与 ZTABS 建筑 UX（离线优先、眩光手套大目标、同步与审批阶段分离、90 秒日报，2026-12-15 搜索核对要点后原创改写）；https://archiveview.com/blog/rfis-submittals-punch-lists-now-in-archiveview ；https://ztabs.co/services/ui-ux-design-for-construction — 与 saas-kanban（通用看板）/mobile-tenant-maintenance（租客报修）不同，本条为施工三台账与责任流转",
 "styles": [
  "建筑施工",
  "RFI",
  "缺陷清单",
  "现场"
 ],
 "title": "工地协同：RFI 球在谁手里+缺陷清单验收关单",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 家庭摄像头：事件时间线+活动区内外分开 (`smart-home-camera-timeline`)

```json
{
 "added_at": "2026-12-15T09:12:00+08:00",
 "category": "智能家居",
 "id": "smart-home-camera-timeline",
 "prompt": "Design a home camera app (phone + desktop web) built around finding the moment, not watching feeds. Home is a live grid of camera tiles, each with name, timestamp and detection chips (person / vehicle / pet / package) in words, a privacy badge per camera, and an HD/SD switch for slow links; a camera detecting motion right now is outlined and its tile subtitle says what in plain language ('Person at front door, 2 min ago'). Tapping a camera opens playback with an event timeline beside or below the player: dots and bars mark motion/sound events, events inside your activity zones are solid and labelled, events outside zones are dimmed dots you can hide with one toggle, and dark gaps honestly show where no recording exists instead of pretending continuous coverage. Timeline scale switches HR / MIN / SEC so clustered events separate when zoomed; hovering or long-pressing an event shows its thumbnail preview before you jump. Filter chips by camera and object type; an events list beside the player carries the AI verdict per clip ('Delivery driver left a parcel') with save-clip and share actions. A calendar picks the day; saved clips survive the rolling deletion window and say so. Privacy mode per camera is one tap and visibly blanks the tile — hidden means hidden, with who hid it and when.",
 "prompt_zh": "家庭摄像头 App：核心是找时刻不是看直播，首页直播网格每格带名称时间戳与人/车/宠物/包裹文字标签、隐私徽标与 HD/SD 切换，正在检测的摄像头描边并用人话说清发生了什么，点开回放带事件时间线——活动区内事件实心带标签、区外事件淡点可一键隐藏、无录像的空缺如实变暗不假装连续，时间线可切小时/分钟/秒刻度拆开扎堆事件、悬停先看缩略图再跳，事件列表带 AI 一句话判读与保存分享，日历选天、已保存片段明示不受滚动删除影响，隐私模式一键黑屏并显示谁何时关的。",
 "scenario": "回家想快速确认今天门口发生过什么、跳到那一段录像时",
 "source": "同类收集，非原作摘录：Google Nest 摄像头时间线帮助页（事件点/条、活动区内外区分、无活动空缺变暗、HR/MIN/SEC 刻度、悬停预览跳事件、日历选天与保存片段）与 AmberSight（多摄像头同步时间线、按类型告警标记、事件筛选与 AI 判读、直播网格标签与数据省流）及 ha-camera（每摄像头隐私徽标、HD/SD、运动中描边，2026-12-15 搜索核对要点后原创改写）；https://support.google.com/googlehome/answer/9225631?hl=en-GB&ref_topic=9305896 ；https://github.com/HuskerMinion/AmberSight ；https://github.com/juju35/ha-camera — 与 smart-home-dashboard（全屋控制）/smart-home-energy-flow（能流）不同，本条为摄像头事件回放",
 "styles": [
  "摄像头",
  "事件时间线",
  "安防",
  "回放"
 ],
 "title": "家庭摄像头：事件时间线+活动区内外分开",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 潮汐钓鱼：潮位曲线+咬钩评级带理由 (`mobile-tide-fishing-planner`)

```json
{
 "added_at": "2026-12-15T09:12:00+08:00",
 "category": "移动端App",
 "id": "mobile-tide-fishing-planner",
 "prompt": "Design a tide and fishing planner app (390x844), deep-sea navy and sand, built to be read outdoors with wet hands. The home screen answers three things in order: tide now (height, rising or falling in words), next turn (high/low time with a live countdown), and the bite — a one-word rating (Prime / Fair / Slack) that always shows its reason underneath ('tide moving + solunar major at dawn, light wind'), labelled as an estimate, never a promise. The centrepiece is today's 24-hour tide curve as a filled shape with high/low markers labelled with time and height, a now-line, and press-and-hold scrubbing that reads the exact height at any moment; solunar major/minor feeding windows shade bands across the curve so overlaps with dawn and dusk are visible. Below: sunrise/sunset, moon phase with illumination, wind and gusts, water temperature and pressure with its 3-hour trend arrow. A week view ranks each day by tidal range and bite rating to pick the best day, minus tides flagged. Saved spots each show level, next turn and mini-curve; a catch log stamps tide, rating, pressure and wind automatically when you record a catch. Everything computes on-device and works with no signal at the coast; the next-turn countdown also lives on the lock screen. A quiet footer states tides are for planning, not navigation.",
 "prompt_zh": "潮汐钓鱼 App：深海蓝+沙色、湿手户外可读，首页按序答三件事——当前潮位（高度+涨退用文字）、下个转折（高低潮时刻带实时倒计时）、咬钩评级一个词（Prime/Fair/Slack）且必带理由并标明是估计不是保证，核心是 24 小时潮位填色曲线标高低潮时刻高度、当前时刻线、按住拖动读任意时刻潮高，索卢纳大/小窗口在曲线上 shading 与黎明黄昏重叠一眼可见，下方日出日落月相风速水温气压三小时趋势，周视图按潮差与评级排名选最佳日子并标负潮，收藏钓点各带潮位与迷你曲线，渔获记录自动盖上当时潮汐评级气压风速，全离线本地计算、倒计时上锁屏，页脚声明仅供计划非导航。",
 "scenario": "钓鱼或赶海前判断几点去、哪个钓点今天值得去时",
 "source": "同类收集，非原作摘录：Slackwater 功能页（潮位曲线按住读高、本地计算无信号可用、索卢纳与最佳钓鱼日排名、潮位窗口倒计时上锁屏、渔获自动盖潮汐）与 Fishing Spots & Tide Times（一个词咬钩评级带理由且声明估计非保证、下个高低潮倒计时、16 小时曲线、气压三小时趋势）及 Tides 应用（24 小时曲线高低标记与当前时刻线、拖动读时高、周视图，2026-12-15 搜索核对要点后原创改写）；https://slackwatertides.com/features/ ；https://apps.apple.com/iq/app/fishing-spots-tide-times/id6814624225 ；https://play.google.com/store/apps/details?id=com.mattbettinger.tides&hl=en&gl=us — 与 mobile-weather-app（通用天气）/mobile-hiking-trail（徒步）不同，本条为潮汐与咬钩窗口",
 "styles": [
  "潮汐",
  "钓鱼",
  "户外",
  "曲线"
 ],
 "title": "潮汐钓鱼：潮位曲线+咬钩评级带理由",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 族谱/家谱：证据分层+虚线待证分支 (`saas-family-tree-genealogy`)

```json
{
 "id": "saas-family-tree-genealogy",
 "title": "族谱/家谱：证据分层+虚线待证分支",
 "category": "SaaS后台",
 "styles": [
  "族谱",
  "家谱",
  "证据链",
  "画布"
 ],
 "scenario": "整理家族史、把口述记忆与档案记录分开管理时",
 "prompt": "Design a family tree / genealogy workspace with evidence layers, not just a pretty chart. Centre: a zoomable tree canvas (pinch/drag, generation rows labelled) where each person card shows portrait or initials, name, birth-death years and place; solid connector lines mean record-supported relationships, dashed lines mean unverified leads, and every dashed link carries a small label saying exactly what is missing. A view switcher offers Evidence (only family-confirmed people and supported claims), Research (adds dashed leads, missing people and the next records to find) and Story (adds historical context, clearly marked as context, never as data). Clicking a person opens a profile rail: facts each tagged Confirmed / Lead / Story, sources attached per claim, spouse and children links, and a privacy toggle that hides living relatives' details by default. Top bar: search by name or place, filter by generation or branch, import/export (GEDCOM, PDF poster), and an evidence ledger count (X confirmed, Y leads) so progress is honest. Warm parchment-and-ink look, serif display type, one muted accent; never present a guess as a fact.",
 "prompt_zh": "族谱工作台：可缩放家谱画布按世代排布、实线为有据关系/虚线为待证线索且虚线必标注缺什么，Evidence/Research/Story 三视图切换（证据/待查/历史背景，背景永不当数据），人物侧栏每条事实打 Confirmed/Lead/Story 标签并挂来源、在世亲属隐私默认隐藏，顶栏搜索筛选与证据台账计数，羊皮纸墨色风、猜测永不冒充事实。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Abhijay Vuyyuru《I Used AI to Trace 300 Years of Family History》（Confirmed/Lead/Story 三标签、Evidence/Research/Story 三视图、虚线待证与隐私规则）与 Family Tapestry（拖拽画布、模板、导出 PDF）及 Lovable 家族树提示词（人物档案/关系映射/可缩放树+侧栏，2026-12-16 搜索核对要点后原创改写）；https://abhijayvuyyuru.substack.com/p/i-used-ai-to-trace-300-years-of-family ；https://play.google.com/store/apps/details?id=com.familytapestry.app&hl=en&gl=us",
 "added_at": "2026-12-16T08:10:00+08:00"
}
```

### 观星 App：今夜可见+暗夜红光模式 (`mobile-stargazing-tonight`)

```json
{
 "id": "mobile-stargazing-tonight",
 "title": "观星 App：今夜可见+暗夜红光模式",
 "category": "移动端App",
 "styles": [
  "天文",
  "观星",
  "暗夜",
  "星图"
 ],
 "scenario": "业余观星者出门前判断今夜能看什么、往哪看时",
 "prompt": "Design a stargazing app that is dark-first so it never ruins night vision: near-black sky, pale starlight text, one violet accent. Home answers 'what is up tonight from here': location and time, sunset / end of twilight / full darkness times, Moon phase with illumination and rise-set, and a Tonight ribbon of the dark hours you can scrub — every row rewrites itself to what has risen, where to look (compass direction + altitude in words) and what has set. Main sky view: drag to look round the horizon with compass points, stars sized by brightness and coloured by temperature, settle on a constellation and its figure draws in line by line with its name; tap a star or planet for a sheet with magnitude, distance, rise/meridian/set times and 'where to look' guidance. Search across stars, planets and constellations answers with where the object is right now, in words. A night-vision red dial slides the whole screen from white light to deep red; a light-pollution slider sets the limiting magnitude honestly (city sky shows fewer stars). Alerts for meteor showers and bright passes are opt-in, with visibility stated per location, never promised.",
 "prompt_zh": "观星 App：暗夜优先不毁夜视，首页答今夜可见（日落/暮光结束/全黑时刻、月相照亮比与升落、可拖动的黑夜时段带、每行写清已升起/往哪看/已落下），星图拖动环视地平线、星座停稳后逐线画出、点星出详情（星等/距离/升中落时刻），搜索直接答现在在哪，红光夜视旋钮整屏转红、光污染滑杆如实决定能见星数，流星雨提醒按地点说清可见性不打包票。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Nightjar 观星 UI kit（暗夜优先、星图拖动与星座逐线画出、Tonight 黑夜时段带、红光夜视旋钮、搜索答现在在哪）与 pulpStars 帮助页（Tonight 日落暮光月相行星、光污染滑杆定极限星等、夜视全红）及 Astronomy Stargazing Night Planner（事件/计划/观测日志，2026-12-16 搜索核对要点后原创改写）；https://motionmart.store/p/nightjar ；https://www.pulpsuite.com/en/help/pulpstars/",
 "added_at": "2026-12-16T08:10:00+08:00"
}
```

### 国际象棋训练：隐藏分难题+错题间隔重练 (`game-chess-puzzle-trainer`)

```json
{
 "id": "game-chess-puzzle-trainer",
 "title": "国际象棋训练：隐藏分难题+错题间隔重练",
 "category": "游戏娱乐",
 "styles": [
  "国际象棋",
  "战术题",
  "评分",
  "间隔重复"
 ],
 "scenario": "做棋类训练产品，想让用户每天练战术且进步可量化时",
 "prompt": "Design a chess puzzle trainer built as a feedback loop, not a board with a feed. Home makes the next session obvious: one compact rating chip (current puzzle rating with a slim range bar, weekly personal record on tap), today's three small goals (puzzles, mistake puzzles, one bot game), streak, and a single Start button serving the next puzzle at roughly a 60-70% solve rate. Puzzle screen: board front and centre, whose move and goal in words ('White to move — mate in 2'), the puzzle's own rating hidden until after you solve it, Hint and Show solution in one row with Retry and Next. A wrong move does not flash red and move on: it holds the position, asks what you missed, then reveals the pattern (the loose piece, the undefended square) with arrows. Missed puzzles enter My Mistakes and return for spaced review after 1, 3, 7, 14 and 30 days. Progress view: rating history (7d/30d/all), accuracy, solve rate by tactical theme (fork, pin, skewer, discovered attack, mate nets) with weakest themes first and a week of puzzles aimed at them. Editorial look: warm cream on near-black, serif display, hairline separators instead of cards; board themes switchable, coordinates always legible.",
 "prompt_zh": "国际象棋训练：首页只有一个评分 chip（当前战术分+区间条、周最佳）+今日三小目标+连胜+一个开始按钮，按约六七成解出率出题；做题屏棋盘居中、目标用人话说（白先行两步杀）、题目分先隐藏解出才揭晓，答错不红闪跳过而是停住问漏看了什么并用箭头揭示战术图案，错题进错题本按 1/3/7/14/30 天间隔重练，进度页看评分曲线与各战术主题解出率、弱项排前并配一周针对性题目，暖奶油配近黑的编辑风。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Open Chess（题库/主题/每日题/错题按 1/3/7/14/30 天重练/弱点档案/每日三目标）与 ChessKinetics 界面文（评分 chip、做题时隐藏题目分、答后分析）及 Chess Puzzles Trainer（主题筛选、评分历史、My Mistakes，2026-12-16 搜索核对要点后原创改写）；https://github.com/jupiutrera/open-chess ；https://chesskinetics.com/blog/the-user-interface/index.html",
 "added_at": "2026-12-16T08:10:00+08:00"
}
```

### 婚礼座位表：拖宾客上桌+分开坐规则检查 (`saas-wedding-seating-planner`)

```json
{
 "id": "saas-wedding-seating-planner",
 "title": "婚礼座位表：拖宾客上桌+分开坐规则检查",
 "category": "SaaS后台",
 "styles": [
  "婚礼",
  "座位表",
  "拖拽",
  "平面图"
 ],
 "scenario": "筹备婚礼排座位，宾客名单与桌次反复调整时",
 "prompt": "Design a wedding seating chart planner as direct manipulation on a floor plan. Paste or import the guest list (groups, households, RSVPs, meals and dietary notes come along with the names); unseated guests sit in a sidebar grouped by invitation with group colours, and the unseated counter always shows how many remain. Centre canvas: the room to scale on dotted paper — round and rectangular tables, head/sweetheart table, dance floor, bar and stage — drag tables to arrange, rotate and resize with snapping alignment guides. Drag a guest onto a chair (halo on the landing chair, dotted trail from where they left); dropping on an occupied chair swaps two people; drag back to the sidebar to unseat. Rules panel: keep households together, keep-apart pairs (named, never the same table), capacity per table; a checks panel flags over-capacity, rule violations and split parties before they become dinner problems, and one Arrange button seats everyone respecting the rules. Output ends in stationery, not a screenshot: A2 seating poster, place/escort cards, caterer's per-table meal lists, and a private find-your-seat QR page (names and tables only) guests open on their phones. Ivory paper look, elegant serif, one gold accent.",
 "prompt_zh": "婚礼座位表：粘贴/导入宾客名单（分组/家庭/RSVP/餐食忌口随名单进来），未排宾客在侧栏按请柬分组带色、未排计数常显；中央是按比例的场地平面图（圆桌/长桌/主桌/舞池/吧台/舞台可拖可转可缩放带对齐吸附），拖宾客到椅子（落点光晕+来源虚线轨迹）、拖到有人椅子即交换、拖回侧栏取消；规则面板管家庭同桌与点名分开坐，检查面板提前标超容/违规/拆散家庭，一键自动排座守规则；产出是 A2 海报/席位卡/餐饮按桌清单/宾客扫码找座页，象牙纸面+衬线+一抹金。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Wedding Charts（粘贴名单、拖宾客上椅、交换、keep-apart 规则、检查面板、A2 海报与找座 QR）与 Fizz Wedding（RSVP 名单拖拽、一键排座守规则、场地布局）及 Table-plan（拖拽交换、未排计数、分组色，2026-12-16 搜索核对要点后原创改写）；https://weddingcharts.com/ ；https://www.fizz.wedding/en-gb/wedding-seating-planner",
 "added_at": "2026-12-16T08:10:00+08:00"
}
```

## 2026-12-16 · 空间收集轮次（公开渠道同类收集，待验证）

### 观鸟识别：实时声谱+候选鸟种带依据 (`mobile-bird-id-sound`)

```json
{
 "added_at": "2026-12-16T09:12:00+08:00",
 "category": "移动端App",
 "id": "mobile-bird-id-sound",
 "prompt": "Design a bird identification app for use outdoors, one-handed in bright light: large touch targets, high-contrast text, works offline with a downloaded regional pack (pack name and size always visible). Home offers four clear entry points — Sound ID, Photo ID, Step-by-step, Explore likely birds here — with current location and date pinned at top because both change the answer. Sound ID screen: a live scrolling spectrogram (pitch up the screen, time across) with a plain-language hint to point the phone and stay quiet; as calls are recognised, candidate species cards appear below in real time with thumbnail, name, and how often it has been heard in this recording; tapping a candidate jumps the spectrogram to the moments it sang and offers reference recordings to compare by ear. Photo ID: crop frame around the bird, then a short candidate list, never a single verdict. Step-by-step asks only size (compared to a sparrow / robin / crow), main colours, and what the bird was doing. Every result is framed as candidates to confirm: 'This is my bird' saves to the life list, 'Not sure' keeps it as unconfirmed, and similar-species warnings name the confusion pair and the field mark or call difference that separates them. Explore lists birds likely at this place and date, most likely first, with prevalence over the year. Calm field-guide look: paper white, deep green ink, one amber accent.",
 "prompt_zh": "观鸟识别 App：户外单手大按钮高对比、离线地区包常显，首页四入口（听声/拍照/三问/本地常见）且地点日期置顶；听声屏实时滚动声谱图、候选鸟种卡实时出现并标本段听到几次、点卡跳到它鸣叫的时刻并可听参考录音对照，拍照先裁框再给候选短名单，三问只问体型（麻雀/知更鸟/乌鸦比）/主色/行为；结果永远是待确认候选，确认才进人生名单、存疑留未确认，相似种警告点名易混对与区分特征，探索页按本地当季可能性排序，纸白深绿的野外图鉴风。",
 "scenario": "在野外听到鸟叫或拍到模糊照片，想当场判断是哪种鸟时",
 "source": "同类收集，非原作摘录：Merlin Bird ID 功能介绍（Sound ID 实时声谱与候选列表、Photo ID 裁框、Step-by-step 三问、Explore 按地点日期列常见鸟、离线鸟包、This is my bird 存人生名单、相似种靠叫声区分，2026-12-16 搜索核对要点后原创改写）；https://www.allaboutbirds.org/news/get-more-from-merlin-bird-id-with-these-powerful-features/ ；https://ebird.org/news/whats-that-bird-song-merlin-bird-id-can-tell-you",
 "styles": [
  "观鸟",
  "声音识别",
  "声谱图",
  "户外"
 ],
 "title": "观鸟识别：实时声谱+候选鸟种带依据",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 志愿者排班：自助报名+换班不找协调员 (`saas-volunteer-shift-roster`)

```json
{
 "added_at": "2026-12-16T09:12:00+08:00",
 "category": "SaaS后台",
 "id": "saas-volunteer-shift-roster",
 "prompt": "Design a volunteer shift roster that removes the coordinator from routine changes. Coordinator view opens on what needs attention: shifts short of people, swap requests, new joiners — each with its next action beside it, not a calendar wall. Building a roster: create a week of shifts by role (gate, parking, info desk, cleanup), each with start/end, place, briefing note, headcount needed and requirements (18+, first aid, food hygiene) that gate who may sign up; draft shifts stay invisible until published, recurring weeks repeat but a single day can be edited alone. Volunteer side is one shared link, no account or password: their next shifts on top, open shifts below showing place, briefing and who is already in; sign up in seconds, full shifts take a waitlist and the first in line is auto-promoted and notified when a spot opens. Someone who cannot make it offers the shift up instead of cancelling — an eligible teammate claims it, the roster updates for everyone, the coordinator only gets a heads-up. Reminders go out the evening before and two hours ahead with place and team, and swapping is possible right from the reminder; shifts sync to personal calendars. Fair-share strip shows hours per volunteer so the same people are not quietly overloaded. Warm civic look, plain language, WCAG AA, large touch targets.",
 "prompt_zh": "志愿者排班：协调员首页只看待处理（缺人班次/换班请求/新成员，每项带下一步）而非日历墙；按角色建一周班次（起止/地点/简报/需几人/资格门槛如成年急救食品卫生），草稿发布前不可见、周重复可单日改；志愿者一条链接免账号，我的班次在上、空缺在下带地点简报与已报名者，秒报名、满员候补自动递补通知；来不了是挂出换班而非取消、合格队友接手全员同步、协调员只收知会；前一晚+提前两小时提醒且可从提醒直接换班、同步个人日历，公平条显示每人小时防悄悄过载，温暖市政风大按钮。",
 "scenario": "活动/社区组织排志愿者班次，不想靠群聊和表格逐个确认时",
 "source": "同类收集，非原作摘录：shiftfold（待处理首页、自助报名、提醒里换班、资格门槛、WCAG AA）与 RosterBee（草稿发布、候补自动递补、个人链接免账号、挂出班次）及 Volunteer Shift Manager（按角色班次、候补、双时点提醒，2026-12-16 搜索核对要点后原创改写）；https://shiftfold.com/en ；https://rosterbee.com.au/features",
 "styles": [
  "志愿者",
  "排班",
  "自助报名",
  "换班"
 ],
 "title": "志愿者排班：自助报名+换班不找协调员",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 鱼缸水质日志：目标带趋势+剂量算清 (`mobile-aquarium-water-log`)

```json
{
 "added_at": "2026-12-16T09:12:00+08:00",
 "category": "移动端App",
 "id": "mobile-aquarium-water-log",
 "prompt": "Design an aquarium water log built for wet hands beside the tank: one screen per test round, a number pad that never moves, Next walks down the parameter list. Each field shows the previous value, the target range, and turns green / amber / red against your own target as you type — never a universal 'good' judgement, because reef, planted and shrimp tanks differ; the test sheet is chosen by tank type (reef, freshwater community, planted, Neocaridina) and units follow the kit you own (dKH or ppm, SG or ppt). Charts plot every parameter against its shaded target band over 2 weeks / 3 months / a year, with water changes and doses marked on the timeline so cause and effect are visible; two parameters can share one chart (nitrate with phosphate), and a stability line warns about daily swing, since stable beats perfect. Dosing calculator starts from the latest test and your target, converts the gap into millilitres of the product you actually own, splits large corrections across days with a daily cap, and logs the dose onto the chart. Maintenance tasks (water change, filter clean, glass, test) repeat on fixed dates or counted from when you last did them, with overdue / due / upcoming grouped in a Today list, snooze and skip, and a nudge when a parameter has not been tested for a while. Calm deep-water look, tabular numerals everywhere.",
 "prompt_zh": "鱼缸水质日志：缸边湿手操作，一轮测试一屏、数字键盘不挪位、Next 逐项下移，每项显示上次值与目标区间、输入即按自设目标变绿黄红（海水/草缸/虾缸标准不同不搞统一好坏），测试表按缸型选、单位随试剂盒；趋势图带目标带底纹、换水与加剂标在时间线上看因果、双参数同图、稳定性提示日波动（稳比完美重要）；剂量计算从最新测试与目标算出自有药剂毫升数、大修正分天加并设日上限、加剂回标图表；维护任务可固定日期或按上次完成起算，今日列表分逾期/到期/将至可延后跳过，久未测参数主动提醒，深水静谧风等宽数字。",
 "scenario": "养海水/草缸要定期测水、换水加剂，怕参数慢慢漂移出事时",
 "source": "同类收集，非原作摘录：Aquabook（单屏测试、输入即红黄绿、上次值与小趋势、目标带图表、双参数同图）与 Aquarium Tracker（按缸型测试表、稳定性波动警告、剂量分天、按上次完成起算的任务）及 Aqua Book（今日逾期/到期/将至分组，2026-12-16 搜索核对要点后原创改写）；https://apps.apple.com/ng/app/aquabook-aquarium-log/id6827912363 ；https://apps.apple.com/lr/app/aquarium-tracker-water-tests/id6824413172",
 "styles": [
  "水族",
  "水质",
  "趋势图",
  "维护提醒"
 ],
 "title": "鱼缸水质日志：目标带趋势+剂量算清",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 练耳训练：听辨反馈说清听到了什么 (`edu-ear-training-drills`)

```json
{
 "added_at": "2026-12-16T09:12:00+08:00",
 "category": "在线教育",
 "id": "edu-ear-training-drills",
 "prompt": "Design an ear-training app where feedback teaches, not just scores. A short diagnostic first places the learner separately per module (intervals, chords, scales, rhythm) so a strong rhythm ear is not held back by weak chords. Daily session is one obvious Start: short drills of up to ten questions, each plays a sound, the learner picks what they heard, taps Check. Answer feedback shows what was actually heard versus what was picked — both sounds replayable side by side, the interval drawn on a staff and lit on a piano keyboard (or guitar fretboard), with a one-line listening cue ('the minor 6th leans, the major 6th opens'). Practice adapts quietly: sounds you miss return sooner, sounds you know return less often, new sounds unlock only when the current set is answered reliably; a mastery gate (about 80%) guards the guided path while free mode lets learners build custom drills — chosen intervals, chords, keys, clefs, octaves, instrument and tempo — to match this week's lesson. Progress view names strongest and weakest sounds from real answers, accuracy per interval and chord type, streak and daily goal; no leaderboard pressure by default. Quiet studio look, staff notation on every screen, works offline, headphones reminder before the first sound.",
 "prompt_zh": "练耳训练：先短诊断按模块分别定级（音程/和弦/音阶/节奏互不拖累），每日一个开始按钮、每组十题内听音选答；反馈不只判对错而是把实际听到的与选错的并排可重听、五线谱画出+钢琴键盘（或吉他指板）点亮、附一句听辨提示；练习自适应：错的更早回来、会的少出现、当前组答稳才解锁新音，引导路径约八成掌握才过关，自由模式可自选音程和弦调性谱号八度乐器速度对齐本周课程；进度页用真实作答指出最强最弱的音与各类型正确率、连胜与日目标，默认无排行榜压力，安静琴房风、每屏带谱面、离线可用、首音前提醒戴耳机。",
 "scenario": "学乐器/声乐要系统练音程和弦听辨，又不知道自己弱在哪时",
 "source": "同类收集，非原作摘录：Ear Gym（反馈展示实际听到的、五线谱常驻、自建练习、弱项统计）与 AI Ear Trainer（四模块分别诊断定级）及 Ear Training: Pitch & Chords（错音更早重现、答稳解锁新音、十题短组，2026-12-16 搜索核对要点后原创改写）；https://play.google.com/store/apps/details?id=com.franciscop.francisco.eargym ；https://apps.apple.com/us/app/ear-training-pitch-chords/id6777068556",
 "styles": [
  "练耳",
  "音程和弦",
  "自适应",
  "音乐"
 ],
 "title": "练耳训练：听辨反馈说清听到了什么",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

### 攀岩记录：难度金字塔+项目高点 (`mobile-climbing-grade-pyramid`)

```json
{
 "added_at": "2026-12-16T09:12:00+08:00",
 "category": "移动端App",
 "id": "mobile-climbing-grade-pyramid",
 "prompt": "Design a climbing log usable at the wall with chalky fingers: log a climb in seconds — grade, attempts, outcome (flash / send / project) and ascent style (onsight, flash, redpoint, repeat) as big tappable chips, plus wall angle (slab, vertical, overhang, roof) and style tags (crimps, slopers, pockets, dynos); indoor gym or outdoor crag, session length and a simple fatigue score. Grades are entered in the system you think in (V-scale or Font for boulders, YDS / French / UIAA for routes) with the other systems shown live underneath, conversions labelled approximate because grades are subjective. The progress centrepiece is a send pyramid per discipline: how many sends at each grade, a healthy wide base under a few at your limit, with a plain-language pyramid check naming where you stall ('plenty of V4, almost no V5 volume — build the base before projecting V6'), plus hardest send, flash rate, angle breakdown and weekly volume with rest days visible. Project board tracks one hard climb across sessions: every burn with its high point by move, where most burns end, beta notes (hands, feet, rest positions), skin and conditions; a tick list planned at home logs with one tap at the wall. Honest framing throughout: a logbook and training aid, not instruction or safety advice. Chalk-and-rock look: warm off-white, charcoal, one route-tape accent colour per grade band.",
 "prompt_zh": "攀岩记录：岩壁边粉手也能秒记，难度/尝试次数/结果（flash/完攀/项目）/攀登方式（onsight/flash/redpoint/重复）全是大芯片，带墙面角度与风格标签（小点/包点/指洞/动态）、室内外场馆与疲劳分；难度按自己习惯的体系录入（抱石 V/Font、线路 YDS/法式/UIAA）其余体系实时对照且标注换算为近似；进度核心是分项目的完攀金字塔（每级完攀数、宽底座托极限）+人话金字塔检查点名卡点（如 V4 很多 V5 量太少先补底座），附最难完攀/flash 率/角度分布/周量含休息日；项目板跨次追踪一条难线：每次尝试高点到第几步、多数尝试死在哪、beta 手脚与休息点、皮肤与条件，在家排的 tick list 到墙边一键记；全程明示只是日志与训练辅助非教学与安全建议，粉笔岩石风、难度带用线路胶带色。",
 "scenario": "抱石/攀岩训练想看清进步卡在哪一级、项目线推进到哪时",
 "source": "同类收集，非原作摘录：Rock Climbing Log & Tracker（秒记芯片、五体系实时换算、金字塔检查、项目高点、tick list、非教学声明）与 Climbing Journal（换算标注近似、beta 序列、风格画像）及 BetaFlow（金字塔看底座弱点，2026-12-16 搜索核对要点后原创改写）；https://play.google.com/store/apps/details?id=com.coddykit.climbing ；https://www.coddykit.com/apps/rock-climbing-log-and-tracker",
 "styles": [
  "攀岩",
  "抱石",
  "难度金字塔",
  "项目线"
 ],
 "title": "攀岩记录：难度金字塔+项目高点",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

## 2026-12-17 · 公开渠道收集（SentryPro/TeslaCamViewer / Bootstrap.build/Hypermatic / Hydrion / Echo/AccentCoach）

### 车机哨兵事件回放：多机位同步+事件时间线 (`car-sentry-event-viewer`)

```json
{
 "id": "car-sentry-event-viewer",
 "title": "车机哨兵事件回放：多机位同步+事件时间线",
 "category": "车机出行",
 "styles": [
  "哨兵模式",
  "行车记录",
  "多机位",
  "事件回放"
 ],
 "scenario": "停车被剐蹭或收到哨兵告警后，在车机大屏上快速定位是哪一刻、哪一侧出事时",
 "prompt": "Design an in-car sentry / dashcam event viewer for a wide centre touchscreen, usable while parked with big touch targets and a dark cabin-friendly theme. Left rail: events grouped by day, each row showing time, place name, event type in words (Sentry alert / Saved clip / Recent) and a small badge for the camera that triggered it; filters for type and date, and a plain warning that recording pauses while the viewer is open. Main stage: synchronised multi-camera playback — front large, rear / left / right (and pillar cameras when present) as smaller tiles around it, all sharing one timeline with play/pause, scrub, 0.25x-2x speed and frame-step; tapping any tile makes it the large view without losing sync. The timeline marks the trigger moment with a labelled pin ('motion detected, left side') and jumps straight to a few seconds before it. Below: Save clip, Export with GPS/timestamp optionally stripped, blur licence plates before sharing, and Delete for this event only — never a single button that wipes everything without a typed confirmation. Show storage honestly: drive space left, how many days of recent footage remain before overwrite, and which clips are encrypted with a padlock state. Location appears as a small map with the event pin; if location was not recorded, say so instead of guessing.",
 "prompt_zh": "车机哨兵回放：左栏按天列事件（时刻/地点/类型用人话/触发机位徽章）+类型日期筛选并明示看回放时录制暂停，主舞台多机位同步播放（前视大图+后/左/右小图、共用一条时间线、倍速与逐帧、点小图切大图不丢同步），时间线标触发时刻并直达其前几秒，下方保存/导出（可去 GPS 时间戳、分享前糊车牌）/只删本条，存储如实显示剩余空间与覆盖天数、加密片带锁标，没记到位置就明说不猜。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：SentryPro《How to View Tesla Sentry Mode Clips》（车机/手机 App/U 盘三处看、按地点时刻列片、加密片解锁、看回放时录制暂停）与 TeslaCamViewer（多机位同步播放、倍速逐帧、事件筛选与地图、导出糊车牌/去 GPS、保险报告）及 Tesla 手册哨兵说明（待机/告警/报警三态，2026-12-17 搜索核对要点后原创改写）；https://sentrypro.app/blog/how-to-view-tesla-sentry-mode-clips/ ；https://github.com/NateMccomb/TeslaCamViewer — 与 car-ev-charging-kiosk（充电桩触屏）/正式库车机中控屏不同，本条为哨兵事件回放",
 "added_at": "2026-12-17T08:10:00+08:00"
}
```

### 周报摘要邮件：单栏可扫读+只说清 5 of 18 (`email-weekly-digest`)

```json
{
 "id": "email-weekly-digest",
 "title": "周报摘要邮件：单栏可扫读+只说清 5 of 18",
 "category": "邮件模板",
 "styles": [
  "摘要邮件",
  "单栏",
  "可扫读",
  "深色模式"
 ],
 "scenario": "产品/社区每周把动态压成一封邮件，让人 30 秒决定点开哪条时",
 "prompt": "Design a weekly digest email template (600px single column, live text throughout — nothing important only inside images) that compresses a week of activity into one scannable message. Masthead in the top 100-150px: wordmark with alt text, issue line with date and issue number in live text, and a hidden preheader that says what is inside. One intro line, then 4-8 story blocks in a fixed order every week: each block is a kicker (section), a headline, a two-line summary that says why it matters, and one descriptive text link — never 'click here'. Exactly one primary button in the whole email; everything else is a text link. Group by topic or workspace with clear section bands, rank by a stated rule, and be honest about truncation: 'Showing 5 of 18 updates' with a View all link, and an empty-week variant that says nothing happened instead of padding. Permission-aware: items the recipient can no longer access are dropped before sending, never shown as locked teasers. Footer: why they received this, manage frequency (daily/weekly/off) and one-click unsubscribe, postal address. System font stack ending in Arial/Helvetica/Georgia, body at least 16px on mobile, 4.5:1 contrast, alt text on every image, and a dark-mode variant where the logo and section bands survive inversion. Long names and titles wrap without breaking the column.",
 "prompt_zh": "周报摘要邮件：600px 单栏全活字（重要信息不只放图里），报头 100-150px 内含字标+期号日期+隐藏预头，一句引言后 4-8 个固定顺序的故事块（眉题/标题/两行说清为何重要/描述性链接、不用「点这里」），全邮件只有一个主按钮、按主题分组并明说排序与截断（Showing 5 of 18+查看全部）、空周就明说无事不凑数，无权限条目发送前剔除不做锁定预告，页脚含接收原因/频率管理/一键退订/地址，系统字体栈、移动端正文≥16px、对比度 4.5:1、深色模式下 logo 与色带不翻车。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Bootstrap.build《Email Newsletter Design》（摘要单栏 4-8 条、报头与预头、活字、深色模式与对比度）与 Email Mavlers 摘要模板指南（单栏可扫读、8-10 条上限、分区色带）及 Hypermatic 产品摘要工作流（排序规则、5 of 18 诚实截断、权限剔除、空状态，2026-12-17 搜索核对要点后原创改写）；https://bootstrap.build/articles/email-newsletter-design/ ；https://www.hypermatic.com/articles/emailify-digest-email-workflow-for-product-teams/ — 与 email-receipt-editorial（订单收据邮件）不同，本条为周报摘要",
 "added_at": "2026-12-17T08:10:00+08:00"
}
```

### 全屋漏水守护：流量异常先关阀再解释 (`smart-home-water-leak-guard`)

```json
{
 "id": "smart-home-water-leak-guard",
 "title": "全屋漏水守护：流量异常先关阀再解释",
 "category": "智能家居",
 "styles": [
  "漏水监测",
  "自动关阀",
  "流量",
  "告警"
 ],
 "scenario": "家里装了智能水阀，想在爆管/慢漏时先止损、再看懂发生了什么时",
 "prompt": "Design a whole-home water leak guard app centred on one honest status: Protected, Shut off, or Needs attention — never a green tick while a sensor is offline. Home shows live flow rate, pressure and water temperature, today's usage, and the main valve state with a large Open/Close control that asks for confirmation and shows who closed it and when. When abnormal flow is detected, the alert screen leads with what already happened ('Valve closed at 02:14 — flow ran 38 minutes at 2.4 GPM while nobody was home'), then the evidence: a flow chart with the abnormal stretch shaded against the household's learned normal band, which rule fired (continuous flow / micro-leak test / point sensor wet, named by room), and multi-channel alert status (push / SMS / call, who acknowledged). Actions in order: Keep shut off, Open for 15 minutes to check, Mark as expected use (sprinklers, guests, filling a pool) which teaches the baseline — each labelled with its consequence. Point sensors list by room with battery and last-seen; a daily micro-leak test result and freeze-risk warning when pipe temperature drops. Away mode tightens thresholds and says so. History keeps every shutoff with its resolution, and the app states plainly what it cannot see (a leak before the valve, a sensor with a dead battery). Calm deep-water palette, tabular numerals, works with gloves-wet hands: big targets, no tiny toggles.",
 "prompt_zh": "漏水守护 App：首页只有一个诚实状态（Protected/Shut off/Needs attention，传感器离线绝不显示绿勾）+实时流量/水压/水温/今日用量+主阀大开关（确认并记录谁何时关的）；异常时告警屏先说已发生什么（02:14 已关阀、无人时以 2.4 GPM 流了 38 分钟）再给证据（流量图异常段对照学习到的正常带 shading、触发规则与房间点名、push/短信/电话谁已确认），动作按序：保持关闭/开 15 分钟检查/标记为预期用水并学习基线，各标后果；点式传感器按房间列电量与最后在线、每日微漏测试、管温低时冻管预警，离家模式收紧阈值并明说，历史保留每次关阀与处置，并明说看不见什么（阀前漏水、传感器没电）。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Hydrion 全屋漏水守护（超声流量/温度/水压、学习家庭用水、秒关阀、多渠道告警、远程开关阀）与智能水表横评（Moen Flo 学习用水模式+每日 MicroLeak 测试、Frizzlife 0.01 GPM 微漏+自动关阀+短信电话、点式传感器，2026-12-17 搜索核对要点后原创改写）；https://gethydrion.com/products/smart-whole-house-water-leak-detector-with-auto-shut-off-valve?utm_content=Facebook_UA&utm_source=facebook&variant=52727398891786 ；https://cleanenergybusinesscouncil.com/buying-guides/best-smart-water-monitors/ — 与 smart-home-camera-timeline（摄像头时间线）/smart-home-energy-flow（能源流向）不同，本条为漏水关阀",
 "added_at": "2026-12-17T08:10:00+08:00"
}
```

### 口语跟读评分：错在哪个音、嘴该怎么动 (`edu-pronunciation-shadowing`)

```json
{
 "id": "edu-pronunciation-shadowing",
 "title": "口语跟读评分：错在哪个音、嘴该怎么动",
 "category": "在线教育",
 "styles": [
  "发音",
  "跟读",
  "音素评分",
  "语言学习"
 ],
 "scenario": "练外语口语想知道到底哪个音发错了、而不是只有一个总分时",
 "prompt": "Design a pronunciation shadowing app where feedback names the exact sound that went wrong. Practice loop on one screen: listen to a native model sentence (American/British, normal and 0.8x), shadow it immediately or repeat after it, hands-free mode opens the mic by itself and stops when you go quiet. Scoring is per sound, not one fuzzy number: every phoneme gets 0-100, wrong letters turn red and nearly-right ones yellow on the word itself (th in think lights up when it came out as s), with overall accuracy, fluency, completeness and prosody beside it. Tapping a flagged sound shows what you said instead, a mouth-position tip for that exact sound, and back-to-back playback — your voice, then the model — before one-tap retry. Content paths: sound lessons built around real confusable pairs (/θ/ vs /s/, /iː/ vs /ɪ/, /l/ vs /r/), sentence sets by everyday topic with translation, and a custom lab where pasting your own script (presentation, interview answers) gets the same per-sound analysis. A weak-sounds profile built from real attempts puts your worst sounds first in the next session; streaks forgive a busy day with a freeze. State honestly when a take is too noisy to judge instead of inventing a score, and offer on-device scoring so recordings need not leave the phone. Calm studio look, IPA shown wherever a sound is discussed.",
 "prompt_zh": "口语跟读评分：一屏闭环（听母语示范句美/英音+0.8 倍速→紧跟影子跟读或复述、免手模式自动开麦静默停），评分细到每个音素 0-100、错的字母在词上变红/接近变黄（think 的 th 发成 s 就亮 th），旁列准确/流利/完整/韵律，点错音看你实际发成了什么+该音的嘴型提示+你的声音与示范背靠背回放再一键重试；内容分易混音对课程（/θ/对/s/、/iː/对/ɪ/、/l/对/r/）、日常话题句带译文、自带稿件实验室（演讲/面试稿同等分析），弱音档案用真实作答把最弱的音排到下次最前、连胜可冻结一天，录音太吵就明说无法判断不编分、可选端侧评分录音不出手机，安静琴房风、谈到音必带 IPA。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Echo 发音 App（逐音评分、错字母红黄标在词上、嘴型提示、背靠背回放、免手跟读、连胜冻结）与 AccentCoach（逐词逐音素评分、0.8 倍速、44 音与易混对、自带稿件实验室）及 Lingovea（弱音档案、端侧评分录音不出手机，2026-12-17 搜索核对要点后原创改写）；https://eco.debugsy.com/ ；https://www.accentcoachapp.com/ ；https://lingovea.com/ — 与 edu-ear-training-drills（练耳听辨）不同，本条为开口跟读评分",
 "added_at": "2026-12-17T08:10:00+08:00"
}
```

## 2026-12-17 · 公开渠道收集第二轮（ScubaBook/Diver's Log / Hivecard/Lori's Bees / PrintLan/Watchtower / Roastweft / Hover/Skylog）

### 潜水日志：深度曲线+耗气趋势+教练签名 (`mobile-scuba-dive-log`)

```json
{
 "id": "mobile-scuba-dive-log",
 "title": "潜水日志：深度曲线+耗气趋势+教练签名",
 "category": "移动端App",
 "styles": [
  "潜水",
  "日志",
  "深度曲线",
  "签名"
 ],
 "scenario": "潜水后想把潜水电脑数据、潜伴与教练签名一次存好，考进阶课程时能出示记录时",
 "prompt": "Design a scuba dive logbook app that fills itself in from the dive computer and still reads like a paper log. Import over Bluetooth or from a file: date, site, max and average depth, bottom time, water temperature and the full depth profile land pre-filled, with anything the computer did not record left blank rather than guessed. Each dive page leads with the depth profile chart (safety stop marked, gas remaining overlaid, zoomable), then structured facts: surface interval since the previous dive, visibility, current, exposure suit and weights, cylinder size with start/end pressure and gas mix (air / nitrox percentage), buddy and operator. Calculated figures are labelled as calculated: SAC / surface air consumption with a trend across dives so improving buoyancy shows up, and repetitive-dive pressure group / NDL only with the model named. Signing is first-class: hand the phone to a buddy or instructor to sign on screen, or send a link they sign in the browser with no account; once signed the entry locks, and a photo of an old paper-log signature is labelled historical evidence, never digital verification. Home shows total dives, hours underwater, deepest/longest records and certifications with expiry reminders; marine-life sightings attach to the dive with first/last seen. Export a clean PDF with signatures for a course or dive centre, plus CSV/JSON of everything. State plainly it is a logbook, not a dive computer, and never replaces dive planning. Deep-water calm palette, tabular numerals, big wet-hand targets.",
 "prompt_zh": "潜水日志：蓝牙/文件导入潜水电脑后日期、潜点、最大/平均深度、底部时间、水温与完整深度曲线自动填好，没记到的留空不猜；每潜先看深度曲线（标安全停留、叠剩余气量、可缩放）再看结构化事实（水面间隔、能见度、水流、湿衣配重、气瓶起止压与气体配比、潜伴与潜店），SAC 耗气率带跨潜趋势看浮力进步、重复潜压力组/免减压限注明所用模型才显示；签名是一等公民——递手机当面签或发链接免账号浏览器签、签完锁定，纸质旧签名照片标注为历史证据而非数字验证；首页总潜数/水下小时/最深最长纪录/证书到期提醒，海洋生物目击挂在该潜并记首末次，导出带签名的 PDF 给课程或潜店及 CSV/JSON 全量，明示只是日志不是潜水电脑、不替代潜水计划，深水静谧风等宽数字大按钮。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：ScubaBook（教练链接签名签完锁定、耗气趋势、潜伴一键同记、数据 JSON 导出）与 Diver's Log（多级深度、气瓶起止压、压力组与重复潜残氮、历史签名标注、非潜水电脑声明）及 Submersion/SeaLog（深度温度曲线、SAC/RMV 趋势、证书到期、PDF 导出，2026-12-17 搜索核对要点后原创改写）；https://www.scubabook.app/en/ ；https://www.helmcoders.com/apps/divers-log/",
 "added_at": "2026-12-17T09:12:00+08:00"
}
```

### 蜂箱巡检：瓦螨阈值按季节判+戴手套能记 (`mobile-beehive-inspection`)

```json
{
 "id": "mobile-beehive-inspection",
 "title": "蜂箱巡检：瓦螨阈值按季节判+戴手套能记",
 "category": "移动端App",
 "styles": [
  "养蜂",
  "巡检",
  "瓦螨",
  "蜂王"
 ],
 "scenario": "开箱检查蜂群时戴着手套、信号不好，想一分钟记完并知道哪箱先处理时",
 "prompt": "Design a beekeeping hive-inspection app built for dirty gloves and spotty signal at the hive, fully offline with sync later. The hive list is an attention queue, not an inventory: hives needing action first, each saying why in plain words — mite count at or above the seasonal action level, no queen or eggs seen last visit, low honey stores, treatment past its planned end, mite re-test due, inspection overdue — with a colour health band (strong / fair / weak / critical) that never shows green when data is stale. An inspection is a four-step wizard with 54px+ targets: queen seen / eggs only / neither (with the hint that fresh eggs mean a queen was here within about 3 days), brood pattern and frames of bees/brood/honey/pollen, temperament and stores, then what you did (supers on/off, feeding, split, requeening) plus a note-for-next-time that resurfaces at the next inspection; voice notes and frame photos attach per step, and a two-question quick check exists for between-inspection visits. Varroa gets its own screen, not a checkbox: record method (alcohol wash / sugar roll / sticky board), mites counted and bees sampled, and the app computes mites per 100 bees against the action level for that season and hemisphere, labelled as general guidance, not veterinary advice; treatments log start, planned end, pre-harvest interval countdown and a before/after recount reminder so effectiveness is visible. Queen registry per hive: marking colour auto-suggested by birth year, age, lineage and replacement history, plus a queen clock after a split or queen loss estimating when to look for eggs. Harvests by hive with yearly totals, season PDF/CSV export. Warm wax-and-timber look, high-contrast outdoor mode.",
 "prompt_zh": "蜂箱巡检：为脏手套与弱信号而做、全离线后同步；蜂箱列表是待处理队列而非库存，需处理的排前并用人话说清原因（螨数达季节行动线/上次没见蜂王和卵/蜜储低/治疗超期/该复测螨/巡检逾期），健康色带数据过期绝不显绿；巡检四步向导大按钮：见王/只有卵/都没有（提示有新卵说明三天内有王）、子脾形态与蜂/子/蜜/粉框数、性情与储量、本次操作（加减继箱/饲喂/分蜂/换王）+下次提醒自动浮现，语音与巢框照片按步挂、另有两问快速检查；瓦螨单独一屏：记方法（酒精洗/糖粉滚/粘板）、螨数与采样蜂数，算每百蜂螨数并对照该季节与半球的行动线、标注为一般指导非兽医建议，治疗记起止/采蜜间隔倒计时/治后复测看疗效；蜂王档案按出生年自动建议标记色、年龄血统更换史，分蜂或失王后有蜂王时钟估何时查卵；按箱记采蜜与年总量、季节 PDF/CSV 导出，蜂蜡原木风+户外高对比模式。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Hivecard（待处理队列人话原因、季节行动线按半球、治疗后复测、年度 PDF）与 Lori's Bees（四步向导 54px 目标、见王/卵三态提示、瓦螨阈值与采蜜间隔倒计时、离线）及 HiveLog（螨率自动算、蜂王标记色按年、蜂王时钟、非兽医建议声明，2026-12-17 搜索核对要点后原创改写）；https://apps.apple.com/rs/app/hivecard-beekeeping-log/id6777542633 ；https://www.lorisbees.com/",
 "added_at": "2026-12-17T09:12:00+08:00"
}
```

### 3D打印农场：材料先行路由+料不够不开打 (`saas-print-farm-queue`)

```json
{
 "id": "saas-print-farm-queue",
 "title": "3D打印农场：材料先行路由+料不够不开打",
 "category": "SaaS后台",
 "styles": [
  "3D打印",
  "打印农场",
  "队列",
  "耗材"
 ],
 "scenario": "同时跑多台打印机接单生产，想让队列自己排、夜里不停机又不打废时",
 "prompt": "Design a 3D print farm console for a wall of mixed printers (Bambu, Klipper/Moonraker, PrusaLink) that keeps printing overnight without babysitting. Fleet wall: one card per printer with live camera thumbnail, current job and layer, progress with time left, nozzle/bed/chamber temperatures, and per-slot filament swatches showing exactly which material and colour is loaded where; an offline machine says 'offline' plainly and never invents a status, and one slow poll never flips a printer red. One central queue: jobs arrive from the slicer, each with material, grams, colours, priority and due time; routing is material-first, colour second — a file sliced for PETG can only land on PETG slots, wrong-material slots are shown disabled with the reason, colour may be substituted freely but material never by accident. Pre-flight guards before any start: filament grams checked against what is actually loaded so a job that would run dry never starts, plate must be confirmed empty (camera check or human tap) after the previous part is collected, and a 'close enough' final check can be rehearsed with zero risk. Failure handling: AI spaghetti / first-layer / detachment detection draws confidence boxes on the live feed, auto-pause is an explicit opt-in (off by default), and the alert carries a camera snapshot to push/email/chat; a stall watchdog alarms when a printer stops making progress instead of silently burning the night. Spool inventory with QR labels and grams deducted per print, low-stock alerts, success rate and cost per printer/material, service logbook with due reminders. Dark control-room theme, tabular numerals, status colours reserved for state only.",
 "prompt_zh": "3D 打印农场控制台：多品牌机群一面墙，每台卡片带实时摄像头缩略图、当前任务与层数、进度剩余时间、喷头/热床/腔体温度、每料位色块明示装的什么材料什么颜色，离线就明说离线不编状态、单次慢响应不误报红；中央队列从切片软件收任务（材料/克数/颜色/优先级/交期），路由材料先行颜色其次——PETG 文件只能落 PETG 料位、错材料料位禁用并写原因、颜色可换材料绝不误换；开打前守卫：克数对实际装料核对、会断料的任务不开打，上一件取走后须确认平台已空（摄像头或人工点），最终检查可零风险预演；AI 失败检测（炒面/首层/脱落）在直播画面画置信框、自动暂停须显式开启默认关、告警带摄像头截图推到手机/邮件/聊天，停滞看门狗在打印机无进展时报警而非静默烧一夜；料卷库存带二维码标签按打印扣克数、低库存提醒、按机器与材料的成功率与成本、保养日志到期提醒，深色控制室风等宽数字、状态色只表状态。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：PrintLan（材料先行颜色其次、料不够不开打、平台占用等待、停滞看门狗、离线不编状态）与 Watchtower（机群直播墙、AI 失败置信框、自动暂停、告警带截图）及 AutoFarm3D/ODIN（中央队列自动路由、料卷二维码库存扣重、成功率成本统计，2026-12-17 搜索核对要点后原创改写）；https://www.printlan.com/ ；https://www.watchtower3d.com/features",
 "added_at": "2026-12-17T09:12:00+08:00"
}
```

### 咖啡烘焙日志：一爆发展比+失重定烘焙度 (`mobile-coffee-roast-log`)

```json
{
 "id": "mobile-coffee-roast-log",
 "title": "咖啡烘焙日志：一爆发展比+失重定烘焙度",
 "category": "移动端App",
 "styles": [
  "咖啡",
  "烘焙",
  "烘焙曲线",
  "发展比"
 ],
 "scenario": "在家/小批量烘豆，想复现上次好喝的那一锅、而不是靠记忆猜时",
 "prompt": "Design a coffee roast log that sits beside the roaster and turns one roast into a repeatable profile. One big Charge button starts the clock; one-tap marks for turning point, dry end, first crack, second crack and drop, each with Undo for a mark tapped too early, because your ears and eyes are on the beans, not the screen. Every 30 seconds a gentle reminder prompts a bean-temperature reading (probe or typed), and each reading lands on the live profile curve with rate of rise drawn alongside so you can watch the climb ease off before crack; the development window from first crack to drop is shaded on the chart with its share of the roast printed right there. After drop, the five numbers that matter are computed and compared with your last roast of the same bean: charge weight, time to first crack, drop time, drop temperature, weight loss percentage — plus development time ratio (drop minus first crack, divided by drop) shown as a check, not a target, with the formula visible, and a rate-of-rise check after first crack flagging a crash or flick. Phase split (drying / Maillard / development) as proportions, green vs roasted weight, and a cupping note days later attached back to the batch so taste closes the loop; overlay two roast curves to see exactly where this batch diverged. Bean inventory deducts green weight per roast and warns when a favourite lot is nearly gone. Honest about method: paper-and-timer mode with no probe still logs marks and weights, and numbers are labelled measured vs typed. Warm roastery look, huge tabular timer readable across the room.",
 "prompt_zh": "咖啡烘焙日志：放在烘豆机旁把一锅变成可复现曲线；一个大 Charge 按钮起表，转折点/干燥结束/一爆/二爆/下豆全是一键标记且可撤销误点（眼睛耳朵在豆子上不在屏幕）；每 30 秒轻提醒记一次豆温（探针或手输），读数实时落到曲线上、升温率 RoR 同图绘制看临爆前爬升放缓，一爆到下豆的发展窗在图上 shading 并直接标占比；下豆后算清五个关键数并与同款豆上一锅对照：入豆量、一爆时间、下豆时间、下豆温度、失重率，发展比 DTR（下豆减一爆除以下豆）作为检查而非目标且公式可见，一爆后 RoR 检查提示 crash/flick；干燥/梅拉德/发展三阶段占比、生豆熟豆重量，几天后的杯测笔记挂回该批次让味道闭环，两条曲线可叠加看这锅在哪偏离；生豆库存按烘焙扣重、爱豆快没了提醒；无探针的纸笔模式也能只记标记与重量，数字标注实测还是手输，温暖烘焙坊风、隔屋可读的巨大等宽计时器。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Roastweft（一键标记可撤销、30 秒提醒记豆温、发展窗 shading 标占比、RoR crash/flick 检查、离线）与 CoffeeTec 烘焙软件横评（豆温/环境温/RoR 曲线、DTR 公式与 20-25% 参考）及烘焙日志指南（五关键数、失重定烘焙度、无探针纸笔模式，2026-12-17 搜索核对要点后原创改写）；https://www.shadowfetch.com/apps/roastweft ；https://toolipedia.app/coffee-roast-log-development-time",
 "added_at": "2026-12-17T09:12:00+08:00"
}
```

### 无人机飞行日志：起飞前清单+电池循环退役线 (`mobile-drone-flight-log`)

```json
{
 "id": "mobile-drone-flight-log",
 "title": "无人机飞行日志：起飞前清单+电池循环退役线",
 "category": "移动端App",
 "styles": [
  "无人机",
  "飞行日志",
  "空域",
  "电池健康"
 ],
 "scenario": "经常飞无人机拍片/作业，想合规留档又怕老电池半空失效时",
 "prompt": "Design a drone flight logbook for pilots who must prove what they flew, where, and whether it was legal. Readiness home as a traffic light: pilot certificate and registration expiry, insurance, each aircraft's service due, battery health and open incidents — anything expired or due is amber/red with the fix beside it, never a green tick over stale data. Planning a flight checks the boring things before you leave: airspace class at the pin, whether authorization (e.g. LAANC or EU subcategory limits) is needed and its approved window with buffer, temporary restrictions, weather and wind against your aircraft's limit, and a battery budget (mission time divided by usable fraction, plus contingency and one spare). Pre-flight checklist is guided and auditable: weather/airspace confirmed, launch site assessed, GPS lock, propellers inspected, battery percentage read from the app not the LEDs, return-to-home altitude set — critical items cannot be skipped silently, and the completed checklist is stored with the flight. Logging captures date, take-off time, duration, location, max height, aircraft with registration/serial/remote ID, batteries used, purpose and outcome, classified day/night/twilight from sun position; anomalies and incidents get their own appendix entry. Battery fleet view tracks charge cycles per pack with green/amber/red health and a retirement warning before the limit (e.g. warn from 80%), because a fatigued pack failing at altitude loses the aircraft. Export one paginated PDF audit packet (flight table, maintenance history, incident appendix, compliance summary) for an inspector, insurer or client, plus CSV. State plainly that checks are guidance, live airspace data may be absent, and the authorization, manual and national rules take precedence. Outdoor-readable, big targets, tabular numerals.",
 "prompt_zh": "无人机飞行日志：给要证明飞了什么、在哪飞、是否合规的飞手；首页就绪状态红绿灯（证书与注册到期、保险、每台机保养到期、电池健康、未结事故，过期或到期显黄红并附解决办法，数据过期绝不显绿）；规划飞行先查无聊但要命的事：落点空域类别、是否需要授权（如 LAANC 或欧盟子类别限高）及批准时间窗留缓冲、临时限制、天气风速对机型上限、电池预算（任务时长除以可用比例加冗余与一块备用）；起飞前清单引导且可审计：天气空域确认、起飞点评估、GPS 锁定、桨叶检查、电量读 App 不看 LED、返航高度设定，关键项不能静默跳过、完成清单随该次飞行存档；日志记日期、起飞时刻、时长、地点、最大高度、飞行器注册号/序列号/远程 ID、用哪几块电池、用途与结果，按太阳位置自动分昼/夜/晨昏，异常与事故单独附录；电池舰队按块追循环数绿黄红健康、达上限前（如 80%）预警退役，因为老电池高空失效就是丢机；一键导出分页 PDF 审计包（飞行表/保养史/事故附录/合规摘要）给检查员、保险或客户，另有 CSV；明示检查只是指导、可能无实时空域数据、授权与手册与本国法规优先，户外可读大按钮等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Hover（飞行全字段含空域类别与 LAANC、电池循环绿黄红退役预警、起飞前清单、飞行点危害档案）与 Skylog EU（就绪红绿灯、逐飞合规检查、电池 80% 预警、无实时空域数据声明）及 Drone Flight Logbook（可审计清单轨迹、昼夜晨昏分类、PDF 审计包，2026-12-17 搜索核对要点后原创改写）；https://apps.apple.com/ng/app/drone-flight-log-tracker-hover/id6770326588 ；https://slateazimuth.com/apps/drone-flight-logbook/",
 "added_at": "2026-12-17T09:12:00+08:00"
}
```

## 2026-12-18 · 公开渠道同类收集（订阅盒/法律案件/温室气候/报税清单）

### 订阅盒自选：先选档位再装盒+跳过不藏 (`ecom-subscription-box-builder`)

```json
{
 "id": "ecom-subscription-box-builder",
 "title": "订阅盒自选：先选档位再装盒+跳过不藏",
 "category": "电商零售",
 "styles": [
  "订阅盒",
  "自选装盒",
  "档位",
  "跳过取消"
 ],
 "scenario": "做订阅盒生意，想让用户自己装盒、选频率，又怕取消藏太深招投诉时",
 "prompt": "Design a subscription box builder that sells flexibility as loudly as the box itself. Step 1 pick a tier (e.g. 6 / 9 / 12 items) with per-item price falling as the box grows; step 2 build your box from a product grid where the same item can be added more than once with a quantity stepper, a sticky box tray fills slot by slot and the remaining count is always visible, and add-ons are labelled as one-time or every-box so nobody is surprised next cycle. Step 3 choose frequency (every month / 2 months / 3 months) and first ship date, with gift mode as a first-class toggle capturing recipient, message and number of deliveries. Price anchor on every step: per-box price, shipping, and 'skip, pause or cancel anytime' written beside the CTA, never buried in an FAQ — cancellation transparency is the churn lever. Account portal mirrors the builder: next box contents editable until the cut-off date with a countdown, skip one cycle in one tap, swap items, pause with a resume date, cancel in the same number of clicks as subscribing. Empty slots, sold-out swaps and a box below the minimum each get a plain-language state with the fix beside it. Warm retail look, real product photography carries the colour, tabular prices.",
 "prompt_zh": "订阅盒自选：先选档位（6/9/12 件、件均价随盒变大下降），再从商品网格自己装盒（同款可多件带数量步进、粘性托盘逐格填满、剩余格数常显，加购标注一次性还是每盒都有免得下周期惊讶），然后选频率（每月/2月/3月）与首发日期、送礼模式是一等开关（收礼人/留言/送几次）；每一步价格锚常显（每盒价/运费），「随时跳过暂停取消」写在 CTA 旁绝不藏 FAQ——取消透明是降流失的杠杆；账户门户镜像装盒器：下盒内容截止日前可改带倒计时、一键跳过一周期、换品、暂停设恢复日、取消步数与订阅一样多；空格/售罄换品/低于起订量各有大白话状态附解决办法，温暖零售风、真实商品图承载色彩、价格等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Subbly Prompt Library（自选装盒档位选择、同款多件数量步进、频率选项、送礼弹窗收收礼人信息）与 Mejba 订阅盒落地页提示词（价格锚、跳过随时、取消政策不许藏、计划对比高亮，2026-12-18 搜索核对要点后原创改写）；https://support.subbly.co/free-resources/builder-prompt-library ；https://www.mejba.me/prompts/subscription-box-landing-page-creator",
 "added_at": "2026-12-18T08:10:00+08:00"
}
```

### 法律案件看板：新动态浮顶+期限规则链 (`saas-legal-case-watchlist`)

```json
{
 "id": "saas-legal-case-watchlist",
 "title": "法律案件看板：新动态浮顶+期限规则链",
 "category": "SaaS后台",
 "styles": [
  "法律",
  "案件",
  "期限",
  "时间线"
 ],
 "scenario": "律所同时盯几十个案件，想一眼看出哪件有新文书、哪个期限在逼近时",
 "prompt": "Design a litigation case watchlist workspace where a team tracks every case on one board instead of checking dockets one by one. Board view: one card per case with case name, court, docket number, date filed and the newest docket entries; anything that arrived since the current user last opened that case is flagged NEW (store a per-user last-opened timestamp per case and compare), cases with new activity float to the top of their group, groups by matter or client are collapsible, and every card shows a visible last-checked timestamp so stale data never looks fresh. Opening a case gives a chronological timeline of every filing, order and motion with attachments and a one-line plain-language summary each. Deadline rail: entered events (complaint filed, summons issued, service) are solid nodes, derived deadlines are dashed nodes each labelled with the typed rule that produced it (e.g. '+21 calendar days to respond'), changing the service date recomputes the whole chain, and a human confirms each computed date before it counts — rules are data, never model guesses, and the page states plainly these are examples not legal advice. Share any filing to a chat channel with a short summary. Respect source rate limits: render from stored data, fetch lazily on open, never fan out one request per case on load. Warm paper ground, serif for matter names, monospace tabular dates, urgency encoded by colour plus label, never colour alone.",
 "prompt_zh": "法律案件看板：团队在一个看板盯所有案件不用逐个查卷宗；每案一卡（案名/法院/案号/立案日/最新文书），自当前用户上次打开后新到的标 NEW（按用户存每案 last-opened 时间戳比对）、有新动态的浮到组顶、按事项或客户分组可折叠、每卡明示 last-checked 时间戳免得旧数据装新鲜；打开案件是每份诉状/裁定/动议的时间线带附件与一行大白话摘要；期限轨：已录事件（起诉/传票/送达）实心节点、推导期限虚线节点且标注产生它的规则原文（如 +21 天答辩），改送达日整链重算、每个算出的日期须人工确认才生效——规则是数据不是模型猜的，页面明示示例非法律意见；任一文书可分享到聊天频道带摘要；守数据源限流：从存量数据渲染、打开才懒加载、绝不加载时每案一请求；暖纸底、事项名衬线、日期等宽数字、紧急度颜色加文字双编码不只靠颜色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：General Input 案件看板提示词（每案一卡、新动态按 last-opened 标记浮顶、分组折叠、last-checked 时间戳、懒加载守限流）与 shadcn Legal Case Timeline（实心事件节点+虚线期限节点标规则、改送达日整链重算、示例非法律意见声明，2026-12-18 搜索核对要点后原创改写）；https://www.generalinput.com/prompts/case-watchlist-board-for-tracking-court-dockets-in-one-place ；https://www.shadcn.io/blocks/ark/timeline-legal-case",
 "added_at": "2026-12-18T08:10:00+08:00"
}
```

### 温室气候分区：先看区再找设备+VPD/DLI (`saas-greenhouse-climate-zones`)

```json
{
 "id": "saas-greenhouse-climate-zones",
 "title": "温室气候分区：先看区再找设备+VPD/DLI",
 "category": "SaaS后台",
 "styles": [
  "温室",
  "气候",
  "分区",
  "传感器"
 ],
 "scenario": "管多棚温室，想气候水肥通风一屏看清、异常时先定位到区再找到设备时",
 "prompt": "Design a smart greenhouse operations console that brings climate, fertigation and equipment into one view, zone-first. Overview separates each greenhouse, the central utility room and the outdoor weather station; select a zone first, then locate equipment by position or name, because growers find a point by where it stands, not by which subsystem owns it. Per-zone screen: air temperature, humidity, light (PAR), CO2 and leaf/soil conditions with current sensor and equipment status together, setpoints beside readings, and derived values growers actually steer by — vapour pressure deficit (VPD) and daily light integral (DLI) — computed and labelled as calculated, with sensor averaging over time where several probes cover one zone. Fertigation view: irrigation flow, nutrient solution EC/pH and temperature, valve groups, recipes and schedules per zone. Ventilation, shading, heating and screens show commanded state versus actual feedback side by side; a command is only 'done' when equipment confirms, and every reading carries its source and timestamp before it enters the management view. Alerts are per-sensor with a visual hierarchy: the interface stays quiet in normal operation and only demands attention on deviation, incident handling links equipment location, reading source, action confirmation and responsible person in one traceable chain. Background or header reflects day/night/rain so a glance says what the sky is doing. Calm agricultural palette, huge tabular numerals readable across the shed, phone view for walking the rows and desktop for the whole site.",
 "prompt_zh": "温室气候分区控制台：气候/水肥/设备一屏、分区优先；总览分开每个棚、中央设备间与室外气象站，先选区再按位置或名称找设备（种植者按站位找点不按子系统）；每区屏：气温/湿度/光照 PAR/CO2/叶面土壤状况与传感器及设备状态同屏、设定值贴着读数，种植者真正用来调控的推导量 VPD（饱和水汽压差）与 DLI（日光积分）算好并标注为计算值、多探头覆盖一区时做时间平均；水肥视图：灌溉流量、营养液 EC/pH 与温度、阀组、每区配方与排程；通风/遮阳/加温/幕布把指令状态与实际反馈并排、设备确认了才算完成，每个读数带来源与时间戳才进管理视图；告警按传感器分级、正常时界面安静只在偏离时要注意力，事故处理把设备位置/读数来源/动作确认/责任人串成可追溯链；背景或页眉反映昼夜雨晴一眼知天，沉稳农业配色、隔棚可读的巨大等宽数字、手机巡行桌面看全场。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：HAIOTS 智慧温室方案（双棚+设备间+气象站、先选区再找设备、读数带来源时间戳、事故责任链）与 Wadsworth Seed 气候控制（分区屏传感器与设备状态同屏、VPD/DLI 计算、多传感器平均、昼夜雨雪背景、逐传感器告警，2026-12-18 搜索核对要点后原创改写）；https://www.haiots.com/en/smart-greenhouse-integrated-solution-en.html ；https://wadsworthcontrols.com/controls/seed/",
 "added_at": "2026-12-18T08:10:00+08:00"
}
```

### 报税材料清单：按身份生成+缺件可先交 (`fin-tax-document-checklist`)

```json
{
 "id": "fin-tax-document-checklist",
 "title": "报税材料清单：按身份生成+缺件可先交",
 "category": "金融",
 "styles": [
  "报税",
  "材料清单",
  "进度",
  "表单"
 ],
 "scenario": "报税季收材料，想按申报身份生成清单、缺哪件一目了然又不堵死提交时",
 "prompt": "Design a tax-return document checklist that adapts to how the person files. First step: filing situation as choice cards (employee / self-employed / retired, plus toggles for rental property, shares and crypto, employees, dependants) — each document in the catalogue lists which situations need it, so the checklist below is generated, not generic: pay summary for employees, client payment summaries and expense receipts for the self-employed, pension statement for the retired, and bank interest, last year's return and photo ID for everyone. Each row: checkbox, document name, a Needed/Optional tag, and one plain line on where to find it; a progress bar and count track only the needed documents (ticking an optional one is kept but does not move the bar). A switch 'the rest will follow by email' lets the form submit with documents missing instead of dead-ending the client; without it, submitting validates every field, each problem shows under its field, and focus moves to the first problem. Output three ways from the same list: a ready-to-send email, a printable checklist, and a CSV for practice software, with the firm's own extra items addable. Safety rules printed on the page: sample data only while testing, never paste tax file numbers or account numbers into the tool, and a plain note that the list is an organiser, not tax advice. One calm column, choice cards stack on phone, count and bar stay above the list.",
 "prompt_zh": "报税材料清单：按申报方式自适应；第一步身份选择卡（雇员/自雇/退休，另加出租房/股票加密/雇人/抚养人开关），目录里每份材料标注哪些身份需要它，清单是生成出来的不是通用模板：雇员要工资汇总、自雇要客户付款汇总与费用收据、退休要养老金对账单，所有人都要银行利息/去年税表/带照片证件；每行复选框+材料名+必需/可选标签+一行大白话说明去哪找；进度条与计数只算必需件（勾了可选件保留但不推进度）；「其余随后邮件补」开关让缺件也能先交不堵死客户，没开时提交逐项校验、问题显示在字段下方、焦点跳到第一个问题；同一份清单三种输出：可直接发的邮件、可打印清单、给事务所软件的 CSV，事务所自有条目可加；安全规则印在页面上：测试只用示例数据、绝不粘贴税号或账号、明示清单只是整理工具非税务意见；一列沉稳布局、选择卡手机上堆叠、计数与进度条常在清单上方。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：thefirm.media 客户材料清单生成器（按客户类型与适用项生成分组清单、邮件/打印/CSV 三输出、只用示例数据安全规则）与 shadcn Document Checklist（身份三选卡、材料按身份标注必需、进度只算必需件、缺件邮件补开关、逐字段校验焦点跳转，2026-12-18 搜索核对要点后原创改写）；https://www.thefirm.media/learn/build/document-request-list ；https://www.shadcn.io/blocks/vue/contact-tax",
 "added_at": "2026-12-18T08:10:00+08:00"
}
```

## 2026-12-18 · 公开渠道同类收集第二轮（酸面团酵头/还债计划/定制蛋糕/RTL镜像/码头泊位）

### 酸面团酵头：喂养比例算峰值+倒排烘焙 (`mobile-sourdough-starter-tracker`)

```json
{
 "id": "mobile-sourdough-starter-tracker",
 "title": "酸面团酵头：喂养比例算峰值+倒排烘焙",
 "category": "移动端App",
 "styles": [
  "酸面团",
  "发酵",
  "喂养日志",
  "倒排计划"
 ],
 "scenario": "养酸面团酵头，总猜不准它几点涨到峰值、几点该开始和面时",
 "prompt": "Design a sourdough starter tracker for home bakers who keep missing the peak. Each named starter (people name them) has a state — active on the counter, fridge, or dormant — its flour blend (e.g. 80/20 bread flour and whole wheat) and its own feeding history. Logging a feed takes seconds: ratio presets 1:1:1 / 1:2:2 / 1:5:5 or custom, flour and water grams, kitchen temperature; as you set the amounts the sheet shows the ratio and the predicted peak time, because a 1:5:5 feed is not timed like a 1:1:1 and warmth speeds fermentation. A rise timer with a lock-screen live activity tracks the climb; one tap on 'it has peaked' saves the actual rise duration to that feeding, and every later prediction is tuned to this starter's own history, with the arithmetic shown, never a generic timetable. Photo-track the rise against a marked jar line and draw the climb as a clean curve with the peak marked. Bake planner works backwards: tell it when warm bread should be on the table and when you sleep or work, and it back-schedules feed, mix, bulk ferment, shaping, proof and bake, shifting the two levers that actually move a timetable — feed ratio and cold retard — until every hands-on step lands while you are awake; reminders say what to do, not just which step it is. Baker's math in percentages (hydration, levain, salt), desired dough temperature giving the water temperature before you mix, and an aliquot-jar bulk target that asks for less rise when the dough is warm, not more. Warm flour-and-crust palette, huge tabular timers readable with floury hands, works offline.",
 "prompt_zh": "酸面团酵头追踪：每罐有名字的酵头有状态（台面活跃/冰箱/休眠）、面粉配比（如 80/20 高筋+全麦）与自己的喂养史；记一次喂养只要几秒：比例预设 1:1:1/1:2:2/1:5:5 或自定义、面粉与水克数、厨房温度，调量时即显示比例与预测峰值时刻（1:5:5 不能按 1:1:1 计时、温度高发酵快）；涨幅计时带锁屏实时活动，一键「已到峰值」把实际涨幅时长存进该次喂养、之后每次预测都按这罐酵头自己的历史校准并展示算法，绝不用通用时间表；照片对着罐身刻度线追涨、曲线标出峰值；烘焙计划倒排：告诉它几点要吃上热面包、你几点睡几点上班，它倒推喂养/和面/一发/整形/二发/烘烤，挪动真正能改时间表的两个杠杆（喂养比例与冷藏发酵）让每步动手环节都落在你醒着的时候，提醒写清要做什么不只是第几步；烘焙百分比（水合/酵头/盐）、目标面温反推水温、取样罐一发目标温度高时要求涨得更少不是更多；暖面粉焦皮配色、沾面粉的手也能读的巨大等宽计时、离线可用。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Autolyse（按喂养比例与厨房温度预测峰值、点「已峰值」后按自家酵头校准、面粉配比、多罐命名）与 Doughwell（倒排烘焙、温度感知、照片追涨标峰值、烘焙百分比与目标面温）及 Sourdough Companion（按睡眠/工作时间倒排、挪喂养比例与冷藏两杠杆、取样罐温度感知一发目标，2026-12-18 搜索核对要点后原创改写）；https://apps.apple.com/in/app/autolyse-sourdough-tracker/id6762701501 ；https://apps.apple.com/au/app/doughwell-sourdough-starter/id6779931291",
 "added_at": "2026-12-18T09:12:00+08:00"
}
```

### 还债计划：雪崩雪球同预算对比+额外还款杠杆 (`fin-debt-payoff-avalanche-snowball`)

```json
{
 "id": "fin-debt-payoff-avalanche-snowball",
 "title": "还债计划：雪崩雪球同预算对比+额外还款杠杆",
 "category": "金融",
 "styles": [
  "还债",
  "雪崩雪球",
  "额外还款",
  "时间线"
 ],
 "scenario": "同时背几笔卡债和贷款，想知道每月多还一点到底能提前多久、省多少利息时",
 "prompt": "Design a debt payoff planner that answers one question: in which month are you debt-free, and what does getting there cost in interest. Enter each debt once — name, balance, APR, minimum payment and due day — then compare avalanche (highest APR first, least total interest), snowball (smallest balance first, first debt gone sooner) and a custom order side by side on the same monthly budget, same minimums, same extra payment, so only the order differs; each row shows debt-free date, total interest, when the first debt clears, and months and interest saved against paying minimums only. One extra-payment lever is the hero control: move it and the debt-free date, months saved and interest saved update live; a one-time payment (bonus, tax refund) applies in the month you choose, and a target-month mode reverses the question to show the extra monthly amount that date requires. Freed minimums from a cleared debt cascade into the next target automatically — show that cascade, it is the engine of both strategies. Month-by-month schedule with one column per debt from now to the last clearance, every payment split into interest charged that month (balance x APR/12, rounded to the cent like a statement) and principal, with the method written out on screen. Log real payments against the plan and let balances follow what actually happened, not the forecast; milestones date each debt cleared and the halfway point, and a one-page printable plan carries order, amounts and dates. State plainly it is a calculator and record book, not financial advice, and that data stays on the device. Calm, non-judgemental tone, tabular numerals everywhere, no red-shaming.",
 "prompt_zh": "还债计划：只回答一个问题——哪个月无债、为此付多少利息；每笔债录一次（名称/余额/APR/最低还款/到期日），雪崩（先还最高 APR、总利息最少）、雪球（先还最小余额、第一笔清得早）与自定义顺序在同一月预算、同最低还款、同额外还款下并排对比，只差顺序，每行显示无债日期/总利息/第一笔清偿时点/相对只还最低省的月数与利息；额外还款杠杆是主控件，一动无债日期与省下月数利息实时更新，一次性还款（奖金退税）落进指定月份，目标月份模式反过来算那个日期需要每月多还多少；一笔清掉后释放的最低还款自动滚入下一目标并把这股滚动画出来（两种策略的引擎）；逐月表每笔债一列从现在到最后一笔清偿，每笔付款拆成当月利息（余额×APR/12、按账单四舍五入到分）与本金，算法写在页面上；真实还款记进计划、余额跟实际走不跟预测走，里程碑标注每笔清偿与过半时点，一页可打印计划带顺序金额日期；明示这是计算器与账本非财务建议、数据留本机，语气沉稳不评判、等宽数字、不红字羞辱。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：Debtchip 还债计划（雪崩/雪球/自定义同预算三行对比、一次性还款落指定月、目标月反推每月多还、整数分舍入）与 ColadoSystems Debt Payoff Planner（额外还款杠杆、逐月表每债一列、付款拆利息本金、算法写在屏上、一页打印计划、非财务建议声明，2026-12-18 搜索核对要点后原创改写）；https://debtchip.com/total-debt-payoff-planner/ ；https://coladosystems.com/systems/debt-payoff-planner-pro",
 "added_at": "2026-12-18T09:12:00+08:00"
}
```

### 定制蛋糕：先问人数再定尺寸+边选边算价 (`ecom-custom-cake-builder`)

```json
{
 "id": "ecom-custom-cake-builder",
 "title": "定制蛋糕：先问人数再定尺寸+边选边算价",
 "category": "电商零售",
 "styles": [
  "定制蛋糕",
  "配置器",
  "按份计价",
  "过敏原"
 ],
 "scenario": "烘焙店接定制蛋糕，想让客户自己选完就出价、不用二十条消息来回问时",
 "prompt": "Design a custom cake builder that turns twenty messages into one priced order. Ask servings first, not size — customers know how many people are coming, not what an 8-inch round feeds — and translate servings into size and tiers on the shop's side, stating whether portions are finger portions for parties or dessert portions for weddings. Steps: occasion, servings, cake type (round tiered / sheet / cupcakes) with tier count or sheet size shown only when relevant, sponge, filling and frosting as photo cards, finish and main colour, the exact inscription, design notes and an inspiration photo, dietary needs. Price updates on every click from one state object: servings x base price per serving, plus per-serving premiums (fondant, premium flavour) and flat design add-ons and delivery as separate lines, itemised in a sticky summary beside a live sketch of the cake whose tiers, filling bands, frosting colour and inscription redraw as options change — never a second, divergent price or preview state. Allergens from every chosen product and option are aggregated and shown before purchase, at checkout and on the order ticket; an allergy that conflicts with a chosen recipe is flagged at the step where it is chosen, not at the end. Pickup date enforces the shop's lead time and real capacity — only slots the workshop can actually make are selectable — then deposit, balance and the deadline for changes are stated before payment. If the shop cannot take payment online, the final action prepares a copyable order request instead of pretending to submit. Warm patisserie look, real cake photography carries the colour, tabular prices.",
 "prompt_zh": "定制蛋糕配置器：把二十条消息变成一张带价订单；先问人数不问尺寸（客户知道来几个人、不知道 8 寸喂几人），人数在店家侧翻译成尺寸与层数，并注明是派对小份还是婚礼甜点份；步骤：场合/人数/蛋糕类型（圆层/方形/纸杯，层数或方尺寸只在相关时出现）/蛋糕胚/夹馅/抹面用照片卡选/表面与主色/准确题字/设计备注与参考图/饮食需求；价格每次点击由同一状态对象重算：人数×每份基础价，加每份溢价（翻糖/高级口味）与固定设计加项、配送分行列示，粘性摘要旁是实时蛋糕草图，层数/夹馅带/抹面色/题字随选项重绘，绝不维护第二份会分叉的价格或预览状态；所选每件商品与选项的过敏原汇总后在购买前、结账与订单票上都显示，与所选配方冲突的过敏在选的那一步就标出不等到最后；取货日期强制店家提前期与真实产能、只可选工坊真能做的时段，付款前明示定金/尾款/改单截止；不能在线收款时最后动作是生成可复制的订单请求而不是假装已提交；温暖法式甜点风、真实蛋糕图承载色彩、价格等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：SugarOrder（边选边算价、尺寸与表面决定价格、过敏原购买前/结账/订单票三处显示、只给真能做的时段、定金）与 Winkquote 蛋糕订单表（先问人数不问尺寸、每份计价公式、翻糖与高级口味每份溢价、设计与配送分行）及 Vibefather 定制蛋糕模板（单状态对象推导份数/SVG 草图/明细/总价、不能收款时生成可复制请求，2026-12-18 搜索核对要点后原创改写）；https://sugarorder.com/ ；https://winkquote.com/blog/cake-order-form",
 "added_at": "2026-12-18T09:12:00+08:00"
}
```

### RTL 镜像审查：镜像流向不镜像数字时钟媒体 (`detail-rtl-mirroring-audit`)

```json
{
 "id": "detail-rtl-mirroring-audit",
 "title": "RTL 镜像审查：镜像流向不镜像数字时钟媒体",
 "category": "细节优化",
 "styles": [
  "RTL",
  "国际化",
  "镜像",
  "图标方向"
 ],
 "scenario": "把界面做阿拉伯语/希伯来语版，想一次查清什么该翻什么绝不能翻时",
 "prompt": "Audit and fix this interface for right-to-left languages (Arabic, Hebrew) using one rule: mirror the reading flow, not every element. Mirror what encodes reading order: page and column flow starts at the top right, navigation order reverses so the first item sits on the right, sidebar moves, form labels, placeholders and validation align to the right, leading and trailing icons inside text fields swap sides, badges move to the top left of their icon, table column order flips so the most important column stays first at the right edge, and sequences in illustrations (onboarding steps, before/after) reverse position. Mirror icons that mean forwards or backwards — back/next arrows, send, reply, undo, list indent, trend lines — using a mirrored copy of the same icon, never a new metaphor. Do not mirror what encodes physical reality or identity: digits inside a number, phone and card numbers, dates, prices and code stay left-to-right sequences even inside RTL text, with the sign in front; clocks and circular refresh or progress indicators still turn clockwise; media playback controls and their progress bar stay left-to-right because they describe the tape, not reading; logos, Latin brand names, photos and checkmarks, spinners, cameras and other non-directional icons stay as drawn; charts with a time axis keep time running left-to-right or the meaning inverts. Judge the in-between icons one by one instead of a global flip: speech-bubble tails, pencils, shopping carts and text-bearing icons carry direction, magnifiers and download arrows do not. Set the numbering system deliberately per market (Arabic-Indic digits in some markets, European digits in others) rather than accepting a default, use logical CSS properties (margin-inline-start, inset-inline-end) instead of left/right so one stylesheet serves both directions, and test with real Arabic strings at full length, not placeholder text, checking truncation, mixed-direction lines with embedded numbers, and that the primary action lands where the reading flow ends. Deliver a before/after pair of the same screen plus a short list of every element you flipped and every one you deliberately left.",
 "prompt_zh": "RTL 镜像审查：一条规则——镜像阅读流向，不镜像每个元素；镜像编码阅读顺序的：页面与列从右上开始、导航反序使首项在右、侧边栏换边、表单标签/占位/校验右对齐、输入框内首尾图标换边、角标移到图标左上、表格列序翻转使最重要列仍在右缘第一、插图里的序列（引导步骤/前后对比）反位；表示前进后退的图标镜像（返回/下一步箭头、发送、回复、撤销、列表缩进、趋势线）且用同一图标的镜像版不换隐喻；不镜像编码物理现实或身份的：数字内部、电话卡号、日期价格代码在 RTL 文本里仍是左到右序列且符号在前，时钟与圆形刷新/进度仍顺时针，媒体播放控件与进度条保持左到右（它描述磁带不描述阅读），Logo/拉丁品牌名/照片/对勾/转圈/相机等无方向图标原样，时间轴图表时间仍左到右否则含义反转；中间地带图标逐个判断不全局翻：气泡尾巴/铅笔/购物车/带文字图标有方向，放大镜/下载箭头没有；数字系统按市场刻意选（有的市场用阿拉伯-印度数字、有的用欧洲数字）不吃默认值，用逻辑 CSS 属性（margin-inline-start/inset-inline-end）代替 left/right 使一份样式表服务双向，用足长真实阿拉伯语字符串测试截断、嵌数字的混合方向行、主操作落在阅读流终点；交付同屏前后对比加一份清单：翻了什么、刻意没翻什么。",
 "tools": [
  "Cursor",
  "v0",
  "Lovable"
 ],
 "source": "同类收集，非原作摘录：Material Design 双向性指南（镜像时导航反序/方向图标镜像/输入框图标换边，数字/时钟/图表/无方向图标不镜像、圆形时间不镜像、媒体进度不镜像）与 RTL 设计最佳实践综述（镜像流向不镜像每元素、数字系统按市场选、角标移左上、逻辑属性，2026-12-18 搜索核对要点后原创改写）；https://m2.material.io/design/usability/bidirectionality.html ；https://blog.thatinygiants.com/en/rtl-design-best-practices/",
 "added_at": "2026-12-18T09:12:00+08:00"
}
```

### 游艇码头泊位图：长宽吃水校验+候补匹配 (`saas-marina-berth-map`)

```json
{
 "id": "saas-marina-berth-map",
 "title": "游艇码头泊位图：长宽吃水校验+候补匹配",
 "category": "SaaS后台",
 "styles": [
  "码头",
  "泊位图",
  "适配校验",
  "候补名单"
 ],
 "scenario": "管游艇码头，想一眼看清哪个泊位空着、哪条船真停得进去、候补轮到谁时",
 "prompt": "Design a marina berth management console built around a scale map, not a table. The map draws pontoons and berths on the real site plan; every berth tile is coloured by status (free / reserved / occupied / out of service) with occupancy, free berths, today's arrivals and departures and the waiting-list count above it, and each number opens its matching list. Every berth carries its limits — max length, beam and draft, shore-power amps, water — and every boat its length, beam, draft, registration and insurance expiry; assigning a boat runs a fit check with clearance built in and the spare room shown, the snuggest fit first, and a booking is refused, with the reason named, when the boat is too big for the berth or the berth is already taken for those dates, so double occupancy is impossible rather than warned about. Contracts are annual, seasonal, monthly or per-night for visitors, priced per metre of boat length with the tariff preview shown before confirming; a berth absence frees the slot for others. Waiting list is a queue by priority and date: when a berth frees, offer the smallest free berth that fits to the next boat that fits it, not simply the head of the queue, and accepting the offer creates a draft contract. Gantt-style occupancy planner for berths and boatyard, drag-and-drop boat swaps on the map with the fit re-checked on drop, tablet pontoon view for arrivals, departures and meter readings that works offline on the dock. State the honest limit on screen: fit checks use the measurements entered and a standard clearance — confirm water depth, fairway swing and harbour rules on the dock before promising a berth. Nautical chart palette, tabular dimensions, status always colour plus label.",
 "prompt_zh": "游艇码头泊位控制台：以比例地图为核心不是表格；地图按真实平面图画浮桥与泊位，每格按状态着色（空闲/已预订/占用/停用），上方是占用率/空位/今日到离/候补人数且每个数字点开对应列表；每个泊位带上限（最大长/宽/吃水、岸电安培、水），每条船带长/宽/吃水/注册/保险到期，分配时跑适配校验（内置间隙、显示剩余空间、最紧凑适配排前），船太大或该日期泊位已被占时拒绝并说清原因——双重占用是不可能而不是警告；合同分年/季/月/访客按夜，按船长每米计价且确认前显示价目预览，泊位主人离港期间释放给他人；候补名单按优先级与日期排队，泊位空出时把能停下的最小空位 offer 给下一条停得下的船而不是简单队首，接受即生成合同草稿；甘特式占用计划覆盖泊位与船厂，地图上拖拽换船且落下时重查适配，平板浮桥视图处理到离与抄表且码头上离线可用；屏上明示诚实边界：适配校验用录入尺寸加标准间隙，承诺泊位前须在码头确认水深/航道回转/港规；海图配色、尺寸等宽数字、状态永远颜色加文字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "source": "同类收集，非原作摘录：ProMarina（比例泊位图拖拽换船、长宽吃水校验、甘特占用计划、离港释放泊位、平板离线抄表）与 Odoo Marina Management（泊位图状态色与顶部计数、按米计价、太大或已被占则拒绝、候补 offer 最小适配空位）及 SlipLedger（内置间隙的适配校验显示剩余空间最紧凑排前、诚实边界声明，2026-12-18 搜索核对要点后原创改写）；https://promarina.eu/en/ ；https://apps.odoocdn.com/apps/modules/19.0/mdv_marina_management",
 "added_at": "2026-12-18T09:12:00+08:00"
}
```

#### 合唱团排练：按声部练唱+到场覆盖 (`saas-choir-rehearsal-parts`)

```json
{
 "id": "saas-choir-rehearsal-parts",
 "title": "合唱团排练：按声部练唱+到场覆盖",
 "category": "SaaS后台",
 "styles": [
  "合唱",
  "声部",
  "排练管理"
 ],
 "scenario": "给合唱团做排练工具，团员在家练自己声部、指挥要看各声部到场情况时",
 "prompt": "Design a choir rehearsal app built around voice parts, not generic events. Each singer sets their part once (soprano/alto/tenor/bass, and upper/lower line when a part splits) and every song opens on their line. Practice player per song: a mixer balancing My Part, Others, Backing and Click with presets (All Parts, Emphasised, Solo, Muted, No Voices), slow down to half speed or speed up without changing key, transpose within a few semitones, section markers you can tap to loop the bars that trip you up, synced lyrics and the score with personal annotations that stay yours and work offline. The conductor uploads a score or PDF plus one track per voice once, builds the setlist attached to each rehearsal date, and sees replies counted per voice part before the evening — not a headcount, because twelve sopranos and no basses is a different rehearsal. Attendance records itself from accept/decline replies (with an optional reason) and QR check-in at the door; announcements go to the whole choir or one section. Show each singer a modest weekly practice goal per piece and the choir's shared progress, never a public ranking of who practised least. Warm rehearsal-room palette, large play controls usable on a music stand.",
 "prompt_zh": "合唱排练：团员定一次声部（含分部上下线）每首歌自动落到自己那行，练唱混音器（我的声部/其他/伴奏/节拍+预设）、变速不变调、段落循环、歌词乐谱同步离线；指挥上传一次乐谱与分声部音轨、曲目单挂到排练日期，到场按声部计数而非总人数，回复与扫码自动记考勤。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-19T08:10:00+08:00",
 "source": "同类收集，非原作摘录：cori 合唱应用（分声部练唱混音、按声部回复计数、乐谱标注、考勤）与 Chorustr 功能页（记住声部与分部、混音预设、变速变调、段落循环、扫码签到，2026-12-19 搜索核对要点后原创改写）；https://cori.music/en/choir-management-software ；https://www.chorustr.com/features"
}
```

#### 农夫市集预订：按摊主下单+市集日自提 (`ecom-farmers-market-preorder`)

```json
{
 "id": "ecom-farmers-market-preorder",
 "title": "农夫市集预订：按摊主下单+市集日自提",
 "category": "电商零售",
 "styles": [
  "农夫市集",
  "预订",
  "自提"
 ],
 "scenario": "给农夫市集做预订，顾客怕好东西卖光、摊主怕备多浪费时",
 "prompt": "Design a farmers market pre-order app where the market day is the unit, not the product catalogue. Shoppers pick a market and date first, see which vendors are actually attending that week, and pre-order from several stalls into one basket that stays grouped by vendor — each group with its own pickup point (stall number), order cutoff and fulfilment state, because one stall packing late must not hold the whole basket hostage. Limited items show real remaining quantity and reserve on payment, never oversell; sold-out favourites offer a notify-me for next market day. Pickup choices are market stall, farm gate, or a food-hub handoff, each with its window; by-weight goods take a deposit at order and settle the exact weight at collection, with the estimate shown as a range. Vendor side: one dashboard per market day with a harvest/prep list totalled across orders, a pickup list by customer with packed/collected states, inventory quantities they can cut when the crop comes in short (affected orders flagged for a message, not silently shorted), and a revenue snapshot. Walk-up sales at the booth use a QR the customer pays on their own phone. Earthy market palette, big type readable in sunlight, works when the field signal does not.",
 "prompt_zh": "农夫市集预订以市集日为单位：先选市集日期、只看本周出摊摊主，多摊一篮但按摊主分组（各自提点/截单/状态互不拖累），限量真实余量付款锁定、按斤卖先付定金自提称重结算；摊主端有备货汇总单、按顾客自提清单、库存下调时受影响订单标记待沟通，摊位散客扫码自付。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-19T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Farmooly（市集自提预订、本周出摊摊主、摊位扫码付）与 Homegrown（按斤定金称重结算、备货汇总、食物枢纽交接）及 EarlyBird Order（预订防卖光、摊主自提清单，2026-12-19 搜索核对要点后原创改写）；https://farmooly.com/ ；https://homegrown.food/sell ；https://earlybirdorder.com/"
}
```

#### 汽修检测报价：照片逐项批准+拒绝项跟进 (`saas-auto-repair-inspection-approval`)

```json
{
 "id": "saas-auto-repair-inspection-approval",
 "title": "汽修检测报价：照片逐项批准+拒绝项跟进",
 "category": "SaaS后台",
 "styles": [
  "汽修",
  "数字检测",
  "报价批准"
 ],
 "scenario": "给独立汽修厂做工单，检测发现要变成客户逐项批准的报价时",
 "prompt": "Design auto repair shop software around one flow: check in, inspect, approve, repair, pay. Check-in scans VIN or plate and loads the customer, vehicle and past visits. The technician inspects on a phone at the bay: each item rated green/yellow/red with a label as well as colour, measurements recorded on the item itself (tread depth, pad thickness, battery result — a tapped measurement can rate the item), photos or video attached to the finding. One tap turns a yellow/red finding into a priced job on the estimate; nothing is retyped. The customer gets one text link, no app or password: safety items first, each job with its photo, price and Approve / Not now, nothing pre-ticked, and the approve button shows the exact total including tax and fees for the lines they ticked. A sent estimate is frozen — changes make a new version, the old one kept; going over the approved amount needs a new yes. Approvals by link, counter signature or phone are all recorded with who, how and when. Declined lines land on a follow-up list with the price offered, ready to text before the next visit; the shop board lanes run Estimate, Approved, In Progress, Completed, Invoiced & Paid, and technicians see vehicle and jobs, never prices or customer details. Grease-proof big tap targets, tabular money.",
 "prompt_zh": "汽修工单一条流：扫 VIN/车牌进厂，技师在工位手机检测（红黄绿带文字标签、胎纹/刹车片厚度记在项目上、照片挂发现项），一键变报价行不重录；客户一条短信链接逐项批准（安全项在前、不预勾、按钮显示含税确切总额），已发报价冻结改版留旧版、超批准额须重新确认，拒绝项进跟进清单，技师看不到价格与客户信息。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-19T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Mech Correct（逐项短信批准、测量自评级、拒绝项跟进、工单看板）与 SecureBays（已发报价冻结版本、不预勾、含税总额、三种批准方式留痕，2026-12-19 搜索核对要点后原创改写）；https://www.mechcorrect.com/ ；https://www.securebays.com/features"
}
```

#### 冲浪预报：涌浪分解+最佳时段+下水日志 (`mobile-surf-session-forecast`)

```json
{
 "id": "mobile-surf-session-forecast",
 "title": "冲浪预报：涌浪分解+最佳时段+下水日志",
 "category": "移动端App",
 "styles": [
  "冲浪",
  "预报",
  "日志"
 ],
 "scenario": "给冲浪者做预报 App，要判断哪个浪点几点下水、并复盘每次下水时",
 "prompt": "Design a surf forecast app that answers where and when, not just how big. Home ranks nearby spots for today, tomorrow and the day after, each with its best contiguous window (daylight, at least two hours) and the reason in one line. The day view is hourly bars from dawn to dusk coloured by how the swell reaches that beach, with the best hours boxed; wind shown as offshore/cross-shore/onshore with direction, because the same swell is clean or ruined by wind. Never show a single wave height alone: decompose primary, secondary and windsea swell with height, period and direction, and say plainly when messy windsea is hiding inside a good-looking number. Tide curve with high/low times and a now marker, water temperature and the wetsuit it implies, daylight and UV. After the session, logging takes a few taps — spot, in/out time, board, 1-5 rating, note — and the app freezes a snapshot of the conditions actually surfed (height, period, wind, tide, water temp averaged over the window) so the logbook can later show which size, period, wind and tide this surfer rates highest, by spot and by board. Forecast model and last-updated time always visible; stale data labelled stale, never dressed as live. Deep-sea palette, numbers huge enough to read with wet hands.",
 "prompt_zh": "冲浪预报回答去哪几点下：附近浪点按今明后排名并给出最佳连续时段与理由，逐小时浪高条框出最佳时段、风分离岸/侧岸/向岸；不只给单一浪高，分解主涌/次涌/风浪的高度周期方向，潮汐曲线带现在标记与水温对应防寒衣；下水日志几下记完并冻结当时海况快照，复盘自己在什么浪高周期风潮下评分最高，预报来源与更新时间常显、过期如实标注。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-19T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Surf Dawn（最佳浪点时段、逐小时浪条、风色标、潮汐曲线）与 Surflogbook（涌浪分解、最佳连续时段、海况快照冻结、按浪板统计，2026-12-19 搜索核对要点后原创改写）；https://apps.apple.com/us/app/surf-dawn-forecast-sessions/id6829862130 ；https://www.surflogbook.com/en/faq"
}
```

## 2026-12-19 第二轮 · 公开渠道同类收集（纹身工作室/滑雪租赁/餐车/撤销代替确认/偏头痛日记）

来源见各条 source 字段（2026-12-19 搜索核对要点后原创改写，同类收集，非原作摘录）。以下 5 条进待验证区，未验证、不进正式库。

#### 纹身工作室：Flash 认领+定金+同意书 (`saas-tattoo-studio-flash-booking`)

```json
{
 "added_at": "2026-12-19T09:12:00+08:00",
 "category": "SaaS后台",
 "id": "saas-tattoo-studio-flash-booking",
 "prompt": "Design tattoo studio software around the chair, not a generic calendar. The flash board is first-class: each design has artist, size range and price, one-of-one pieces are claimed the moment a deposit lands and instantly show as claimed everywhere, repeatable flash shows how many times it has been done. A booking request captures idea, placement, approximate size, style, reference photos and budget, and the quote is built from size + placement + artist rate before a time is offered. Deposit is collected at booking, credited to the final invoice, with the forfeit rule for no-show or late cancellation stated in plain words before payment; if the deposit is taken at the counter, the payment link switches itself off so nobody pays twice. Consent and health questionnaire are signed on the client's phone before arrival, timestamped and stored against the booking, with a calendar label showing which appointments still need a form; health answers are visible only to the artist doing the piece and front desk, never in the shared day view. Each session logs inks and needle configurations used, allergies and healing photos, so a touch-up months later opens with the full history. Aftercare queue runs itself: 24-hour check-in, 7-day healing photo, touch-up window, each with a reminder to the artist. Guest artists get temporary calendars with their own deposit and split rules that expire when the guest spot ends. Dark studio palette, big chair-side tap targets, money tabular.",
 "prompt_zh": "纹身工作室以椅子为核心：Flash 板上独一无二的图在定金到账瞬间被认领并全站显示已认领，预约请求先收想法/部位/尺寸/风格/参考图/预算再按尺寸+部位+纹身师费率报价；定金预约时收、抵尾款、爽约没收规则付款前明说，柜台收了定金支付链接自动失效防重复付；同意书与健康问卷到店前手机签好带时间戳存档，日历标注谁还缺表，健康信息只对当事纹身师与前台可见；每场记录墨水与针型、过敏、愈合照片，护理队列自动排 24 小时回访/7 天愈合照/补色窗口，客座纹身师有到期自失效的临时日历与分成规则。",
 "scenario": "给纹身工作室做预约系统，Flash 图不能被两个人同时认领、定金与同意书要在到店前办完时",
 "source": "同类收集，非原作摘录：Tattoo Studio Pro（Flash 按尺寸价格上架、定金支付链接柜台收款后自动失效、同意书与墨水针型记录、按纹身师着色的日历标注缺表）与 Tattoo Booking（Flash 认领防双订、定金抵尾款爽约没收、客户墨水史与愈合照、护理跟进队列，2026-12-19 搜索核对要点后原创改写）；https://apps.apple.com/in/app/tattoo-studio-pro/id1490817384 ；https://tattoobooking.co/",
 "styles": [
  "纹身",
  "Flash图",
  "定金",
  "同意书"
 ],
 "title": "纹身工作室：Flash 认领+定金+同意书",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 滑雪租赁：到店前填尺寸+套装锁件 (`ecom-ski-rental-fit-profile`)

```json
{
 "added_at": "2026-12-19T09:12:00+08:00",
 "category": "电商零售",
 "id": "ecom-ski-rental-fit-profile",
 "prompt": "Design ski and snowboard rental booking that gets a family fitted and out the door on a peak Saturday, not just reserved. Booking collects a fit profile per person before arrival — height, weight, age, ability level and boot size (stance for snowboarders) — and a returning skier's profile and last boot size carry over so they only confirm. A package is sold as one listing but reserves a unit of every component (skis, boots, poles, helmet), so availability stays true per size: the storefront only offers boot and ski sizes actually on the wall, and a component can never be double-booked separately. Multi-day pricing discounts longer trips and a holiday-week surcharge is shown in the price breakdown before payment, never added at the counter. Each skier signs their own waiver on their phone from the confirmation link, minors routed to a guardian to co-sign; the pickup screen shows who is still unsigned. At the bench, staff work a pickup checklist, scan the specific skis and boots handed over so the package becomes real gear with fleet numbers, and can swap an assigned unit if the fit is wrong; binding settings are set and checked by the technician from their own chart and recorded on the rental, the software never presents a calculated setting as verified. Returns scan back in, late fees pre-fill, edge or base damage opens a tune work order and that gear stays off the calendar until serviced; tune due counts by rentals or days and warns before the gear goes out again. Pre-booked guests get a fast lane separate from walk-ups. Snow-bright palette, sizes and fleet numbers huge and tabular.",
 "prompt_zh": "滑雪租赁预订以高峰周六快速出门为目标：每人到店前填尺寸档案（身高/体重/年龄/水平/雪鞋码，单板加站姿），回头客档案与上次鞋码自动带出只需确认；套装按一件卖但逐件锁库存（板/鞋/杖/头盔），店面只展示墙上真有的尺码、部件不能被单独重复订；多日折扣与假期加价付款前在价格明细里明示；每人手机签免责、未成年走监护人共签，取件屏显示谁还没签；试穿台按清单扫码绑定具体雪具编号、合身不对可换件，固定器由技师按图表设定检查并记录、软件不把计算值冒充已核验；归还扫码、逾期费预填、刃/板底损伤开保养工单且该装备下架到保养完，保养按出租次数或天数到期提前警告，预订客与散客分道。",
 "scenario": "给雪具租赁店做线上预订，高峰周六早上要让一家人快速试好出门时",
 "source": "同类收集，非原作摘录：Ribbe 滑雪租赁指南（到店前尺寸、尺寸档案与上次鞋码、套装扫码绑定具体雪具、免责监护人共签、预订快车道）与 Renta（套装逐件锁库存、尺码按变体计数、假期加价与多日折扣、损伤开工单下架、明确不计算 DIN 由技师按图表设定，2026-12-19 搜索核对要点后原创改写）；https://www.ribbe.co/blog/best-ski-rental-software ；https://beta.getrenta.io/ski-rental-software",
 "styles": [
  "滑雪租赁",
  "尺寸档案",
  "套装库存"
 ],
 "title": "滑雪租赁：到店前填尺寸+套装锁件",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 餐车点单：站点日程+86 售罄板 (`ecom-food-truck-stop-schedule`)

```json
{
 "added_at": "2026-12-19T09:12:00+08:00",
 "category": "电商零售",
 "id": "ecom-food-truck-stop-schedule",
 "prompt": "Design a food truck ordering app where the address is a schedule, not a profile field. The unit is a stop: place, date, start and end. The crew checks in at the stop and the live pin and Open status appear; the end time turns them off by itself, so yesterday's pin can never be shown — no location is ever displayed without an end time, and it is derived from schedule plus check-in, never typed into a text box. This week's stops are listed for regulars with add-to-calendar, and each stop carries its own menu (the festival gets six items, the lunch lot the full board) and its own prices when a venue takes a cut. Preorders open a set number of minutes before the stop, are capped by what the small kitchen can plate per 15-minute pickup slot — full slots grey out so the kitchen never gets buried — and close when the stop closes or the food runs out. In the truck, one tablet runs the live queue (Now cooking / Ready for pickup / Later today) and the 86 board: one tap marks an ingredient out and every dish using it updates at once, dishes that cannot be made without it sell out, dishes that can are served without it and the menu says so before anyone pays; paid add-ons switch off on their own when their ingredient runs out, bottled drinks count down and warn when low. Wait times are honest, worked out from average prep time and orders ahead or set by hand in a rush, and a ready order texts the customer to the window. Big type readable in sunlight and queue noise, works from a QR code with no app download.",
 "prompt_zh": "餐车点单把地址做成日程而非资料字段：单位是站点（地点/日期/起止），车组到站签到才出现实时定位与营业状态、结束时间自动下线，绝不显示昨天的定位、定位永不手填；本周站点列表可加日历，每站有自己的菜单（音乐节六样、午餐点全菜单）与场地抽成价；预订在开站前若干分钟开放、按小厨房每 15 分钟出餐量限额满额变灰、关站或卖完即关闭；车内一台平板跑实时队列（制作中/待取/今日稍后）与 86 售罄板：一键标某食材售罄、所有用到它的菜同步更新，做不了的售罄、能做的注明缺该料再卖，付费加料随食材自动下架，瓶装饮料倒数低量警告；等待时间按平均出餐与前方订单诚实估算或忙时手设，做好短信叫号，扫码免下载、大字阳光下可读。",
 "scenario": "给餐车做点单页，地址每天变、卖完的东西要立刻从菜单消失时",
 "source": "同类收集，非原作摘录：Newly 餐车应用解析（站点为单位、签到开定位结束自动关、每站菜单与价格、预订按出餐量限额）与 Curbjoy（86 售罄板一键同步菜单、缺料可做则注明、15 分钟自提时段满额变灰、诚实等待时间，2026-12-19 搜索核对要点后原创改写）；https://newly.app/build/food-truck-app ；https://www.hexand.co/work/curbjoy",
 "styles": [
  "餐车",
  "站点日程",
  "售罄同步"
 ],
 "title": "餐车点单：站点日程+86 售罄板",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 撤销代替确认：延迟提交+精确还原 (`detail-undo-over-confirm`)

```json
{
 "added_at": "2026-12-19T09:12:00+08:00",
 "category": "细节优化",
 "id": "detail-undo-over-confirm",
 "prompt": "Replace confirmation dialogs with undo for frequent, reversible actions, and keep confirmation only where it earns its interruption. Decide per action with two questions — can it be cleanly reversed, and does it happen often: common and reversible (delete a comment, archive a task, remove a file to trash) applies immediately with no dialog; rare and irreversible (delete a workspace, transfer money) confirms, naming the exact thing and its consequence in the title and a verb-first button like 'Delete 3 invoices', never 'Are you sure?' with OK/Cancel; rare, severe but recoverable for a while does both. Build undo as deferred commit, not rollback: the item leaves the list at once, a toast names what happened ('Invoice archived') with an Undo button for at least five seconds (longer for bulk), and the irreversible write plus side effects — emails, webhooks, payment captures — wait on the server with an expiry until the window closes, so Undo cancels rather than unpicks, and closing the tab cannot strand a half-done action. Undo restores the exact prior state: same position in the list, same selection, same scroll — re-adding the row at the bottom breaks the promise. Keep one undo window at a time: a second action commits the first instead of stacking ambiguous pending undos. Back the toast with a persistent path — trash or history where items can be restored for days — and never hide Undo in an overflow menu; where no recovery exists, say 'This cannot be undone' plainly. The reason to show in the design notes: a confirm dialog on a frequent action trains people to dismiss dialogs unread, which disarms the guard on the actions that genuinely needed one.",
 "prompt_zh": "用撤销代替确认处理高频可逆操作，确认框只留给值得打断的：按「能否干净还原×是否高频」决策——常见可逆（删评论/归档任务/移入回收站）立即生效不弹窗，罕见不可逆（删工作区/转账）才确认且标题点名对象与后果、按钮用动词短语如「删除 3 张发票」不用「确定吗+确定/取消」，罕见严重但可恢复的两者都做；撤销用延迟提交而非回滚：条目立刻消失、toast 点名发生了什么并带至少 5 秒撤销（批量更长），不可逆写入与副作用（邮件/webhook/扣款）在服务端带过期时间等窗口结束，撤销是取消而非拆解，关标签页也不会留半成品；撤销精确还原原位置/选中/滚动，同一时间只开一个撤销窗口、第二个动作提交第一个，toast 之外还有回收站/历史的持久恢复路径、撤销不藏进溢出菜单，无恢复时明说「此操作无法撤销」。",
 "scenario": "列表里频繁删除/归档，每次弹确认框用户都闭眼点掉时",
 "source": "同类收集，非原作摘录：Undo Instead of 'Are You Sure?'（服务端延迟提交、副作用等窗口关闭、持久恢复路径）与 Undo over confirm（立即生效/延迟提交/精确还原/单窗口四件套）及 Wayflyer 设计标准（至少 5 秒、标题点名范围、动词按钮，2026-12-19 搜索核对要点后原创改写）；https://www.lochana.co/blog/undo-reversible-actions ；https://www.product.inc/aiux/undo-over-confirm ；https://design.wayflyer.com/latest/design-guides/reversibility-7dUsBU7U",
 "styles": [
  "撤销",
  "延迟提交",
  "破坏性操作"
 ],
 "title": "撤销代替确认：延迟提交+精确还原",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 偏头痛日记：一键计时+无痛日对照 (`mobile-migraine-diary-clear-days`)

```json
{
 "added_at": "2026-12-19T09:12:00+08:00",
 "category": "移动端App",
 "id": "mobile-migraine-diary-clear-days",
 "prompt": "Design a migraine diary built for the moment pain begins, not for a form. One huge button starts an attack with the exact time and asks nothing; one tap ends it, with 'started earlier' shortcuts (15 minutes to 2 hours ago) and a live elapsed timer on the lock screen so an attack is never left running by mistake. Everything else is optional, addable any time in any order, during or after: severity on a simple scale (log it several times during one attack to make a pain timeline), where it hurts, aura and symptoms, suspected triggers, medication with dose and time plus a later 'did it help?' check-in, non-drug relief tried (dark room, cold pack) with its own timer kept separate from medication totals. Equally first-class is the clear day: one tap on 'No migraine today', optionally with sleep, stress and foods, because analytics can only compare migraine days against ordinary ones if ordinary days are recorded; a gentle daily reminder can be answered from the notification itself. The month calendar colours each day by worst severity, multi-day attacks show on every day they cover, clear days carry a tick, and tapping an empty past day offers mark-clear or log-attack. Insights stay descriptive, never diagnostic: headache days per month, longest pain-free stretch, which triggers co-occur most, whether medication taken early tends to help more, acute-medication days per month with a calm flag to discuss at the next appointment when use climbs. A date-range PDF report for the doctor holds the summary and every entry. True-black low-light mode for light sensitivity, huge targets usable with eyes half closed, no account, data on device with export. State plainly in the app: a diary, not a medical device; it does not diagnose or treat.",
 "prompt_zh": "偏头痛日记为发作当下设计：一颗大按钮一键开始计时什么都不问、一键结束，带「其实更早开始」快捷与锁屏计时防忘关；其余全可选、发作中或事后任意顺序补（疼痛程度可多次记成时间线、部位、先兆症状、疑似诱因、用药剂量时间与事后「有效吗」回访、非药物缓解单独计时不混入用药统计）；「今天无偏头痛」同样一等公民一键记录（可选睡眠/压力/饮食），因为只有记了普通日子才能对照诱因，每日提醒可直接在通知上回答；月历按当日最重程度着色、跨天发作每天都显示、无痛日打勾，点空白过去日可补记；洞察只做描述不做诊断（每月头痛天数、最长无痛间隔、常共现诱因、早用药是否更有效、每月急性用药天数偏高时平静提示下次就诊时谈），可导出日期范围 PDF 给医生；真黑低光模式护畏光、大目标半闭眼可用、无账号数据在本地可导出，屏上明示这是日记不是医疗器械、不诊断不治疗。",
 "scenario": "给偏头痛患者做记录 App，发作当下没力气填表、事后又想看清诱因时",
 "source": "同类收集，非原作摘录：Megrim 开源偏头痛日记（无痛日对照分析、本地存储导出、发作计时与误触丢弃）与 Migraine Diary 功能页（一键开始不提问、更早开始快捷、通知上回答无痛日、医生 PDF 报告）及 Migraine Pal（真黑低光模式、疼痛时间线、非药物缓解与用药统计隔离，2026-12-19 搜索核对要点后原创改写）；https://github.com/smaegley/megrim ；https://migrainediaryapp.com/features/",
 "styles": [
  "偏头痛",
  "发作日记",
  "诱因对照"
 ],
 "title": "偏头痛日记：一键计时+无痛日对照",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

## 2026-12-20 · 公开渠道收集（同类收集）

来源：公开渠道页面搜索核对要点后原创改写，标注同类收集非原作摘录；已与正式库及待验证区去重。

#### 公共图书馆：跨馆预约+取书窗口 (`mobile-library-hold-pickup`)

```json
{
 "id": "mobile-library-hold-pickup",
 "title": "公共图书馆：跨馆预约+取书窗口",
 "category": "移动端App",
 "styles": [
  "图书馆",
  "预约取书",
  "借阅"
 ],
 "scenario": "做城市公共图书馆 App，读者想跨馆找书、预约到常去分馆取时",
 "prompt": "Design a city public library app built around holds, not browsing. Search the catalogue across all branches and show live availability in plain words per copy: 'on shelf at Central', '2 holds ahead of you at Northgate', 'due back 3 Jan'. Placing a hold asks one thing — which branch to pick up at — then shows your place in line and an honest estimate that updates as copies move; when the book arrives, a notification starts a clear 7-day pickup window with the shelf location and a countdown, and one tap extends it once or releases it for the next reader. The home screen leads with what needs action: ready-to-pick-up holds, loans due in 3 days and 1 day with one-tap renewal (and a plain reason when renewal is blocked by a hold queue), then the digital library card with barcode for the self-service shelf. Accessibility is a feature, not a setting: large text, screen-reader labels on every status, statuses never by colour alone. Calm civic look: warm paper ground, ink text, one deep green accent, tabular numerals for dates and queue positions.",
 "prompt_zh": "公共图书馆 App 以预约为核心：跨馆搜索逐本显示大白话状态（在架/前面几人排队/预计归还日），预约只问取书分馆、显示排队位置与会更新的预计时间，到馆通知开启 7 天取书窗口带架位与倒计时、可延一次或释放给下一位；首页先放待取与临期借阅（一键续借、被预约挡住时明说原因），再放带条码的电子借书证，大字与读屏标签齐全、状态不只靠颜色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Crux 城市公共图书馆 App 案例（跨馆预约到选定分馆、7 天取书窗口、到期前 3 天/1 天提醒一键续借、电子借书证条码）与 Figr 图书馆预约取书队列模板（预约通知/取书窗口/过期预约，2026-12-20 搜索核对要点后原创改写）；https://crux-kappa-three.vercel.app/problems/case/pm/city-library-app/ ；https://figr.design/templates/library-hold-pickup-queue"
}
```

#### 种子台账：发芽率+存放衰减 (`saas-seed-germination-ledger`)

```json
{
 "id": "saas-seed-germination-ledger",
 "title": "种子台账：发芽率+存放衰减",
 "category": "SaaS后台",
 "styles": [
  "种子库存",
  "发芽测试",
  "台账"
 ],
 "scenario": "给留种园丁/社区种子库做库存，关心老种子还剩多少发芽率时",
 "prompt": "Design a seed ledger for people who save their own seed, organised around two questions: how old is it, and does it still sprout? Each seed lot is one row: crop, variety, harvest/packed year, source, storage place (jar, tin, fridge, freezer), unit in the owner's own word (packets, grams, ounces) and on-hand amount that updates itself — Added raises it, Sown lowers it, Counted resets it to what was actually found, with the full log kept in order. Germination tests are first-class: log seeds placed vs sprouted, show the rate and test date on the lot, chart each lot's tests over years, and flag packets two or more seasons old as 'time for a germination test' and lots expiring this season as 'sow first'. A dashboard strip shows low/out stock feeding a shopping list grouped by source, what was sown in the last 60 days, and which storage method loses germination slowest by crop, ranked from the owner's own retests. Blank germination is fine and never an error. Earthy ledger look: cream ground, ink-green text, hairline rules, tabular numerals, status as a word beside its dot.",
 "prompt_zh": "种子台账围绕两个问题：多老了、还发芽吗。每批种子一行（作物/品种/年份/来源/存放处/自有单位/在手量，Added 增、Sown 减、Counted 按实盘重置且全程留日志）；发芽测试一等公民（放几粒出几粒、发芽率与日期上行、逐年曲线），两季以上标「该测发芽了」、本季到期标「先播」；看板有低库存购物清单（按来源分组）、近 60 天播种、按自有复测排的存放方式衰减排名，发芽率留空不报错。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T08:10:00+08:00",
 "source": "同类收集，非原作摘录：garden.gg 库存（发芽测试记录、播种自动扣减、临期与待测提醒）与 Seed Ledger（Added/Sown/Counted 台账、种子年份+发芽率并列、按来源购物清单，2026-12-20 搜索核对要点后原创改写）；https://garden.gg/features/inventory/ ；https://ledgerlightco.com/a-seed-box-you-can-trust-how-the-seed-ledger-works/"
}
```

#### 社区冰箱：临期先行+认领状态机 (`mobile-community-fridge-expiry`)

```json
{
 "id": "mobile-community-fridge-expiry",
 "title": "社区冰箱：临期先行+认领状态机",
 "category": "移动端App",
 "styles": [
  "社区冰箱",
  "临期",
  "食物分享"
 ],
 "scenario": "做社区冰箱/食物分享 App，志愿者在户外强光下快速认领临期食物时",
 "prompt": "Design a community fridge app for perishable inventory that decays by the hour. Every listing card leads with three urgent facts as icon-plus-text badges, never colour alone: remaining quantity, shelf life left ('eat within 6 hours', not a raw date), and storage temperature (refrigerated / frozen / shelf). Cards move through four states — Available, Claimed, In transit, Completed — and inside the final 60 minutes the border switches to a high-contrast warm warning and the copy changes from quantity to a pickup-deadline countdown. Expiring-soon items lead the home screen, larger than the rest; a most-wasted watchlist shows what got thrown out most last month so donors stop over-supplying it. Claiming is one thumb: 56px full-width buttons in a bottom bar, bottom sheets over top navigation, sunlight-readable contrast above 14:1, and photo verification at drop-off (one reference photo of box placement, QR or single-tap sign-off on receipt). Volunteers get collection checkpoints with the donor photo pinned to the header. Civic utility look: white and slate surfaces, near-black text, one warm action colour, no pastel decoration.",
 "prompt_zh": "社区冰箱 App 处理按小时衰减的库存：每张卡先给三件急事（剩余量/「6 小时内吃掉」式剩余保质期/冷藏冷冻常温，图标+文字徽章不只靠颜色），状态机 Available→Claimed→In transit→Completed，最后 60 分钟边框转高对比暖色警告、文案变取货倒计时；临期食物在首页置顶放大，另有上月最浪费榜单劝捐赠者别过量；认领单手完成（56px 全宽底栏按钮、底部抽屉、强光下 14:1 对比），投放拍照核验、收货 QR/一键签收。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Foosh 食物分享 UI 架构（四态状态机、最后 60 分钟警告、图标+文字徽章、56px 按钮与强光对比）与 FridgePrint 原型（临期红区、最浪费榜单、「expires in X days」表述，2026-12-20 搜索核对要点后原创改写）；https://dpopstudio.co/blog/foosh-food-sharing-mobile-app-ui-architecture ；https://github-wiki-see.page/m/anisa9/foodwaste-project/wiki/High-Fidelity-Prototype"
}
```

#### 维修咖啡馆：接单队列+配件预留 (`saas-repair-cafe-intake`)

```json
{
 "id": "saas-repair-cafe-intake",
 "title": "维修咖啡馆：接单队列+配件预留",
 "category": "SaaS后台",
 "styles": [
  "维修接单",
  "队列",
  "配件"
 ],
 "scenario": "给社区维修咖啡馆/修理铺做接单台，物品从进门到取走不能丢单时",
 "prompt": "Design an intake board for a community repair cafe where every item follows one visible path: Intake → Diagnose → Approve → Parts → Repair → Pickup, with invalid jumps rejected and a plain reason shown. Intake captures owner, item, fault description, condition photos, what came with it (cable, case, charger) and a signed drop-off slip with a ticket number like RC-2026-0142 that is printed as a QR label for the item; scanning the label anywhere jumps straight to the ticket. Diagnosis adds technician notes and a quote built from parts plus labour lines, never a guessed total; when the owner approves, linked parts are reserved from shelf stock or marked short/on-order with an expected date, and the ticket waits in a visible 'waiting parts' column instead of disappearing. Role views keep it calm: front desk sees intake and pickups, fixers see only their bench queue, the organiser sees overdue and uncollected items. Owner updates go out at diagnosis, approval and ready-for-pickup. Warm workshop look: off-white surfaces, deep navy structure, one electric accent, monospace tabular ticket numbers.",
 "prompt_zh": "维修咖啡馆接单板：每件物品走一条可见路径 Intake→Diagnose→Approve→Parts→Repair→Pickup，非法跳转拒绝并明说原因；接单记主人/物品/故障/现状照片/附带物，签收单带 RC-2026-0142 式单号并打印 QR 标签贴物品、扫码直达工单；诊断报价由配件+人工逐行构成不猜总价，批准后配件从货架预留或标缺货/在途带预计日期、工单进可见的「等配件」列；前台/维修者/组织者各看自己的队列，诊断、批准、待取三节点通知主人。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T08:10:00+08:00",
 "source": "同类收集，非原作摘录：MendBee 维修中心（Intake→Diagnose→Parts→Repair→Pickup 五段路径、工单全上下文）与 Worksuite Service & Repair 文档（接单签收、批准后配件预留/缺货、等配件状态，2026-12-20 搜索核对要点后原创改写）；https://www.mendbee.com/ ；https://worksuite.lk/docs/user/service-and-repair/"
}
```

## 2026-12-20 · 公开渠道收集（同类收集，第二轮）

来源：公开渠道页面搜索核对要点后原创改写，标注同类收集非原作摘录；已与正式库及待验证区去重。

#### 离线同步：本地已存≠已同步+冲突对照 (`detail-offline-sync-conflict`)

```json
{
 "id": "detail-offline-sync-conflict",
 "title": "离线同步：本地已存≠已同步+冲突对照",
 "category": "细节优化",
 "styles": [
  "离线优先",
  "同步状态",
  "冲突解决"
 ],
 "scenario": "给离线优先 App/后台做同步状态界面，用户断网编辑、重连后与服务器版本冲突时",
 "prompt": "Design the sync-status layer for an offline-first app where 'saved on this device' and 'synced to the server' are never the same word. A persistent status pill cycles through five labelled states with icon plus text, never colour alone: Synced (with last-synced time), Offline — 3 changes saved on this device, Syncing 2 of 5, Waiting to retry (with next retry time and a Retry now button), and Conflict needs review. Tapping the pill opens a queue sheet listing every pending change in order — what changed, when, on which record — each with its own state, so a single failed item never blocks or hides the rest. When the same record was edited offline and on the server, show a conflict review screen: field-by-field rows with 'Your offline version (Tue 14:02, this phone)' and 'Server version (Tue 15:40, web)' side by side, differing fields highlighted, identical fields collapsed; let the user pick per field or take one whole side, preview the merged result before confirming, and keep the losing version in history with an Undo. Never show a success check until the queue is actually empty, never auto-resolve high-stakes fields (amounts, statuses) by last-write-wins, and say plainly when a change was rejected by the server and why, with the local copy preserved. Calm utility look: light neutral canvas, graphite text, one cobalt accent, hairline separators, tabular numerals for counts and times.",
 "prompt_zh": "离线同步状态层：状态药丸五态带图标+文字（已同步含时间/离线已存本机几条/同步中几分之几/等待重试含下次时间/冲突待处理），点开是逐条待同步队列；冲突时逐字段左右对照本机版与服务器版（标时间与设备）、可逐字段选或整侧取、合并前预览、落选版进历史可撤销；队列没空绝不打成功勾，高风险字段不许时间戳自动覆盖，被服务器拒绝要明说原因且保留本地副本。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T09:20:00+08:00",
 "source": "同类收集，非原作摘录：OpenDesign 离线与同步状态提示词（区分本地已存与已同步、冲突双版本对照、队列未清不报成功）与 mejba.me 离线同步冲突解决提示词（逐条 sync_status、手动并排合并、重试退避，2026-12-20 搜索核对要点后原创改写）；https://open-design.ai/prompts/offline-sync-status/ ；https://www.mejba.me/prompts/mobile-offline-sync-conflict-resolution"
}
```

#### 文本截断：省略号位置+全文可达 (`detail-text-truncation-overflow`)

```json
{
 "id": "detail-text-truncation-overflow",
 "title": "文本截断：省略号位置+全文可达",
 "category": "细节优化",
 "styles": [
  "文本溢出",
  "省略号",
  "无障碍"
 ],
 "scenario": "做数据表格/卡片列表/导航，长名称、文件路径、ID 与多语言文案经常撑爆容器时",
 "prompt": "Design a text-overflow system for a data-dense product and show it working on a table, a card list and a sidebar at once. Pick the strategy by content type, not by habit: body prose always wraps; short single-line values (names, labels, table cells) truncate with a single ellipsis character; long prose collapses to three lines with a Show more / Show less toggle that expands in place; code, hashes and wide tables scroll inside their own bounded region so the page body never scrolls sideways. Truncate at the end by default, but truncate in the middle when the tail is the identifying part — file paths and IDs keep at least the last segment visible, e.g. '…/reports/2026-Q1.pdf', and account numbers keep 4-6 characters at both ends. Every truncated value must be recoverable without a mouse: tooltip on hover AND keyboard focus, full text still in the accessible name for screen readers, double-click selects the whole string for copying, and the tooltip appears only when the text is actually clipped, showing the value itself with no extra explanation. Front-load the distinguishing words so the visible part still identifies the row, reserve fixed width for status/count/date columns so they never truncate, and prove it with stress content: a 60-character German compound label, an unbroken URL, and a translated UI 40% longer than English. Clean system look: white surfaces, ink text, one indigo accent, hairline row separators, 8px spacing grid.",
 "prompt_zh": "文本溢出系统按内容类型选策略：正文永远换行、短标签尾部省略号、长文三行折叠展开、代码/宽表在自身区域内横滚；路径与 ID 用中间截断保留尾部识别段、账号两端各留 4-6 字符；被截断的值必须键盘可达（hover+focus 出 tooltip、读屏读全文、双击复制整串），tooltip 只在真被裁剪时出现且只显示值本身；用 60 字德语长词、无断点 URL、长 40% 的译文做压力测试同屏展示。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T09:20:00+08:00",
 "source": "同类收集，非原作摘录：Clumio 设计系统 Overflow（前/中/尾三种截断、账号中间截断两端留 4-6 字符、双击复制整串）与 KDS 内容溢出模式（按内容类型选策略、全文键盘可达、译文长 30% 容忍，2026-12-20 搜索核对要点后原创改写）；https://design.clumio.com/84879e905/p/50073c-overflow/b/059ebb ；https://kds.stg.koder.dev/en-US/patterns/patterns-content-overflow.html"
}
```

#### 业余电台日志：单条录入+通联前查重 (`mobile-ham-radio-logbook`)

```json
{
 "id": "mobile-ham-radio-logbook",
 "title": "业余电台日志：单条录入+通联前查重",
 "category": "移动端App",
 "styles": [
  "业余电台",
  "通联日志",
  "户外操作"
 ],
 "scenario": "给业余无线电爱好者做手机日志 App，在野外/比赛现场要秒记一次通联（QSO）时",
 "prompt": "Design a ham radio logbook app built for logging a contact in under five seconds, outdoors, possibly with gloves. The home screen is one single-strip entry form: callsign first and largest, then RST sent/received with sensible defaults per mode, band and mode as chunky segmented chips that follow the radio if connected, UTC time auto-filled and always shown next to local time so nobody logs the wrong day. As the callsign is typed, a worked-before panel answers instantly: entity and flag, name/QTH/grid if known, and a band-by-mode matrix showing worked vs confirmed, with a clear 'dupe on 20m SSB today' warning in contests instead of silently accepting it. One big Log button, then the form clears except band/mode and focus returns to callsign. Below, recent QSOs as a dense mono list; each contact shows per-service sync state in words (sent to LoTW / confirmed on QRZ / not sent yet) because a confirmation only counts from the service that gave it. Profiles for POTA/SOTA/contest bring their extra fields (park reference, exchange) to the top and count progress toward a valid activation. Dark, night-friendly theme with a true-black option, huge touch targets, tabular mono numerals, one amber accent; everything works offline and exports ADIF.",
 "prompt_zh": "业余电台日志 App 为野外五秒记一次通联而设计：首页一条录入带（呼号最大、RST 按模式给默认值、波段/模式大分段块、UTC 与本地时间并排防记错日），输入呼号即出通联前查重面板（实体国旗、姓名/QTH/网格、波段×模式已通/已确认矩阵，比赛重复通联明警告）；大 Log 按钮后只清呼号保留波段模式；近期通联等宽密排、每个同步服务单独标状态（确认只认给确认的那个服务），POTA/SOTA/比赛档案把专属字段顶上来并计激活进度，真黑夜间主题、离线可用、导出 ADIF。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T09:20:00+08:00",
 "source": "同类收集，非原作摘录：OpsLog（单条录入带、worked-before 波段/模式矩阵、呼号查询自动填 QTH/网格）与 Ham Logging App（各服务单独确认状态、POTA/SOTA/比赛档案字段置顶、ADIF 导入导出，2026-12-20 搜索核对要点后原创改写）；https://github.com/GregTroar/OpsLog ；https://apps.apple.com/st/app/ham-logging/id6772468054"
}
```

#### 天文台夜班排期：暗夜窗口+目标可见性 (`saas-observatory-night-scheduler`)

```json
{
 "id": "saas-observatory-night-scheduler",
 "title": "天文台夜班排期：暗夜窗口+目标可见性",
 "category": "SaaS后台",
 "styles": [
  "天文台",
  "排期",
  "暗夜窗口"
 ],
 "scenario": "给天文俱乐部/共享望远镜做预约排期，成员抢的是整夜暗空而不是钟点时段时",
 "prompt": "Design a shared-telescope scheduling console for an astronomy club where members book nights, not clock slots. The calendar's unit is the observing night, labelled by its starting date even when it runs past midnight, and each night cell shows its real astronomical-dark window (dusk to dawn computed for the site), moon phase and illumination, and a cloud outlook — a night with a full moon and two hours of darkness must look different from a long dark one before anyone clicks. Booking enforces club rules automatically and says so in plain words: per-member quota, minimum notice, booking horizon, optional approval queue showing each member's usage at a glance. Inside a night, a target planner plots altitude curves over the dark window for the member's target list, shading where each target is actually observable after airmass, moon-distance and telescope altitude/hour-angle limits, and warns when a target never clears the limits that night instead of letting it fail at 2 a.m. Connection details (VPN, app password, bridge URL) stay hidden until 15 minutes before the slot starts, then reveal only to the booked member; clouded-out nights release automatically with the quota refunded. Next morning, captured frames land in the member's own library with a night report. Deep-night look: near-black indigo ground, star-white text, one warm amber accent for the booked night, mono tabular times always paired UTC and local.",
 "prompt_zh": "共享望远镜排期台以「夜」为单位（按起始日期标、跨午夜不拆），每格显示真实天文暗夜窗口、月相照度与云量展望，满月短夜和长暗夜一眼可分；预订自动执行俱乐部规则并大白话说明（配额/最少提前/可订范围/审批队列含成员用量）；夜内目标规划把高度曲线画在暗夜窗口上、按气团/月距/望远镜高度角限位阴影标出真能观测的时段，整夜够不着的目标提前警告；连接信息开场前 15 分钟才对预订者揭示，阴天夜自动释放并退配额，次晨成片进成员自己的库带夜报。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T09:20:00+08:00",
 "source": "同类收集，非原作摘录：Astryx Scope Time（按天文暗夜窗口订整夜、月相云量日历、配额审批、开场前 15 分钟揭示连接信息、阴天自动释放）与 Visplot（目标高度曲线对气团/月距/望远镜限位求可观测窗口，2026-12-20 搜索核对要点后原创改写）；https://www.astryx.space/clubs/ ；https://arxiv.org/pdf/2604.14151"
}
```

#### Solarpunk 落地页：叶绿日光金+有机曲线 (`landing-solarpunk`)

```json
{
 "id": "landing-solarpunk",
 "title": "Solarpunk 落地页：叶绿日光金+有机曲线",
 "category": "落地页官网",
 "styles": [
  "Solarpunk",
  "生态未来",
  "有机曲线"
 ],
 "scenario": "给气候/新能源/社区花园类产品做落地页，要乐观的绿色未来感而不是末日警告时",
 "prompt": "Design a landing page for a community solar-and-garden platform in a solarpunk style: an optimistic green future where technology and plants grow together, the deliberate opposite of cyberpunk. Warm cream ground (#FFF9ED) with a soft cream-to-pale-green gradient and a radial sunlight glow from the top corner; deep canopy green (#1E5631) for headings and body-size links, leaf green (#4C9A2A) reserved for large fills and display type, sun gold (#F4C430) for badges and the primary CTA always carrying dark green text, never white. Typography: Fraunces soft serif for headlines, Nunito rounded sans for body at 1.7 line-height. Shapes are organic, not rectangular: cards and image masks use asymmetric leaf radii (border-radius: 70% 30% 60% 40% / 40% 60% 30% 70%) in moderation, section dividers are flowing art-nouveau vine lines, and botanical illustration grows through the layout — leaves on card corners, stems as timeline rails — never pasted on as clip art. Shadows are tinted green, never grey. Hero: headline, one gold CTA, and a greenhouse-glass illustration panel with solar panels among tomato vines; below, three benefit cards, a live 'this week in the garden' strip with kWh generated and kilograms harvested in tabular numerals, member stories, and a join section. Refuse black grounds, sharp corners, neon and dystopia; keep body text contrast at least 4.5:1 despite the sunny palette.",
 "prompt_zh": "Solarpunk 落地页：暖奶油底+奶油到浅绿渐变+角落日光晕，深冠层绿管标题与正文链接、叶绿只用于大面积填充与展示字、日光金做徽章与主 CTA 且必配深绿字；Fraunces 柔衬线标题+Nunito 圆体正文，卡片用不对称叶形圆角、分隔线是新艺术藤蔓线、植物插画长进布局（卡角叶、时间轴茎）而非贴纸，阴影带绿调；英雄区温室玻璃插画（番茄藤间的太阳能板）+ 本周发电量/收获量等宽数字条，拒绝黑底尖角霓虹，正文对比度仍守 4.5:1。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-20T09:20:00+08:00",
 "source": "同类收集，非原作摘录：Agence Wagner Solarpunk 设计美学（日光金/叶绿/暖奶油色板、Fraunces+Nunito、新艺术曲线）与 Claude Design Skills Solarpunk token（叶绿仅大字填充、日光金配深色字、植物长进布局、对比度提醒，2026-12-20 搜索核对要点后原创改写）；https://www.agencewagner.com/webdesigns/examples/Solarpunk.html ；https://claude-design-skills.convoke.software/styles/solarpunk"
}
```

## 2026-12-21 · 公开渠道同类收集（4 条进待验证区）

来源见各条 source（2026-12-21 搜索核对要点后原创改写，同类收集非原作摘录）；已与正式库及待验证区按 id 与场景+风格去重（牙科诊椅排班与医生预约、婚纱双约束预约与婚礼 RSVP、滑冰场次与健身团课、宠物寄养网格与宠物医院预约场景均不同）。本轮验证额度已用满，4 条留待后续轮次。added_at 统一记 2026-12-21T08:10:00+08:00。

#### 牙科诊所排班：按诊椅列+今日看板四列 (`saas-dental-chair-schedule`)

```json
{
 "id": "saas-dental-chair-schedule",
 "title": "牙科诊所排班：按诊椅列+今日看板四列",
 "category": "SaaS后台",
 "styles": [
  "诊椅排班",
  "今日看板",
  "空档填补"
 ],
 "scenario": "小型牙科诊所前台排一天的诊椅与医生，取消空档要立刻从复诊名单补上时",
 "prompt": "Design a dental clinic day-schedule console organized by operatory chair, not by clock alone. One column per chair with the provider's colour on every appointment block, a live 'now' line across the day, and hygiene / restorative / emergency blocks visually distinct so a hygienist's column never looks bookable for a crown prep. Beside the grid, a Today board in four columns — Expected, Waiting room, In the chair, Done — where reception marks arrival, seated and no-show with one tap, and website booking requests land at the top awaiting one-tap confirmation. When a cancellation opens a gap, the gap itself becomes an action: it lists overdue recall patients who fit that exact length, each with months overdue and a one-tap 'send booking link'; sending flips the row to 'link sent' instead of opening a phone list. Dragging an appointment to another chair or time shows an undo 'Back to 10:30, Chair 2' toast, and patient names never leak into exported calendar titles — outside the console an appointment is just 'Appointment'. Clean clinical look: white ground, one teal accent, provider colours muted, tabular times.",
 "prompt_zh": "牙科排班台以诊椅为列、医生颜色标在每个预约块上，一条实时 now 线横贯全天，洁牙/修复/急诊块一眼可分；旁置今日看板四列（待到/候诊/已上椅/完成）一键打状态，网站预约请求置顶一键确认；取消出的空档本身变成动作——列出正好塞得下的逾期复诊患者（逾期月数+一键发预约链接，发完行内变「已发送」）；拖动改椅改时给可撤销 toast，导出日历里绝不出现患者姓名。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Smile（按诊椅列排班、洁牙/修复/急诊块、复诊提醒带预约链接）、dentamie（按医生/诊椅排、Today 看板四列、拖动改期可撤销、日历不露患者名）与 BooDoo Chairside（诊椅时间线+now 线、空档从复诊名单填、逾期条），2026-12-21 搜索核对要点后原创改写；https://cms.castopia.ai/smile/features ；https://dentamie.com/en/funkcije/raspored ；https://boodoo.ai/apps/for-business/dental-practice-management-software"
}
```


#### 婚纱店试纱：试衣间与造型师双约束预约 (`saas-bridal-fitting-rooms`)

```json
{
 "id": "saas-bridal-fitting-rooms",
 "title": "婚纱店试纱：试衣间与造型师双约束预约",
 "category": "SaaS后台",
 "styles": [
  "试纱预约",
  "试衣间管理",
  "候补名单"
 ],
 "scenario": "婚纱精品店接试纱预约，一个时段要同时有空试衣间和空造型师才算能订时",
 "prompt": "Design a bridal boutique appointment console where a bookable slot must satisfy two resources at once: a free fitting room AND a stylist on shift who is not with another bride — the calendar shows both constraints, so a Saturday with a free room but no stylist reads 'waitlist only', never as open. Appointment types carry their own duration, deposit rule and visibility (bridal consult 90 min public, alterations fitting staff-only, pickup hidden from the public page). Each booking arrives with the intake that lets the stylist prepare: wedding date, budget, size, party size and the bride's saved favourite gowns, and the day view pins each bride's Top 3 shortlist — only from gowns actually in stock in her size or larger — to her room card. A full day still takes names: the waitlist offers a freed slot to up to ten brides at once and the first to confirm takes it, with the offer state visible instead of a phone tree. No-show protection is per type: card held or fee taken, charged only by staff action, never automatically. Ivory ground, serif display type, one muted gold accent; capacity counts people working, not rooms.",
 "prompt_zh": "婚纱预约台一个时段要双约束同时满足才可订：有空试衣间且有当班空闲造型师，有房没人时显示「仅候补」不装有空；预约类型各带时长/订金规则/可见性（新娘咨询公开、改衣试穿仅内部、取纱不对公众显示）；每条预约带齐造型师备纱所需信息（婚期/预算/尺码/同行人数/收藏婚纱），日视图把每位新娘的 Top 3（只从真有库存且尺码不小于她的纱里选）钉在试衣间卡上；满员日仍收候补，空出的时段同时offer给最多十人、先确认先得且状态可见；防爽约按类型持卡或收费、只能员工手动扣。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T08:10:00+08:00",
 "source": "同类收集，非原作摘录：CloudBridal（试衣间+造型师双约束才放时段、满员候补同时offer多人、防爽约持卡、预约问题）与 BridalOp（试衣间管理、类型时长/订金、容量按在岗人数）及 DressedOS（Top 3 只从有库存尺码合适里选），2026-12-21 搜索核对要点后原创改写；https://cloudbridal.com/features/appointment-scheduling ；https://bridalop.com/features/ ；https://www.dressedos.com/"
}
```

#### 滑冰场次预约：浇冰缓冲+鞋码预选 (`mobile-ice-rink-session`)

```json
{
 "id": "mobile-ice-rink-session",
 "title": "滑冰场次预约：浇冰缓冲+鞋码预选",
 "category": "移动端App",
 "styles": [
  "场次预约",
  "容量",
  "租鞋"
 ],
 "scenario": "家庭订公共滑冰场次，场次之间要留浇冰时间、到场不想排队租鞋签免责时",
 "prompt": "Design a public ice-skating session booking app where the unit is the session, not the hour: each session card shows start–end, live remaining spots ('12 spots left in the 4pm session') and the resurfacing buffer after it drawn as a hatched 'ice resurfacing' gap, so families see why the next session starts when it does and never book into Zamboni time. Booking captures each skater's shoe size for rental and signs the waiver at home — guardians sign for minors with an age check — so arrival is scan-in and lace up, with the manifest showing green 'waiver done, ready to skate' per skater. A birthday-party booking generates a guest invite link; each parent claims their kids' tickets, picks skate sizes and signs from home, while the host sees '12 of 15 confirmed, 3 waivers pending'. Walk-ins share the same live capacity count and are blocked when the session is full, and an exclusive whole-sheet hire closes that session to the public automatically. Ice-blue ground, white cards, one deep navy accent; capacity numbers tabular and honest.",
 "prompt_zh": "滑冰预约以场次为单位：每张场次卡显示起止、实时剩余名额，场次后的浇冰缓冲画成斜纹「浇冰中」间隔，家长一眼懂下一场为什么那个点开始、不会订进浇冰时间；预订时逐人填租鞋鞋码、在家签免责（未成年由监护人签带年龄校验），到场扫码即上冰，名单逐人绿标「免责已签，可上冰」；生日派对生成嘉宾邀请链接，各家家长自行认领票/选鞋码/签字，主办方看「15 人已确认 12、3 份免责待签」；现场散客共用同一实时容量、满员自动拦截，整场包场自动关闭该场次公众售票。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T08:10:00+08:00",
 "source": "同类收集，非原作摘录：wakesys 冰场（场次容量+浇冰缓冲、到场前签免责含监护人、鞋码预选、派对邀请链接与确认进度、包场自动关公众售票）与 VenueOra（场次缓冲、租具同单、扫码入场），2026-12-21 搜索核对要点后原创改写；https://www.wakesys.com/ice-rinks ；https://venueora.io/timed-entry-ticketing"
}
```

#### 宠物寄养：犬舍网格按最忙夜算容量 (`saas-pet-boarding-kennel`)

```json
{
 "id": "saas-pet-boarding-kennel",
 "title": "宠物寄养：犬舍网格按最忙夜算容量",
 "category": "SaaS后台",
 "styles": [
  "寄养网格",
  "喂药排班",
  "疫苗门禁"
 ],
 "scenario": "宠物寄养店排多晚住宿，容量要按住宿期间最忙的一晚算、喂食喂药不能漏时",
 "prompt": "Design a pet-boarding kennel console built on one grid: runs down the side, days across the top, each stay a bar in its run, colour-coded full / checking in today / open. Availability is counted against the busiest night of the whole stay, so a booking that fits tonight but overflows Saturday is refused at booking time with the full night named — the kennel cannot be oversold. A run can hold sibling dogs up to its capacity and counts as vacant until that capacity is reached; a family books as one reservation with a row per dog. From the same screen staff print run cards for the doors (feeding, medications, vet, emergency contact, allergy and behaviour flags, belongings) that match the screen exactly, and work a care board listing everything still due across the building — each feeding and dose marked done, skipped or missed with who and when, and an alert if anything is unmarked past its cutoff. Vaccine gates check required vaccines at booking and again at check-in against the checkout date, warn or block, with any override reason logged. Warm neutral ground, one forest-green accent; today's header counts in-house, check-ins, check-outs and open runs.",
 "prompt_zh": "宠物寄养台一张网格管全场：犬舍为行、日期为列、每段住宿是舍内一条色块（满/今日入住/空闲色标）；容量按整段住宿最忙的一晚算，今晚有位但周六溢出的预订在下单时就被拒并点名满的那晚，绝不超卖；一间舍可住同窝多只到容量上限、未满仍算有位，一家人一单、每只狗一行；同屏批量打印门卡（喂食/用药/兽医/紧急联系人/过敏行为标记/随身物品）与屏幕完全一致，护理看板列全楼未完成事项，每次喂食喂药记完成/跳过/漏掉及经手人时间、过截止未标记就报警；疫苗在预订与入住时各查一次、按离店日判有效期，可警告或拦截、放行必须留理由。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Animal Friends OS（犬舍网格、按最忙夜算容量防超卖、门卡、护理看板超时报警、疫苗门禁）与 Alaga Kennel Board（房态色标、喂食喂药排班），2026-12-21 搜索核对要点后原创改写；https://animalfriendsos.com/os/kennel-software ；https://alaga.io/kennel-board"
}
```

## 2026-12-21 · 公开渠道同类收集第二轮（4 条进待验证区）

来源见各条 source（2026-12-21 搜索核对要点后原创改写，同类收集非原作摘录）；已与正式库及待验证区按 id 与场景+风格去重（陶艺窑炉与既有手作/追踪类、Risograph 与既有印刷/拼贴风落地页、眼镜加工与牙科排班/医生预约、日期范围选择器与既有选择控件均不同）。4 条留待后续轮次验证。added_at 统一记 2026-12-21T09:12:00+08:00。

#### 陶艺窑炉：烧制曲线+试片锥+开窑缺陷记录 (`mobile-pottery-kiln-firing-log`)

```json
{
 "id": "mobile-pottery-kiln-firing-log",
 "title": "陶艺窑炉：烧制曲线+试片锥+开窑缺陷记录",
 "category": "移动端App",
 "styles": [
  "窑炉日志",
  "烧制曲线",
  "作品阶段"
 ],
 "scenario": "社区陶艺工作室成员跟自己的作品从拉坯到开窑，要看懂一窑烧到哪、烧得对不对时",
 "prompt": "Design a mobile pottery kiln log where the piece, not the booking, is the core object. Each piece card carries form, clay body, wet and fired dimensions and a stage pipeline — greenware, bisque, glazed, finished — filterable by stage. A firing screen shows the schedule as editable ramp / hold / cool segments with the drawn temperature curve, target cone, peak temperature, total hours and estimated power cost from the kiln's rating; highlight the 520-620C quartz-inversion zone on the curve so a fast ramp through it reads as a risk, not a detail. The load plan is shelf by shelf, so a tall vase visibly cannot sit under a low shelf. During the firing, one tap timestamps a controller reading against the planned curve; after unloading, record witness-cone packs (how each of the three cones bent) and log defects per piece — crawled, pinholed, crazed — next to what came out right, so the next firing starts from evidence. Track element wear as firings and hours since the elements were changed, and flag when the same schedule starts running longer. Warm clay ground, one kiln-orange accent, tabular temperatures; state plainly that the app logs and plans, it does not control the kiln.",
 "prompt_zh": "陶艺窑炉日志以作品为核心：每件作品带器型/泥料/湿坯与烧成尺寸和阶段管线（生坯→素烧→上釉→成品）；烧制页把升温/保温/降温段画成温度曲线，标目标锥号、峰值温度、总时长与按功率估的电费，520–620°C 石英相变区在曲线上高亮、升太快一眼是风险；装窑按层规划、高瓶塞不进低层看得见；烧制中一键打点记录控制器读数对照计划曲线，开窑后记三支试片锥弯倒程度并逐件记缺陷（缩釉/针孔/开片）与烧对的部分；电热丝按更换后窑次与小时计磨损、同曲线越烧越久就提醒，并明说只记录不控窑。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Kiln Log（作品阶段、ramp/hold/cool 段与曲线、试片锥、开窑缺陷、电热丝磨损与电费、只记录不控窑）、GlazeCone（石英相变区、收缩尺寸、缺陷教练）与 fired up!（按层装窑、维护提醒），2026-12-21 搜索核对要点后原创改写；https://play.google.com/store/apps/details?id=com.coddykit.pottery ；https://appyonder.com/ios/app/glazecone-kiln-and-clay-log/id6840921195?country=mg ；https://yourfiredup.com/studios/wheel-and-classes"
}
```

#### Risograph 孔版印刷风：双色油墨套印错位落地页 (`landing-risograph-zine`)

```json
{
 "id": "landing-risograph-zine",
 "title": "Risograph 孔版印刷风：双色油墨套印错位落地页",
 "category": "落地页官网",
 "styles": [
  "Risograph",
  "套印错位",
  "半调网点"
 ],
 "scenario": "独立出版/市集/小厂牌做活动页，要像自印小报一样有手工印刷感而不是数字滤镜时",
 "prompt": "Design a landing page for an indie zine fair in a true risograph print style, not a filter over a normal site. Limit the whole page to two spot inks — fluorescent pink (#FF48B0) and federal blue (#3255A4) — on warm newsprint (#F4F0E6), never pure white and never a third hue or a smooth gradient. Every ink layer uses mix-blend-mode: multiply so overlaps overprint into a real third colour (pink over blue turns violet); never fake overlaps with opacity or hand-painted colours. Misregistration is deliberate and consistent: the second plate sits 2-3px off in one direction on display type and solid shapes, enough to read as print drift, never so much that type turns to mush. Photographs become halftone dot screens or duotones, flat areas carry a fine grain at 4-10% opacity, and tone comes from dot density, not gradients. Type: an ultra-heavy poster display face for headlines, a slab with typewriter flavour for listings; blue carries all body text (pink on paper fails contrast and is for plates, fringes and shapes only). Layout is hand-assembled — poster frames, bands rotated a few degrees, collaged images, centred and flush-left mixed on purpose — but the underlying grid stays deliberate, and forms and buttons stay simple and legible: texture lives in the decoration, never on top of text.",
 "prompt_zh": "Risograph 落地页是真印刷逻辑而非滤镜：全页只用荧光粉+联邦蓝两色专色油墨、暖新闻纸底不用纯白、不用第三色不用平滑渐变；所有墨层 mix-blend-mode: multiply 套印出真实第三色（粉压蓝变紫），不许用透明度或手涂假套印；错版故意且方向一致（展示字与色块偏 2–3px，像印刷漂移又不糊字）；照片转半调网点/双色调，平色带 4–10% 细颗粒，层次靠网点密度；超粗海报展示字+打字机味衬线正文，蓝字管全部正文、粉只做色版与装饰（粉字压纸对比度不够）；版面手工拼贴（海报框、斜几度的色带、居中与左对齐故意混排）但网格要讲究，表单按钮保持简单可读、纹理只在装饰不在文字上。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Laarpi Riso Zine（真实孔版色、半调、错版、海报版式）、freedesignmd Risograph 美学（2–3 专色、multiply 套印、2px 错位、4–10% 颗粒、表单保持可读）与 skilld risograph-zine 规则（粉不载字对比度、纸色非白），2026-12-21 搜索核对要点后原创改写；https://www.laarpi.com/styles/riso-zine ；https://freedesignmd.com/lexicon/risograph ；https://skilld.dev/gh/parthjadhav/app-store-screenshots/app-store-screenshots/-/style-prompts/14-risograph-zine.md"
}
```

#### 眼镜店加工台：处方不重抄+镜片质检+重做留痕 (`saas-optical-lab-job-board`)

```json
{
 "id": "saas-optical-lab-job-board",
 "title": "眼镜店加工台：处方不重抄+镜片质检+重做留痕",
 "category": "SaaS后台",
 "styles": [
  "加工工单",
  "处方质检",
  "重做追踪"
 ],
 "scenario": "眼镜店把一副眼镜从验光处方送外加工厂再到取镜，怕抄错轴位、怕逾期没人催时",
 "prompt": "Design an optical shop job console where every pair of glasses starts from the signed prescription record, so sphere / cylinder / axis / addition / prism per eye flow to the lab ticket unchanged — nobody retypes figures from a test card, and a swapped eye or wrong axis has nowhere to enter. The dispenser adds frame (model, colour, size), lens type, index, coatings and the counter measurements (PD, fitting height), takes the deposit, and sends the job to a named lab with its job reference. One status board carries every job by stage — Ordered, At Lab, Ready, Patient Notified, Picked Up — each card showing the promised date and time in stage; a card past its promised date turns red and counts as overdue, and chasing the lab is logged on the card (delay reason, what the lab said, new ETA, next follow-up date) instead of living in someone's memory. When the pair returns, QC checks the finished lenses on the lensmeter against the prescription and either passes it or opens a remake linked to the original job with reason and who pays — lab error, non-adapt, warranty — so the lab credit is claimable and the same lens is never ordered twice blind. Moving a job to Ready offers to message the patient; dispensing records fit adjustment and the balance paid. Clean clinical white, one deep-teal accent, prescription figures in tabular numerals with OD/OS never abbreviated away.",
 "prompt_zh": "眼镜加工台每副眼镜都从已签处方记录开单：双眼球镜/柱镜/轴位/下加光/棱镜原样流到加工单、没人从验光卡重抄，抄错轴位左右眼互换无处发生；配镜师加镜框（型号/颜色/尺寸）、镜片类型折射率镀膜与柜台测量（瞳距、瞳高），收订金后发给指定加工厂并记工单号；一张状态看板按阶段管全部工单（已下单/加工中/已到店/已通知/已取镜），每卡显示承诺日期与停留时长、逾期变红计数，催厂记录写在卡上（延误原因/厂家说法/新 ETA/下次跟进日）不靠记性；回店先上焦度计按处方质检，通过才通知取镜，不通过开与原单关联的重做单并记原因与谁付费（厂家错/不适应/保修），厂家抵扣可索赔、同镜片不会盲目重订；到店可一键通知顾客，取镜记调校与尾款。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Got2（处方拉入、状态看板五阶段、逾期变红、催厂日志、保修重做关联原单）、GullySystem（处方不重抄、焦度计质检、重做留痕索赔）与 DeciCore Lenswold（PD/瞳高、QC、重做谁付费），2026-12-21 搜索核对要点后原创改写；https://got2.cloud/sales ；https://www.gullysystem.com/product/optical-store-management-software ；https://www.decicore.dev/industries/optical-shop/"
}
```

#### 日期范围选择器：预设栏+悬停预览+时区明示 (`detail-date-range-picker`)

```json
{
 "id": "detail-date-range-picker",
 "title": "日期范围选择器：预设栏+悬停预览+时区明示",
 "category": "细节优化",
 "styles": [
  "日期范围",
  "预设",
  "键盘可达"
 ],
 "scenario": "后台报表/预订流里选日期区间，用户多半点预设、偶尔自选且怕时区算错一天时",
 "prompt": "Design a date-range picker for an analytics dashboard that treats presets as the primary path, not an afterthought: a left rail of relative presets (Today, Yesterday, Last 7 days, Last 30 days, Month to date, Last month, Custom) where one click applies and closes, and each preset's meaning is explicit — 'Last 7 days' includes today, counted in the organisation timezone, which is named in a small timezone pill under the calendar instead of silently assumed. Custom selection shows two synchronised months side by side, each a fixed 6-row grid so the popover height never jumps between months; first click sets the start and clears the end, hovering previews the span in a lighter fill that must not look confirmed, and a second click before the start swaps the pair rather than erroring. Two text inputs above the grid stay in sync both ways — clicking updates the fields, typing a valid date moves the highlight — and the trigger summarises the active range in natural language ('Last 30 days: Sep 7 - Oct 6') instead of raw ambiguous dates. Disabled dates (future, blackout, outside the window) are visibly distinct from out-of-month days, keep aria-disabled with a reason, and a range may not silently cross a blackout. Keyboard is complete: roving tabindex, arrows by day and week, PageUp/PageDown by month, Enter to select, and an aria-live region narrates each step. On mobile the popover becomes a full-height bottom sheet: preset pills scroll horizontally on top, one vertically scrolling month grid below, 44px touch targets, no hover preview pretence.",
 "prompt_zh": "日期范围选择器把预设当主路径：左侧预设栏（今天/昨天/近 7 天/近 30 天/本月至今/上月/自定义）一键应用即关闭，且每个预设口径明示——「近 7 天」含今天、按组织时区算，时区写在日历下方小标签里不默默假设；自选时双月并排同步、每格固定 6 行使弹层高度不跳，首击定开始并清结束、悬停用浅色预览区间且不能像已确认、第二击点在开始之前自动交换不报错；上方两个文本框双向同步（点选更新输入、输入合法日期高亮跟着走），触发器用自然语言汇总（「近 30 天：9月7日–10月6日」）不用含糊裸日期；禁用日（未来/黑名单/超窗）与非本月日长得不一样、带 aria-disabled 与原因，区间不能悄悄跨过黑名单日；键盘完整（roving tabindex、方向键按日/周、PageUp/Down 按月、Enter 选定、aria-live 播报每步）；移动端变全高底部抽屉：顶部预设横滑、单月纵向滚动、44px 触控目标、不假装有悬停预览。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-21T09:12:00+08:00",
 "source": "同类收集，非原作摘录：builtux 日期范围 UX（预设栏一键、双月悬停填充、时区标签、自然语言触发器、移动端抽屉）、techinterview（悬停预览状态机、反选交换、预设含今天口径、禁用日）与 JSBits（固定 6×7 网格、键盘映射、aria-live），2026-12-21 搜索核对要点后原创改写；https://builtux.com/date-range-picker-ux-b2b-saas-calendar-guide-2026/ ；https://www.techinterview.org/post/3233475319/build-date-range-picker-with-presets/ ；https://www.jsbits.com/frontend-design/design-a-date-range-picker"
}
```

## 2026-12-22 · 公开渠道收集（每日轮次）

来源：web 搜索公开渠道产品/流程说明页，提示词按要点原创改写，标注「同类收集，非原作摘录」。去重：养蜂蜂箱巡检、鱼缸水质日志与待验证存量同场景已弃选；以下 4 条与正式库及待验证区无同场景同风格重复。

#### 帆船赛裁判台：起航信号序列+OCS+修正时间 (`mobile-sailing-regatta-committee`)

```json
{
 "id": "mobile-sailing-regatta-committee",
 "title": "帆船赛裁判台：起航信号序列+OCS+修正时间",
 "category": "移动端App",
 "styles": [
  "帆船赛",
  "裁判",
  "倒计时"
 ],
 "scenario": "俱乐部帆船赛裁判船上跑起航、记冲线并当场出修正成绩时",
 "prompt": "Design a sailing regatta race-committee app for a phone on the committee boat, readable in glare with wet hands. The start screen runs the RRS Rule 26 sequence as one huge countdown (5-4-1-0, or 3-2-1-0 for club racing) with the class flag and preparatory flag (P / I / Z / U / Black) shown as the actual flag to raise or lower at each signal, sound cues, and one-tap postpone and recall; a multi-class grid shows each fleet LIVE / NEXT / DONE so two starts never collide. Before the gun, tap boats that are OCS; an X-flag individual recall auto-scores them, a general recall resets the sequence and logs the cause boats. Finishing is one tap per boat as it crosses, with undo for a mistaken tap and editable finish times afterwards; elapsed time converts instantly to corrected time under the series handicap (PHRF time-on-time or time-on-distance, IRC/ORC factor, Portsmouth Yardstick, or scratch), and scoring penalties (OCS, DNF, DSQ, RAF, redress) apply from a picker while keeping the finish position for the record. Series view: low-point standings with configurable discards and RRS tie-breaks, sign-on list so DNC/DNS score correctly, protest deadline computed from the last finish, and a timestamped committee log exportable as PDF for the protest room. State plainly that phone GPS flags possible early starts for the race officer to confirm — the flags on the committee boat govern, the app does not decide.",
 "prompt_zh": "帆船赛裁判台为裁判船上强光湿手而做：起航屏是巨大的 RRS 26 倒计时（5-4-1-0 或俱乐部 3-2-1-0），每声信号显示该升/降的级别旗与预备旗（P/I/Z/U/黑旗）实物图样+声响，一键延期与召回，多级别网格标 LIVE/NEXT/DONE 防两场起航撞车；鸣枪前点选抢航（OCS）船，X 旗个别召回自动计分、全面召回重置序列并记肇事船；冲线一船一拍、误拍可撤销、赛后可改冲线时间，实际用时即时按系列让分制换算修正时间（PHRF 时对时/时对距、IRC/ORC 系数、朴茨茅斯让分或无让分），判罚（OCS/DNF/DSQ/RAF/救济）从选择器套用且保留冲线名次备查；系列视图：低分制总分+可配弃赛+RRS 平分裁决、签到名单使 DNC/DNS 计分正确、抗议截止按最后一船冲线推算、带时间戳的裁判日志可导出 PDF 交抗议室，并明说手机 GPS 只提示疑似抢航供裁判确认、裁判船旗号为准、App 不做裁决。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-22T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Sail Command（Rule 26 序列与预备旗、个别/全面召回、判罚集、裁判日志 PDF、修正时间即时算）、Regatta Score（OCS 点选、冲线点记、多种让分修正）与 VesselSOS Racing（GPS 只标记不裁决、抗议截止、签到计人），2026-12-22 搜索核对要点后原创改写；https://www.sailcommand.com/features ；https://apps.apple.com/iq/app/regatta-score/id979994804 ；https://racing.vesselsos.com/sailing-race-tracking-app/"
}
```

#### 黑胶压片厂：母盘→电镀→试压签核→量产 (`saas-vinyl-pressing-plant`)

```json
{
 "id": "saas-vinyl-pressing-plant",
 "title": "黑胶压片厂：母盘→电镀→试压签核→量产",
 "category": "SaaS后台",
 "styles": [
  "黑胶",
  "制造",
  "签核门"
 ],
 "scenario": "独立厂牌盯一张唱片从母带到出货、怕试压没签核就量产时",
 "prompt": "Design a vinyl pressing plant order console where a release moves through gated stages and cannot skip the gate that protects it: Master received (side breaks, running order, label copy checked against the audio), Cutting (lacquer or DMM, matrix numbers for each side recorded as they will appear in the dead wax), Galvanics (father → mother → stamper per side, each stamper inspected, trimmed, centre-punched and given a press-count life of roughly 1,000-1,500 records with a warning as it approaches the limit), Test pressing, Printing, Pressing, QC, Packing. The test-pressing stage is a hard gate: a small run from the production stampers ships to the artist, who signs off in the console on sound, track order and surface noise — full pressing stays locked until that written approval lands, and a rejection loops back to cutting or galvanics with the reason attached, never just a status change. Pressing shows copies pressed vs ordered, colour recipe and puck weight, in-line QC sampling with defect types (non-fill, stitching, off-centre label, warped) counted per batch, and reject rate against the plant threshold. Stamper archive: every stamper stored by catalogue number so a repress can skip cutting and galvanics if the metal is still sound, with its remaining life stated before anyone promises a repress date. Artist view is the same timeline read-only with honest stage ETAs; plant view adds machine schedule and which job is blocking which press. Warm black-and-label-cream look, catalogue and matrix numbers in tabular mono.",
 "prompt_zh": "黑胶压片厂订单台让一张唱片走带门禁的阶段、跳不过保护它的那道门：母带接收（分面/曲序/标贴文案与音频核对）、刻纹（漆盘或 DMM、每面矩阵号按将出现在死蜡区的样子记录）、电镀（每面 father→mother→stamper，压模逐个检验/修边/冲中孔并记约 1000–1500 张的寿命、接近上限预警）、试压、印刷、压制、质检、包装；试压是硬门禁：用生产压模小批量压出寄艺人，艺人在台内签核音质/曲序/底噪——书面批准落地前量产保持锁定，驳回带原因退回刻纹或电镀、不是只改个状态；压制页显示已压/订购数、颜色配方与料饼克重、在线抽检缺陷分类计数（填充不良/针脚纹/标贴偏心/翘曲）与批次不良率对阈值；压模档案按目录号存放，金属仍完好时再版可跳过刻纹电镀、且先报剩余寿命再许诺再版日期；艺人视图是同一时间线只读版+诚实阶段 ETA，厂方视图加机器排程与哪单堵着哪台压机，暖黑+标贴奶油色、目录号矩阵号等宽字体。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-22T08:10:00+08:00",
 "source": "同类收集，非原作摘录：DiscSnap（刻纹/电镀 father-mother-stamper/压模寿命约 1000–1500/料饼）、AFG Record Manufacturing（九步流程、试压书面批准后才量产、压模按目录号归档再版）与 HOT WAX（5 张试压签核、在线质检），2026-12-22 搜索核对要点后原创改写；https://discsnap.com/blog/how-vinyl-record-pressing-plants-work/ ；https://afgmediacompany.com/process/ ；https://www.hotwaxmusic.com/pages/faq"
}
```

#### 桌游咖啡馆：桌位与游戏副本一起订 (`saas-board-game-cafe`)

```json
{
 "id": "saas-board-game-cafe",
 "title": "桌游咖啡馆：桌位与游戏副本一起订",
 "category": "SaaS后台",
 "styles": [
  "桌游",
  "预订",
  "副本库存"
 ],
 "scenario": "桌游馆周五晚桌位、游戏副本、计时收费与会员时长一起管时",
 "prompt": "Design a board game cafe console where a booking reserves two scarce things at once: a table that fits the party and the actual physical copies of the games they came for. The floor plan is live — tables with min/max covers, walk-in tables held back, a few clear-down minutes between visits, and an event occupying its tables — and the booking flow assigns the best-fit table (a pair never lands on the eight-player wargames table) while holding each chosen game against copy-level inventory, so the box is on the table when they sit down and nobody else can book that copy. The library imports from BoardGameGeek or a spreadsheet and tracks every copy: condition, missing pieces flagged, ready-for-tonight state; a finder recommends by party size, play time, complexity and mood from copies actually free. Lending runs two ways: QR label on each box for an unattended shelf (scan to borrow, scan to return) or a five-minute code on the visitor phone that staff scan at a manned desk, with loan length fitted to the game's own playing time so a filler returns long before a four-hour epic. Table time is the bill: per-person hourly or fixed-length pricing shown before paying, drinks added to the tab from the table, split bills, memberships with included hours and low-balance warnings, deposits or a saved card only from the group size where no-shows start to hurt — and billing keeps working offline. Tonight view: arrivals, waitlist, games due back, tables overstaying.",
 "prompt_zh": "桌游咖啡馆台一次预订锁两样稀缺资源：装得下这伙人的桌位，和他们专程来玩的游戏实物副本；平面图实时（每桌最少/最多人数、留给散客的桌、两场之间留收桌分钟、活动占用其桌位），预订自动配最合适的桌（两人不会坐上八人战棋桌）并按副本级库存留游戏、盒子到店就在桌上且别人订不到那一盒；游戏库从 BoardGameGeek 或表格导入、逐副本跟踪（品相、缺件标记、今晚可用态），推荐器按人数/时长/复杂度/心情从真正空闲的副本里挑；借阅两种模式：无人货架每盒 QR 标签扫借扫还，或有人柜台用访客手机上五分钟有效的码由店员扫码交接，借期按游戏本身时长定、毛线游戏远早于四小时大作归还；桌时即账单：按人小时或固定时长价下单前明示、桌边点单入账、可拆账、会员含时长与低余额提醒、押金或预授权只从爽约开始疼的人数起收，且断网计费照常；今晚视图：到店名单、候补、待归还游戏、超时桌位。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-22T08:10:00+08:00",
 "source": "同类收集，非原作摘录：BookingNinja/BoardSheep（桌位+游戏副本一起订、最适桌分配、桌边点单）、Ludoya（平面图订桌、QR 标签/柜台码两种借阅、借期按游戏时长）与 CafeTimer/SWAA（桌时计费离线、会员时长），2026-12-22 搜索核对要点后原创改写；https://bookingninja.io/industry/board-game-cafes ；https://www.ludoya.com/for/venues ；https://boardgamecafe.swaa.life/"
}
```

#### 腕表维修台：机芯档案+校表仪读数+零件等待 (`saas-watch-repair-bench`)

```json
{
 "id": "saas-watch-repair-bench",
 "title": "腕表维修台：机芯档案+校表仪读数+零件等待",
 "category": "SaaS后台",
 "styles": [
  "腕表维修",
  "工单",
  "读数"
 ],
 "scenario": "独立制表师管数周的保养单、怕零件等待期客户没消息时",
 "prompt": "Design a watch repair bench console built around the timepiece, not the ticket: every watch is a permanent record keyed by brand, reference, calibre and serial number, so a returning piece shows its full service history across visits — movement services, gaskets, crowns, crystals, timing readings — before anyone quotes. Intake captures condition photos (dial, case-back, movement, bracelet), box and papers, accessories handed over and the customer's sign-off, and prints a ticket and tag for the bag. The job board moves through Received, Diagnosing, Awaiting Estimate Approval, In Progress, Waiting Parts, Testing, Ready, Collected, with the estimate approved from the customer's phone and bench phases (disassembly, cleaning, reassembly, regulation, water test) logged as dated checklist notes under the job, so a multi-week overhaul never goes quiet — status texts go out at each stage change with a tracking link. Timing-machine readings are first-class fields, not notes: rate, amplitude, beat error and pressure-test result recorded before and after service, compared visit over visit, and printed on the pickup certificate; a watch cannot move to Ready until final QC readings are entered. Parts are tied to the job and cross-referenced by calibre (mainspring, gasket set, crown), with supplier lead times, overdue parts flagged, and the customer notified the moment a part arrives. Each watchmaker has a bench queue balancing quick battery jobs against complex overhauls; warranty end date per service, and a warranty return opens linked to the original job. Quiet bench look: warm off-white, one deep green accent, serials and readings in tabular mono.",
 "prompt_zh": "腕表维修台以表为核心而非工单：每只表是按品牌/型号/机芯/序列号建的永久档案，回头表报价前先看到跨次完整保养史（机芯保养、防水圈、表冠、表镜、校表读数）；收表拍品相照（表盘/底盖/机芯/表带）、记盒证与随附配件、客户签收，打印工单与袋签；工单看板走已接收→诊断中→待估价确认→维修中→等零件→测试中→可取→已取，估价由客户手机确认，台面工序（拆解/清洗/组装/调校/防水测试）作为带日期的清单笔记记在单下、数周大保养不冷场，每次状态变化发短信+查询链接；校表仪读数是一等字段不是备注：日差、摆幅、偏振、压力测试结果保养前后各记一次、跨次对比、打印在取表证书上，未录最终质检读数不能进可取；零件绑工单并按机芯交叉索引（发条、防水圈套装、表冠），记供应商交期、逾期零件标红、零件一到立刻通知客户；每位制表师有自己的台面队列平衡换电池快单与复杂大保养，每次保养记保修截止、保修返修开单关联原单；安静工作台风：暖米白+一抹深绿、序列号与读数等宽字体。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-22T08:10:00+08:00",
 "source": "同类收集，非原作摘录：RepairTree（固定状态流、台面工序日志、校表/防水读数上证书、零件到货通知）、Horvanta（序列号/校表质检读数/盒证、估价手机确认）与 Wollopit（按序列号保养史、等零件阶段、保修关联），2026-12-22 搜索核对要点后原创改写；https://repairtree.app/watch-repair ；https://horvanta.com/ ；https://wollopit.com.au/for/watchmakers/"
}
```

## 2026-12-22 · 公开渠道收集（每日轮次·第二轮）

来源：web 搜索公开渠道设计指南/产品说明页，提示词按要点原创改写，标注「同类收集，非原作摘录」。去重：与正式库及待验证区无同场景同风格重复（拖拽键盘替代与 spt-drag-6 拖拽类型集角度不同，已在条目内注明）。

#### 禁用按钮要说明原因：隐藏/禁用/可点报错三选一 (`detail-disabled-reason`)

```json
{
 "added_at": "2026-12-22T09:12:00+08:00",
 "category": "细节优化",
 "id": "detail-disabled-reason",
 "prompt": "Design the unavailable-action pattern for a SaaS console so a greyed-out button is never a dead end. Decide per action, in this order: if this role can never do it here, hide it entirely (a viewer never sees Delete); if it is blocked only by something unfilled, keep Save / Submit / Next enabled and explain on click — highlight the missing fields, move focus to the first one, never disable a submit until the form is valid; if it is blocked by record status, selection or plan, show it visibly disabled in a muted version of its own colour (not faint grey that fails contrast) with the reason in visible text next to it, not only in a tooltip — a disabled button cannot take keyboard focus and touch users cannot hover, so tooltip-only reasons are unreachable. The reason says what unlocks it and offers the path: 'Requires the Billing admin role — Request access', 'Select at least one row to export', 'Available on the Team plan — Compare plans'. While an action is running, disable it to prevent double submission and label the progress. For a whole screen outside the user's reach, show a permission empty state naming the required permission (generic 'Access denied' only when naming it would leak something sensitive) with a way back. Read-only values that can never change render as plain text, not as disabled inputs pretending they might unlock.",
 "prompt_zh": "不可用操作三选一不留死胡同：此角色永远做不了的直接隐藏（只读用户不见删除）；只差没填完的保持保存/提交可点、点击时高亮缺项并把焦点移到第一个，绝不禁用到表单合法为止；被记录状态/未选中/套餐挡住的才显示禁用，用自身颜色的降饱和版而非看不清的浅灰，原因写成按钮旁的可见文字而非只藏 tooltip（禁用按钮拿不到键盘焦点、触屏不能悬停，tooltip 等于没写），且写清什么能解锁并给出路径（需账单管理员—申请权限/至少选一行才能导出/团队版可用—对比套餐）；执行中禁用防重复提交并标进度；整屏无权限给权限空状态写明所需权限（会泄密才用泛化的无权访问）并留返回路；永远改不了的值渲染成纯文本、不装成可能解锁的禁用输入框。",
 "scenario": "后台里按钮因权限、套餐、状态或未填完而不可用，用户对着灰按钮猜原因时",
 "source": "同类收集，非原作摘录：Fernando Ruiz 角色/权限 UI（隐藏 vs 禁用、解释原因、敏感时泛化）、IFS Helix 禁用动作指南（提交保持可点、原因写在旁、tooltip 不可达）与 Certara 设计系统 inactive states（保持可点优先、只读文本 vs 隐藏），2026-12-22 搜索核对要点后原创改写；https://www.fernandoux.com/en/wiki/techniques/identity-roles-states/ ；https://ifs-helix.supernova-docs.io/latest/guidelines/disabling-actions-GUkHEiIH ；https://certara-ds.web.app/guidelines/state-management/",
 "styles": [
  "禁用态",
  "权限",
  "可达性"
 ],
 "title": "禁用按钮要说明原因：隐藏/禁用/可点报错三选一",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 拖拽必须有键盘替代：抓取-移动-放下+播报 (`detail-drag-keyboard-alt`)

```json
{
 "added_at": "2026-12-22T09:12:00+08:00",
 "category": "细节优化",
 "id": "detail-drag-keyboard-alt",
 "prompt": "Design drag-and-drop reordering for a kanban board and a sortable list where dragging is an enhancement, never the only way. Pointer users drag with a clear drop indicator and the other items shifting to preview the landing slot. Keyboard users get a grab-and-move model on the same reorder function: each item is focusable, Space or Enter grabs it (visually lifted, with a short hint 'Arrow keys to move, Space to drop, Escape to cancel'), arrows move it one position or one column at a time, Space drops, Escape restores the original index exactly. A polite aria-live region announces the whole cycle in short phrases — 'Grabbed Deploy to staging', 'Position 3 of 7', 'Dropped at position 3', 'Move cancelled, back to position 5' — because without announcements a keyboard move is blind; do not rely on the deprecated aria-grabbed / aria-dropeffect. For long lists and cross-container moves also offer a 'Move to…' menu (top, bottom, specific column) so nobody needs nine arrow presses, and a single-pointer click-to-pick-up, click-to-place alternative for users who cannot sustain a drag (WCAG 2.5.7). Drag handles are at least 24px, focus stays on the moved item after drop, and the new order saves once on drop, not on every arrow press. Note: differs from spt-drag-6 (the six drag pattern types) — this is the accessible alternative every drag needs.",
 "prompt_zh": "拖拽只是增强、不能是唯一路径：指针拖有落点指示线、其他项让位预览落点；键盘走同一排序函数的抓取-移动模型——每项可聚焦，空格/回车抓起（视觉抬起+短提示「方向键移动、空格放下、Esc 取消」），方向键逐位/逐列移动，空格放下，Esc 精确还原原位；aria-live 礼貌播报全程短句（已抓取/第 3 位共 7 位/已放下/已取消回第 5 位），不用已废弃的 aria-grabbed/aria-dropeffect；长列表与跨容器另给「移动到…」菜单（置顶/置底/指定列）免得连按九次方向键，并给点选-点放的单指针替代照顾拖不住的用户（WCAG 2.5.7）；拖拽手柄至少 24px，放下后焦点留在被移动项上，顺序只在放下时保存一次而非每按一次方向键存一次。与 spt-drag-6（拖拽六种类型）不同，这是每个拖拽都该配的无障碍替代。",
 "scenario": "看板/列表靠拖拽排序或跨列移动，键盘与读屏用户被挡在门外时",
 "source": "同类收集，非原作摘录：Modern Framework Accessibility 键盘拖拽替代（抓取-移动状态机、播报短句、Move to 菜单、WCAG 2.5.7）与 Accessible Drag and Drop States（aria-grabbed/dropeffect 已废弃、双模式排序），2026-12-22 搜索核对要点后原创改写；https://www.modern-framework-accessibility.com/core-accessibility-principles-for-modern-frameworks/keyboard-navigation-patterns-for-modals/keyboard-accessible-drag-and-drop-alternatives/ ；https://html.xicae.org/accessible-trees-role-tree/accessible-drag-and-drop-states-aria-dropeffect/",
 "styles": [
  "拖拽",
  "键盘",
  "无障碍"
 ],
 "title": "拖拽必须有键盘替代：抓取-移动-放下+播报",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 返回列表回到原地：条目锚点而非像素偏移 (`detail-scroll-restoration-anchor`)

```json
{
 "added_at": "2026-12-22T09:12:00+08:00",
 "category": "细节优化",
 "id": "detail-scroll-restoration-anchor",
 "prompt": "Design list-to-detail navigation that returns the user to exactly where they left, in a long or infinitely scrolling list. Do not store a pixel offset: in an infinite list the document height on return is never what it was, so an 18,400px offset restores nothing. Instead capture an item anchor when leaving — the stable id of the first partly visible item plus its offset from the viewport top — and store it on the history entry being left, not in a global. On Back, restore the already-loaded pages (or fetch a window around the anchor), render, then position the anchored item at its old offset in one jump with no visible scroll animation and no flash of the top of the list; briefly highlight the item the user came back from so the eye re-lands. Forward navigation to a fresh page still starts at the top, and a breadcrumb or tab tap is a new navigation, not a restoration. If the anchored item was deleted or filtered out meanwhile, land on its nearest surviving neighbour and say so in a small notice rather than silently dumping the user at the top. Filters, sort order, loaded page count and the list's own scroll container state all come back with the position; images reserve their aspect-ratio space so late loading does not shove the restored position away. On iOS Safari, pick one mechanism — let bfcache restore, or manual restoration from history state — never both fighting, and save on pagehide, not beforeunload.",
 "prompt_zh": "列表进详情再返回要回到原地：不存像素偏移（无限列表返回时文档高度早变了，18400px 偏移什么也恢复不了），离开时存条目锚点——视口顶部第一个半露条目的稳定 id+它距视口顶的偏移，存在正离开的那个历史条目上而非全局变量；返回时先恢复已加载页（或按锚点取一窗数据）、渲染完再一次性把锚点条目放回原偏移，无可见滚动动画、不闪列表顶部，并短暂高亮刚回来的那条让眼睛落点；前进到新页仍从顶部开始，面包屑/标签点击算新导航不恢复；锚点条目已被删或被筛选掉时落到最近的存活邻居并小字说明，不默默把人扔回顶部；筛选、排序、已加载页数与列表自身滚动容器状态随位置一起回来，图片预留宽高比空间防迟到加载把恢复位置顶走；iOS Safari 只选一种机制（bfcache 恢复或手动按 history state 恢复）不许两边打架，保存时机用 pagehide 不用 beforeunload。",
 "scenario": "长列表/无限滚动点进详情再返回，用户被扔回顶部要重新找时",
 "source": "同类收集，非原作摘录：Frontend Routing 无限列表滚动恢复（条目锚点 id+偏移、存历史条目、删了优雅降级）与 iOS Safari 返回滚动恢复（bfcache 与手动恢复二选一、pagehide 保存、虚拟列表存首个可见项 key），2026-12-22 搜索核对要点后原创改写；https://www.frontend-routing.com/history-api-state-management/scroll-restoration-strategies/scroll-restoration-in-infinite-scroll-lists/ ；https://dev.to/driftstack/ios-safari-back-button-scroll-restoration-why-it-lands-in-the-wrong-place-and-how-to-test-it-26ee",
 "styles": [
  "滚动恢复",
  "列表详情",
  "导航"
 ],
 "title": "返回列表回到原地：条目锚点而非像素偏移",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 密室逃脱中控：多房同盯+分级提示+复位清单 (`saas-escape-room-gamemaster`)

```json
{
 "added_at": "2026-12-22T09:12:00+08:00",
 "category": "SaaS后台",
 "id": "saas-escape-room-gamemaster",
 "prompt": "Design an escape room gamemaster console where one operator runs several rooms from a single screen. The wall view shows every live room as a tile: countdown, current objective in the room's puzzle sequence, hints used, camera thumbnail, and a pace indicator against the room's typical solve curve so a team that is stuck glows before they ask. Opening a room gives the control surface: pause / add time, send a hint from the scripted three levels per puzzle (nudge, direction, near-answer — the level chosen is logged, and hints arrive on the in-room screen in-world, not as a voice from the ceiling), free-text hint, trigger props and doors, switch scenes, lighting and audio, and a one-tap recover that returns the room to a known-good state when a prop misfires. Auto-hint rules can fire after a configurable stuck timeout, but the GM sees and can veto the countdown to it. Before the game the console shows who is coming — first-timers, birthday, regulars, waiver and payment status, sensory warnings from the booking — and after it, the reset checklist with photo references per prop, ticked step by step, with reset errors logged; the next booking cannot check in until reset is signed off. Results feed the leaderboard (official time, hints, escape rate per room) and the team's completion message. Dark control-room look, timers in tabular mono, alarm states impossible to miss but never flashing at players.",
 "prompt_zh": "密室中控让一个 GM 一屏盯多间房：墙面视图每间房一张瓦片（倒计时、当前谜题进度、已用提示、监控缩略图、与该房典型解题曲线的节奏对比，卡住的队伍在开口求助前先亮起来）；点开一间房是控制面：暂停/加时、按每道谜题预设三级发提示（轻推/指方向/近答案，选哪级留痕，提示以世界观内的方式出现在房内屏幕而非天花板广播）、自由文本提示、触发机关与门、切场景灯光音效，机关抽风时一键恢复到已知良好状态；自动提示可在卡住超时后触发但 GM 看得见倒计时且能否决；开场前显示来客画像（首刷/生日/老玩家、免责与付款状态、预订时的感官警告），结束后是带实物照片参照的复位清单逐步勾选、复位错误留痕，复位未签核下一场不能签到；成绩进排行榜（官方用时/提示数/各房逃脱率）并生成队伍完成消息；深色中控风、计时等宽字体、告警状态绝不漏看但绝不闪给玩家看。",
 "scenario": "密室店一个 GM 同时盯几间房、发提示、控机关并在场次间复位时",
 "source": "同类收集，非原作摘录：Drawbridge（GM 一屏多房、目标与提示、自动提示超时、复位清单带照片、逃脱率）、EscapeMVP（GM Console 来客画像、房内屏计时/提示/场景）与 DeciCore LockStep（每谜题三级预设提示、复位清单、排行榜官方用时），2026-12-22 搜索核对要点后原创改写；https://www.drawbridgesolutions.com/features ；https://www.escapemvp.com/ ；https://www.decicore.dev/industries/escape-room/",
 "styles": [
  "密室",
  "中控",
  "倒计时"
 ],
 "title": "密室逃脱中控：多房同盯+分级提示+复位清单",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```

#### 速通分段计时器：PB 差值+金段+最佳总和 (`game-speedrun-split-timer`)

```json
{
 "added_at": "2026-12-22T09:12:00+08:00",
 "category": "游戏娱乐",
 "id": "game-speedrun-split-timer",
 "prompt": "Design a speedrun split timer overlay, narrow enough to sit beside the game on stream. The header names the game and category; below, the split list shows each named segment with its cumulative split time and a delta against the personal best at the same point — negative and green when ahead, positive and red when behind, brighter when time was gained or lost on that segment, paler when still ahead but bleeding — with the sign always printed so colour is never the only cue. A segment faster than the best ever is a gold split, starred and labelled, and golds are kept even if the run is reset. The footer carries the numbers runners actually decide on: Sum of Best (every best segment added up, the run already proven piece by piece), Best Possible Time updating live (current time plus best segments for everything left, so mid-run you know if PB is still on), possible time save (PB minus Sum of Best), attempt count, and previous-segment delta. Controls are hotkeys first — Space start/split, Backspace undo, S skip a missed split, P pause, R reset — ignored while typing in a field, with undo and skip never corrupting the comparison. Splits import and export as LiveSplit .lss (names, PB splits, best segments, attempts) and a finished run beating PB becomes the new PB only after confirmation. The running clock is huge tabular mono; while a segment runs past its comparison the delta appears live so the loss is visible before the split. State plainly it is a browser timer, not frame-timed verification for submissions.",
 "prompt_zh": "速通分段计时叠加层窄到能贴在直播画面旁：顶部游戏名+类别，下方分段列表每段显示累计时间与同点对 PB 的差值——领先负数绿、落后正数红，本段赚了/亏了颜色更亮、还领先但在亏则更淡，且符号永远印出来不只靠颜色；比历史最佳还快的段是金段、打星标注，重置这把也保留金段；底部是玩家真正拿来做决定的数：最佳总和（每段最佳相加、已逐段证明能跑出的成绩）、实时更新的最佳可能成绩（当前用时+剩余各段最佳，中途就知道 PB 还有没有戏）、可省时间（PB 减最佳总和）、尝试次数、上段差值；操作以快捷键为先（空格开始/分段、退格撤销、S 跳过漏按段、P 暂停、R 重置），在输入框打字时不触发，撤销与跳过不弄坏对比基准；分段可导入导出 LiveSplit .lss（段名/PB 分段/最佳段/尝试数），跑完破 PB 须确认后才成为新 PB；运行中时钟是巨大的等宽数字，本段超时对比基准时差值实时出现、不用等分段才看见亏损；并明说这是浏览器计时、不是提交成绩用的逐帧验证。",
 "scenario": "速通玩家直播刷 PB，要一眼看清领先落后与这把还有没有戏时",
 "source": "同类收集，非原作摘录：top10k 速通计时（差值四色含义、金段、最佳总和/最佳可能成绩、.lss 导入导出、非逐帧验证声明）、Galaxy of Tools（快捷键、上一段差值）与 Splitmark（符号不只靠颜色、撤销/跳过键位、金段重置保留），2026-12-22 搜索核对要点后原创改写；https://top10k.com/tool/speedrun-timer ；https://galaxyoftools.com/speedrun-timer/ ；https://videogamesrecordse.com/timer/",
 "styles": [
  "速通",
  "计时器",
  "直播叠加"
 ],
 "title": "速通分段计时器：PB 差值+金段+最佳总和",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ]
}
```


## 2026-12-23 · 公开渠道同类收集（本轮 4 条）

#### 高尔夫开球表：一个表接住所有预订渠道 (`saas-golf-tee-sheet`)

```json
{
 "id": "saas-golf-tee-sheet",
 "title": "高尔夫开球表：一个表接住所有预订渠道",
 "category": "SaaS后台",
 "styles": [
  "高尔夫",
  "预订",
  "开球表"
 ],
 "scenario": "高尔夫球场前台同时接会员 App、访客网页、散客、抽签与团体包场预订、不能超卖时",
 "prompt": "Design a golf tee sheet that is one sheet for every way a tee time gets booked: member app, public booking page, walk-up at the counter, phone, lottery draw and society block all create the same booking row, hold capacity in the same transaction and post to the same ledger, so the sheet cannot oversell and green fees need no re-keying. The operational view is built for a busy counter: time rows at the course interval (e.g. every 8 minutes) with up to four player slots each, drag a group to move or swap it with every staff screen updating live, and slot identity includes course, date, time and starting hole so shotgun, crossover and two-tee starts are real patterns, not workarounds. Each player shows member/guest/walk-up type with colour codes, paid / checked-in / no-show status, walking-or-riding toggle with cart fees calculated automatically, and booking rules keyed to membership category (who may book, how far ahead, how many guests, at what price). A cancelled slot is offered to the waitlist automatically with SMS/email alerts; frost delays and maintenance windows publish the new start time to staff and members together and count confirmed bookings before it. Starter view adds pace-of-play tracking and a printable sheet; rain checks, deposits and no-show charges follow the stated cancellation policy. Show occupancy and revenue per tee time without leaving the sheet.",
 "prompt_zh": "高尔夫开球表：会员 App/访客页/散客/电话/抽签/团体包场全进同一张表、同一事务占位不超卖；前台可拖拽移组实时同步，槽位含起始洞支持散弹/双发球台开球，会员类别决定预订窗口与价格，取消自动递补候补，霜冻延迟同步通知并统计受影响预订。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Links Meridian 高尔夫开球表（一个表接住所有渠道、槽位含起始洞、霜冻延迟、候补递补）、Lightspeed Golf（会员类别规则、On Deck 候补、节奏跟踪）与 TeeOps（付费/签到/爽约状态、拖拽移组带付款、出发员打印表），2026-12-23 搜索核对要点后原创改写；https://linksmeridian.com/golf-tee-sheet-software ；https://www.lightspeedhq.com/golf/tee-sheet/ ；https://www.teeopsgolf.com/platform/"
}
```

#### 露营地营位地图：真实布局选位+防重复预订 (`saas-campground-site-map`)

```json
{
 "id": "saas-campground-site-map",
 "title": "露营地营位地图：真实布局选位+防重复预订",
 "category": "SaaS后台",
 "styles": [
  "露营",
  "地图选位",
  "预订"
 ],
 "scenario": "露营地/RV 公园让客人按真实园区布局选营位、前台与线上共用一套库存时",
 "prompt": "Design a campground reservation system where guests pick their exact pitch on a map of the real park layout — zones, facilities and the water drawn in, every pitch with clear boundaries, colour-coded by type (tent, caravan, motorhome, glamping) and by availability for the chosen dates (green available, yellow limited, red full) — never a dropdown list of site numbers. Each site knows its max rig length, hookups (30/50A, water, sewer), pull-through or back-in, pad surface, shade, waterfront, pet and accessibility rules; hard rules filter (a 40-footer is never offered a 32-foot pad, greyed out with the reason), preferences rank, and when a guest books a site type the auto-assigner picks the best fit and says why. Front desk, phone and online bookings share one engine: every night of a stay is claimed in a single all-or-nothing transaction so double-booking is impossible, holds claim real inventory and release themselves on expiry, and a multi-pitch group booking succeeds whole or not at all. Staff get three live views of the same data — tape-chart grid (sites as rows, dates as columns, stays as draggable bars), month calendar with occupancy and arrivals, and the site map with status pins — plus deposits by season, group blocks with a release cutoff, and an arrival checklist (balance, gate code, plates). Map and list views are equals, keyboard accessible and phone-first.",
 "prompt_zh": "露营地营位地图：按真实园区布局选位、营位按类型与所选日期可用性着色；每位知车长/水电排污/穿行或倒车/宠物无障碍，硬规则过滤并说明灰掉原因、自动分配讲清理由；前台电话线上共用一引擎、整段住宿原子占位防重复预订、保留超时自动释放、团体多位全成或全不成；员工侧磁带图/月历/地图三视图同数据。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T08:10:00+08:00",
 "source": "同类收集，非原作摘录：BasecampHQ 露营预订（磁带图/日历/地图三视图、原子占位、车辆匹配硬规则）、Camp2Find（互动地图选位、类型与可用性着色）与 Calendarista Campground（真实布局绘位、15 分钟保留、多位全成或全不成、地图列表等权），2026-12-23 搜索核对要点后原创改写；https://www.trybasecamphq.com/features/reservations ；https://camp2find.eu/en/features ；https://www.calendarista.com/calendarista-campground/"
}
```

#### 动物园饲养巡检：围栏边记完一圈 (`mobile-zoo-keeper-rounds`)

```json
{
 "id": "mobile-zoo-keeper-rounds",
 "title": "动物园饲养巡检：围栏边记完一圈",
 "category": "移动端App",
 "styles": [
  "动物园",
  "巡检",
  "离线记录"
 ],
 "scenario": "饲养员在围栏边逐只记录喂食、用药与观察、信号差也不能等回办公室补录时",
 "prompt": "Design a zoo keeper rounds app used on a phone at the enclosure, wet hands and no signal included. The day opens on My Day: your shift, your sections, tasks due and a missed-observations count (how many animals still lack today's feeding, enrichment or training check). Logging a whole round is one sitting, not twelve forms: pick the animal or the group (a flock, school or colony is a subject like any single animal), the form keeps date and choices for the next entry and counts as you go; each feeding records what was offered, what was consumed and which feed it was (AM, mid-day, PM). The medication round already knows what is due — one round covers every dose, each logged Taken, Partially taken or Refused with notes — and pinned care plans sit at the top of each animal ('scatter bamboo in high forks before 08:30', stressor and handling notes) so they are seen before the gate opens. Urgent welfare flags jump to the top of the daily log; entries can be made by tap, hold-to-talk voice note, photo or NFC/QR tag on the enclosure, work fully offline, and sync in the order they happened with device and server times both kept. The shift ends with a keeper report naming area and shift, a mention per animal that lands on its own record, and a handover note the next shift acknowledges; curators read the same records from the office, with weights, body condition and the vet trail on one animal history.",
 "prompt_zh": "动物园饲养巡检：手机在围栏边用、湿手无信号也能记；开屏是我的班次+待办+漏记计数，一圈喂食一次记完不填十二张表（群体也算一个对象、记投喂量/吃掉量/哪一餐），用药轮次预知到期剂量并记服下/部分/拒绝，护理计划钉在每只动物顶部；紧急福利标记置顶，可点按/语音/拍照/NFC 记录、离线后按发生顺序同步；班末交接报告逐只落回动物档案、下一班确认。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T08:10:00+08:00",
 "source": "同类收集，非原作摘录：AnimalLytics 动物园管理（我的班次、漏记计数、一圈一次记完、用药三态、交接报告）、ZooLog+（离线围栏边记录、语音/NFC、钉住护理计划、紧急福利标记）与 Echidna（饲养与兽医共用一份动物档案），2026-12-23 搜索核对要点后原创改写；https://www.animallytics.com/ ；https://zoologplus.com/ ；https://echidnacare.com/for/zoos"
}
```

#### 精酿酒吧吧台 POS：酒头/酒桶/账单一体 (`saas-brewery-taproom-pos`)

```json
{
 "id": "saas-brewery-taproom-pos",
 "title": "精酿酒吧吧台 POS：酒头/酒桶/账单一体",
 "category": "SaaS后台",
 "styles": [
  "精酿",
  "POS",
  "酒吧"
 ],
 "scenario": "精酿酒厂自营吧台卖现打、品鉴套装与外带、要盯每桶还剩多少时",
 "prompt": "Design a brewery taproom POS built for beer, not retail. Every tap has its own pour sizes at their own prices — flight pour, pint, growler, crowler — and a flight is built by tapping a few taps in sequence; rotating a tap (new beer, new sizes, new prices) takes seconds and the tap list guests see updates with it. Keg levels are tracked by keg and by pour: stock deducts with every pour, a keg near empty warns before the Friday rush, and the moment a keg kicks the beer stops selling everywhere — bar register, handheld and table QR menu alike — instead of disappointing the next guest. Tabs open with a card on file or a table QR code; guests can order and pay from their table, see the tab so far, add a tip after close, and split checks by item, amount or guest count, with happy-hour and kick-the-keg pricing applied automatically and voids/refunds behind a manager password. A floor map shows every table and bar seat at a glance (open, seated, waiting on a tab); crowler and package labels print from the register; case breaking sells singles while inventory stays in cases. The whole thing keeps pouring when the internet drops — tabs, orders, receipts and the cash drawer run locally and reconcile when connection returns — and end-of-day reports break down sales, tips and each tax owed by tender.",
 "prompt_zh": "精酿吧台 POS：每个酒头有自己的杯型与价格（品鉴/品脱/大瓶/罐装外带）、品鉴套装点选几个酒头拼成、换酒几秒完成；酒桶按桶与按杯扣库存、快空提前预警、桶一空全渠道自动停售；账单可押卡或扫桌码开、客人桌边点单付款看账、结账后加小费、按品项/金额/人数拆账，欢乐时光与清桶价自动生效，作废退款要经理密码；平面图看全场桌位状态，断网照常营业、恢复后对账。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T08:10:00+08:00",
 "source": "同类收集，非原作摘录：freebeer 酒吧 POS（每酒头杯型定价、酒桶余量、桌码点单、断网本地运行）、IcosaPOS 酒厂 POS（押卡账单、按桶按杯库存、拆箱卖单瓶、外带标签）与 PosBytz 酒厂 POS（桶空自动停售、平面图、拆账），2026-12-23 搜索核对要点后原创改写；https://www.parkfour.com/apps/freebeer/index.html ；https://www.icosapos.com/breweries ；https://posbytz.com/en/restaurant/brewery-pos-system/"
}
```


## 2026-12-23 · 公开渠道同类收集（第二轮，本轮 4 条）

#### 复制按钮反馈：复制了什么、成没成、失败怎么办 (`detail-copy-clipboard-feedback`)

```json
{
 "id": "detail-copy-clipboard-feedback",
 "title": "复制按钮反馈：复制了什么、成没成、失败怎么办",
 "category": "细节优化",
 "styles": [
  "复制反馈",
  "剪贴板",
  "无障碍"
 ],
 "scenario": "页面上有邀请链接、优惠码、API 密钥、订单号等要粘到别处的值时",
 "prompt": "Design copy-to-clipboard controls for values people paste elsewhere — invite links, coupon codes, API keys, order numbers, branch names. The button sits inline directly beside the value it copies, always visible (never hover-only, so keyboard and touch users can reach it), one click, no confirmation dialog. Its accessible label names the payload ('Copy coupon code', not 'Copy'), and the copied payload is defined separately from the display format: a grouped card number may display with spaces but copy digits only, a truncated link copies in full, and labels or tracking parameters never sneak in. Feedback has four honest states — idle, copying (only when the value must be fetched first), copied, failed — and success is shown only after the clipboard write actually resolves: swap the icon to a check in a success colour and the tooltip to 'Copied!' for about two seconds, announce it through a polite live region, and keep focus on the button. On failure say what to do next ('Couldn't copy — select the code below') and keep the full value visible as selectable text or a read-only field that auto-selects on focus, so manual copy always works. Empty values say 'Nothing to copy' instead of silently writing a blank. On platforms that already show a system copy confirmation, don't stack a second toast. For secrets, warn that anything copied can be read by other apps and offer reveal/hide separately from copy.",
 "prompt_zh": "复制按钮紧贴要复制的值、常显不靠悬停、一次点击无确认框；无障碍标签说清复制什么，复制内容与显示格式分开定义（分组号码复制纯数字、截断链接复制全文、不带标签和追踪参数）；反馈分空闲/复制中/已复制/失败四态，写入真正成功后才变对勾+「已复制」约两秒并用 live region 播报、焦点不丢；失败时给出下一步且全文保持可选中手动复制，空值明说无可复制，系统已有复制提示时不叠第二条 toast，密钥另提示剪贴板可被其他应用读取。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T09:15:00+08:00",
 "source": "同类收集，非原作摘录：GitHub Primer Copy 模式（常显、标签命名、成功后图标互换约两秒、live region）、CampusDown 复制 UX（显示与复制格式、敏感值、系统提示去重）与 Ataraxy（写入 resolve 后才报成功、手动兜底），2026-12-23 搜索核对要点后原创改写；https://primer.style/product/scenario-patterns/copy/ ；https://wiki.campusdown.com/en/w/copy-to-clipboard-ux ；https://ataraxydevelopers.com/website-copy-buttons-clipboard-feedback-fallback/"
}
```

#### 自助仓储仓位图：状态一眼清+欠费阶梯+门禁联动 (`saas-self-storage-unit-map`)

```json
{
 "id": "saas-self-storage-unit-map",
 "title": "自助仓储仓位图：状态一眼清+欠费阶梯+门禁联动",
 "category": "SaaS后台",
 "styles": [
  "仓储",
  "仓位图",
  "欠费管理"
 ],
 "scenario": "自助仓储运营方管多个场地的仓位出租、按月收租与欠费处置时",
 "prompt": "Design a self-storage management console centred on a visual unit map: upload the facility blueprint or use grid mode, every unit drawn in place and colour-coded live by status — vacant, reserved, occupied, overdue/overlocked, turnover-cleaning, out of service — so staff see the whole site without opening a record. Each unit carries size, floor, door type, climate control, street rate and in-place rate, current tenant, deposit, balance and insurance on file; occupancy reads by site and unit mix, with net absorption and delinquency reports the owner can run across facilities. Move-in is contactless: pick a unit online, sign the lease digitally, pay the prorated first month, and a unique gate code is provisioned the moment the lease signs. Billing runs on each tenant's own anniversary date; when payment fails, a delinquency ladder advances on its own clock — reminder, late fee, overlock work order, final notice, lien steps the agreement allows — each stage dated on the account, five days late getting a different letter than forty-five, and gate access revokes at the configured stage and restores the moment they pay, with every grant, denial and exit logged. Move-out flips the unit to turnover and creates the inspect-sweep-lock checklist before it can list again. Where a size runs near full, suggest raising its street rate; where it sits empty, suggest lowering — but never change an existing tenant's rate silently.",
 "prompt_zh": "自助仓储仓位图：蓝图或网格上每间仓按空置/预留/已租/逾期加锁/退租清理/停用实时着色；每仓带尺寸/楼层/门型/恒温/挂牌价与在租价/租客/押金/余额/保险，占用率按场地与仓型看；无接触入驻在线选仓签约付按天折算首月、签约即发专属门禁码；租金按各租客周年日收，欠费阶梯自动推进（提醒→滞纳金→加锁工单→最终通知→留置步骤）每步记日期，门禁到阶段自动撤销、付款即恢复且进出全留痕；退租自动转清理清单，仓型近满建议涨挂牌价但不悄悄改在租租金。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T09:15:00+08:00",
 "source": "同类收集，非原作摘录：Polystorage（蓝图仓位图、签约发门禁、逾期锁门）、GullySystem（周年日收租、欠费阶梯、退租清理）与 StorageUnitOS（欠费阶梯分级信件、付款恢复门禁），2026-12-23 搜索核对要点后原创改写；https://polystorage.io/ ；https://www.gullysystem.com/product/storage-facility-management-software ；https://www.storageunitos.ai/"
}
```

#### 保龄球馆球道预订：联赛/散客/派对共用一份库存 (`saas-bowling-lane-reservations`)

```json
{
 "id": "saas-bowling-lane-reservations",
 "title": "保龄球馆球道预订：联赛/散客/派对共用一份库存",
 "category": "SaaS后台",
 "styles": [
  "保龄球",
  "球道预订",
  "联赛"
 ],
 "scenario": "保龄球馆同时接联赛、生日派对、线上预订与散客、不能把同一条道卖两次时",
 "prompt": "Design a bowling centre system where leagues, parties, online bookings and walk-ins all draw from one lane inventory, so no lane is ever promised twice. The front desk works a visual lane grid with real-time status per lane — open bowl, reserved, league play, cosmic/glow mode, maintenance — and can drag-and-drop a group to another lane when a pinsetter goes down, with the scoring system following: lanes open, load bowler names and close from the reservation, extra time added to the bill instead of argued about at the desk. Guests book by the hour or by the game with shoe sizes pre-selected and the full price including mandatory fees shown before paying; glow-bowling windows carry their own prices in the same calendar automatically. Walk-ins join a text waitlist (name, phone, party size, accessible-lane need) and are matched to the next suitable free lane, notified by SMS, convertible straight into a reservation. League nights are season schedules that block their lanes from every other sale, pull scores from the scoring system rather than re-typing, and compute standings, averages and handicaps under the league's own percentage and basis score, with fees split visibly between the centre's lane fees and the league prize fund. Shoe checkout is barcode-scanned by size with low-stock alerts on popular sizes, and lane-side QR ordering routes food to the kitchen with lane and seat numbers.",
 "prompt_zh": "保龄球馆一份球道库存：联赛/派对/线上/散客共用、同一条道不卖两次；前台看实时球道网格（散打/预留/联赛/夜光模式/维修），机器故障拖拽换道且计分系统跟随开道载入姓名、超时自动计费；客人按小时或局数预订、预选鞋码、含必付费用全价先行，夜光时段自动用夜光价；散客短信候补按需求（含无障碍道）匹配空道并可直接转预订；联赛整季排程锁道、比分从计分系统拉取不重录、按联赛自己的让分规则算排名均分、费用分清球馆道费与联赛奖金池；鞋按码扫码出借、低库存预警，道边扫码点餐带道号座号进厨房。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T09:15:00+08:00",
 "source": "同类收集，非原作摘录：NewAgeSysIT 保龄球馆软件（一份库存、计分联动、联赛让分与奖金池拆分）、AlleyTrak（短信候补转预订）与 IOX Lane（球道网格拖拽换道、鞋码扫码、道边点餐），2026-12-23 搜索核对要点后原创改写；https://newagesysit.com/blog/bowling-center-software-features-must-haves-for-a-us-bowling-center-and-family-entertainment-operator/ ；https://alleytrak.com/newsroom/article/?ID=213 ；https://iox.llc/lane"
}
```

#### 轮渡订票：人车同单+甲板余位+停航一键改签 (`mobile-ferry-vehicle-booking`)

```json
{
 "id": "mobile-ferry-vehicle-booking",
 "title": "轮渡订票：人车同单+甲板余位+停航一键改签",
 "category": "移动端App",
 "styles": [
  "轮渡",
  "人车同单",
  "停航通知"
 ],
 "scenario": "带车坐轮渡出行、要确认甲板还有没有位置、怕天气停航时",
 "prompt": "Design a ferry booking app where passengers and vehicles are one booking against one inventory: each sailing shows estimated remaining deck space alongside seats, and a car, campervan, trailer or motorbike is booked by length and height so the deck plan fills properly — a long vehicle is never sold space that only fits a hatchback. Saved travel preferences (named routes, usual vehicle, passenger details) make rebooking a frequent crossing two taps, and the home screen leads with the next sailing being ticketed, current conditions and any service notices for your routes. The ticket lives in the phone wallet with a QR for gangway scanning that works without reception; at the terminal, the booking reference is one tap from the home screen for the ticket booth, and check-in lanes and latest check-in time are stated in plain words, not buried in terms. When weather cancels or delays a sailing, the app does not just say 'cancelled': it offers the next sailings that still fit your vehicle, one-tap rebook keeping the same passengers and vehicle, or a refund, and says which option keeps a return leg valid. Multi-trip and resident passes count down at boarding with trips remaining visible before you travel. Live position and revised arrival time update during the crossing, and port info (gate, parking, bus and taxi) is attached to each terminal.",
 "prompt_zh": "轮渡人车同单共用一份库存：每班次同时显示座位与甲板预估余位，汽车/房车/拖车/摩托按长高预订、长车不卖短位；常用路线/车辆/乘客存成偏好、复订两下完成，首页先给正在售票的下一班、当前海况与所订路线通知；票进手机钱包、登船二维码无信号可扫，码头售票窗用的预订号首页一键调出，值机车道与最晚值机时间说人话；天气停航不只报取消——给出还能装下你车的后续班次、一键改签保留乘客与车辆、或退款，并说明哪种不影响返程；多次票/居民票登船自动扣次、余次出行前可见，航行中实时位置与修正到达时间，港口信息附在每个码头上。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-23T09:15:00+08:00",
 "source": "同类收集，非原作摘录：Wollopit 轮渡系统（人车共享库存、按长高订甲板、停航短信改签、多次票扣次）、BC Ferries App（常用路线偏好、甲板余位、售票窗预订号）与 Hogia BOOKIT（停航批量改班次），2026-12-23 搜索核对要点后原创改写；https://wollopit.com.au/for/ferries-and-cruises/ ；https://www.bcferries.com/app ；https://www.hogia.se/int/ferry-systems"
}
```

```json
{
 "id": "saas-flight-school-dispatch",
 "title": "飞行学校调度：飞机/教员/学员三方同表+放行看板",
 "category": "SaaS后台",
 "styles": [
  "调度",
  "航空培训",
  "冲突拦截"
 ],
 "scenario": "飞行学校排课时飞机、教员、学员三方任何一方冲突或飞机停飞都要在订课当下拦住时",
 "prompt": "Design a flight school scheduling and dispatch console where aircraft, instructors, students, simulators and briefing rooms share one schedule, each resource its own row with day/week/month views. Booking a dual lesson, solo flight, rental or ground session checks all three parties at once: double-booking an aircraft, instructor or student is blocked before saving, and an aircraft in maintenance, grounded, carrying a grounding squawk or past its 100-hour/annual inspection cannot be booked at all — the row shows why in plain words. A 'find a time' flow lists only slots where student, instructor and a free aircraft all line up within school rules. The dispatch board shows today's flights with departure METAR, a risk assessment and a Go / Check / No-go verdict that names its reason but never silently blocks a flight. Closing a flight records Hobbs and tach, landings and lesson grades in one debrief entry that updates aircraft hours, inspection countdowns, the student's syllabus progress and the draft invoice together; solo checkout is refused without a current solo endorsement, and missing medicals or paperwork surface on the booking itself, not at the ramp.",
 "prompt_zh": "飞行学校调度台：飞机/教员/学员/模拟机/讲评室同一张表各占一行，订课三方冲突当场拦截，维修中/停飞/有停飞故障单/超检的飞机根本订不了且行上写明原因；找时段只列三方都空的格子，放行看板给今日航班+METAR+风险评估+Go/Check/No-go 并说明理由；关单一次录 Hobbs/Tach/落地数/成绩，同步更新飞机小时、检修倒计时、学员大纲进度与账单草稿，无现行单飞签注不许单飞放行，证件缺失在订课时就亮出来。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T08:10:00+08:00",
 "source": "同类收集，非原作摘录：AeroLog（学员档案共享、找时段、放行看板 FRAT+METAR、停飞飞机不上表）、Sky Schedule（数据库级防重订、Hobbs/Tach 放行、证件检查）与 Tailplane（订课规则、候补名单、关单讲评一录多更新），2026-12-24 搜索核对要点后原创改写；https://aerolog.us/flight-school-software ；https://skyschedule.io/flight-school-scheduling-software ；https://tailplane.com/features/scheduling"
}
```

```json
{
 "id": "saas-balloon-ride-weather-scrub",
 "title": "热气球预订：日出班次+载重配平+天气取消一键改签",
 "category": "SaaS后台",
 "styles": [
  "预订",
  "天气取消",
  "载重"
 ],
 "scenario": "热气球运营的班次跟着日出走、天气说取消就取消、篮子按重量不按座位卖时",
 "prompt": "Design a booking and operations console for a hot air balloon ride operator, built around the three things generic ticketing gets wrong. First, slots follow the sun: sunrise and sunset departures auto-shift per launch site and season instead of hand-edited times. Second, capacity is weight, not seats: passenger weights are captured at booking, each basket load is planned against the balloon's real payload limit with a drag-and-drop load plan, and readiness turns green only when every weight and signed waiver is in. Third, weather cancels the product: scrubbing a flight is one tap that notifies every passenger by text and email, offers the next available departures, and converts the booking to a weather credit that never expires — nobody phones down a list at 4:30 a.m. Include per-balloon pilot and chase-crew assignment, printable manifests, a two-way SMS inbox threaded per customer, gift vouchers that redeem into a chosen date, and a queue holding scrubbed guests until they pick a new day. The pilot alone decides go/no-go; the software only makes acting on the decision cheap.",
 "prompt_zh": "热气球运营台围绕三件通用售票做不对的事：班次跟日出日落自动漂移（按起飞点与季节）；容量按重量不按座位——订票收体重、每篮按真实载荷上限拖拽配平、体重与免责签署齐了才亮绿；天气取消一键完成——短信邮件通知全员、给出后续可选班次、转成永不过期的天气额度，不用凌晨逐个打电话。另含每球飞行员/追球组指派、可打印乘客名单、按客户串联的双向短信收件箱、可兑换选日的礼品券、取消客人排队待选新日；飞不飞只由飞行员定，软件只让执行决定变便宜。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Sky Desk（日出班次、载重配平、一键天气取消+自动改签、双向短信、数字免责）、Quick Release/Bókun/TuriTop 对比（升力计算、取消转券、飞行员定飞停），2026-12-24 搜索核对要点后原创改写；https://www.myskydesk.com/ ；http://galacticnews.site/article/hot-air-balloon-booking-software-flights-weather-holds-and-gift-vouchers"
}
```

```json
{
 "id": "saas-pet-grooming-salon",
 "title": "宠物美容沙龙：按狗排时长+疫苗先查+美容单跟宠走",
 "category": "SaaS后台",
 "styles": [
  "预约",
  "宠物档案",
  "状态流"
 ],
 "scenario": "宠物美容店排班时长取决于狗的体型毛量、疫苗过期要在到店前拦住时",
 "prompt": "Design a pet grooming salon console where the appointment is built around the dog, not a fixed slot. Booking picks the pet first: breed, weight band and coat type set the price and block the right duration automatically, and one booking can hold a full groom for one dog and a bath-and-nails for the other, each priced and timed on its own line. The day view colours appointments by groomer and by operational status from pending through checked-in, bathing, grooming, to ready-for-pickup, with one-tap status moves and a lobby screen showing who is ready and the estimated ready time so clients stop asking the front desk. Every pet carries a grooming sheet that follows it forever — coat, cut preference, blade sizes, product sensitivities, temperament and behaviour flags, allergies, vet and emergency contact, before/after photos per visit. Vaccination records (rabies, bordetella) are checked at booking and again on the appointment: expired or expiring-before-the-visit flags chase the paperwork before the dog is in the building, with the salon choosing per service whether a gap warns or blocks online booking. Recurring 4/6/8-week rebooking by coat cycle, waitlist, and a one-tap 'ready for collection' text close the loop.",
 "prompt_zh": "宠物美容沙龙台以狗为中心排班：先选宠，品种/体重档/毛质自动定价并占对时长，一单可装一只全套美容+另一只洗澡剪指甲、各自计价计时；日视图按美容师与状态（待确认→已到店→洗澡中→美容中→可接走）着色、一键推进，大厅屏显示谁好了与预计时间；每只宠一张终身美容单（毛质/造型/刀头/敏感/性情/过敏/兽医与紧急联系人/每次前后照）；疫苗（狂犬/窝咳）订时与到店前双查，过期或访前到期提前追件，沙龙可按服务定警告还是拦截；4/6/8 周按毛周期复订、候补名单、一键发「可来接」短信收尾。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T08:10:00+08:00",
 "source": "同类收集，非原作摘录：GroomPal（宠物档案/疫苗到期提醒/候补）、Furbello（八状态日历、疫苗访前到期警告、大厅屏）与 Alaga（数字美容单、前后照、按品种体型定价时长、周期复订），2026-12-24 搜索核对要点后原创改写；https://groompal.com/features ；https://www.furbello.com/features ；https://alaga.io/solutions/groomers"
}
```

```json
{
 "id": "saas-theatre-costume-wardrobe",
 "title": "剧场服装间：按尺寸年代找衣+整套件数点出点回",
 "category": "SaaS后台",
 "styles": [
  "库存",
  "租赁",
  "扫码出入库"
 ],
 "scenario": "剧团/学校服装间几千件衣服靠记忆找、整套借出回来总少件时",
 "prompt": "Design a costume wardrobe inventory for theatres and rental houses where every piece starts as a photo taken on the rack — label included, offline in the basement if need be — and becomes a record with type, colours, fabric, period, measurements and home rack. Finding is by measurement, not memory: search chest 36–38, waist 28–30, cream, Victorian, on Rack B, and see the photo grid before walking to the rail. Costumes are never double-booked: a production hold reserves racks across rehearsal and run dates and blocks other bookings, and the costume plot shows who wears what per character and scene with actor measurements, fitting photos filed on both the actor and every piece in frame. Checkout lists every piece of a look (wig, gloves, accessories included) and return check-in counts pieces back one by one — missing or damaged items bill against the deposit, late fees compute from the return timestamp, and returned pieces route to cleaning or the workroom and stay unavailable until cleaning is logged. Scanning a returned piece shows its home rack in big type so things go back where they live; a strike list shows everything still out after the show, and lending to other theatres turns an approved borrow request into a loan with fees, deposit and agreement.",
 "prompt_zh": "剧场服装间库存：每件衣服从货架上拍一张照建档（标签入镜、地下室离线也能拍），记录类型/颜色/面料/年代/尺寸/归属货架；找衣按尺寸不靠记忆——胸围 36–38、腰围 28–30、奶油色、维多利亚、 B 架，先看照片墙再去货架；服装绝不重订，剧目占用横跨排练与演出期并挡住其他预订，服装表按角色场景列谁穿什么+演员尺寸，试装照同时挂演员与入镜每件衣；借出逐件列清单（含假发手套配饰），归还逐件点回，缺件损坏扣押金、迟还费按归还时间算，退回件进清洗或维修队列、清洗登记前不可再借；扫码归还大字显示归属货架，演后清点表列所有未归件，外借给其他剧团的申请批准后自动成带费用押金协议的借单。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Costume Ledger（拍照建档、按尺寸找衣、扫码出入库、剧目借衣单、外借）、DeciCore Wardrobe（整套件数点出点回、押金迟还费、清洗周转）与 CueCall（服装表、试装照双挂、所有权状态），2026-12-24 搜索核对要点后原创改写；https://costumeledger.com/ ；https://www.decicore.dev/industries/costume-rental/ ；https://www.cuecall.app/features/inventory"
}
```

```json
{
 "id": "detail-colorblind-charts",
 "title": "色盲安全图表：颜色之外再加一层编码",
 "category": "细节优化",
 "styles": [
  "无障碍",
  "数据图表",
  "冗余编码"
 ],
 "scenario": "做仪表盘/报表图表，怕红绿区分、状态点、图例颜色让色觉障碍用户读不懂时",
 "prompt": "Make every chart in this dashboard readable without color vision. Never encode data by hue alone: pair color with a second channel — line charts vary solid/dashed/dotted strokes and label each line directly at its end instead of relying on a legend; bars add pattern fills (stripes, dots, crosshatch) and value labels on the bars; scatter plots vary marker shape (circle, square, triangle) as well as color. Use a colorblind-safe categorical palette (Okabe-Ito) capped at six categories, grouping minor ones into 'Other'; sequential data uses a single-hue lightness ramp (Viridis/Cividis), diverging data blue through neutral gray to orange, never red-to-green. Status is never a bare colored dot: pair it with an icon and a word (✓ OK, ! Warning, ✕ Error), and form errors get an icon plus message text, not just a red border. Two-series comparisons default to blue vs orange. Check the whole screen in grayscale: if two series collapse into the same gray, add lightness separation, pattern or direct labels until the message survives. Keep text at 4.5:1 contrast and chart marks at 3:1 against their background, axis labels at least 12px, and offer a data-table view of every chart for screen readers.",
 "prompt_zh": "图表不靠颜色单独传信息：折线用实线/虚线/点线+线尾直标，柱子加纹理填充+数值标签，散点换标记形状；分类色用 Okabe-Ito 且不超过六类，顺序数据用单色明度渐变、正负用蓝-灰-橙不用红绿；状态点必配图标和文字，整屏转灰度仍能读懂，并给每张图配数据表视图。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Colorblind.io 色盲友好数据可视化指南（多通道编码、Okabe-Ito/Wong 调色板、顺序/分类/发散配色）与 OCXLY 色盲友好设计（蓝橙优于红绿、状态配图标文字、灰度自检），2026-12-24 搜索核对要点后原创改写；https://colorblind.io/guides/data-visualization ；https://ocxly.com/color-blind-friendly-design.md"
}
```

```json
{
 "id": "landing-frutiger-aero",
 "title": "Frutiger Aero 落地页：蓝天草地+水润凝胶按钮",
 "category": "落地页官网",
 "styles": [
  "Frutiger Aero",
  "千禧乐观",
  "自然科技"
 ],
 "scenario": "想做 2004–2013 年那种蓝天草地、气泡水滴、玻璃拟态前身的乐观科技感落地页时",
 "prompt": "Design a landing page in Frutiger Aero style, the glossy nature-tech optimism of roughly 2004–2013. The backdrop is a composed scene, not a flat color: bright blue sky gradient with soft clouds and lens flare up top, a rolling green grass band along the bottom, translucent bubbles and water droplets drifting in the mid-ground, maybe one tropical fish. Panels are translucent white glass with real backdrop blur over the scene, a bright sheen line along the top edge, 12px radius and soft blue-tinted shadows, so text sits on light glass with dark ink at 4.5:1 contrast or better. Buttons are aqua gel: vertical white-to-sky-blue gradient, a specular highlight cap on top, 1px bright rim, and a visible press-down state — pressable, wet-looking, never flat fills. Palette is sky blue, aqua and leaf green with white light and a touch of sunshine yellow; no neon, no dark mode, no chrome. Type is a friendly humanist sans in the Frutiger/Segoe family, light body weight with semibold headings, generous spacing and few elements per screen. Hero pairs the headline with a glossy product render floating among bubbles; feature cards each carry a small nature-plus-tech motif (leaf with droplet, fish, sun rays). Motion is buoyant and smooth — bubbles rise slowly, sheen sweeps on hover — and respects prefers-reduced-motion. It should feel like technology that still believed in nature: clean, eco-optimist, plastic-smooth.",
 "prompt_zh": "Frutiger Aero 落地页：蓝天白云+绿色草坡+气泡水滴的完整场景作背景，半透明白玻璃面板带真实模糊与顶部高光，按钮是水润的 aqua 凝胶（上白下蓝渐变+高光帽+按压感），天蓝/水绿/叶绿配色，人文无衬线字体，整体是 2004–2013 年科技与自然和解的乐观感。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Icons8《What Is Frutiger Aero?》（玻璃水润、气泡、蓝天草地、镜头光晕、aqua 按钮清单）与 NameThatUI Frutiger Aero 风格简报（自然融合科技、凝胶高光、人文无衬线、对比度与减动效要求），2026-12-24 搜索核对要点后原创改写；https://icons8.com/blog/articles/what-is-frutiger-aero/ ；https://namethatui.com/styles/frutiger-aero"
}
```

```json
{
 "id": "ai-agent-human-handoff",
 "title": "AI 转人工审批队列：决策卡六要素+置信分流",
 "category": "AI产品",
 "styles": [
  "人机协同",
  "审批队列",
  "置信度"
 ],
 "scenario": "AI Agent 自动干活、但低置信或高风险动作要停下来等人拍板时",
 "prompt": "Design a human-in-the-loop review console for an AI agent that works autonomously and only stops for decisions it should not make alone. Routing is by confidence and stakes: high-confidence routine actions execute automatically and land in an audit log; low-confidence or irreversible ones enter a review queue ordered by urgency, age and risk, not plain FIFO. Each queue card is a decision card with six fields in scan order: the exact Decision needed, the Consequence of each option (side effects, what is irreversible), the Reason the agent stopped (low confidence, policy boundary, missing facts) with a visual confidence indicator that says what action follows from the level, the Evidence (source document, diff, logs, citations) shown side-by-side with the proposal so clicking a field highlights where it came from, the Expiry after which the answer goes stale, and the Recovery path if the human declines or delays. Three interaction types look different: clarifying questions are compact and reversible, approvals show scope, requester identity and explicit Approve / Edit / Reject / Escalate actions, confirmations for irreversible loss add deliberate friction and a safer alternative. Reviewers clear the queue by keyboard (J/K to move, Enter to approve), routine validated fields are greyed out so anomalies stand out, and every correction is captured as a diff against the agent's original proposal for later evaluation. An SLA countdown on each card escalates automatically to a supervisor instead of expiring silently, ownership shows who decided what, and a top bar always offers pause-agent and adjust-boundaries in one click, never buried in settings.",
 "prompt_zh": "AI 转人工审批台：按置信度与风险分流，高置信自动执行进审计日志，低置信/不可逆进按紧急度排序的队列；每张决策卡六要素（要定的事/各选项后果/停下原因+置信指示/证据与提案并排对照/过期时间/拒绝或拖延的退路），澄清、审批、不可逆确认三种交互长相不同，支持 J/K/Enter 键盘清队、修正留 diff、SLA 超时自动升级，暂停 Agent 永远一键可达。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T09:12:00+08:00",
 "source": "同类收集，非原作摘录：ReasonCore《Designing AI-to-Human Handoffs》（中断六要素、三类交互、检查点恢复）与 Eveonix 人机协同模式（置信分流、分级升级、SLA 超时、队列排序与动作集）、Balensa HITL 审批 UI（并排对照、键盘清队、异常高亮、修正 diff），2026-12-24 搜索核对要点后原创改写；https://reasoncore.dev/post/designing-ai-to-human-handoffs-a-rubric-and-ui-guidelines ；https://eveonix.com/resources/human-in-the-loop-workflow-design-patterns ；https://www.balensa.studio/insights/how-to-design-human-in-the-loop-ai-workflows"
}
```

```json
{
 "id": "detail-table-column-pinning",
 "title": "宽表格冻结列：标识列钉左+操作列钉右+密度三档",
 "category": "细节优化",
 "styles": [
  "数据表格",
  "冻结列",
  "高密度"
 ],
 "scenario": "后台表格十几列横向滚来滚去、滚到右边忘了这行是谁、还要批量勾选时",
 "prompt": "Fix this wide admin table so horizontal scrolling never loses context. Pin at most two columns: the row identifier (checkbox plus primary name or ID) frozen to the left and the action column frozen to the right, each with an opaque background that follows row hover/selected states and a subtle shadow on the scrolling edge so cells passing underneath read as depth, not collision; pinning more than two columns leaves no viewport for data. The header row stays sticky on vertical scroll, and sort headers show three unambiguous states — unsorted indicator on hover only, ascending, descending. Numbers, money and percentages are right-aligned in tabular figures so decimal points stack; text stays left-aligned and headers match their column's alignment. Offer a density toggle — compact 36px rows for ledgers, standard, relaxed 52px for two-line cells — persisted per user, not reset every session. Bulk selection states its scope in words: the header checkbox selects only the visible page by default, then an inline banner offers 'select all 2,400 matching' explicitly, so nobody bulk-deletes a database thinking they ticked 25 rows. Row actions appear on keyboard focus-visible exactly as on hover, long text truncates with ellipsis and reveals in full on focus or in a preview panel, and column order, pinning, visibility, sort and filters serialize into the URL so a view can be shared. Below tablet width each row collapses to a summary card with at most four fields: identifier, status badge, key metric or time, and one tap target into detail.",
 "prompt_zh": "宽表格只冻结两列：左侧标识列（勾选+名称/ID）、右侧操作列，带不透明底色与滚动边缘阴影；表头纵向粘住，排序三态明确，数字右对齐等宽、表头对齐跟列走；密度三档（36px 紧凑/标准/52px 宽松）按用户持久化；全选默认只选本页并用横幅明示可选全部匹配项，行操作键盘聚焦同样可见，视图状态进 URL，窄屏行折叠成四字段摘要卡。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-24T09:12:00+08:00",
 "source": "同类收集，非原作摘录：BuiltUX 企业数据表格 UX（双向冻结列、密度控制、等宽数字对齐）与 Akash Baghel 高密度 B2B 表格（最多钉两列、全选范围明示、键盘聚焦显操作、移动端摘要卡）、VyomCode B2B 表格（粘性列不透明底色、Carbon 密度档位），2026-12-24 搜索核对要点后原创改写；https://builtux.com/enterprise-data-table-ux-virtualization-filters/ ；https://akashui.framer.ai/blog/designing-high-density-b2b-data-tables ；https://vyomcodesolutions.in/blog/b2b-data-table-ux-dense-patterns"
}
```

```json
{
 "id": "car-ev-route-planner",
 "title": "车机电量路线规划：到达电量+充电站链",
 "category": "车机出行",
 "styles": [
  "电动车导航",
  "到达电量",
  "充电规划"
 ],
 "scenario": "长途自驾规划路线，要提前知道到站/到目的地还剩多少电、停哪充多久时",
 "prompt": "Design an in-car EV route planner where arrival charge is the headline number, not remaining range. The route summary leads with 'Arrive with 18%' for the destination and for each planned charging stop, plus total distance, driving time and charging time as separate figures so the cost of charging is never hidden inside the ETA. When predicted arrival charge falls below the driver's reserve (default 20% en route, 30% at destination, both adjustable), the planner automatically builds a charging chain from rapid stations along the route, optimized for total trip time: each stop card shows connector type and count, charging power, live occupancy, predicted arrival SoC, suggested charge target and estimated stop duration. Show uncertainty honestly — a low-margin warning appears before the route becomes critical, and when weather, speed or traffic changes the forecast, a one-line explanation says what changed and offers an action (add a stop, charge longer, slow down) instead of just dropping the number. Draw the drivable-range boundary on the route itself, mark battery preconditioning status before a DC stop, and let the driver swap or remove any stop with the whole chain recalculating instantly. Large touch targets, glanceable at arm's length, dark cockpit theme with one electric accent.",
 "prompt_zh": "车机电量路线规划：到达电量（Arrive with 18%）当头条数字，驾驶/充电时间分开算；低于预留电量自动生成沿途快充站链（每站到站电量/建议充到/停留时长/空闲枪数），预报变化给原因和补救动作，续航边界画在路线上、预热状态可见，换站删站整链即时重算。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T08:10:00+08:00",
 "source": "同类收集，非原作摘录：EVKX《EV Information Design》（到达电量为头条、预留电量、不确定性说明与补救动作）与 NNG EV Navigation（沿路线搜桩、每站到站电量/建议充电量/时长、默认预留 20%/30%、预热），2026-12-25 搜索核对要点后原创改写；https://EVKX.net/technology/userinterface/informationdesign/ ；https://nng.com/products/ev-navigation"
}
```

```json
{
 "id": "email-password-reset",
 "title": "密码重置邮件：单按钮+过期明示+非本人安抚",
 "category": "邮件模板",
 "styles": [
  "事务邮件",
  "账号安全",
  "极简"
 ],
 "scenario": "做账号密码重置/安全提醒邮件，要防钓鱼感又让用户一眼敢点时",
 "prompt": "Design a password reset email that contains almost nothing, on purpose. Recognizable sender name (the brand, never a bare no-reply), a plain subject that says exactly what it is ('Reset your Acme password', no urgency, no cleverness), and a preheader stating the expiry. Body is four beats: one sentence naming the product and the account email so users with several accounts know which one, one large thumb-sized button labelled by its action ('Reset password', never 'Continue'), the full reset URL repeated as plain text underneath for clients that strip buttons and users who want to inspect the link, and the expiry plus single-use rule in words ('This link expires in 30 minutes and can only be used once'). Close with the reassurance line for people who did not ask: ignore this email and your password will not change — plus one support link and a note that the brand never asks for passwords by email. No navigation bar, no product recommendations, no social icons, no tracking-wrapped links: the button points straight at your own HTTPS domain. 16px+ dark text on light ground, works with images blocked, and ships with a plain-text part carrying the same four beats.",
 "prompt_zh": "密码重置邮件：可识别发件人+直白主题，正文只有四拍——点名产品与账号邮箱、一个大按钮（Reset password）、按钮下重复完整链接、明示 30 分钟过期且只能用一次；末尾安抚非本人可忽略、无导航无推荐无追踪链接，附纯文本版。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T08:10:00+08:00",
 "source": "同类收集，非原作摘录：SendLayer 密码重置邮件最佳实践（六要素、单 CTA、过期明示、纯文本版）与 Reloop 密码重置邮件指南（点名账号、非本人安抚、无追踪链接），2026-12-25 搜索核对要点后原创改写；https://sendlayer.com/blog/password-reset-emails-best-practices-examples/?utm_source=rss&utm_medium=rss&utm_campaign=password-reset-emails-best-practices-examples ；https://reloop.sh/blog/password-reset-email-best-practices"
}
```

```json
{
 "id": "game-quest-log",
 "title": "游戏任务日志：进行中/已完成+目标进度+奖励",
 "category": "游戏娱乐",
 "styles": [
  "任务系统",
  "RPG",
  "日志"
 ],
 "scenario": "做 RPG/休闲游戏的任务日志界面，玩家要查目标进度、奖励并追踪任务时",
 "prompt": "Design a game quest log as a journal, not a settings page. Left column: Active and Completed tabs with counts, quests grouped by category (main, side, daily) with a search box; each row shows title, a one-line objective summary with live progress (6/10) and a marker for tracked quests. Right column is the detail pane for the selected quest: who gave it, the briefing in two or three lines, every objective as a checklist with current/target counts and progress bars (optional and hidden objectives visually distinct, completed ones ticked and dimmed), rewards as icon chips with amounts (currency and items), and time left as a live countdown when the quest expires. Actions sit at the bottom of the detail pane and look different by state: Track/Untrack pins the quest to the HUD tracker, Claim appears only when objectives are done, Abandon is quiet and asks for confirmation. A compact HUD tracker companion lists only tracked quests and their current objectives in the screen corner and renders nothing when nothing is tracked. Locked quests stay visible and say what is standing in the way. On narrow screens the detail replaces the list with a back button. Clear verbs everywhere — collect, defeat, deliver — and status colour always paired with an icon or word.",
 "prompt_zh": "游戏任务日志：左列进行中/已完成双 tab 带计数、按主线/支线/日常分组可搜索，右列详情（发布者、简报、目标清单带进度条、可选/隐藏目标区分、奖励图标筹码、剩余时间倒计时）；追踪上 HUD、完成才出现领取、放弃要确认，锁定任务写明卡在哪。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Goozz UI Quest Log 组件（双 tab 计数、目标进度、奖励、追踪/领取/放弃、HUD tracker、窄屏堆叠）与 Unity Asset Store Quick Quest Log（分类 tab、详情面板、锁定原因、HUD 追踪），2026-12-25 搜索核对要点后原创改写；https://www.goozz.io/docs/components/quest-log/ ；https://assetstore.unity.com/packages/tools/game-toolkits/quick-quest-log-quest-system-396496"
}
```

```json
{
 "id": "doc-quote-estimate",
 "title": "报价单文档：范围+明细表+有效期+接受线",
 "category": "简历文档",
 "styles": [
  "报价单",
  "商务文档",
  "A4"
 ],
 "scenario": "给客户发服务报价单/估价单，要总价、覆盖范围、有效期一眼可扫时",
 "prompt": "Design a one-page A4 quotation document built for scanning: clients look for three things — the total, what the total covers, and how long the price holds — so make those impossible to miss. Header band with company name and logo, the word QUOTATION, quote number, issue date and valid-until date in long form; below it a prepared-for block (client name, company, billing address) that can be copied straight into the invoice later. A short scope summary in three to five bullets states what is included, how many revision rounds, and one explicit exclusions line for what is not included. The itemized table has four columns only — description, quantity, rate, amount — with 3 to 8 rows naming work the client recognizes, numbers right-aligned in tabular figures. Totals block shows subtotal, tax with its rate labelled, and a bold grand total, plus deposit due on acceptance and balance due. Terms in plain lines: deposit timing, final payment timing, accepted methods, and 'changes to scope are quoted separately before work proceeds'. End with an acceptance line (name, signature, date) kept together with the terms so a page break never splits them. One accent colour, generous margins, print-clean PDF output.",
 "prompt_zh": "报价单文档：A4 一页为扫读而建——总价、覆盖范围、有效期三件事一眼可见；页眉报价号+签发/有效日期，范围摘要带明确不包含项，明细表只四列（描述/数量/单价/金额）等宽数字右对齐，小计+税率+加粗总价+定金/尾款，条款写明范围变更另行报价，末尾接受签字线与条款不拆页。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Waco3 报价单模板指南（六区块、扫读三件事、明细表与条款）与 RustedF HTML/PDF 报价模板（范围清单、投资明细表、有效期、双签字线不拆页），2026-12-25 搜索核对要点后原创改写；https://waco3.io/blog/business-quotation-template/ ；https://rustedf.com/blog/free-quote-template/"
}
```

## 2026-12-25 · 公开渠道同类收集（空间收集轮次，本轮 4 条进待验证区）

```json
{
 "id": "detail-csv-import-mapping",
 "title": "CSV 导入：字段映射+试运行预检+行级错误",
 "category": "细节优化",
 "styles": [
  "数据导入",
  "字段映射",
  "行级校验"
 ],
 "scenario": "后台要让用户把 Excel/CSV 批量导入（客户、商品、供应商），表头五花八门、导入后才发现错一片时",
 "prompt": "Design a CSV import flow that shows what the system understood before it writes anything. Step one, before upload: a downloadable template with the exact header row and two example rows, the rules in plain words next to the file control (required columns, date and number formats, allowed values, size and row limits), and one sentence stating what happens to existing records ('Customers are matched by email: existing ones are updated, new ones are created'). After upload, do not start work — report what was detected in a sentence (delimiter, encoding, row count, headers) with a way to override the delimiter when a semicolon file was read as commas. Then the mapping table: each file column on the left with two or three real sample values, a dropdown of destination fields on the right, pre-filled by fuzzy header matching (case, spacing, common aliases like 'Phone #' to phone). Three distinct states: mapped, ignored (an optional column left out is not an error), and unresolved required field flagged in red and blocking progress; two source columns mapped to the same destination must ask the user to resolve, never guess. Preserve identifiers as text so 00127 does not become 127, and make ambiguous dates (03/04/2026) confirm their convention instead of silently picking one. Offer a preview of the first 10-20 rows as they will be understood after mapping and transforms (trim, case, date format). Before committing, run a dry-run validation and report counts — would create, would update, skipped, rejected — with every rejected row giving row number, column, the offending value and a fix the user can apply; show the first 20 on screen and offer the full annotated error list as a download. State the commit policy in the primary button's neighbourhood: all-or-nothing or partial import, and what a blank cell does (leave existing value vs clear it). Let users save the mapping for the next import from the same source.",
 "prompt_zh": "CSV 导入先展示系统理解了什么再写入：上传前给模板+规则+匹配键说明，上传后报告检测到的分隔符/编码/行数可纠正；映射表左列带真实样本值、右列下拉预填模糊匹配，分已映射/忽略/必填未解决三态，双列抢同一字段要用户裁决；编号保前导零、歧义日期确认格式；提交前试运行预检报新建/更新/跳过/拒绝计数，拒绝行给行号+列+原值+改法并可下载完整错误清单，明示全有全无还是部分导入、空单元格语义，映射可保存复用。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Sylantix《CSV Imports for SaaS》（分隔符/编码检测、映射保存、前导零与歧义日期、试运行计数、行级错误下载）与 datahacks《Designing a CSV Import Screen》（模板与规则前置、展示系统理解、真实数据预览）、Mockitt《CSV Import UX》（映射三态、双列冲突、提交策略明示），2026-12-25 搜索核对要点后原创改写；https://sylantix.com/blog/csv-imports-for-saas ；https://datahacks.dev/library/designing-csv-import-screen-users ；https://mockitt.com/en/guide/csv-import-ux.html"
}
```

```json
{
 "id": "landing-wabi-sabi",
 "title": "侘寂风落地页：未漂白纸底+不对称留白+不匀圆角",
 "category": "落地页官网",
 "styles": [
  "侘寂",
  "日式极简",
  "大地色"
 ],
 "scenario": "陶艺/茶/手作/民宿/建筑工作室官网，要安静、旧、带手工痕迹而非科技感时",
 "prompt": "Design a wabi-sabi landing page for a ceramics studio where imperfection is the brand. Ground everything in unbleached paper tones (#F5F0E8 page, #E8E0D4 surfaces) with warm charcoal ink text (#3A3632) and at most two muted accents drawn from natural materials — moss green (#7A8B72) and clay (#B89B7A) — never bright or saturated colour, never gradients, glow or heavy shadow. Lay a paper/plaster grain texture at 4-10% opacity over surfaces and let tone drift slightly across a section so nothing looks factory-flat. Leave 55-75% of each screen empty: one focal item per view, placed off-centre by 8-15% on an asymmetric grid, sections separated by 96-160px of space instead of borders; where a divider is unavoidable use a 1px hairline at 20-30% opacity that stops short of both edges. Round image corners unevenly (2px, 6px, 14px, 4px on the four corners) and let one torn-paper or irregular stone silhouette break the rectangle rhythm. Typography stays quiet: a light serif (Noto Serif JP / Cormorant Garamond) at weight 300-400 only, headings 28-56px sentence case with +0.02em to +0.08em tracking, body leading 1.8, text columns capped at 600-700px, and one short vertical phrase set with writing-mode: vertical-rl as the only flourish. Buttons are transparent with a 1px ink border at 25% opacity, 2px radius, wide letter-spacing — no filled primary shouting for clicks. Product photos show cracked glaze, weathered wood and hands at work, captioned in small ash-grey text. Motion, if any, is a slow fade; no bounce, no parallax showmanship.",
 "prompt_zh": "侘寂风落地页：未漂白纸底 #F5F0E8+暖炭墨字，最多苔绿/陶土两支低饱和点缀，纸纹肌理 4-10% 透明度；每屏 55-75% 留白、焦点偏心 8-15%、区块靠 96-160px 间距而非边框分隔，图片四角不匀圆角（2/6/14/4px）；细衬线 300-400 字重、行高 1.8、窄文本栏，一句竖排字作唯一装饰，按钮透明描边不抢戏，动效只有慢淡入。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Skills Directory《Wabi Sabi Web》（未漂白色板、留白比例、偏心构图、不匀圆角、竖排字）与 Agence Wagner《Wabi-Sabi》、StyleKit Wabi-Sabi 风格页（纸底/墨字/苔绿陶土色值、细衬线、发丝线、拒绝高饱和与重阴影），2026-12-25 搜索核对要点后原创改写；https://www.skillsdirectory.com/skills/musicalbee-wabi-sabi-web ；https://www.agencewagner.com/webdesigns/examples/Wabi-Sabi.html ；https://www.stylekit.top/en/styles/wabi-sabi"
}
```

```json
{
 "id": "ecom-loyalty-points-wallet",
 "title": "会员积分钱包：余额换算+等级进度+到期提醒+兑换目录",
 "category": "电商零售",
 "styles": [
  "会员积分",
  "等级进度",
  "兑换"
 ],
 "scenario": "电商会员中心/积分页，积分数字抽象、用户不知道值多少钱、能换什么、什么时候过期时",
 "prompt": "Design a loyalty points wallet that answers three questions in order: what do I have, what does it buy, how do I get more. Top zone is a status readout, not a dashboard: one canonical spendable balance larger than anything else with the unit spelled out and its money value beside it ('2,480 points = $24.80', exchange rate stated in the interface, e.g. 100 points = $1), pending points shown separately with the date they unlock ('+120 pts from order #4471 available after Nov 20'), and the expiry rule surfaced right next to the balance, not buried in terms ('420 points expire March 31') with a clear path to spend them. Beside it, tier status: current tier badge, a progress bar with a text equivalent, and the gap in concrete terms ('520 pts to Platinum') plus what the next tier unlocks and when the tier period resets. Middle zone is the redemption catalog sorted by what the user can afford now: each reward card shows points cost first and any cash top-up second; rewards just out of reach show progress framing ('80 pts away') instead of a greyed-out dead end, and out-of-stock or limit-reached states say so plainly. Bottom zone: ways to earn as short rows with the reward badge per action (purchase, review, referral, streak). A points history ledger lists every earn, redemption and expiry with order references. Design the edge states explicitly: brand-new user at zero, balance below the cheapest reward, points just expired, tier upgrade available, redemption failed. The same balance pill, tier badge and earn callout ('Earn 120 points with this purchase') reuse the store's pricing tokens in header, product page, cart and checkout, where redemption is a single toggle showing applied value and the new order total live — never a separate visual language for loyalty.",
 "prompt_zh": "会员积分钱包按「有什么/能换什么/怎么赚」三问排版：顶部唯一可花余额最大并标注换算金额（100 分=$1）、待入账积分单独带解锁日期、到期提醒紧贴余额（420 分 3 月 31 日过期）；等级徽章+进度条+具体差距（还差 520 分到铂金）与权益；兑换目录按买得起排序、差一点的显示还差多少而非灰掉；下方赚分方式与积分流水，零余额/刚过期/兑换失败等边缘状态齐全，余额药丸与赚分提示复用全站价格样式、结账一键抵扣实时更新总价。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T09:12:00+08:00",
 "source": "同类收集，非原作摘录：JustFigma《Loyalty Program UI》（余额/等级/赚分/抵扣四组件全站复用、结账抵扣状态）与 Digital Immigrant 奖励页框架（唯一余额、换算率明示、到期紧贴余额、边缘状态清单、按买得起排序）、ZSpace 电商忠诚度 UX（待入账单独显示、等级重置说明），2026-12-25 搜索核对要点后原创改写；https://justfigma.com/designing-loyalty-programs-and-rewards-ui-in-figma/ ；https://www.digitalimmigrant.org/how-to-design-a-user-reward-page-a-build-ready-framework-for-points-coupons-and-8639b69be7b2c5fcc687 ；https://www.zspace.in/blogs/ecommerce-loyalty-program-ux"
}
```

```json
{
 "id": "mobile-air-quality-aqi",
 "title": "空气质量 App：AQI 大数字+污染物拆解+最佳外出时段",
 "category": "移动端App",
 "styles": [
  "空气质量",
  "AQI",
  "健康建议"
 ],
 "scenario": "做空气质量/雾霾 App，用户出门前要一眼知道能不能跑步、要不要戴口罩、几点空气最好时",
 "prompt": "Design a mobile air quality app that turns invisible pollution into one clear answer. The hero is a single large AQI number with its band label in words ('Unhealthy for sensitive groups'), a colour-coded meter showing where the value sits on the full scale, and the main pollutant driving it named underneath ('Main pollutant: PM2.5') — colour always paired with the word, never colour alone. Directly below, plain-language guidance for today: mask, exercise and opening windows, each as a short verdict row, plus an activity guide (run, cycle, walk, air out the home) with go / caution / avoid states. A sensitive-group mode toggle (children, older adults, pregnancy, asthma) visibly tightens every recommendation and says that it did. Then the pollutant breakdown: PM2.5, PM10, O3, NO2, SO2 and CO, each with its value, its own mini scale marker, and one plain sentence on what it is and where it comes from. An hourly AQI forecast chart for the next 24 hours highlights the cleanest-air window of the day ('Best time outside: 15:00-17:00') so users can time a run or the school walk, followed by a 4-7 day outlook with expected peaks. Saved places list shows each location's AQI chip for quick comparison, alerts are threshold-based and user-set ('Notify me above 150'), and stale data is labelled with its update time instead of pretending to be live. Include a small home-screen widget variant: AQI number, band word and next-hours sparkline. Health copy carries a quiet disclaimer that it is general information, not medical advice.",
 "prompt_zh": "空气质量 App：首屏一个 AQI 大数字+等级词+色阶标尺+首要污染物（颜色必配文字），下方口罩/运动/开窗三条大白话建议与跑步骑行等活动指南，敏感人群模式一开全部建议收紧并明示；污染物拆解 PM2.5/PM10/O3/NO2/SO2/CO 各带数值、迷你标尺和一句来源说明；24 小时预报图高亮全天最干净时段，收藏地点 AQI 对比、阈值自设提醒、数据过期标注更新时间，附桌面小组件版与健康免责声明。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-25T09:12:00+08:00",
 "source": "同类收集，非原作摘录：App Store《Air Quality Index: AQI Tracker》（实时 AQI 色阶、污染物拆解、最佳外出时段、敏感人群模式、活动指南）与《Weather AQI》（逐时 AQI 图、污染物逐项拆解、阈值自设提醒），2026-12-25 搜索核对要点后原创改写；https://apps.apple.com/in/app/air-quality-index-aqi-tracker/id6834343576?platform=ipad ；https://apps.apple.com/in/app/weather-aqi-air-quality-index/id6759970553"
}
```

## 2026-12-26 · 公开渠道收集（献血预约/宠物医院/订阅盒管理/建筑事务所官网）

来源核对：献血见 projectech 献血营管理与 Hemoglobin 献血 App 案例；宠物医院见 VetComputer 与 OpenVPM 功能页；订阅盒见 Webshop Toolbox 订阅自助控制设计与 Awtomic 客户门户文档；建筑事务所见 Runique 与 Swiper Studio 模板说明（均为搜索结果核对）。4 条均为库里没有的页面/功能类型，只进待验证区；提示词按来源要点原创改写，标注「同类收集，非原作摘录」。已与正式库及待验证区去重。

#### 献血预约与资格自检 (`mobile-blood-donation`)

```json
{
  "id": "mobile-blood-donation",
  "title": "献血预约与资格自检",
  "category": "移动端App",
  "styles": [
    "献血",
    "预约",
    "资格自检"
  ],
  "scenario": "做献血 App，需要资格自检、献血点预约与紧急用血响应时",
  "prompt": "Design a blood donation app home screen: a donor card with blood group, last donation date and a clear 'eligible again on' date computed from the minimum interval; a quick eligibility self-check (age, weight, days since last donation, recent illness/travel) that explains any failing item instead of just blocking; nearby donation centres and camps with date, time slots and remaining capacity, bookable in two taps; an urgent requests feed filtered by blood group and city showing hospital, units needed and time posted, with an availability toggle so donors can pause requests; and a giving history with donation count and badges. Calm white-and-red palette, large tap targets, no paid-donor language — verified voluntary donors only.",
  "prompt_zh": "献血 App：献血者卡（血型/上次献血/再次可献日期）+资格自检逐项说明不过原因，附近献血点时段余量两步预约，按血型城市筛紧急用血需求，可暂停接单开关与献血记录徽章。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-12-26T08:10:00+08:00",
  "source": "同类收集，非原作摘录（要点据 projectech 献血营管理与 Hemoglobin 献血 App 案例搜索结果核对，提示词原创，2026-12-26；https://projectech.in/projects/online-blood-donation-camp-management-donor-scheduling/，https://krithikram.netlify.app/case/hemoglobin/）"
}
```

#### 宠物医院诊疗工作台 (`saas-vet-clinic`)

```json
{
  "id": "saas-vet-clinic",
  "title": "宠物医院诊疗工作台",
  "category": "SaaS后台",
  "styles": [
    "宠物医院",
    "诊疗",
    "预约日历"
  ],
  "scenario": "做宠物医院管理系统，前台预约、诊室病历与收费要一条线时",
  "prompt": "Build a veterinary clinic workspace: a day agenda with one column per vet and room, colour-coded by status (booked, checked in, in exam, done, no-show), drag to move and one-click check-in that updates a shared waiting-room board on every screen; a patient record per pet with species, breed, age, weight trend, allergies and owner, and a single timeline of consultations, vaccines, prescriptions and lab results; a visit page with SOAP notes, vitals coloured against species normal ranges, vaccine batch recording and prescription dose check by weight; sign-and-lock on finished visits; billing generated from the visit, plus vaccine and recheck reminders. Few clicks, clear status, whole team on the same record.",
  "prompt_zh": "宠物医院工作台：按医生/诊室分列的日程（状态色标、拖动改期、一键签到同步候诊屏），宠物档案+诊疗时间线，SOAP 病历+体征按物种正常范围着色+按体重剂量校验，签封病历自动生成账单与疫苗提醒。",
  "tools": [
    "v0",
    "Lovable",
    "Cursor"
  ],
  "added_at": "2026-12-26T08:10:00+08:00",
  "source": "同类收集，非原作摘录（要点据 VetComputer 与 OpenVPM 兽医软件功能页搜索结果核对，提示词原创，2026-12-26；https://vetcomputer.com/，https://github.com/evangauer/openvpm）"
}
```

#### 订阅盒自助管理（跳过/暂停/取消） (`ecom-subscription-box`)

```json
{
  "id": "ecom-subscription-box",
  "title": "订阅盒自助管理（跳过/暂停/取消）",
  "category": "电商零售",
  "styles": [
    "订阅盒",
    "自助管理",
    "留存"
  ],
  "scenario": "电商订阅盒要让用户自助跳过、暂停、改频次而不是直接取消时",
  "prompt": "Design a subscription box management page that makes skip and pause easier than cancel: each subscription card shows status pill (active/paused/failed), what is in the next box, next charge date, next shipment date, frequency and total per delivery before any action; direct-labelled controls — 'Skip the order scheduled for 15 November' naming the exact delivery and the new next date, with undo; pause for one month or until a chosen restart date, stating plainly whether billing and shipments both stop; change frequency, swap or remove items, update address and card; cancel as the last option, offering skip/pause/frequency alternatives first with an optional one-tap reason, and stating whether an already-paid order still ships. Hide actions that do not apply to the current status.",
  "prompt_zh": "订阅盒自助管理：卡片先讲清下箱内容/扣款日/发货日/频次/金额，跳过写明具体哪一单与新日期可撤销，暂停可选时长并说明扣款发货是否都停，取消放最后并先给跳过/暂停/改频次替代。",
  "tools": [
    "v0",
    "Lovable",
    "Framer"
  ],
  "added_at": "2026-12-26T08:10:00+08:00",
  "source": "同类收集，非原作摘录（要点据 Webshop Toolbox 订阅自助控制设计与 Awtomic 客户门户文档搜索结果核对，提示词原创，2026-12-26；https://webshoptoolbox.com/how-to-design-self-service-subscription-controls-for-your-ecommerce-store-pause-skip-and-cancel-options/，https://docs.awtomic.com/docs/managing-subscriptions-in-the-customer-portal）"
}
```

#### 建筑事务所作品集官网 (`landing-architecture-studio`)

```json
{
  "id": "landing-architecture-studio",
  "title": "建筑事务所作品集官网",
  "category": "落地页官网",
  "styles": [
    "建筑事务所",
    "作品集",
    "画廊极简"
  ],
  "scenario": "建筑/室内设计事务所官网，要以项目影像为主、克制排版时",
  "prompt": "Design an architecture studio portfolio site like a printed monograph: calm neutral palette (soft white, warm beige, off-black, one clay accent), generous negative space and an editorial grid; a full-bleed hero project image with the studio name in large refined type; featured projects in deliberately varied compositions (full-bleed, split grid, stacked caption) rather than a repeating card template, each with title, location, year and sector in precise small captions; a project index filterable by sector, scope, status and scale; project detail pages with key facts, description, photo grid, drawings and 'explore similar projects'; studio section with principles, process photography of sketches and models, team and offices; contact with an inquiry form. Let the buildings carry the page — decoration stays out of the way.",
  "prompt_zh": "建筑事务所官网：画册式克制排版，暖米白+近黑+陶土强调色，全幅主图大标题，精选项目用不同构图排布（全幅/分栏/叠注），项目索引可按类型状态规模筛选，详情含关键数据与相似项目，工作室理念与过程影像。",
  "tools": [
    "v0",
    "Lovable",
    "Framer"
  ],
  "added_at": "2026-12-26T08:10:00+08:00",
  "source": "同类收集，非原作摘录（要点据 Runique 建筑事务所 UI 模板与 Swiper Studio 建筑工作室模板搜索结果核对，提示词原创，2026-12-26；https://www.figma.com/community/file/1587440200639458028/runique-architecture-firm-website-ui-design-figma，https://studio.swiperjs.com/templates/architecture-studio）"
}
```


## 2026-12-26 · 公开渠道同类收集（空间收集轮次，本轮 4 条进待验证区）

```json
{
 "id": "detail-bulk-action-bar",
 "title": "批量操作条：选中计数常驻+范围明示+混合资格拆分",
 "category": "细节优化",
 "styles": [
  "批量操作",
  "多选",
  "数据表格"
 ],
 "scenario": "后台列表要批量打标签/归档/删除，用户最怕选错范围、误删看不见的行时",
 "prompt": "Design bulk actions for a data table where scope is never ambiguous. Nothing is selected at rest: no permanent bulk buttons. Selecting the first row (checkbox, Shift-click for a contiguous range, Space on a focused row) swaps the table toolbar in place — same position, table does not shift down — into a selection toolbar whose most prominent copy is the live count ('14 selected'), always visible even after scrolling, with the 2-3 most frequent non-destructive actions as buttons, the rest in an overflow menu, destructive actions visually isolated, and a Clear control. The header checkbox selects only the visible page and shows an indeterminate state for partial selection; then an inline banner offers the wider scope as a separate explicit step ('All 25 on this page are selected — Select all 3,500 matching'), and choosing it updates the banner and count in words. Mixed eligibility is stated before running, never silently dropped: 'Approve 15 invoices? 5 are already paid and will be skipped.' Confirmation scales with reversibility and blast radius: reversible small sets run immediately with an undo toast naming the count; destructive or large sets confirm with the exact count and impact in the title and a verb-first button. During the run show progress; afterwards report succeeded, skipped and failed separately, with retry that re-runs only the failed items. On mobile there are no checkboxes by default: long-press or a Select button enters an explicit selection mode, the header becomes count plus Cancel, and actions move to a bottom bar within thumb reach (three plus overflow). Rule throughout: if the interface cannot say exactly which records will change, the command is not ready to run.",
 "prompt_zh": "批量操作条：未选中时不常驻按钮，选中首行后工具栏原地切换为选中态、计数「14 已选」滚动也常驻，常用动作直出、其余进溢出、危险动作隔离；表头勾选只选本页（半选态），横幅再明示「选全部 3500 条匹配」；混合资格先拆分告知（批准 15 张、5 张已付将跳过），可逆小批量直接执行带撤销，破坏性大批量按确切数量确认；结果分成功/跳过/失败汇报、重试只跑失败项，移动端长按进选择模式、动作落底部拇指区。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-26T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Statecraft《Bulk Actions UX Pattern》（原地切换工具栏、计数常驻、本页 vs 全部匹配、混合资格拆分）与 BuiltUX《Bulk Action Bar UX》、Figr《Bulk Actions UX》（五步序列、确认按可逆性与影响面缩放、失败重试），2026-12-26 搜索核对要点后原创改写；https://statecraftux.com/patterns/bulk-actions ；https://builtux.com/bulk-action-bar-ux-multi-select-tables-saas-2026/ ；https://figr.design/blog/bulk-actions-ux"
}
```

```json
{
 "id": "detail-autosave-draft-recovery",
 "title": "自动保存与草稿恢复：状态常驻+失败明示+版本对比",
 "category": "细节优化",
 "styles": [
  "自动保存",
  "草稿恢复",
  "编辑器"
 ],
 "scenario": "长表单/文章编辑器用户写了一大段，怕关标签、断网、崩溃后内容丢失时",
 "prompt": "Design autosave and draft recovery for a long-form editor or form so the user never has to wonder whether their work is safe. A save-status indicator sits in a fixed spot near the title or submit action and cycles through plain states — Editing, Saving, Saved with the time ('Saved 10:42') — announced politely to assistive tech, never a spinner with no words. Saving is debounced (about 800ms after typing pauses for long text, faster for short fields), also fires on blur and navigation intent, and Cmd/Ctrl+S still works as an explicit fallback; 'Saved' (draft protected) and 'Published/Submitted' are visibly different states. Every edit also persists locally, so a crash, accidental tab close or dead network loses nothing. Failure is communicated immediately and specifically, not buried: the indicator turns to a warning naming what failed and when ('Household income answer failed to save at 10:42'), the latest typed value stays visible and copyable, and scoped recovery actions sit right there — Retry save, Copy answer, Restore last saved, Continue after saved — with unsafe continuation (submit/publish) blocked or clearly warned until the risk resolves. On return, a recovery prompt shows the unsaved draft's timestamp and a preview with Restore, Preview and Discard; never silently override either the local draft or the server version. When local and server diverge (another device, a collaborator), show both versions side by side with their timestamps and let the user compare, choose, merge or duplicate — never pick a winner silently. Keep a version history of meaningful snapshots, previewable before restoring, where restoring creates a new version instead of deleting the current one. Session timeout mid-edit re-authenticates in place and restores the draft rather than discarding it.",
 "prompt_zh": "自动保存与草稿恢复：保存状态固定位置常驻（编辑中/保存中/已保存 10:42），停顿约 800ms 防抖保存+失焦保存+Cmd+S 兜底，「已保存草稿」与「已发布」明确区分；每处编辑同步存本地，崩溃关标签不断稿；保存失败立刻点名哪一字段几点失败、最新值保持可见可复制，就地给重试/复制/恢复上次保存/保存后继续，未解决前拦住提交；回来时恢复提示带时间戳与预览（恢复/预览/丢弃），本地与服务器分叉时双版本并排对比让用户选、绝不静默覆盖，版本历史可预览、恢复生成新版本，会话超时原地重登不断稿。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-26T09:12:00+08:00",
 "source": "同类收集，非原作摘录：UX Patterns Guide《Autosave recovery》（失败点名、恢复动作就地、最新值可见可复制）与 JobPrep Arena《Designing Transparent Auto-Save and Draft Recovery》（状态常驻、本地持久化、恢复三选项、冲突双版本并排）、VibeFix 草稿自动保存指南（三层防护、防抖分档），2026-12-26 搜索核对要点后原创改写；https://uxpatternsguide.com/patterns/autosave-recovery/ ；https://jobpreparena.com/blog/designing-transparent-auto-save-and-draft-recovery-states-to-minimize-user-anxiety ；https://vibefix.work/en/explore/vibe-project-draft-autosave-guide"
}
```

```json
{
 "id": "smart-home-routine-builder",
 "title": "智能家居自动化编辑器：当/如果/那么+试运行+失败兜底",
 "category": "智能家居",
 "styles": [
  "自动化",
  "规则编辑器",
  "场景"
 ],
 "scenario": "智能家居 App 要让普通用户自己搭「日落后开门亮玄关灯」这类自动化，又怕误触发时",
 "prompt": "Design a smart-home routine builder readable as one plain sentence: WHEN a trigger happens, IF conditions hold, THEN actions run — three stacked sections labelled exactly that way, each row a tappable sentence fragment ('When: front door opens', 'Only if: after sunset and someone is home', 'Then: hallway light on at 20%'). Triggers cover time, sunrise/sunset with offsets (preferred over fixed clock times for lighting), motion and contact sensors, device state changes, arrival/departure and voice phrases; conditions narrow context (time window, weekday, home/away/night/guest mode, a state held for a duration like 'door open for 5 minutes') and are visually distinct from triggers — a precondition is not another trigger, and the UI says so with an 'only if' toggle. Actions are an ordered, reorderable list with optional delays between steps, and one failing step (a device offline) never halts the rest of the sequence. Every routine card in the list reads as its full sentence summary with an enable switch, last-run time and a plain-language name ('Hallway night light'), grouped by mode. Before saving, a Test run executes the actions now and reports each step's result; a 'why didn't it run' history explains skipped runs by naming the unmet condition ('Skipped 21:03 — mode was Guest'). Failure is never silent: an unavailable device produces a notification and a fallback option instead of pretending success, and every routine has an obvious manual override (pause until tomorrow, disable) so people stay in control. Warn in place about classic misfires — a motion light with no darkness condition, two routines fighting over the same device — as gentle inline hints, not blocking errors.",
 "prompt_zh": "智能家居自动化编辑器按一句话读：当（触发）/只有当（条件）/那么（动作）三段堆叠、每行是可点的句子片段；触发含日出日落偏移（优于固定时刻）、传感器、到家离家，条件含模式（在家/离家/夜间/客人）与状态持续时长，且与触发明确区分；动作可排序可加延迟、单步失败不中断整串；列表卡片即整句摘要带开关与上次运行，保存前可试运行逐步报结果，「为何没运行」历史点名未满足的条件，设备离线发通知给兜底不假装成功，可随时暂停覆盖，经典误触发（感应灯没加天黑条件、两条规则抢同一设备）就地温和提示。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-26T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Technygrow《Building Smart Home Routines That Actually Work》（触发/条件/动作解剖、日落偏移、模式、序列失败不中断、试运行）与 Bettesworth 自动化公式（WHEN/IF/THEN/WAIT/UNLESS/失败兜底）、Homatic SmartThings 例程编辑器说明（If/Then 两半、precondition 区分、状态持续条件），2026-12-26 搜索核对要点后原创改写；https://technygrow.com/guides/building-smart-home-routines/ ；https://bettesworthconstruction.com/automation-ideas-for-everyday-life-routines-that-make-smart-homes-actually-useful/ ；https://www.homatic.ai/how-to-build-smart-home-automations/"
}
```

```json
{
 "id": "doc-contract-redline-review",
 "title": "合同修订审阅：删除线/插入色+逐条接受拒绝+轮次对照",
 "category": "简历文档",
 "styles": [
  "合同",
  "修订痕迹",
  "审阅"
 ],
 "scenario": "法务/商务要审对方发回的合同改动，逐条决定接受、拒绝还是再改一版时",
 "prompt": "Design a contract redline review screen where every proposed change is settleable one at a time. Header states the contract's short name, both version labels being compared ('v2 ours → v3 theirs'), who holds the pen, and a live count of open changes; a view switch toggles between All markup, Clean (as if all accepted) and Original. The document column keeps standard conventions: deletions struck through and still readable, insertions underlined in a contrasting colour exactly where the new words go, a replacement shown as deletion-then-insertion of only the words that changed ('60 days' struck, '30 days' inserted) — never a whole paragraph struck to fix one number, and formatting-only noise filtered out by default with a toggle to reveal it. A right rail lists changes as cards in document order, each naming the clause and the change as a verb phrase ('Cap data-breach claims at 2x fees'), classified by what it does to the deal — substantive (money, risk, deadline, duty), drafting (same deal, different words) or housekeeping (numbering, typos) — with the margin comment explaining why, Accept filled and Reject outlined side by side; settling dims the losing side, rewrites the card to state what now stands, decrements the open count and replaces both buttons with Undo. Filters slice the rail by clause type (payment, term and renewal, liability, ownership, data), by author and by open/settled; clicking a card scrolls the document to the mark and vice versa. A clause history strip shows each side's position across negotiation rounds so wording rejected two rounds ago is recognisable when it returns. Guardrails: warn before sending if internal comments remain, show a self-run comparison result (their file vs the exact version sent) so unmarked changes cannot hide, and keep Accept-all/Reject-all behind a confirmation that names the count.",
 "prompt_zh": "合同修订审阅：页眉写清合同名、对比的两版（v2 我方→v3 对方）、谁执笔与未决改动数，可切全部标记/干净版/原版；正文守惯例——删除线保留可读、插入下划线异色就地显示、替换只划改动的词（60 天→30 天）、纯格式噪声默认过滤；右栏改动卡按文档序、标题是动词短语并分实质/措辞/事务三类，带边注理由，接受实心拒绝描边并排，定案后败方变暗、卡片改述现行文本、计数减一并变撤销；可按付款/期限/责任/权属/数据等条款类型与作者筛选，点卡与正文互跳；条款轮次条显示双方历轮立场防旧措辞回潮，发送前提醒内部评论未清、自跑对比揪未标记改动，全部接受/拒绝要报数确认。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-26T09:12:00+08:00",
 "source": "同类收集，非原作摘录：BrieflyGo《How to Redline a Contract》（删除线/插入/边注惯例、只改必要的词、格式噪声）与 Bruno Delorence redline review 组件（逐条定案、接受拒绝并排、定案后撤销、计数递减）、MeetRiver 修订对照与回应日志（按对交易的影响分类、条款轮次史、自跑对比防未标记改动），2026-12-26 搜索核对要点后原创改写；https://www.brieflygo.com/docs/how-to-redline-a-contract ；https://brunodelorence.com/components/redline-review ；https://meetriver.com/tools/redline-comparison-and-response"
}
```

## 2026-12-27 · 公开渠道同类收集（本轮 4 条进待验证区）


#### 图书馆预约取书：馆藏状态+取书点+到期提醒 (`mobile-library-reservation`)

```json
{
 "id": "mobile-library-reservation",
 "title": "图书馆预约取书：馆藏状态+取书点+到期提醒",
 "category": "移动端App",
 "styles": [
  "图书馆",
  "预约",
  "取书"
 ],
 "scenario": "读者想查一本书在不在馆、预约后去哪取、借的书何时到期时",
 "prompt": "Design a public-library app organised around three reader tasks: find a title, reserve a copy, and track loans. Catalogue search is debounced with filters for category, availability and format; each result shows cover, title, author and a plain availability state (On shelf at Central, 2 copies out, due back Mar 3) — never a Reserve button enabled before availability is actually checked. Book detail separates content from action: bibliographic info and shelf location first, then Reserve with pickup-branch choice; if reservation is blocked (already borrowing it, reservation cap reached) the button is disabled with the reason written next to it, and if all copies are out, offer notify-me instead. Confirmation states what was reserved, where to pick it up, and by when, and the reservation appears under My Loans with a pickup code and expiry countdown. My Loans lists current loans with due dates sorted by urgency, one-tap renew where allowed (with the reason when not), and overdue items in a warning colour with the fine amount. Distinguish empty search results (offer to revise the query), service unavailable, and signed-out (sign in and return to the same book) as three different states.",
 "prompt_zh": "图书馆 App 按找书/预约/看借阅三件事组织：搜索防抖+分类在馆筛选，结果写清在馆状态（在架/借出预计归还日），详情先书目与架位再预约选取书馆，被拦时按钮禁用并写原因、全借出改到货通知；确认页写清取什么去哪取何时前取，借阅页按到期紧迫排序、可续借一键续、逾期显罚款，空结果/服务不可用/未登录三种状态分开。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T08:10:00+08:00",
 "source": "同类收集，非原作摘录（要点据 BookFinder 图书馆 UX 案例与图书馆 App 信息架构指南搜索结果核对，提示词原创，2026-12-27；https://contra.com/p/cQXWPsoE-a-gateway-to-the-world-of-literary-exploration-and-knowledge，https://1938.com.es/en/mobile-app-architecture-wireframes）"
}
```

#### 租车取还车验车：同角度拍照+损伤标注+押金拆分 (`mobile-car-rental-inspection`)

```json
{
 "id": "mobile-car-rental-inspection",
 "title": "租车取还车验车：同角度拍照+损伤标注+押金拆分",
 "category": "移动端App",
 "styles": [
  "租车",
  "验车",
  "拍照清单"
 ],
 "scenario": "自助租车取车还车时，用户怕旧伤算到自己头上、押金扣得不明不白时",
 "prompt": "Design a self-service car-rental pickup and return inspection flow where pickup creates the evidence baseline and return is judged against it. Pickup: booking card with pickup window and address, identity check, then a guided photo checklist — front, back, left, right, each corner, interior, odometer, fuel/charge gauge — with progress ('3 of 5 photos'), timestamped captures that cannot be replaced after upload, and retake before confirming. Existing damage is marked by tapping a top-view car diagram: a pin drops, a sheet asks type (scratch, dent, chip, crack), size and note, and pins from earlier rentals show in amber so old damage is visibly not yours. Confirming shows the summary and unlocks the car (with a Bluetooth fallback note when there is no network). Return mirrors pickup exactly — same photo angles mandatory at both ends, same odometer and fuel slots — then submits as a request, not a closed case: the store confirms, and any extra fees (over-mileage, over-time, cleaning) are itemised for a second payment before the deposit moves. Deposits are shown as two separate pots (vehicle deposit, violation deposit) with separate refund timelines, never one blended number.",
 "prompt_zh": "租车自助验车：取车建证据基线、还车按基线判，引导拍照清单（前后左右四角/内饰/里程/油电量）带进度、照片带时间戳上传后不可替换，点俯视图车身落损伤钉选类型大小、旧伤琥珀色区分；确认后解锁（无网蓝牙兜底），还车同角度同槽位必填、提交只是待门店确认，超里程超时等费用逐项列明再付款，车辆押金与违章押金两笔分开显示退款时限。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T08:10:00+08:00",
 "source": "同类收集，非原作摘录（要点据 X-Rent 取车验车流程与 Ptaxi 还车验车押金说明搜索结果核对，提示词原创，2026-12-27；https://docs.afaqy.pro/en/x-rent，https://www.ptaxi.net/blog/car-rental-return-inspection-and-deposit-refund/）"
}
```

#### 志愿者班次报名：容量进度+冲突点名+候补不冒充确认 (`saas-volunteer-shifts`)

```json
{
 "id": "saas-volunteer-shifts",
 "title": "志愿者班次报名：容量进度+冲突点名+候补不冒充确认",
 "category": "SaaS后台",
 "styles": [
  "志愿者",
  "班次排班",
  "报名"
 ],
 "scenario": "公益组织排志愿者班次，怕超报、撞班、候补被当成已确认时",
 "prompt": "Design a volunteer shift sign-up board where fill state is always legible. Shifts are grouped by place and day; each shift row shows role, hours, and a progress bar of signed-up against needed ('Packing 6 of 8') that turns green when full, with capacity and waitlist as separate, clearly labelled states — a waitlist place is never styled or worded like a confirmed one. Signing up is one press and leaving is one press, but a clash is refused in words: if the volunteer already holds an overlapping shift, name that shift in the status line instead of signing them up, and back-to-back shifts that merely touch are allowed. Filters narrow by place, skill and tag (outdoors, remote, family-friendly) without changing the list height, so rows do not jump. The volunteer's own commitments view totals their hours, shows check-in state, and explains cancellation effects before they confirm (who gets promoted from the waitlist). Organizer side: publish shifts with capacity, skills and recurrence, see live fill rates, pull a roster, and export CSV for check-in day; duplicate sign-ups for the same shift are rejected with a plain message. Empty states distinguish no shifts published, all shifts full (join waitlist), and filters matching nothing.",
 "prompt_zh": "志愿者班次报名：按地点日期分组，每班角色时段+报名进度条（6/8，满员变绿），候补与已确认样式措辞严格分开不冒充；报名退班各一键，撞班直接点名已占班次拒绝、首尾相接不算撞；按地点技能标签筛选不改变列表高度防跳动，我的承诺页汇总工时与取消后果（谁从候补递补），组织者可发布带容量技能重复规则的班次、看实时满员率、导名单 CSV，重复报名明确拒绝。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T08:10:00+08:00",
 "source": "同类收集，非原作摘录（要点据志愿者管理排班指南与 Shiftly 班次调度搜索结果核对，提示词原创，2026-12-27；https://yeshbe.com/blog/build-a-volunteer-management-and-shift-sign-up-app，https://devpost.com/software/shiftly-volunteer-shift-scheduler）"
}
```

## 2026-12-27 · 公开渠道同类收集（空间收集轮次，本轮 4 条进待验证区）

#### 分页：范围总数常驻+截断页码+跳页与失效深链兜底 (`detail-pagination-range`)

```json
{
 "id": "detail-pagination-range",
 "title": "分页：范围总数常驻+截断页码+跳页与失效深链兜底",
 "category": "细节优化",
 "styles": [
  "分页",
  "数据表格",
  "位置感"
 ],
 "scenario": "后台/搜索结果有几千条，用户要知道自己在哪、还剩多少、能跳到指定页时",
 "prompt": "Design pagination for a work table or search result set where position is never a guess. The footer always states the range and total in words ('51–100 of 1,284'), never just 'Page 2', alongside a page-size selector with a few clearly tiered choices (10 / 25 / 50 / 100) that is remembered per user. Numbered pages truncate to at most 7–9 buttons keeping first, last and a window around the current page ('1 … 14 [15] 16 … 47'), the current page marked by contrast and aria-current, Previous/Next disabled but still visible at the boundaries so the layout never shifts. For thousand-page sets add a compact go-to-page input as a power-user affordance, validating out-of-range input inline instead of silently clamping. The page lives in the URL (?page=3) so positions are shareable and Back works; changing filters or page size returns to page 1, and changing page scrolls to the top of the table, not the top of the page, moving focus there for keyboard and screen-reader users with an aria-live announcement of the new range. Edge cases are designed, not improvised: a deep link to a page that no longer exists lands on the last valid page with a notice rather than an empty screen; when exact totals are too expensive to count, show '1,000+' and keep Previous/Next working; row selection persists across pages by id with the total selected shown in the toolbar. On mobile, drop tiny page numbers for a Load more button that states the remainder ('Show 50 more · 1,184 remaining') so the footer stays reachable. Rule of thumb shown in the design: paginate when users must locate, compare or return to a position; reserve infinite scroll for grazing feeds.",
 "prompt_zh": "分页位置感：页脚永远写范围与总数（51–100 / 共 1284）而非只写第几页，每页条数分档选择并记住；页码截断保留首尾与当前窗（1 … 14 [15] 16 … 47）最多 7–9 个，上下页到界禁用不隐藏防布局跳动；千页级加跳页输入且越界行内报错不静默夹取；页码进 URL 可分享可后退，改筛选或条数回第 1 页，翻页滚到表格顶部并移焦、aria-live 播报新范围；深链指向已消失页落到最后有效页并提示，总数算不起时显 1000+ 仍可翻，跨页勾选按 id 保留并显总数，移动端改「再显示 50 条 · 还剩 1184」不挤小页码。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T09:13:00+08:00",
 "source": "同类收集，非原作摘录：Statecraft《Pagination UX Pattern》（范围总数、页码进 URL、失效深链、移动端 Load more 显剩余）与 Andrew Coyle《Design Better Pagination》（截断逻辑、总数透明、条数分档、跳页）、Stellae Pagination 组件指南（禁用不隐藏、aria-live、移焦），2026-12-27 搜索核对要点后原创改写；https://statecraftux.com/patterns/pagination ；https://www.andrewcoyle.com/blog/design-better-pagination ；https://www.stellae.design/components/pagination"
}
```

#### Webhook 投递日志：失败原因点名+原文载荷+一键重放 (`saas-webhook-delivery-replay`)

```json
{
 "id": "saas-webhook-delivery-replay",
 "title": "Webhook 投递日志：失败原因点名+原文载荷+一键重放",
 "category": "SaaS后台",
 "styles": [
  "Webhook",
  "开发者控制台",
  "投递日志"
 ],
 "scenario": "开发者接了 Webhook 收不到事件，要自查是超时、签名错还是自己服务挂了时",
 "prompt": "Design a webhook delivery log for a developer platform that answers 'what failed and why' without a support ticket. Configuration and deliveries sit on the same page or one click apart. Each delivery row is scannable without opening: event type in the exact documented name in monospace (invoice.paid), timestamp with timezone and relative time on hover, attempt number, response latency, and a status that is never colour alone — the HTTP code (200 / 404 / 500) or, when there was no response, the named failure reason, because timeout, DNS failure and TLS error are three different fixes; a slow 200 is flagged as a timeout-in-waiting. Filters slice by endpoint, event type, status and time range. The detail drawer is where debugging happens: the full request exactly as transmitted — headers, signature header, and the raw payload bytes verbatim with a copy button that copies the verbatim bytes (never a reformatted body, which would break signature comparison) — plus the response body truncated with expand, and a retention/masking note for personal data and secrets. The retry policy is written on the page in plain language ('We retry up to 8 times over 24 hours with backoff, then disable the endpoint and email you'), with an attempt timeline showing each try's time, code and next scheduled retry, and an exhausted state labelled in words ('Gave up'). Two controls are first-class: Resend this delivery, replaying the exact event under the same event id so receivers can deduplicate, and Send a test event per event type, clearly marked as test and appearing in the same log so the send–receive–verify loop checks out in one place. Endpoint health is summarised up top (success rate, consecutive failures, auto-disabled state with re-enable), and signature help shows which headers were signed and warns that re-serialising JSON breaks verification.",
 "prompt_zh": "Webhook 投递日志：配置与投递记录同页，每行不展开可扫——事件名等宽原名、带时区时间、尝试序号、响应耗时，状态不用纯颜色、写 HTTP 码或点名失败原因（超时/DNS/TLS 是三种修法），慢 200 标预警；详情抽屉给原样请求头、签名头与原始载荷字节（复制也是原文，防重排版毁签名核对）、响应体截断可展开、个人数据留存与脱敏说明；重试策略用人话写在页面上（24 小时 8 次退避后停用端点并发邮件），尝试时间线显每次结果与下次重试，耗尽标「已放弃」；一键重放同一事件 id 供接收方去重，测试事件标明并进同一日志闭环核对，顶部汇总端点健康与自动停用恢复。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T09:13:00+08:00",
 "source": "同类收集，非原作摘录：DEV《Webhook Delivery Logs: Show Developers What Failed Without Making Them Guess》（行内五要素、失败点名、载荷原文、重试策略人话、重放与测试事件）与 PublishBuddy Webhook 签名/重试文档（同 id 重投、exhausted 显 Gave up、连续失败停用端点）、BuiltUX Webhook 管理 UX（端点健康、载荷检查器、重试沙盒四层），2026-12-27 搜索核对要点后原创改写；https://dev.to/og_gravix/webhook-delivery-logs-show-developers-what-failed-without-making-them-guess-5b47 ；https://docs.publishbuddy.com/webhooks/signing ；https://builtux.com/b2b-saas-webhook-management-event-log-ux-debugging-2026/"
}
```

#### 信封预算：待分配归零+信封液面+超支挪钱补洞 (`fin-envelope-budget`)

```json
{
 "id": "fin-envelope-budget",
 "title": "信封预算：待分配归零+信封液面+超支挪钱补洞",
 "category": "金融",
 "styles": [
  "信封预算",
  "纸质账本",
  "移动端"
 ],
 "scenario": "想按类别管住月度花销、每笔钱先有去处、某类超了要从别类挪时",
 "prompt": "Design a mobile envelope-budgeting app with a warm paper-ledger look: cream backdrop, ink-charcoal figures, sage green for positive balances and terracotta clay reserved only for overspending — colour appears only on money, everything structural stays calm ink on cream, amounts in tabular figures aligned to the cent. The month header leads with two numbers: safe-to-spend / left in envelopes, and a 'Ready to assign' pill that must reach zero (every dollar given a job); over-assigning turns it negative with a plain explanation. Each category is an envelope row or card whose fill level is the gauge — fill rises (or drains) with spent ÷ budget, no separate progress bars — showing assigned, activity and available as three distinct numbers, grouped under Needs / Wants / Savings with per-group totals. An overspent envelope turns clay, shows the exact over amount and a Cover action: pick a category with room (options that cannot cover the whole gap are greyed with their remaining shown), confirm, and both envelopes animate to their new balances while the month total stays unchanged. Moving money also works proactively via drag-one-envelope-onto-another or a bottom sheet with From/To selects showing remainders, a large amount with steppers and quick chips, and a confirm button naming the move ('Move $40 to Dining out'). Adding a spend previews what the category will keep before saving. Month switching shows closed months with rollover amounts and future months as not-yet-started; leftover rolls forward, last month's overspend does not haunt this month. Category detail shows a percent-spent meter, a four-week spend pattern and its transactions; a ledger tab lists dated transactions with category tags and income/expense colour discipline.",
 "prompt_zh": "信封预算 App：纸质账本风（奶油底、墨色数字、鼠尾草绿表结余、陶土色只给超支，颜色只上钱），月头显信封余量与「待分配」必须归零（每笔钱有去处、超分配变负并说明）；每类是一个信封、液面即仪表（已花/预算，无多余进度条），分配/活动/可用三数分开，按必需/想要/储蓄分组带组小计；超支信封变陶土显确切超额，点补洞从有余类挪（补不满的选项置灰显余量），挪后双信封动画、月总额不变；也可拖信封叠挪或底部表单选从哪到哪带余量、金额步进与快捷筹码、按钮写明挪多少到哪；记一笔先预览该类还剩多少，月份可切看结转、旧超支不带入新月。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T09:13:00+08:00",
 "source": "同类收集，非原作摘录：Sleek Envelope 预算模板（纸质账本、颜色只上钱、信封液面、安全可花）与 Design Lounge 信封预算屏（液面=已花/预算、超支珊瑚、拖拽挪钱、月份切换结转）、Meridian 信封预算指南（待分配归零、分配/活动/可用三数、结转规则），2026-12-27 搜索核对要点后原创改写；https://sleek.design/templates/budgeting-app ；https://www.designlounge.live/p/fintech-budget-envelopes ；https://meridianmoney.app/help/budgeting"
}
```

#### 智能门锁访客码：三类权限+到期自动失效+开锁审计 (`smart-home-lock-guest-access`)

```json
{
 "id": "smart-home-lock-guest-access",
 "title": "智能门锁访客码：三类权限+到期自动失效+开锁审计",
 "category": "智能家居",
 "styles": [
  "智能门锁",
  "访客权限",
  "审计日志"
 ],
 "scenario": "要给保洁、客人、维修工开门，又怕码发出去收不回、不知道谁进过时",
 "prompt": "Design smart-lock guest access management where every code has an owner, a window and an expiry — never a shared master code. The access list groups people by type with plain labels ('Cleaner · Tue 10:00–13:00', 'Guest · this weekend') and each row shows code type, active window, last used and a one-tap revoke. Creating access starts by choosing the type, explained in one line each: Permanent for family (24/7, no expiry, visually flagged as the risky kind), Recurring schedule for cleaner/dog-walker (specific weekdays and hours, inactive outside them), Temporary for guests and contractors (explicit start and end datetime, auto-expires, with AM/PM and timezone double-checks and a small buffer suggestion), and One-time for deliveries (single unlock, then dead). Each person gets a unique auto-generated code — reuse across people is blocked with the reason (logs become meaningless) — shown once with secure-share actions and instructions for the guest, never the owner's own code. Before saving, a summary reads back the whole grant as a sentence ('Maria can unlock Front Door Tuesdays 10:00–13:00, starting Jun 3, until revoked') and warns on classic mistakes: no end date on a temporary code, window wider than the visit, lock clock/timezone out of sync. The activity log is an audit trail: who unlocked, when, by code/app/fingerprint, failed attempts and tamper alerts, filterable by person, with push-notification toggles for unlocks and failures. Expired codes move to a greyed history instead of vanishing, a periodic access-audit prompt surfaces stale grants ('Contractor code still active after 90 days — keep or revoke?'), and auto-lock timing (1–5 minutes) sits next to access settings. Revocation is instant, confirmed by name, and the log records it.",
 "prompt_zh": "智能门锁访客权限：每个码有主人、时窗、到期日，绝不共用主码；列表按人分组标签写清（保洁·周二 10–13 点），每行显类型、有效窗、上次使用与一键撤销；新建先选类型并一句话讲清——长期（家人 24 小时、标为高风险）、周期排班（保洁遛狗、窗外自动失效）、临时（客人维修、起止时间自动过期、核对上下午与时区、建议留缓冲）、一次性（快递、用后即废）；一人一码禁止复用并说明原因（否则日志无意义），码只显一次带安全分享；保存前整句复述授权并警告无到期日、时窗过宽、锁时钟不同步；活动日志即审计（谁何时用什么方式开锁、失败尝试、防撬告警）可按人筛选，过期码进灰色历史不消失，定期审计提醒僵尸授权，自动上锁时长与权限设置相邻，撤销即时且记入日志。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-27T09:13:00+08:00",
 "source": "同类收集，非原作摘录：SureLockKey 门锁码管理指南（长期/排班/临时三类、季度权限审计）与 DataRemovalAcademy 访客码安全分享（临时码/一次性/移动钥匙、一人一码、缓冲时窗、日志与撤销）、Suojieyun App 说明（一次性与定时密码、开锁审计记录），2026-12-27 搜索核对要点后原创改写；https://surelockkey.com/blog/change-electronic-door-lock-codes-app/ ；https://dataremovalacademy.com/share-smart-lock-access-with-guests-safely-temporary-codes-logs-and-revocation/ ；https://www.lingbits.com/en/bt-link-app/"
}
```

## 2026-12-28 · 公开渠道同类收集（搬家报价/会议议程/家电维修/共享办公工位）

来源核对：4 条均于 2026-12-28 经 web 搜索核对公开渠道主题要点（Appy Club/Swarmz/VibeFather 搬家报价、OpenDesign/Brella 会议议程、Appy Club/Swarmz 家电维修、ShipNative/Swarmz 工位预订），只按主题原创改写，标注「同类收集，非原作摘录」。去重：与正式库及待验证区既有 id/场景+风格均不重复（搬家、会议参会日程、家电维修、工位预订均为库内未有场景；会议议程区别于待验证区会议活动落地页 landing-conference-event，是参会者日程工具非售票页）。4 条均无来源视频，按旧法生成验证；本轮验证额度已用满，只进待验证区。added_at 统一记本轮时间 2026-12-28T08:10:00+08:00。

#### 搬家报价：按房间盘点+体积估算+透明账本 (`mobile-moving-quote`)

```json
{
 "id": "mobile-moving-quote",
 "title": "搬家报价：按房间盘点+体积估算+透明账本",
 "category": "移动端App",
 "styles": [
  "搬家",
  "报价",
  "清单"
 ],
 "scenario": "搬家前要自己盘点家具、拿到可信报价而不是等电话回访时",
 "prompt": "Design a moving quote flow (mobile-first) that answers practical questions before asking for contact details. Step 1: home size and move date with real availability. Step 2: room-by-room inventory (living room, kitchen, bedrooms) — each item has a volume value, box counts are a separate line with plus/minus for small/medium/book boxes because boxes are what people undercount, and special-handling flags for piano, safe and glass. Step 3: access questions that change crew time — flights of stairs, elevator, parking distance, long carry. A persistent estimate ledger stays visible (sticky bottom sheet on mobile) explaining labor, truck size, crew, hours and mileage charges instead of one opaque number; changing any item updates volume, recommended truck and price range together. The pricing rule is stated in one sentence on the page. Booking carries the current estimate into the final step with a deposit to lock the date, and a moving-day checklist (parking cleared, elevator reserved, boxes packed) is sent after booking. Warm ivory surfaces, deep spruce text, restrained apricot accent, tabular numbers.",
 "prompt_zh": "搬家报价：先答实用问题再要联系方式，按房间盘点家具（每件带体积、纸箱单独一行加减、钢琴保险柜标特殊搬运），再问楼层电梯停车等影响工时的问题；估价账本常驻展开人工/车型/里程构成，改任何一项体积与价格同步变，计价规则一句话写明，预订带估价付定金锁日期，事后发搬家日清单。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Appy Club 搬家公司 App（引导盘点、真实档期、即时估价、定金锁日期、搬家日清单）与 Swarmz 搬家报价系统（按房间清单、体积、纸箱单列、特殊物品、进出条件、计价规则一句话）及 VibeFather Moving Company Quote Page（透明估价账本），2026-12-28 搜索核对要点后原创改写；https://www.appy.club/apps-for/moving-companies ；https://swarmz.net/blog/build-your-own-moving-quote-system ；https://vibefather.ai/templates/moving-company-quote-page"
}
```

#### 会议议程：按时段收藏+冲突显形+改场通知 (`mobile-conference-agenda`)

```json
{
 "id": "mobile-conference-agenda",
 "title": "会议议程：按时段收藏+冲突显形+改场通知",
 "category": "移动端App",
 "styles": [
  "会议",
  "议程",
  "收藏"
 ],
 "scenario": "参会者要在多轨会议里拼自己的日程、怕撞场和临时改会议室时",
 "prompt": "Design a conference companion app, mobile-first, three connected views: Schedule, Session detail, My day. Schedule: date selector chips, track and type filters, session rows with a narrow time column, track color bar, uppercase track label, bold title, room, and a circular plus to bookmark. My day lists bookmarked sessions in time order and shows overlapping saved sessions explicitly as a conflict banner — never silently remove a selection; if a bookmark overlaps an open networking slot, ask before blocking it. Room changes and schedule changes arrive as notices pinned to the affected session, not a generic feed. Session detail: dark surface, track label, large title, speakers, room with a mini map hint, bookmark and share. Timezone is always labeled (venue time), reminders fire before bookmarked sessions, and the agenda syncs to the phone calendar. Black, white and one acid-yellow accent, bold conference typography, bottom navigation Schedule / My day / Notices / More.",
 "prompt_zh": "会议议程 App：日程/详情/我的一天三视图，日期 chips 加轨道筛选，场次行时间列加轨道色条一键收藏；收藏撞场显式报冲突绝不悄悄删，与社交时段重叠先询问，改会议室通知钉在对应场次上，时区标注场馆时间，可同步手机日历；黑白加酸黄粗排版。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T08:10:00+08:00",
 "source": "同类收集，非原作摘录：OpenDesign Event Companion Schedule（按时间轨道浏览、个人议程、冲突与改场通知显式呈现）与 Brella 收藏场次帮助（My Schedule、与社交时段重叠询问、日历同步），2026-12-28 搜索核对要点后原创改写；https://open-design.ai/prompts/event-companion-app/ ；https://help-attendees.brella.io/en/articles/180563-bookmark-sessions-and-change-the-schedule-view"
}
```

#### 家电维修预约：先选家电故障+照片诊断+费用明示 (`mobile-appliance-repair`)

```json
{
 "id": "mobile-appliance-repair",
 "title": "家电维修预约：先选家电故障+照片诊断+费用明示",
 "category": "移动端App",
 "styles": [
  "维修",
  "预约",
  "诊断"
 ],
 "scenario": "家里电器坏了，想先知道大概什么问题、多少钱、什么时候能来修时",
 "prompt": "Design an appliance repair booking app, mobile-first. Appliance first: washing machine, fridge, oven, dishwasher, dryer as big tap targets, each opening its common faults written in customer words ('won't drain', 'not cooling', 'error code on display'), never technician jargon. Then brand and model fields with a hint where the model plate hides, plus photo upload for the error code or visible damage — one photo of the display is worth a paragraph of description. The diagnostic fee is shown next to the slot picker in plain sight, with whether it is deducted from the repair bill; arrival windows are real two-hour ranges. After diagnosis, an itemized quote (parts, labor, warranty days) is approved with one tap in the app. Include an honest repair-or-replace note for old units, warranty lookup by serial number before booking a paid visit, and technician en-route status. Warm working-trust palette, big targets, no phone call required to reach a slot.",
 "prompt_zh": "家电维修预约：先选家电大按钮、再选顾客话写的常见故障（不排水/不制冷/显示故障码），填品牌型号带铭牌位置提示，传故障码照片；诊断费贴着时段选择明示并说明是否抵扣维修费，到达窗为真实两小时段，诊断后分项报价一键确认，老机器给修还是换的实在建议，保修可先按序列号查。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Appy Club 家电维修预约（选家电品牌、诊断时段、上门费明示、保修查询、照片故障码上传）与 Swarmz 家电维修站（家电优先、常见故障顾客话、诊断费是否抵扣、修换建议），2026-12-28 搜索核对要点后原创改写；https://www.appy.club/apps-for/appliance-repair ；https://swarmz.net/blog/appliance-repair-website"
}
```

#### 共享办公工位预订：平面图选座+额度扣减+扫码签到 (`saas-coworking-desk-booking`)

```json
{
 "id": "saas-coworking-desk-booking",
 "title": "共享办公工位预订：平面图选座+额度扣减+扫码签到",
 "category": "SaaS后台",
 "styles": [
  "工位预订",
  "平面图",
  "额度"
 ],
 "scenario": "共享办公/混合办公要按天订工位、按小时订会议室、防爽约占座时",
 "prompt": "Design a coworking desk and meeting-room booking app. Book is the main screen: pick a day, then a floor plan with numbered desks (numbers match the physical desk labels) grouped by zone — window row, quiet room, phone booths — free desks clearly marked, your own booking highlighted, and a who-is-in list for the day. Desks book by the day (half-day optional), rooms by the hour; the same resource can never be double-booked for overlapping times, enforced in data not just UI. Desk types are tagged (standing, monitor, quiet, accessible near lift) and filterable. Members hold monthly credits: a desk day and a room hour each cost credits, shown before confirming and refunded if cancelled before the day starts. Each desk has a QR code; check-in scans it, and a booking not checked in by the cutoff is released with the member notified. My Bookings lists upcoming bookings with cancel and check-in; admin sees occupancy by day and desk — booked, checked-in, no-show — so full days are obvious. Calm paper tones, hairlines, one slate-blue accent.",
 "prompt_zh": "共享办公工位预订：选日期后平面图选座（编号与实物一致、按窗边/安静区/电话亭分区、自己订的高亮、附今日在场名单），工位按天会议室按小时、数据层防重复预订，工位类型可筛；会员月额度订前显扣减、提前取消退回，扫工位二维码签到、超时未签到自动释放并通知，管理员看按天占用与爽约。",
 "tools": [
  "v0",
  "Cursor",
  "Lovable"
 ],
 "added_at": "2026-12-28T08:10:00+08:00",
 "source": "同类收集，非原作摘录：ShipNative 共享办公工位预订（平面图、额度、扫码签到、超时释放、占用统计）与 Swarmz 工位预订系统（平面图编号、按天订、工位类型、谁在场名单），2026-12-28 搜索核对要点后原创改写；https://www.shipnative.dev/build/coworking-desk-booking-app ；https://swarmz.net/blog/build-your-own-desk-booking-system"
}
```


## 2026-12-28 · 公开渠道同类收集（@提及补全/图片裁剪/错误追踪/一周餐单）

来源核对：4 条均于 2026-12-28 经 web 搜索核对公开渠道主题要点（TechInterview/CompleteFrontend/human-kit @提及、ARC UI/neobrutalism/MiniDev 图片裁剪、Sentry 指南/error-tracking-expert/CompleteFrontend 错误追踪、Newly/Mythex/VibeFather 餐单清单），只按主题原创改写，标注「同类收集，非原作摘录」。去重：与正式库及待验证区既有 id/场景+风格均不重复（@提及补全、图片裁剪上传、错误追踪 issue、一周餐单购物清单均为库内未有场景；裁剪区别于文件上传打标签，错误追踪区别于实时运维监控与事件指挥）。4 条均无来源视频，按旧法生成验证；本轮只进待验证区。added_at 统一记本轮时间 2026-12-28T09:12:00+08:00。

#### @提及补全：词首触发+光标浮层+整块 token 删除 (`detail-mention-autocomplete`)

```json
{
 "id": "detail-mention-autocomplete",
 "title": "@提及补全：词首触发+光标浮层+整块 token 删除",
 "category": "细节优化",
 "styles": [
  "@提及",
  "自动补全",
  "键盘导航"
 ],
 "scenario": "评论/聊天输入框里打 @ 要选人通知，又怕邮箱地址误触发、选完删不干净时",
 "prompt": "Design an @mention autocomplete for a comment/chat composer that feels invisible until needed. Trigger rules first: '@' only opens suggestions at the start of a word (start of text or after whitespace/punctuation), so typing an email like mail@example.com never pops a list; the query is the text between '@' and the caret, a space or line break closes the popup, and IME composition (Chinese/Japanese input) must not trigger or be interrupted mid-composition. The suggestion popup anchors to the caret, not the whole input, flipping above when space below is short and never covering the line being typed on mobile; each row shows avatar, display name and handle, with recently-mentioned and in-this-thread people ranked first, matched letters highlighted, and a quiet footer hinting the keys. Keyboard is the real test: ArrowUp/Down move the highlight without moving the caret, Enter or Tab inserts, Escape closes and keeps the typed text, mouse hover and keyboard highlight stay in sync, and focus never leaves the editor (combobox/listbox ARIA with the active row announced). Async search debounces ~150ms, cancels stale requests so a slow earlier response cannot overwrite newer results, shows a subtle loading row, and an empty result offers 'No matches — invite by email' instead of a dead end. Inserting replaces '@query' with a mention token that stores the user id (renames update the label, notifications resolve by id, never by parsing text), renders as a softly tinted chip, adds a trailing space so typing continues as normal text, and deletes as one unit — first Backspace at its edge selects the whole token, second removes it. Also cover '#channel' as a second trigger with its own source, and long names truncating in rows without breaking the popup width.",
 "prompt_zh": "@提及补全：@ 只在词首触发（邮箱不误弹）、中文输入法组字不打扰，浮层贴光标定位上下翻转不挡正在打的行，行内头像+名字+账号、常提及与本串成员优先、匹配字高亮；上下键移动高亮不移光标、回车/Tab 插入、Esc 关闭保留已打文字，焦点不离编辑器且读屏播报当前行；搜索防抖并取消过期请求防旧结果覆盖，无结果给邀请入口；插入的是存用户 id 的整块 token（改名自动更新、通知按 id 不靠解析文本），带尾随空格，退格先选中整块再删，另支持 #频道第二触发。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T09:12:00+08:00",
 "source": "同类收集，非原作摘录：TechInterview《Build a Mention Input》（词首触发、光标定位、防抖取消、键盘规则、token 整块删除、combobox ARIA）与 CompleteFrontend @-mention 设计（存 id 抗改名、移动端键盘遮挡、多触发引擎）及 human-kit Mention 文档（边界规则、IME 组字不触发、原子删除），2026-12-28 搜索核对要点后原创改写；https://www.techinterview.org/post/3233475297/build-mention-input-at-tagging-twitter-slack/ ；https://completefrontend.com/system-design/problems/mention-input ；https://ui.human-kit.com/docs/mention"
}
```

#### 图片裁剪上传：比例锁定+框外压暗+多尺寸实时预览 (`detail-image-crop-upload`)

```json
{
 "id": "detail-image-crop-upload",
 "title": "图片裁剪上传：比例锁定+框外压暗+多尺寸实时预览",
 "category": "细节优化",
 "styles": [
  "图片裁剪",
  "上传",
  "头像"
 ],
 "scenario": "上传头像/封面/商品图必须塞进固定形状槽位，怕用户把脸裁掉或传上糊图时",
 "prompt": "Design a crop-before-upload step for avatars, covers and product photos where the output shape is decided before the user starts. The stage letterboxes the photo at a fixed height; a crop rectangle sits over it with everything outside dimmed, rule-of-thirds gridlines inside, and eight touch-sized handles (corners and edges). When the slot shape is known, lock the aspect ratio (1:1 avatar with a circular mask preview, 16:9 cover) through every drag, resize and zoom — offer free-form only when the slot truly is; alternatively pin the frame and let dragging pan the photo underneath, which suits profile photos. Zoom slider plus pinch/wheel scale the image around the crop center (1x–4x) while the rectangle stays put and never leaves the image or shrinks below a usable minimum; add 90-degree rotate and a reset that restores position, zoom and rotation in one tap. Beside or below the stage, live previews show the result at the sizes it will actually be seen (large avatar, small list avatar, cover banner) so users judge legibility at 32px, not just the big crop, plus the output pixel dimensions — and warn plainly when the cropped region is below the recommended resolution ('This crop is 240×240, below the 512×512 we recommend — it may look soft') instead of silently accepting a blurry upload. Keyboard works fully: arrows move/pan (Shift for bigger steps), +/− zoom, R rotates, 0 resets, with position and size announced to screen readers in the image's own pixels. Export reads the crop in natural image pixels and uploads at natural resolution; loading shows a skeleton, a failed load or a cross-origin export error says what happened and how to recover, and re-cropping later reopens with the previous crop remembered rather than starting over.",
 "prompt_zh": "裁剪上传：舞台定高信箱式放图，裁剪框外压暗、内带三分网格与八个触控手柄；槽位形状已知就全程锁比例（头像 1:1 圆罩预览、封面 16:9），或钉死框拖图平移；缩放绕裁剪中心 1–4 倍框不跑出图外，带 90° 旋转与一键重置；旁边实时预览实际使用尺寸（大头像/列表小头像/横幅）并显输出像素，裁出区域低于推荐分辨率时明说会糊而不是默默收下；键盘方向键移动、加减缩放、R 旋转、0 重置且读屏播报原图像素位置，导出按原图分辨率，加载骨架、失败说明恢复法，再次裁剪记住上次框位。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T09:12:00+08:00",
 "source": "同类收集，非原作摘录：ARC UI Image Cropper（框外压暗、三分线、比例锁定、缩放绕中心、原图像素导出、键盘与读屏播报）与 neobrutalism Image Cropper（固定框平移模式、圆形裁剪导出为方图、锁比例适用槽位）及 MiniDev UI Image Cropper（比例预设、实时预览、旋转重置快捷键），2026-12-28 搜索核对要点后原创改写；https://arcui.dev/docs/components/image-cropper/ ；https://neobrutalism.com/ui/angular/image-cropper ；https://ui.minidev.pro/docs/image-cropper"
}
```

#### 错误追踪 Issue：指纹聚合+堆栈折叠+受影响用户与回归标记 (`saas-error-tracking-issue`)

```json
{
 "id": "saas-error-tracking-issue",
 "title": "错误追踪 Issue：指纹聚合+堆栈折叠+受影响用户与回归标记",
 "category": "SaaS后台",
 "styles": [
  "错误追踪",
  "开发者控制台",
  "堆栈"
 ],
 "scenario": "线上报错刷屏，要分清是同一个 bug 还是新问题、影响多少人、哪个版本引入时",
 "prompt": "Design an error-tracking issue list and detail page (Sentry-style) that answers 'what is broken, for whom, since when, and who owns it' at a glance. The list groups by fingerprint — the same bug 10,000 times is one row with an event count, never 10,000 rows — and each row shows the exception type and message, a mini bar chart of occurrences over the selected range (a spike reads as a bad deploy), events vs distinct users as two separate numbers (one user hitting it 10,000 times is a different fire than 10,000 users hitting it once), first-seen and last-seen with the release each belongs to, assignee, and state: unresolved, resolved, or ignored for known third-party noise, with the list defaulting to unresolved. A regression badge marks issues that came back after being resolved in a release, naming that release. The detail page leads with type + message, then the stack trace most-recent-call first with in-app frames expanded (file, line, the crashing line highlighted with a few lines of source context) and library/framework frames collapsed behind a count, plus a plain warning when source maps are missing and the trace is minified mush, with how to fix the upload. Beside it: tags (browser, OS, environment, release, server), request context (method + path, user id — personal data scrubbed and labelled as scrubbed), and breadcrumbs: the last actions before the crash as a timeline (clicks, navigations, network calls with status) so the bug can be diagnosed without reproducing it. Event navigation steps through individual occurrences (latest / oldest / by user) without losing the aggregate stats, and distribution panels break the issue down by browser version, release and country to expose 'only old Safari' patterns. Actions are first-class: assign, resolve in next release, ignore with a reason and an until-condition (until it affects N users / for 7 days), create a linked ticket, and alert rules for new issue, regression and spike — each state change recorded in an activity feed on the issue.",
 "prompt_zh": "错误追踪：列表按指纹聚合（同一 bug 一万次也是一行带计数），每行显异常类型与消息、发生迷你柱图（尖峰即坏发布）、事件数与受影响用户数分开（一个人撞一万次和一万人各撞一次是两种火）、首次/末次出现及所属版本、负责人与未解决/已解决/已忽略三态，解决后复发标回归徽章并点名版本；详情堆栈最近调用在前、自己代码帧展开带崩溃行高亮与上下文、库帧折叠计数，缺 source map 时明说堆栈是压缩乱码并给上传修法；旁置标签（浏览器/环境/版本）、请求上下文（个人信息已脱敏并标注）、崩溃前操作面包屑时间线免复现可诊断；可逐条翻单次事件不丢聚合统计，按浏览器版本/版本/国家分布暴露「只在旧 Safari」；指派、随下个版本解决、带理由与到期条件的忽略、建关联工单、新问题/回归/尖峰告警都是一等操作，状态变更记入活动流。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Sahinov Sentry 仪表盘指南（指纹聚合一行、事件/用户双数、迷你柱图、三态、source map 缺失后果）与 error-tracking-expert skill（in-app 帧指纹、面包屑叙事、版本标记与回归、用户影响区别于频次）及 CompleteFrontend 错误追踪（捕获/富化/符号化/分组/告警五职），2026-12-28 搜索核对要点后原创改写；https://www.sahinov.in/training/tools/13-sentry/dashboard-guide ；https://skills.lc/Lucent-Financial-Group/Zeta/lucent-financial-group-zeta-claude-skills-error-tracking-expert-skill-md ；https://completefrontend.com/system-design/learn/error-tracking"
}
```

#### 一周餐单：份量缩放+库存扣减+按货架生成购物清单 (`mobile-meal-plan-grocery`)

```json
{
 "id": "mobile-meal-plan-grocery",
 "title": "一周餐单：份量缩放+库存扣减+按货架生成购物清单",
 "category": "移动端App",
 "styles": [
  "餐单",
  "购物清单",
  "移动端"
 ],
 "scenario": "周末排一周吃什么、去超市不想漏买重买、家里已有的调料别再买时",
 "prompt": "Design a weekly meal-planner app (mobile-first, four bottom tabs: Plan, Recipes, Groceries, Pantry) whose real job is turning seven days of dinners into one trustworthy shopping list. Plan is a week grid (Monday start, breakfast/lunch/dinner slots that can be hidden if unused): tap a slot to search the recipe library and drop a recipe in, set servings for that entry (a four-serving recipe planned for two must scale), or mark the slot as leftovers or eating out so it contributes nothing to the list; swapping a meal is one sheet, not delete-and-re-add. Recipes store ingredients as structured rows — quantity (fractions and ranges allowed), unit from a fixed list, normalized item name, preparation note kept out of the name ('onion, diced' is item onion + note diced) — because free-text ingredient lines cannot be merged. One tap on 'Send week to grocery list' scales every recipe to its planned servings, merges duplicates across the week (same item + same unit summed; mismatched units shown side by side rather than silently converted wrong), subtracts pantry stock and never-list staples (salt, oil, pepper), rounds up to whole packages where package size is known ('need 300g, sold in 500g — buy 1'), and groups what remains by store aisle in walking order (produce, dairy, pantry, bakery) with each line showing amount, unit and which recipes it came from. In the store the list is built for one hand and bad signal: big check-off targets with strikethrough, checked items sink but stay visible, manual extras (dish soap) add inline, everything works offline and syncs back for the household when reconnected, and a shared list shows who checked what. Pantry tracks staples plus optional quantities with use-by dates, warning when a planned recipe needs something expiring before its day. Show the week's estimated food cost and cost per serving, distinguishing what the meals use from what the register charges for whole packages. Sunlit kitchen palette: warm linen background, forest ink text, herb green primary, tomato red reserved for warnings, tabular figures for quantities.",
 "prompt_zh": "一周餐单 App：计划/菜谱/购物/库存四 tab，周网格早午晚槽位可隐藏，点槽搜菜谱放入并设本餐份量（四人份菜按两人缩放），可标剩菜/外食不进清单，换菜一个面板搞定；菜谱食材结构化存（数量可分数区间、单位固定表、食材名归一、处理备注不进名字）才合并得了；一键生成清单时按份量缩放、全周同食材同单位合并（单位不一致并排显不乱换算）、扣库存与常备调料、按整包向上取整（需 300g 卖 500g 买 1 包），按超市行走顺序货架分组，每行显数量单位与来自哪几道菜；店内单手大勾选、划线沉底不消失、可加日用品、离线可用回连同步、家人共用显谁勾的；库存带保质期并警告食材在做菜日之前过期，周成本区分实际用掉与结账整包价；暖亚麻底、森林墨字、香草绿主色、番茄红只给警告。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-28T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Newly 餐单购物清单构建（结构化食材四段、合并扣库存按货架分组、离线勾选同步）与 Mythex 餐单 App 指南（周视图槽位、份量缩放、常备品排除、家庭共享）及 VibeFather 餐单模板（四 tab、换菜面板、货架分组清单、阳光厨房配色），2026-12-28 搜索核对要点后原创改写；https://newly.app/build/meal-planner-grocery-list-app ；https://mythex.ai/guides/how-to-build-a-meal-planner-app ；https://vibefather.ai/templates/meal-planner-grocery-list-app"
}
```


## 2026-12-29 · 公开渠道同类收集（礼品卡钱包/隐私数据权利/公交月票/公益捐赠页）

来源核对：4 条均于 2026-12-29 经 web 搜索核对公开渠道主题要点（Brainy/JustFigma 礼品卡、JustFigma/GDPR 表单隐私权利、Farestage/NJ Transit 公交月票、C.U.N.Y./ArcStone 捐赠页），只按主题原创改写，标注「同类收集，非原作摘录」。去重：与正式库及待验证区既有 id/场景+风格均不重复（礼品卡钱包、隐私数据权利、公交月票、公益捐赠均为库内未有场景；捐赠区别于献血预约，月票区别于航班登机牌）。4 条均无来源视频，按旧法生成验证；本轮只进待验证区。added_at 统一记本轮时间 2026-12-29T08:10:00+08:00。另：本轮去重移除 2026-12-27 重复收集的 mobile-pharmacy-refill 一条（与 2026-12-14 既有条目同 id 同场景，保留较早一条）。

#### 礼品卡钱包：余额上卡面+大条码+部分抵扣 (`ecom-gift-card-wallet`)

```json
{
 "id": "ecom-gift-card-wallet",
 "title": "礼品卡钱包：余额上卡面+大条码+部分抵扣",
 "category": "电商零售",
 "styles": [
  "礼品卡",
  "钱包",
  "余额"
 ],
 "scenario": "用户手里有几张礼品卡，要一眼看清还剩多少钱、结账时怎么抵、抵不完怎么办时",
 "prompt": "Design a gift-card wallet where the balance is the hero, not a field in a list. Each saved card shows store name small in the corner and the remaining balance as the largest type on the card face, with masked number, expiry (or 'no expiry') and a 'balance as of' timestamp so a stale figure never poses as truth. Tapping a card opens it full-screen: a large scannable barcode/QR on its own white panel sized for a cashier's scanner, card number and PIN below it with copy buttons as the fallback when scanning fails, and two clearly different actions (Use in store, Use online). Transaction history is a ledger of 56px rows — load, redeem, refund, expiry — each with date and signed amount, and the balance only changes after the register confirms. At checkout, gift cards are a payment method, not a promo code: a separate field (number + PIN) distinct from discounts, an applied row showing amount applied and remaining balance, and when the card does not cover the order, a plain 'Pay remaining $24.50 with card below' line. States: expired, zero balance, insufficient balance with the exact remaining amount, and after 3 failed attempts a rate-limit notice with a retry time. Never show a full card number unmasked by default; reveal is behind auth and logged.",
 "prompt_zh": "礼品卡钱包：余额是卡面上最大的字（店名缩小、带掩码号/有效期/余额更新时间），点开全屏大条码供收银扫码、卡号 PIN 在下方带复制兜底，流水账本逐笔显充值/抵扣/退款；结账时礼品卡是支付方式不是优惠码（独立输入框、已抵金额与剩余余额分开显、抵不完明示还需付多少），过期/零余额/余额不足/多次失败限流都有状态，全号默认掩码、查看需验证。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Brainy《Gift Card App Design: Balance First》（余额上卡面、条码尺寸、流水行高）与 JustFigma《Gift Cards & Vouchers UI》（支付方式非优惠码、部分抵扣、过期/零余额/限流状态），2026-12-29 搜索核对要点后原创改写；https://brainy.ink/paper/gift-card-app-design ；https://justfigma.com/designing-gift-cards-and-vouchers-ui-in-figma/"
}
```

#### 隐私与数据权利：导出/删除/更正一页办清 (`saas-privacy-data-request`)

```json
{
 "id": "saas-privacy-data-request",
 "title": "隐私与数据权利：导出/删除/更正一页办清",
 "category": "SaaS后台",
 "styles": [
  "隐私",
  "数据导出",
  "账号删除"
 ],
 "scenario": "用户要下载自己的数据、更正或删除账号，不想发邮件给客服干等时",
 "prompt": "Design a 'Privacy & data' account page where data rights are self-service, in plain language, not legal shorthand. Top: a short summary of what is stored (profile, orders, addresses, payment tokens — never raw card numbers). Then four request cards — Download my data, Correct my data, Export (portable format), Delete my account — each with one sentence on what it means and what happens next. Download flow: confirm identity (password or OTP) before anything is prepared, show exactly which categories are included and which are not (payment tokens are not exportable) before confirming, then a pending state with an honest time estimate, and a ready state with file size and a download link that expires in 7 days, mirrored by email. Delete flow is visually separated at the bottom: consequences listed first (active orders, subscriptions, store credit, losing login), re-authentication, type DELETE to confirm, then a grace period with a cancel path and the exact date deletion completes; anything kept for legal reasons is named, not hidden. Every submitted request appears in an Active requests list with type, submitted date, status and the statutory response window (one month, extendable for complex requests) so the user holds a receipt. Optional sharing toggles (analytics, personalization, third-party) use plain descriptions and sync with the cookie-consent record — one source of truth, never two switches that disagree.",
 "prompt_zh": "隐私与数据权利页：先说清存了什么（不显原始卡号），下载/更正/导出/删除四张卡各一句话讲清后果；下载先验身份、确认前列明含哪些数据不含哪些、准备中给诚实预估、就绪后链接 7 天过期并同步邮件；删除在页底单独隔离，先列后果（订单/订阅/余额/登录失效）、再验身份、输入 DELETE 确认、宽限期内可取消并写明完成日期，依法保留的逐项点名；已提交请求有清单回执（类型/日期/状态/一月法定时限），可选分享开关与 Cookie 同意共用一份记录不打架。",
 "tools": [
  "v0",
  "Cursor",
  "ChatGPT"
 ],
 "added_at": "2026-12-29T08:10:00+08:00",
 "source": "同类收集，非原作摘录：JustFigma《Privacy Settings UI》（导出/删除/开关三流程、含与不含清单、链接过期）与 GDPR 数据请求表单要点（四类请求大白话、身份确认、一月法定时限、提交回执），2026-12-29 搜索核对要点后原创改写；https://justfigma.com/designing-privacy-settings-and-data-management-ui-in-figma/ ；https://webdevpuneet.com/ui-snippets/gdpr-data-request-form/"
}
```

#### 公交月票：大二维码+日封顶进度+自动续费说明 (`mobile-transit-pass`)

```json
{
 "id": "mobile-transit-pass",
 "title": "公交月票：大二维码+日封顶进度+自动续费说明",
 "category": "移动端App",
 "styles": [
  "公交",
  "月票",
  "二维码"
 ],
 "scenario": "通勤族每天刷码乘车，要看月票还剩几天、今天花了多少、封顶了没有时",
 "prompt": "Design a public-transit pass app around one job: show the code, prove the fare. Home leads with the active monthly pass as a tactile card — large QR/barcode that visibly refreshes on a timer (with a countdown ring so a screenshot is obviously stale), pass name, valid-until date as a bold numeral, and days remaining. Below it, today's fare cap as a filling progress bar: each tap adds its fare until the cap is reached, then the bar completes and the copy flips to 'Rest of today: free' — with today's journeys listed underneath showing what each actually cost, including the ones that cost nothing after the cap. Ticket wallet sorts by status (active, upcoming, expired) and buying offers single/day/week/month as four cards each stating validity in plain words ('2 hours', 'until end of service', '30 days from first tap') next to the price, never price alone. Top-up shows the balance rolling to its new figure and explains auto top-up exactly: trigger threshold, amount, and how to turn it off, before it is enabled. A low-balance or expiring-soon state warns before the gate, not at it, and the pass works offline with the last-synced time shown. Nearby departures and line status are one tap away but never push the pass below the fold.",
 "prompt_zh": "公交月票 App：首页先给月票卡本身——大二维码定时刷新带倒计时环（截图一眼看出过期）、有效期大数字、剩余天数；下方今日票价封顶进度条随每次刷码填充、封顶后翻成「今日余下免费」，今日行程逐条显实际花费（含封顶后 0 元的）；票夹按生效/待生效/过期排序，购票四档（单次/日/周/月）价格旁写清有效期大白话；充值余额滚动到新数字、自动充值先讲清触发线与关闭方式，余额低/快到期提前在闸机前提醒，离线可用并显最后同步时间。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Motionmart Farestage 公交 App UI kit（日封顶随刷码填充、条码刷新、充值说明）与 NJ Transit App Redesign（月票卡大二维码+日期大数字、地图-列表-票据节奏），2026-12-29 搜索核对要点后原创改写；https://motionmart.store/p/farestage ；https://freebies.fluxes.com/nj-transit-app-redesign/"
}
```

#### 公益捐赠页：月捐默认+金额带成果+极简表单 (`landing-nonprofit-donation`)

```json
{
 "id": "landing-nonprofit-donation",
 "title": "公益捐赠页：月捐默认+金额带成果+极简表单",
 "category": "落地页官网",
 "styles": [
  "公益",
  "捐赠",
  "月捐"
 ],
 "scenario": "公益组织要一个只做一件事的捐赠落地页，让访客在手机上快速完成月捐时",
 "prompt": "Design a nonprofit donation landing page with exactly one job. Headline states impact, not process ('Clean water for a village, every month'), with one subhead sentence tying to the campaign the visitor arrived from. Giving type comes before amounts: Monthly and One-time at equal visual weight with Monthly pre-selected, and the annual impact shown next to the monthly figure ('$15/month = 180 meals a year'), plus a plain line on how to change or cancel anytime and a reminder before the first renewal. Suggested amounts are 4-5 options each labelled with a concrete, verified outcome ('$25 feeds a family for a week'), the middle option near the typical gift and one noticeably higher as an anchor, plus a custom amount field — never bare numbers. The form asks only for name, email and payment (Apple Pay / Google Pay first on mobile); account creation is offered after the gift, never before. Strip navigation, sidebars and competing calls to action; keep a minimal header whose logo links home and a footer with privacy and contact. Trust signals sit next to the form, not elsewhere: secure-checkout mark, registered-charity status and number, rating seal if held, and one line on where the money goes. The button repeats the commitment ('Give $25 monthly'), errors say what went wrong and how to fix it, all text meets 4.5:1 contrast, and confirmation restates the same outcome the donor picked, with an emailed receipt showing amount, date and transaction number.",
 "prompt_zh": "公益捐赠落地页：标题讲成果不讲流程，月捐/单次同等醒目且月捐默认选中、月额旁写年化成果（$15/月=一年 180 餐）并明示随时可改可取消、续扣前提醒；4–5 个建议金额每个都带具体成果标签（中间档贴近常见捐额、一档明显更高作锚）加自定义金额，不裸奔数字；表单只收姓名/邮箱/支付（移动端 Apple/Google Pay 优先），建账号放到捐完之后；去掉导航与 competing 入口，信任信号（安全支付/慈善登记号/评级/资金去向一句）贴在表单旁，按钮复述承诺（每月捐 $25），确认页复述所选成果并邮件发带交易号的收据。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T08:10:00+08:00",
 "source": "同类收集，非原作摘录：C.U.N.Y.《Donation Page Optimization》（月捐默认、金额带成果、砍表单、去导航）与 ArcStone 捐赠页取舍指南（成果金额、信任信号、即时确认收据、无障碍对比度），2026-12-29 搜索核对要点后原创改写；https://www.cuny.com/blog/donation-page-optimization-10-tactics-to-boost-conversions/ ；https://www.arcstone.com/what-to-include-on-your-nonprofits-donation-page-and-what-to-leave-off/"
}
```


## 2026-12-29 · 公开渠道同类收集（快捷键速查/房贷摊还/ER图/花粉预报）

来源核对：4 条均于 2026-12-29 经 web 搜索核对公开渠道主题要点（dev.to/Accessible Data Interfaces/SaaS UI 快捷键、uipkge/InnoxTools/PITI 房贷、db-schema-viewer/DB Planner/DevToolbox ER 图、Pollen Count/PollenPal/Pollenary 花粉预报），只按主题原创改写，标注「同类收集，非原作摘录」。去重：与正式库及待验证区既有 id/场景+风格均不重复（快捷键速查区别于命令面板，房贷摊还区别于债务偿还，ER 图、个人花粉预报均为库内未有场景）。4 条均无来源视频，按旧法生成验证；本轮只进待验证区。added_at 统一记本轮时间 2026-12-29T09:12:00+08:00。

#### 快捷键速查浮层：? 唤出+按任务分组+可搜索 (`detail-keyboard-shortcuts-overlay`)

```json
{
 "id": "detail-keyboard-shortcuts-overlay",
 "title": "快捷键速查浮层：? 唤出+按任务分组+可搜索",
 "category": "细节优化",
 "styles": [
  "快捷键",
  "速查浮层",
  "可发现性"
 ],
 "scenario": "产品快捷键越加越多，用户根本不知道有、更记不住，想学又无处查时",
 "prompt": "Design a keyboard-shortcut cheat-sheet overlay that makes shortcuts discoverable instead of a power-user secret. It opens with '?' from every screen (including modals and empty states) and also from a visible 'Keyboard shortcuts' entry in the help menu, because someone who does not know '?' cannot find a page that only '?' opens; Esc, '?' again, or clicking outside closes it, focus returns to where it was, and it never fires while the user is typing in an input, textarea or rich-text editor. Group by task, not by key — Navigation, Editing, Lists, Account, five groups of six beat one list of thirty — with the action written in the user's words first and the key second, each group a captioned table so screen readers can read action and key as related columns. Render keys as small bordered keycaps with the platform's real modifiers (Cmd on Mac, Ctrl on Windows/Linux, detected automatically), spell key names readably for assistive tech ('Control', 'Shift', 'Up Arrow', not glyphs alone), and show sequences honestly: 'G then I' is a different promise from 'G + I'. When the list is long, put a search box at the top, focused on open, filtering across action names and keys with a friendly empty state; the overlay itself must never push the keys below the fold for decoration. Include the escape hatch in the same place: a setting to turn single-letter shortcuts off entirely (they fight screen-reader navigation and text fields), plus a note on conflicts with browser/OS bindings. Finally, teach in context, not only here: the same shortcut appears in the tooltip of the button it replaces, beside the command in the command palette, and as aria-keyshortcuts on the control — the overlay is the complete reference, those are the hints that build the habit.",
 "prompt_zh": "快捷键速查浮层：? 在任何界面唤出、帮助菜单里也有可见入口（不知道 ? 的人靠它找），Esc/?/点外关闭、焦点归位、在输入框打字时绝不劫持；按任务分组（导航/编辑/列表/账号，五组六个胜过一列三十个）动作写用户的话在前、键在后，每组是带标题的表格供读屏按列读；键帽按平台显真实修饰键（Mac 是 Cmd、Win 是 Ctrl 自动识别），键名可读（Control/Shift/Up Arrow 不只给符号），序列诚实区分「G 然后 I」与「G+I」；列表长时顶部搜索框打开即聚焦、按动作与键过滤带空状态；同一处放单字母快捷键总开关（防与读屏和输入冲突）并说明与浏览器/系统冲突；习惯靠上下文教——按钮 tooltip、命令面板、aria-keyshortcuts 都带同一快捷键，浮层只是完整参考。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T09:12:00+08:00",
 "source": "同类收集，非原作摘录：dev.to《Keyboard Shortcut Cheat Sheets》（? 全局唤出、按任务分组、平台真实键、序列写法、可搜索）与 Accessible Data Interfaces 快捷键帮助对话框（分组表格、kbd 可读键名、单字母开关、可见入口）及 SaaS UI 快捷键 UX（约定键位、tooltip/命令面板上下文教学），2026-12-29 搜索核对要点后原创改写；https://dev.to/og_gravix/keyboard-shortcut-cheat-sheets-the-help-modal-power-users-actually-open-4l25 ；https://www.accessible-data-interfaces.com/core-aria-keyboard-navigation-for-data-uis/keyboard-shortcuts-and-command-palettes/keyboard-shortcut-help-dialogs/ ；https://www.saasui.design/blog/saas-keyboard-shortcuts-ux-patterns"
}
```

#### 房贷摊还计算器：提前还款双曲线+本息占比+逐年表 (`fin-mortgage-amortization`)

```json
{
 "id": "fin-mortgage-amortization",
 "title": "房贷摊还计算器：提前还款双曲线+本息占比+逐年表",
 "category": "金融",
 "styles": [
  "房贷",
  "提前还款",
  "摊还表"
 ],
 "scenario": "买房或已背房贷的人想算清月供里多少是利息、每月多还一点能省多少年多少息时",
 "prompt": "Design a mortgage amortization calculator whose point is the comparison, not a single monthly number. Inputs on the left as paired slider + number fields (loan amount, annual rate in 0.125% steps, term with 15/20/30-year presets, start date) plus three separate extra-payment levers that must not be conflated: extra principal every month, an annual lump sum applied every 12th month, and a biweekly-equivalent toggle explained in plain words ('pays one extra month a year'). Everything recalculates live with the real fixed-rate formula — no Calculate button — and the headline is four KPI cards: standard monthly principal-and-interest, total interest paid, interest saved by the extras, and time shaved off formatted as exact years and months with the new payoff date. A dual balance curve plots the standard schedule as a dashed line against the accelerated payoff as a solid line, the gap between them shaded and labelled as interest avoided; a principal-vs-interest ratio bar shows the lifetime split, and a first-payment breakdown makes the front-loading visible ('month 1: 86% interest') so users see why early extra principal matters. Below, a year-by-year table (principal paid, interest paid, extra principal, ending balance) expands to month-by-month and exports the full schedule as CSV. Keep taxes, insurance and PMI as clearly separate optional monthly lines in a PITI donut, never blended into principal-and-interest, and state assumptions beside the results (fixed rate, extras applied to principal, no prepayment penalty) with a plain disclaimer that this is an estimate, not a lender quote. Tabular numerals everywhere, currency formatted consistently, and invalid inputs (rate 0, extra larger than balance) handled inline without wiping the chart.",
 "prompt_zh": "房贷摊还计算器：重点是对比不是单个数字——左侧贷款额/利率（0.125% 步进）/年限预设滑杆配数字框，三种提前还款分开不混（每月多还本金、每年一笔大额、双周等效并用大白话解释为一年多还一个月），改动即实时重算不用点计算；顶部四张 KPI（标准月供本息、总利息、提前还款省下的利息、缩短的年数月数与新还清日期），双曲线图虚线标准计划对实线加速计划、中间阴影标为省下的利息，本息占比条显全期构成、首月拆分点明前期利息占大头（首月约 86% 是利息）所以早还本金才值；下方逐年表（本金/利息/额外本金/期末余额）可展开逐月并导出 CSV，税费保险 PMI 作为可选行单独进 PITI 环图绝不混入本息，假设（固定利率、多还进本金、无提前还款罚金）与「估算非银行报价」写在结果旁，等宽数字、非法输入行内提示不清空图表。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T09:12:00+08:00",
 "source": "同类收集，非原作摘录：uipkge Loan Calculator（滑杆参数、提前还款模拟、本息占比条、逐年摊还表）与 InnoxTools 房贷提前还款手册（月供/年大额/双周三杠杆、省息与缩短年限 KPI、双曲线、CSV 全表）及 webdevpuneet PITI 拆分（真实摊还公式、首月利息拆分、税费保险分开），2026-12-29 搜索核对要点后原创改写；https://uipkge.dev/vue/blocks/loan-calculator/ ；https://www.innoxtools.com/blog/mortgage-extra-principal-biweekly-amortization-curtailment-handbook ；https://webdevpuneet.com/ui-snippets/mortgage-payment-breakdown/"
}
```

#### 数据库 ER 图：表卡片+列级连线+悬停追踪关系 (`saas-schema-er-diagram`)

```json
{
 "id": "saas-schema-er-diagram",
 "title": "数据库 ER 图：表卡片+列级连线+悬停追踪关系",
 "category": "SaaS后台",
 "styles": [
  "ER图",
  "数据库",
  "开发者工具"
 ],
 "scenario": "接手一个几十张表的库，要看清表与表怎么关联、改一列会牵动谁时",
 "prompt": "Design a database schema ER-diagram viewer for making a large schema legible, not just drawing boxes. Tables are cards on a pan/zoom canvas with a minimap and fit/reset controls; each card lists columns with type, PK/FK/unique badges, a not-null marker and column notes, long tables collapsing past a dozen fields with an expand affordance, and enums rendered as their own small cards so allowed values are one glance away. Relationship lines run from the referencing column to the column it references — not table to table — with crow's-foot ends (single tick for one, fork for many) and optional/mandatory marks, so 'one customer, many orders, each order exactly one customer' reads directly off the line; a notation toggle switches crow's foot / UML / Chen without moving the layout. Hovering or selecting a table highlights every relationship it takes part in and dims the rest, which is how you navigate a hundred-table schema; a left sidebar groups tables by schema namespace with search, field/FK/index counts per table, expand/collapse all, and double-click to fly the canvas to a table. Import is text-first: paste SQL DDL or DBML (or connect an ORM schema) and the diagram redraws, parse errors shown as warnings pinned to the offending line rather than a blank canvas, and positions are saved on the board, not in the schema, so tidying the picture never edits the design. Sticky notes can sit anywhere on the canvas where the questions are, a stats strip summarises tables/relationships/indexes, and export offers SVG for docs, PNG at 2x, and generated CREATE TABLE SQL — with a clear statement that parsing happens locally and the schema is never uploaded.",
 "prompt_zh": "数据库 ER 图查看器：表是可平移缩放画布上的卡片（带小地图与适配/重置），列显类型与 PK/FK/唯一徽章、非空标记和列注释，长表超十二列折叠可展开，枚举单独成小卡一眼看可选值；关系线从外键列连到被引用列而非表对表，鸦足端（一竖为一、分叉为多）加可选/必选标记，一对多直接读线，鸦足/UML/Chen 三种记法一键切换不挪布局；悬停或选中一张表高亮它参与的全部关系、其余变暗，百表库靠这个导航，左侧栏按 schema 分组带搜索、每表字段/外键/索引计数、全部展开折叠、双击飞到该表；文本优先导入（粘 SQL DDL 或 DBML 重绘、解析错误钉在出错行而非白屏），位置存画板不存 schema、整理画面不改设计，便签贴在有疑问处，统计条汇总表/关系/索引，导出 SVG/2x PNG/CREATE TABLE SQL 并明示本地解析不上传。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T09:12:00+08:00",
 "source": "同类收集，非原作摘录：db-schema-viewer（三种 ERD 记法、PK/FK 配色、长表折叠、小地图、按 schema 分组）与 DB Planner ER 工具（列级连线、枚举卡、悬停追踪、文本为源、位置不入 schema）及 DevToolbox ERD Editor（鸦足基数、SVG/PNG/SQL 导出、本地处理），2026-12-29 搜索核对要点后原创改写；https://github.com/maxgfr/db-schema-viewer ；https://dbplanner.io/er-diagram-tool ；https://www.dev-toolbox.tech/tools/erd-editor"
}
```

#### 花粉过敏预报：个人安全分+逐时峰值+症状日记找元凶 (`mobile-pollen-allergy-forecast`)

```json
{
 "id": "mobile-pollen-allergy-forecast",
 "title": "花粉过敏预报：个人安全分+逐时峰值+症状日记找元凶",
 "category": "移动端App",
 "styles": [
  "花粉",
  "过敏",
  "健康预报"
 ],
 "scenario": "花粉季鼻炎/哮喘用户出门前想知道今天对自己危不危险、几点最严重、到底对哪种花粉过敏时",
 "prompt": "Design a pollen allergy forecast app around a personal answer, not a generic count. The home screen leads with a personal Safety Score (0-10) computed only from the species the user marked as theirs — birch, grass, ragweed, mugwort, alder, olive — with a plain-language verdict and one action ('High for you after 14:00 — take antihistamine before lunch, keep windows shut this evening'), because a city-wide number that includes pollens you do not react to is noise. Below it, today's hourly curve for the user's species with the peak window shaded, split into morning/afternoon/evening at a glance, then a 4-5 day outlook where each day names the plants behind the level ('Ragweed Saturday, grass Sunday') rather than only a colour; severity uses a five-step green-to-red scale always paired with words and numbers, never colour alone. Species detail shows each pollen's level against its own threshold, season progress, and whether it is rising or falling. Alerts are per species with a severity threshold and lead time (notify 2-24 hours before it crosses), one calm morning summary covering all saved places, and a season-start alert; saved places include home, work and follow-me. The symptom diary is two taps from anywhere (congestion, sneezing, itchy eyes, headache, medicine taken), and after about ten entries an insights view correlates bad days with the pollens actually in the air, naming likely triggers with confidence and which symptoms they drive — labelled honestly as a pattern in your own log, not a diagnosis, with a 90-day PDF report to take to an allergist. Air quality (AQI, PM2.5) sits beside pollen on the same screen since the two compound, widgets show now + next peak, and stale or modelled data is timestamped rather than presented as measured fact.",
 "prompt_zh": "花粉过敏预报 App：首页先给个人安全分（0–10，只按用户标记的物种算——桦木/草/豚草/蒿/桤木/橄榄），配大白话结论与一个动作（下午两点后对你高危、午饭前吃抗组胺、今晚关窗），全市通用数含你不过敏的花粉只是噪声；下方今日逐时曲线阴影标峰值时段、早中晚一眼分清，4–5 天预报每天点名背后的植物（周六豚草、周日草）不只给颜色，五级绿到红量表永远配文字与数字不靠颜色 alone；物种详情显各自阈值、花季进度与升降；提醒按物种设阈值与提前量（超标前 2–24 小时）、每天一条晨间汇总覆盖所有保存地点加花季开始提醒，地点含家/公司/跟随我；症状日记随处两下记完（鼻塞/喷嚏/眼痒/头痛/吃药），记满约十条后洞察把难受日与当时空气中的花粉对照、点名疑似元凶与置信度并诚实标注只是个人日志规律非诊断，可导出 90 天 PDF 给过敏医生；AQI 与 PM2.5 同屏（两者叠加），小组件显当前与下一个峰值，模型/过期数据带时间戳不冒充实测。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-29T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Pollen Count App（逐时预报、物种阈值五级、按物种阈值提前提醒、症状日记十条后相关性分析）与 PollenPal（只按本人过敏原算安全分、花粉与 AQI 同屏、晨间一条通知）及 Pollenary（预报点名植物、两下记症状、90 天医生报告、非诊断声明），2026-12-29 搜索核对要点后原创改写；https://apps.apple.com/in/app/pollen-count-forecast-alerts/id6742685070 ；https://apps.apple.com/nz/app/pollenpal-allergy-forecast/id6761559299 ；https://apps.apple.com/pk/app/pollenary/id6775881137"
}
```

#### 电车充电会话：电量环+剩余时间+费用实时跳字+充满提醒 (`mobile-ev-charging-session`)

```json
{
 "id": "mobile-ev-charging-session",
 "title": "电车充电会话：电量环+剩余时间+费用实时跳字+充满提醒",
 "category": "移动端App",
 "styles": [
  "充电",
  "电车",
  "实时状态"
 ],
 "scenario": "电车在充电桩充电时，用户想一眼知道充到多少、还要多久、花了多少钱、能不能提前走时",
 "prompt": "Design an EV charging session screen that answers three questions at a glance: how full, how long, how much. Lead with a large charge ring showing current percentage in tabular numbers, the target percentage as a tick on the ring (80% daily vs 100% trip, switchable), and live power in kW with a small charging curve showing taper as the battery fills. Below it, time remaining to target and to full side by side, estimated range added so far in km, and a live cost counter ticking up with the per-kWh price and any idle-fee warning once charging completes. Show station and connector, session start time, and energy delivered; warn plainly if power drops ('Charging slowed — shared cabinet, another car plugged in'). Actions: stop charging (with confirm), set departure time so charging finishes just before leaving, and notify-me at target. States for plugged-in-waiting, charging, complete-but-still-plugged (idle fee counting), and fault with a plain-language reason and retry. Dark, glanceable from arm's length, one accent colour, no decorative car render taking half the screen.",
 "prompt_zh": "电车充电会话屏：一眼答三问——多满、多久、多少钱。大电量环显当前百分比（等宽数字）、目标电量刻度（日常 80%/出行 100% 可切）、实时功率 kW 与随电量收窄的充电曲线；下方到目标/到满双剩余时间、已增加续航 km、费用实时跳字带单价与充满后占位费警告；显站点/枪号、开始时间、已充电量，功率下降大白话说明原因（共用充电柜、另一辆车刚插上）；操作含停止充电（需确认）、设定出发时间倒排完成、到目标提醒；状态覆盖已插枪等待/充电中/已充满未拔枪（占位费计时）/故障（大白话原因+重试）；深色、伸手可读、单一强调色，不拿半屏放装饰车图。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T08:10:00+08:00",
 "source": "公开渠道同类收集，非原作摘录：按电车充电会话常见要素（电量环、目标电量、功率曲线、费用与占位费、出发时间倒排）原创改写，2026-12-30 收集"
}
```

#### 密码管理器保险库：健康分+弱密码清单+自动填充状态 (`saas-password-manager-vault`)

```json
{
 "id": "saas-password-manager-vault",
 "title": "密码管理器保险库：健康分+弱密码清单+自动填充状态",
 "category": "效率工具",
 "styles": [
  "密码管理",
  "安全",
  "保险库"
 ],
 "scenario": "用户想知道自己哪些账号密码弱、重复、泄露过，并一键逐个改掉时",
 "prompt": "Design a password manager vault home that leads with security health, not a grid of logos. Top: a health score with plain-language breakdown — weak, reused, old, and breached counts, each tappable into a fix list sorted by risk (banking and email first). The vault list groups by category with search, each row showing site, username, last-changed age, and a strength dot paired with a word, never colour alone; revealing a password requires re-authentication and auto-hides after 10 seconds, copying clears the clipboard after 30 seconds with a visible countdown. A breach alert banner names the affected accounts and the exact next step. Detail view: password history, linked passkey/2FA status, notes, and a guided change-password flow. Empty, locked, and sync-error states are calm and specific; biometric unlock is offered but never the only way in. Dense, trustworthy, one accent colour, tabular numbers for counts and ages.",
 "prompt_zh": "密码管理器保险库首页：先讲安全健康、不堆 logo 网格。顶部健康分带大白话拆解——弱/重复/老旧/已泄露各几条，点进按风险排序的修复清单（银行与邮箱优先）；保险库按分类分组带搜索，每行显站点、用户名、上次修改距今、强度点配文字不靠颜色 alone；查看密码需重新验证、10 秒自动隐藏，复制后剪贴板 30 秒清除带可见倒计时；泄露横幅点名受影响账号与确切下一步；详情含密码历史、通行密钥/双因素状态、备注与引导式改密流程；空态/锁定/同步失败都平静具体，生物解锁可选但永不是唯一入口；信息密、可信、单一强调色，计数与时长用等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T08:10:00+08:00",
 "source": "公开渠道同类收集，非原作摘录：按密码管理器健康报告与保险库常见要素（健康分、弱/重复/泄露清单、自动隐藏与剪贴板清除）原创改写，2026-12-30 收集"
}
```

#### 小票扫描报销：OCR 字段确认+分类+与银行卡流水对账 (`fin-receipt-scan-expense`)

```json
{
 "id": "fin-receipt-scan-expense",
 "title": "小票扫描报销：OCR 字段确认+分类+与银行卡流水对账",
 "category": "金融",
 "styles": [
  "报销",
  "OCR",
  "对账"
 ],
 "scenario": "出差回来一堆小票要报销，想拍照自动识别、逐项确认、并和刷卡记录对上时",
 "prompt": "Design a receipt-scan expense flow that treats OCR as a draft, never as truth. Capture screen with edge detection and a retake hint for glare; then a confirmation screen splitting the receipt image (tap to zoom, recognised regions highlighted) from extracted fields — merchant, date, total, tax, currency, payment method — each field showing a confidence state, low-confidence fields outlined and first in tab order, every value editable inline. Line items expand for split expenses: assign items to categories or people, tip and tax distribute proportionally, totals must reconcile to the receipt total with the difference shown in red until it reaches zero. Match against card transactions automatically and show matched/unmatched plainly; duplicates warn before saving. Then submit into a report with policy checks inline (over-limit, missing receipt over threshold, weekend spend) explained in plain language with what to fix, not just a red icon. Status timeline after submit: submitted, approved, paid, with dates.",
 "prompt_zh": "小票扫描报销流程：OCR 只当草稿不当事实。拍摄屏带边缘检测与反光重拍提示；确认屏左图右字段（点图放大、识别区域高亮），商家/日期/总额/税额/币种/付款方式各带置信状态，低置信字段描边且 Tab 顺序靠前、全部可原地改；明细行可展开分摊（按分类或人分， 小费与税按比例摊），分摊合计必须与小票总额对平、差额红字显示直到归零；自动与银行卡流水匹配、已匹配/未匹配明说，重复小票保存前警告；提交进报销单时政策校验行内说明（超限、超阈值缺票、周末消费）用大白话讲怎么改、不只给红图标；提交后状态时间线：已提交/已批准/已打款带日期。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T08:10:00+08:00",
 "source": "公开渠道同类收集，非原作摘录：按报销 OCR 常见要素（置信度确认、分摊对平、流水匹配、政策校验）原创改写，2026-12-30 收集"
}
```

#### 备份与恢复状态：最近成功时间+可恢复点+恢复演练结果 (`saas-backup-restore-status`)

```json
{
 "id": "saas-backup-restore-status",
 "title": "备份与恢复状态：最近成功时间+可恢复点+恢复演练结果",
 "category": "SaaS后台",
 "styles": [
  "备份",
  "恢复",
  "可靠性"
 ],
 "scenario": "管理员想确认备份真的能恢复、最近一次成功是什么时候、恢复要多久时",
 "prompt": "Design a backup and restore status page that answers 'can we actually recover?' instead of 'did a job run?'. Lead with last successful backup time in plain relative language ('2 hours ago') plus the recovery point objective it implies, and the last restore drill result with date, duration, and what was verified — a backup never tested is labelled unproven, not green. A timeline of restore points shows each with size, type (full/incremental), retention expiry, and integrity-check status; failed or partial backups are listed with the plain-language reason and retry action, never silently skipped. Storage usage against quota with a forecast of when retention will force deletions. Restore flow: pick a point, preview what will be overwritten, choose in-place or side-by-side, type-to-confirm for production, progress with estimated time remaining and a cancel that explains what state it leaves behind. Schedule editor shows next run and warns if the window overlaps peak hours. Calm ops aesthetic, status always word plus colour, tabular numbers for times and sizes.",
 "prompt_zh": "备份与恢复状态页：回答「真能恢复吗」而不是「任务跑过吗」。顶部最近成功备份的大白话相对时间（2 小时前）与它意味着的恢复点目标（RPO），加上最近一次恢复演练的结果、日期、耗时与验证了什么——没测过的备份标「未证实」不标绿；可恢复点时间线逐个显大小、类型（全量/增量）、保留到期与完整性校验状态，失败/部分备份列明大白话原因与重试、绝不静默跳过；存储用量对配额并预报何时因保留策略删旧；恢复流程：选恢复点、预览将覆盖什么、选原地或并行恢复、生产环境打字确认、进度带预计剩余时间、取消时说明会留下什么状态；计划编辑显下次运行并警告与高峰时段重叠；平静运维风，状态永远文字配颜色，时间与大小用等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T08:10:00+08:00",
 "source": "公开渠道同类收集，非原作摘录：按备份可靠性常见要素（RPO、恢复演练、完整性校验、保留预报）原创改写，2026-12-30 收集"
}
```

#### 金额输入框：按币种小数位+本地分隔符+失焦格式化+粘贴读回确认 (`detail-currency-input-locale`)

```json
{
 "id": "detail-currency-input-locale",
 "title": "金额输入框：按币种小数位+本地分隔符+失焦格式化+粘贴读回确认",
 "category": "细节优化",
 "styles": [
  "金额输入",
  "本地化",
  "表单细节"
 ],
 "scenario": "做跨境收款、报销或定价表单时，金额要让不同地区用户按自己习惯输入、且绝不能被静默四舍五入时",
 "prompt": "Design a currency amount input that treats typed text, the parsed amount, and the displayed format as three separate things. Never use type=number (browser steppers, rejects comma decimals); use inputmode=decimal so mobile shows a decimal keypad. The currency symbol or ISO code sits inline on the side the locale expects — prefix for USD/GBP, suffix for SEK/PLN — always visible so the user knows what they are entering, and the numeric value is right-aligned in tabular figures. Decimal places come from the currency, not a hard-coded two: JPY 0, USD/EUR/CNY 2, KWD/BHD 3. Do not reformat while the user is typing and jump their caret; format on blur with Intl.NumberFormat in the viewer's locale but the value's currency (a German reviewer of a US amount sees 1.234,56 $). Accept pasted amounts with their own symbol, group separators and decimal separator, strip and parse them, but refuse a different currency than the field's and never round silently — if the pasted value has more decimals than the currency allows, or the text is ambiguous (1.250 could be one-thousand-two-hundred-fifty or one-point-two-five), stop and ask, showing a read-back line under the field in the user's own format ('You entered: 1,250.00 USD') before submit. Store integer minor units plus ISO 4217 code internally, never a float. Negative amounts: accounting parentheses in ledgers and tables, a real minus sign (U+2212) for deltas, never colour alone. The aria-label names the currency, the symbol is aria-hidden, helper text states min/max, and the field is wide enough for the longest amount at 200% zoom without clipping.",
 "prompt_zh": "金额输入框把「打的字、解析出的金额、显示格式」当三件事：不用 type=number（步进器+拒逗号小数），用 inputmode=decimal 唤起小数键盘；币种符号/代码按本地习惯内联在左或右且永远可见，数字右对齐等宽；小数位由币种定不写死两位（日元 0、美元/欧元/人民币 2、科威特第纳尔 3）；打字时不重排跳光标、失焦才用 Intl.NumberFormat 按看的人的地区格式+值的币种格式化；粘贴带符号与分隔符的金额可解析，但币种不符拒绝、小数超位绝不静默四舍五入、1.250 这类歧义停下来问，并在框下用用户自己的格式读回确认（你输入的是 1,250.00 USD）再提交；内部存整数最小单位+ISO 代码不用浮点；负数在账本用会计括号、增减用真减号 U+2212、不靠颜色 alone；aria-label 点名币种、符号 aria-hidden、辅助文字写明上下限，框宽够 200% 缩放不截断。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T09:12:00+08:00",
 "source": "同类收集，非原作摘录：UX Patterns for Developers《Currency Input Pattern》（按币种小数位、符号前后缀、失焦格式化、不用 type=number）与 uiready.dev《Design a Money and Number Input That Works in Every Locale》（文本/金额/显示三分离、粘贴解析、歧义询问、读回确认、整数最小单位），2026-12-30 搜索核对要点后原创改写；https://uxpatterns.dev/patterns/forms/currency-input ；https://uiready.dev/system-design/locale-money-number-input"
}
```

#### 装饰艺术落地页：黑金双线边框+太阳放射纹+阶梯框+宽字距大写 (`landing-art-deco`)

```json
{
 "id": "landing-art-deco",
 "title": "装饰艺术落地页：黑金双线边框+太阳放射纹+阶梯框+宽字距大写",
 "category": "落地页官网",
 "styles": [
  "Art Deco",
  "黑金",
  "对称几何"
 ],
 "scenario": "精品酒店、爵士酒吧、婚礼/晚宴或高端酒类品牌想要 1920 年代盖茨比式奢华感、又怕做成化装舞会时",
 "prompt": "Design a landing page in strict Art Deco style — controlled extravagance, geometry as the ornament itself. Palette is a three-colour contract only: near-black lacquer ground (#1a1a1a), metallic gold (#D4AF37) for all linework, borders and key chrome, warm cream (#F5F0E8) for text and light sections; at most one deep jewel accent (emerald or oxblood) for rare emphasis, never a second metal. Every composition is centred and mirrored on a single vertical axis: a stepped ziggurat frame (nested, incrementally sized rectangles traced in a thin gilt line, like a skyscraper crown) around the hero image, and one sunburst/fan motif radiating from a fixed centre point built with conic-gradient — ornament lives in frames and that one sunburst, nowhere else. Borders are 1-2px solid gold, doubled or tripled with small gaps, with small diamond or chevron glyphs as section markers; depth comes from line weight and stepped bands, never soft shadows or blur. Typography stands tall: an elegant display serif or geometric sans in uppercase with 0.2-0.3em letter-spacing for headlines and nav, light-to-medium weight never heavy, quiet body text below; a small-caps utility strip of metadata (date, location, edition) frames the content under the nav. Generous luxury spacing, sharp edges, chevron dividers. No organic hand-drawn illustration, no rounded friendly sans, no asymmetric loose grid — Deco stylises nature into geometry, never the reverse. Gold text only on black (passes AA), never gold on emerald; any shimmer respects prefers-reduced-motion.",
 "prompt_zh": "严格 Art Deco 落地页——克制的奢华、几何本身就是装饰。配色只守三色契约：近黑漆面底（#1a1a1a）、金属金（#D4AF37）包办全部线条边框与关键控件、暖奶油（#F5F0E8）做文字与浅色段，最多一个深宝石色（祖母绿/牛血红）偶尔点缀、绝不上第二种金属；所有构图居中沿单条竖轴镜像——主图套阶梯金字塔框（逐层缩小的矩形细金线，像摩天楼冠），一处太阳放射/扇形纹从固定中心以 conic-gradient 放射，装饰只住在边框和这一处放射纹里；边框 1–2px 实金线、双线或三线带小间隙，小菱形/人字纹做章节标记，纵深靠线宽与阶梯带、不用柔影不用模糊；字体挺拔：优雅衬线或几何无衬线大写加 0.2–0.3em 字距做标题导航、轻中字重不用粗黑，正文安静，导航下加一条小写大写体元信息带（日期/地点/期号）；留白奢侈、边缘锐利、人字纹分隔；不用有机手绘插画、不用圆润亲和无衬线、不用松散非对称网格——Deco 是把自然几何化、永不反过来；金字只压黑底（过 AA）、绝不金压祖母绿，微光动效尊重 prefers-reduced-motion。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T09:12:00+08:00",
 "source": "同类收集，非原作摘录：aesthetic.fyi《Art Deco》（金压黑 #D4AF37/#1a1a1a、几何对称、双三线金边、宽字距大写、阶梯形）与 palettedesk《Art Deco Website Design》（阶梯框、太阳放射、双线代柔影、小写大写体元信息带）及 claude-design-skills Art Deco 规范（金压黑过 AA、金压祖母绿禁用、装饰只放边框与一处放射纹），2026-12-30 搜索核对要点后原创改写；https://aesthetic.fyi/art-deco/ ；https://palettedesk.com/en/styles/art-deco ；https://claude-design-skills.convoke.software/styles/art-deco"
}
```

#### 遛狗实时报告：GPS 路线+大小便图钉+照片卡+结束报告卡 (`mobile-dog-walking-live-report`)

```json
{
 "id": "mobile-dog-walking-live-report",
 "title": "遛狗实时报告：GPS 路线+大小便图钉+照片卡+结束报告卡",
 "category": "移动端App",
 "styles": [
  "遛狗",
  "GPS追踪",
  "报告卡"
 ],
 "scenario": "主人把狗交给遛狗员后，想实时看到走到哪、尿了几次、喝水没，结束收到一张能转发的报告卡时",
 "prompt": "Design a dog-walking live report app with two faces: the walker's one-thumb recording screen and the owner's follow-along view. Walker side: today's route list with each dog, address, lockbox/gate/alarm notes visible only to the assigned walker; tap Start when the leash clips on and GPS begins drawing the route with elapsed time, distance, pace and weather pinned at top, recording continuing with the phone locked or offline (events queue and sync later). Tagging what happens is single big buttons sized for gloves with a leash in the other hand — pee, poop (with stool quality), water, treat, play, note, photo — never a form; each tap pins to the map and timeline exactly where and when it happened, photos captioned with the minute taken and nearest cross street. Owner side: a notification when the walk starts and when it ends (not a ping for every pee), a live map with route, time and updates, plus lock-screen Live Activity. On Finish the report card builds itself — route map with pee/poop/water/food pins, duration, distance, timeline, checklist, photo cards and a short personal note — shareable to family in one tap and deliverable by text/email private link so owners need not install anything. Group walks track each dog's own time through pickups and drop-offs, and owners only ever see their own pet's photos and notes. Weather flags heat/cold risk for today's dogs so walks get shortened in time. Warm, trustworthy, one accent colour, tabular numbers for time and distance.",
 "prompt_zh": "遛狗实时报告 App 双面设计：遛狗员单手记录屏+主人跟随屏。遛狗员侧：今日路线单列每只狗、地址与锁盒/侧门/警报备注（只对当日指派者可见），牵引绳扣上点开始、GPS 即画路线，顶部钉住时长/距离/配速/天气，锁屏与离线都继续记、事件排队后同步；记录发生的事全是单颗大按钮（戴手套、另一手牵绳也能按）——小便、大便（带性状）、喝水、零食、玩耍、备注、拍照，绝不填表单，每次点按都钉到地图与时间线上发生的位置时刻，照片带拍摄分钟与最近路口；主人侧：开始与结束各一条通知（不为每次小便 ping），实时地图看路线时长与动态，锁屏 Live Activity；点结束报告卡自动生成——带大小便/喝水/进食图钉的路线图、时长距离、时间线、清单、照片卡与一句个人备注，一键分享家人，也可短信/邮件私密链接送达、主人不用装 App；群遛逐只计各自时长（接送穿插），主人只看自家宠物的照片备注；天气对今日的狗标高温/严寒风险以便及时缩短；温暖可信、单一强调色，时长距离等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Walkies（实时 GPS 路线、大小便地图标记、结束报告卡、Live Activity、离线记录、高温风险提醒）与 LeashReport（单手大按钮记录、照片带时间路口、锁盒备注只对指派者可见、短信邮件私密链接送达）及 Doggy Logs（群遛逐只计时、主人只看自家宠物），2026-12-30 搜索核对要点后原创改写；https://personalwalkies.com/features/gps-walk-tracking ；https://leashreport.com/ ；https://apps.apple.com/gh/app/doggy-logs/id823392086"
}
```

#### 数据标注工作台：数字键选类+框选画布+AI 预标注虚线框+复核队列 (`ai-data-annotation-labeling`)

```json
{
 "id": "ai-data-annotation-labeling",
 "title": "数据标注工作台：数字键选类+框选画布+AI 预标注虚线框+复核队列",
 "category": "AI产品",
 "styles": [
  "数据标注",
  "键盘优先",
  "复核队列"
 ],
 "scenario": "给训练数据打标（图片框选/文本分类）要快又准，AI 先预标注、人来纠正并经第二人复核时",
 "prompt": "Design a data annotation workbench built keyboard-first, because mouse-only labeling is several times slower. Layout: left queue rail listing tasks with status and label count, centre canvas, right class palette and annotation list (one line per label on this item). Number keys 1-9 select the class (the lit class is what you draw next), B bounding box, G polygon, V select/edit, Space or P pan, wheel zoom, F fit, H hide overlays to check pixel-tight edges, ? opens the shortcut sheet, Ctrl/Cmd+Enter submits and prefetches the next task so transitions are instant. Drawing: click-drag for boxes, click points then Enter to close a polygon, arrow keys nudge, overlaps get z-order controls, min box size and max count validated inline. AI pre-labels arrive as dashed outlines with visible confidence and source (AI vs human) so they read as suggestions to correct, not facts; smart-select and text-prompt assist sit beside manual tools. An 'unsure' toggle plus a short edge-case comment routes the item to review instead of forcing a guess. Review queue: a second person (never the original labeler) approves, requests changes with a pinned issue on the exact zone, or reassigns; flagged reasons are explicit — uncertain, difficult, disagreement between labelers, low model confidence — and consensus projects need 2-3 independent labelers to agree before acceptance. Opening a task takes an edit lease (locked_by with expiry) so two people never label the same item, incomplete work returns to the queue after timeout, and accepted labels lock with author and date kept. Top bar shows save state, queue depth and throughput per hour. Dense, calm, dark developer-tool aesthetic, one accent colour.",
 "prompt_zh": "键盘优先的数据标注工作台——纯鼠标打标慢好几倍。布局：左队列栏列任务状态与已有标签数，中间画布，右侧类别盘与标注清单（本条每个标签一行）；数字键 1–9 选类（亮着的类就是接下来画的），B 框选、G 多边形、V 选择编辑、空格/P 平移、滚轮缩放、F 适配、H 隐藏覆盖层查像素级贴边、? 开快捷键表、Ctrl/Cmd+Enter 提交并预取下一条做到切换零等待；绘制：拖拽画框、逐点点击后 Enter 闭合多边形、方向键微移，重叠有层级控制，最小框与最大数量行内校验；AI 预标注以虚线框出现并显置信度与来源（AI/人工），读作待纠正的建议不当事实，智能选区与文本提示辅助与手动工具并排；「不确定」开关加一句边界备注把条目送复核、不逼人猜；复核队列由第二人（绝不是原标注者）批准、把问题钉在具体区域退回修改、或重新指派，标记原因明说——不确定/困难/标注者分歧/模型低置信，共识项目需 2–3 人独立一致才接受；打开任务即拿编辑租约（锁定人带过期）防两人标同一条，超时未完成回队列，已接受标签锁定并保留作者日期；顶栏显保存状态、队列深度与每小时产量；信息密、平静、深色开发者工具风、单一强调色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T09:12:00+08:00",
 "source": "同类收集，非原作摘录：yeshbe《Build a Data Labeling and Annotation Tool》（键盘优先、任务锁定与过期、共识人数、AI 建议虚线框、预取下一条）与 VISION 文档（数字键选类、B/G/V/H/? 快捷键、编辑租约、复核批准/退回）及 m3forge Annotators（不确定标记、复核原因分类、标注者一致性），2026-12-30 搜索核对要点后原创改写；https://yeshbe.com/blog/build-a-data-labeling-and-annotation-tool ；https://evtechvision.com/docs ；https://www.m3forge.com/docs/processors/annotators"
}
```

#### 员工股权门户：已归属/未归属三数+悬崖时间线+下期归属+行权成本 (`fin-equity-vesting-portal`)

```json
{
 "id": "fin-equity-vesting-portal",
 "title": "员工股权门户：已归属/未归属三数+悬崖时间线+下期归属+行权成本",
 "category": "金融",
 "styles": [
  "股权归属",
  "悬崖期",
  "员工门户"
 ],
 "scenario": "员工拿到期权/RSU 后想知道现在真正属于自己多少、下一次归属何时多少、离职会失去什么时",
 "prompt": "Design an employee equity portal that answers in plain language, because grant paperwork does not. Each employee sees only their own grants. Lead with three clear numbers: what it is worth today (at the latest share price, labelled paper value not cash, with the price date), what is already theirs (vested shares and their value), and what it costs to claim (exercise cost at strike). Below, a visual vesting timeline per grant — start, cliff (nothing vests before it; on the cliff date the accumulated months vest at once, e.g. 25% at month 12 of a 48-month schedule), then equal monthly tranches to fully vested — with today marked on the line, next tranche date and amount called out, and a table of every vest date with shares vesting, cumulative shares and cumulative percentage. Grant cards name the type (ISO/NSO/RSU/RSA), grant date, strike and current FMV, and refresher or promotion grants are separate cards with their own schedules, never merged. A what-if slider shows value at today's price, 2x and 5x, clearly hypothetical. Time-sensitive windows get countdown banners: the 30-day 83(b) election clock for restricted stock, option expiry, and the post-leaving exercise window — with what happens on leaving stated plainly (unvested forfeited; vested exercisable until a date). Accepting a new grant happens here after reading terms and schedule. Every figure carries 'not tax advice — talk to a CPA' where tax is implied, numbers are tabular, status is word plus colour, calm trustworthy fintech aesthetic, one accent colour.",
 "prompt_zh": "用大白话回答的员工股权门户——授予文件可不说人话。每人只看自己的授予；顶部三数讲清：今天值多少（按最新股价、标注纸面价值非现金并带股价日期）、已真正属于自己的多少（已归属股数与价值）、拿走要花多少（按行权价的行权成本）；下方每笔授予一条可视归属时间线——开始、悬崖（悬崖前一股不归、悬崖日累计月份一次归属，如 48 个月计划第 12 个月归 25%）、之后等额月度分期到全归属——今天标在线上，下期归属日期与股数点名，附每期日期/归属股数/累计股数/累计百分比表；授予卡点名类型（ISO/NSO/RSU/RSA）、授予日、行权价与当前公允价，刷新/晋升授予各自独立成卡带自己的计划、绝不合并；假设滑杆看现价/2 倍/5 倍价值并明说假设；时效窗口用倒计时横幅——限制性股票 83(b) 的 30 天时钟、期权到期、离职后行权窗口，离职后果大白话写明（未归属作废、已归属可于某日前行权）；新授予在此读完条款与计划后接受；凡涉税处带「非税务建议、请咨询 CPA」，数字等宽、状态文字配颜色，平静可信金融风、单一强调色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-30T09:12:00+08:00",
 "source": "同类收集，非原作摘录：OpenCaptable 员工页（今天值多少/已属于你/行权成本三数、悬崖时间线、现价/2x/5x 假设滑杆、纸面价值声明）与 Anima HR 股权文档（悬崖前不归、悬崖日累计一次归属、下期与全归属日期）及 AxisSynapse Equity 文档（授予类型、83(b) 30 天时钟、刷新授予独立成卡、非税务建议），2026-12-30 搜索核对要点后原创改写；https://opencaptable.dev/features ；https://animahr.io/docs/admin/modules/equity-grants/ ；https://docs.axissynapse.com/hcm/equity"
}
```

## 2026-12-31 · 公开渠道收集（冲浪潮汐/有声书/博物馆分时/烘焙换算）

- 状态：2026-12-31 搜索核对各来源要点后按统一格式原创改写，标注「同类收集，非原作摘录」；与正式库及待验证区去重，四主题库内均无同类条目。
- 说明：本批 4 条均为待验证候选，未进 prompts.json 正式库；验证通过后转入并补 verified 与 previews 效果图。

### 本批新增待验证条目（4 条）

#### 潮汐冲浪预报：可拖动浪高时钟+潮汐曲线+最佳时段评分 (`mobile-tide-surf-forecast`)

```json
{
 "id": "mobile-tide-surf-forecast",
 "title": "潮汐冲浪预报：可拖动浪高时钟+潮汐曲线+最佳时段评分",
 "category": "移动端App",
 "styles": [
  "冲浪预报",
  "潮汐曲线",
  "时段评分"
 ],
 "scenario": "冲浪/赶海前想一眼判断几点去、浪多大、风与潮是否配合时",
 "prompt": "Design a mobile surf and tide forecast screen built around one scrub-able 24-hour swell clock: the saved spot leads with surf height now in large numerals and a poor/fair/good rating; 24 hourly swell bars coloured by quality with wind arrows (speed and direction, offshore called out) and a tide curve underneath showing high/low times and heights, the spot's best tide band shaded and night dimmed; scrubbing any hour updates swell height, period, direction, wind and tide readouts together so they never disagree. Below, a seven-day strip of three-hour blocks (tap a day to open its clock), a swell compass showing primary and secondary swell trains against the spot's swell window, and an alert builder (minimum surf, acceptable winds, tide range) that re-marks which hours this week would ring. State units (m/ft, km/h) and the spot's local time explicitly, label the forecast model and its update time, and never present a rating without the numbers behind it. Light-first for reading in sun, one accent colour, tabular numerals.",
 "prompt_zh": "潮汐冲浪预报：浪点以当前浪高大数字+差/可/好评级领衔，24 小时浪高柱按质量着色、风箭头标离岸风、下方潮汐曲线标高低潮时刻高度并阴影最佳潮位带与夜间；拖动任一小时浪高/周期/方向/风/潮读数同步更新；下方七日三小时块、涌浪罗盘（主/次涌浪对浪点窗口）、提醒设置回标本周会响的时段；单位、浪点本地时间、预报模型与更新时间明说，评级必带背后数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Groundswell 冲浪预报 UI kit（可拖动浪高时钟、潮汐曲线最佳潮位带、涌浪罗盘、提醒回标）与 Surfcast（主/次/三级涌浪、3 小时时段、潮汐曲线、单位选择），2026-12-31 搜索核对要点后原创改写；https://motionmart.store/p/groundswell ；https://apps.apple.com/us/app/surfcast-swell-wind-tide/id6760907145"
}
```

#### 有声书播放器：整书进度+章节列表+命名书签+睡眠定时渐弱 (`content-audiobook-player`)

```json
{
 "id": "content-audiobook-player",
 "title": "有声书播放器：整书进度+章节列表+命名书签+睡眠定时渐弱",
 "category": "内容社交",
 "styles": [
  "有声书",
  "章节导航",
  "睡眠定时"
 ],
 "scenario": "听长篇有声书，跨天续听、跳章节、睡前定时且不丢位置时",
 "prompt": "Design an audiobook player that treats a book like a book, not an album: a large cover, title, author and narrator; two progress levels — whole-book progress with time remaining at the actual playback speed (tap to toggle total length) and current-chapter progress — with chapter tick marks on the book bar; a chapter list highlighting and auto-scrolling to the current chapter, each row showing its length and finished state; transport with separately configurable skip-back/skip-forward intervals (15/30/45/60s) shown on the buttons, speed control 0.5x-3x remembered per book, and an undo action after any scrub or chapter/bookmark jump. Named bookmarks with an optional note, listed in a sheet with jump-to and delete, marked on the progress bar. Sleep timer by minutes or end of chapter, fading volume over the last 15 seconds instead of cutting mid-word, with shake-to-extend. Smart rewind on resume proportional to pause length (capped), position auto-saved continuously, and a mini-player that persists across screens. Warm, calm, one accent colour, large thumb-zone controls.",
 "prompt_zh": "把书当书听的有声书播放器：大封面+作者/朗读者；双层进度——整书进度按实际倍速算剩余时间（点按切总时长）、章节刻度标在整书条上，当前章进度单列；章节列表高亮并自动滚到当前章、每行带时长与听完态；快退/快进间隔分别可设（15/30/45/60 秒）且标在按钮上，0.5–3 倍速逐书记忆，拖动或跳章/跳书签后可撤销；命名书签带备注、在进度条打点、清单可跳可删；睡眠定时按分钟或章末、最后 15 秒渐弱不切词、摇一摇延长；恢复播放按暂停时长智能回退，位置持续自动保存，迷你播放器跨屏常驻。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Saga 有声书播放器（整书/章节双进度、按倍速剩余时间、命名书签、睡眠定时渐弱、智能回退、撤销跳转）与 Volume（逐章进度、撤销上次快进、倍速预设），2026-12-31 搜索核对要点后原创改写；https://github.com/gaut3/saga ；https://apps.apple.com/au/app/volume/id6782785495"
}
```

#### 博物馆分时预约：日期日历+时段余量+票种步进+容量防超卖 (`ecom-museum-timed-entry`)

```json
{
 "id": "ecom-museum-timed-entry",
 "title": "博物馆分时预约：日期日历+时段余量+票种步进+容量防超卖",
 "category": "电商零售",
 "styles": [
  "分时预约",
  "容量控制",
  "票务"
 ],
 "scenario": "博物馆/展览要分时段限流售票，游客选日期时段票种且不能超卖时",
 "prompt": "Design a museum timed-entry booking page in three numbered steps beside a sticky order summary: step one, a mini month calendar disabling past days and closed weekdays (e.g. Mondays) with keyboard focus and month paging; step two, entry time slots for the chosen date, each showing places remaining with low-availability and sold-out states — sold-out slots offer a waitlist instead of a dead end; step three, ticket types (adult, senior, student, child, free child, member) with circular quantity steppers, eligibility badges and per-ticket prices, free tickets still consuming slot capacity. The summary rewrites date, time and guest count live, lists each ticket line, a per-paid-ticket service fee and the total; validation caps tickets per order, never sells beyond the slot's remaining capacity, holds places during checkout and re-counts before payment, and enables checkout only when date, time and at least one ticket are chosen. State the arrival window and late-arrival rule plainly ('enter between 10:00 and 10:30, stay as long as you like'), member free-slot rules, and that the ticket carries a QR code checked against its window at the gate. Quiet gallery aesthetic, serif display plus clean sans, one accent colour, AA contrast, reflows to 360px.",
 "prompt_zh": "博物馆分时预约三步页+吸顶订单摘要：第一步小月历禁用过去日期与闭馆日（如周一）、支持键盘与翻月；第二步所选日期的入场时段各显余量、低余量与售罄态，售罄给候补而非死路；第三步票种（成人/老人/学生/儿童/免票儿童/会员）圆形数量步进+资格徽章+单价，免票也占时段容量；摘要实时改写日期/时段/人数、逐行票款、按付费票收的服务费与总价；校验限单笔张数、绝不超卖时段余量、结账期间锁位且付款前复数，日期时段票齐了才可结账；到场窗口与迟到规则大白话写明（10:00–10:30 入场、停留不限），会员免票预约规则与票面二维码按窗口核验一并说明；安静画廊风、衬线标题配无衬线正文、单一强调色、AA 对比、360px 可用。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T08:10:00+08:00",
 "source": "同类收集，非原作摘录：VenueOra 分时票务指南（时段容量、售罄关售、闸机核窗口与宽限）与 stealthis.dev 博物馆订票页（三步流程、时段余量、票种步进、防超卖校验）及 Ticket Falcon（结账锁位、售罄候补、到场窗口），2026-12-31 搜索核对要点后原创改写；https://venueora.io/guides/timed-entry-ticketing-capacity-and-time-slots ；https://stealthis.dev/r/museum-ticket-booking/ ；https://www.ticketfalcon.com/timed-entry-ticketing/"
}
```

#### 烘焙配方换算：份量/烤盘面积缩放+烘焙百分比+克重分数双显 (`tool-baking-recipe-scaler`)

```json
{
 "id": "tool-baking-recipe-scaler",
 "title": "烘焙配方换算：份量/烤盘面积缩放+烘焙百分比+克重分数双显",
 "category": "效率工具",
 "styles": [
  "配方缩放",
  "烘焙百分比",
  "烤盘换算"
 ],
 "scenario": "把配方改份量或换烤盘尺寸，要每样原料克重与水合率都不算错时",
 "prompt": "Design a baking recipe scaler with two modes sharing one ingredient table: (A) serving multiplier — original to target servings with the exact scale factor shown (e.g. 4 to 6 = 1.50x); (B) pan-area converter — original pan to your pan (round, square, rectangular, loaf; inches or cm) computing true surface area (round pi r squared vs length x width) so batter depth stays identical, with the area ratio stated (8-inch round 50.3 sq in to 9x13 117.0 sq in = 2.33x). Each ingredient row shows base amount, scaled kitchen fraction (1/4, 1/3, 1/2, 2/3, 3/4) and exact metric grams/mL side by side, converted with ingredient-specific density so a cup of flour and a cup of sugar differ; a baker's-percentage column sets flour to 100% and expresses everything relative to it, with hydration (liquid/flour) called out and invariant under scaling. Handle eggs honestly: scaled egg count rounded to whole eggs with the back-calculated factor offered for re-scaling. Warn beyond 2x to check leavening, spices and bake time rather than trusting the original timer, note fill no more than two-thirds, and show a bake-time cue (+5-10 min for a larger batch, test the centre). Fixed arithmetic, no AI guessing; everything stays in the browser. Warm kitchen-counter aesthetic, tabular numerals, one accent colour.",
 "prompt_zh": "双模式烘焙配方换算共用一张原料表：(A) 份量倍率——原份量到目标份量并明示精确倍率（如 4→6 为 1.50 倍）；(B) 烤盘面积换算——原盘到自有盘（圆/方/长方/吐司模，英寸或厘米）按真实面积算（圆 πr² 对长×宽）保持面糊深度一致并写明面积比（8 寸圆 50.3 平方英寸到 9×13 的 117.0 为 2.33 倍）；每行原料并排显示原量、缩放后厨房分数（1/4、1/3、1/2、2/3、3/4）与精确克/毫升，按原料密度换算（一杯面粉与一杯糖不同重）；烘焙百分比列以面粉为 100%、其余相对面粉，水合率（液体/面粉）点名且缩放不变；鸡蛋如实处理——缩放后取整并给出反算倍率供再缩放；超 2 倍提醒核对膨松剂/香料/烘烤时间别信原计时、装模不超三分之二、给烘烤时间提示（大批量 +5–10 分钟、测中心）；固定算术不靠 AI 猜、数据只留浏览器；温暖厨房台面风、等宽数字、单一强调色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Paran 配方份量与烤盘换算（分数+克重双显、水合率、面积公式、烘烤时间提示）与 ScheckEats 配方计算器（烘焙百分比、按盘/按蛋缩放、密度换算）及 MFXGJ 烤盘换算（整蛋取整与反算倍率、装模三分之二），2026-12-31 搜索核对要点后原创改写；https://paran.app/guides/recipe-serving-pan-size-converter/ ；https://scheckeats.com/recipe-calculator/ ；https://mfxgj.com/baking-recipe-scaler/"
}
```

## 2026-12-31 · 公开渠道收集（Cron 构建器/图片热点/信用分模拟/乐观回滚）

- 状态：2026-12-31 搜索核对各来源要点后按统一格式原创改写，标注「同类收集，非原作摘录」；与正式库及待验证区去重，四主题库内均无同类条目。
- 说明：本批 4 条均为待验证候选，未进 prompts.json 正式库；验证通过后转入并补 verified 与 previews 效果图。

### 本批新增待验证条目（4 条）

#### Cron 表达式构建器：五段命名高亮+人话解读+下五次运行+夏令时提醒 (`tool-cron-expression-builder`)

```json
{
 "id": "tool-cron-expression-builder",
 "title": "Cron 表达式构建器：五段命名高亮+人话解读+下五次运行+夏令时提醒",
 "category": "效率工具",
 "styles": [
  "Cron 表达式",
  "开发者工具",
  "自然语言解读"
 ],
 "scenario": "写定时任务表达式怕读错，需要边写边确认它到底何时触发时",
 "prompt": "Design a cron expression builder/explainer as a single self-explaining field: the five parts (minute, hour, day of month, month, weekday) sit in one monospace input with each part's name labelled underneath, and the part under the caret lights up with a gliding hairline underline. Directly below, a plain-language sentence updates on every keystroke ('At 09:00, Monday to Friday'), generated from the parsed value sets rather than canned templates so ranges, lists and steps (*/15, 1-5, 1,3,5) all read correctly. Under that, list the next five actual run times computed by minute-stepping from now, each with date, time in the schedule's own time zone (with a zone picker, defaulting to local and warning that servers usually run UTC) and a relative 'in 3h 20m'. Preset chips (every 5 minutes, hourly, daily 09:00, weekdays, monthly) write all five fields at once and re-highlight whichever preset the current expression matches. Validation is per-field and names the culprit ('The hour goes from 0 to 23, not 24'), turning only that part red while the last good sentence and run list stay visible, dimmed, so nothing jumps. Handle the two classic traps explicitly: when both day-of-month and weekday are restricted, state that standard cron fires on either (OR, not AND); and flag any upcoming run that a daylight-saving change would skip or repeat in the chosen zone. An expression that can never fire (30 February) terminates with a clear 'never runs' message instead of spinning. Copy button with a confirmation state; everything runs in the browser. Quiet developer-tool aesthetic, tabular numerals, one accent colour, AA contrast.",
 "prompt_zh": "Cron 表达式构建/解读合一：五段（分/时/日/月/周）在一个等宽输入框里、每段下方标名字、光标所在段以滑动细线高亮；正下方人话句随每次击键更新（「09:00，周一至周五」），由解析出的值集生成而非套模板，范围/列表/步进（*/15、1-5、1,3,5）都读得对；再下列出按分钟步进实算的下五次运行时间，带日期、所选时区时间（时区选择器，默认本地并提醒服务器多为 UTC）与「3 小时 20 分后」相对时间；预设 chips（每 5 分钟/每小时/每天 09:00/工作日/每月）一键写五段且当前表达式命中哪个预设哪个高亮；校验逐段点名（「小时是 0–23，不是 24」），只把出错段标红、上一版正确解读与运行列表变淡保留不跳动；两个经典坑明说——日与周同时受限时标准 cron 是「或」不是「与」，所选时区夏令时跳过/重复的运行要标记；永不触发的表达式（2 月 30 日）明确报「永不运行」不空转；复制按钮带确认态、全在浏览器跑；安静开发者工具风、等宽数字、单一强调色、AA 对比。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Hairline UI Cron 输入（五段命名高亮、人话句、下五次运行、逐段报错、夏令时标记）与 webdevpuneet Cron 构建器（值集展开、日/周 OR 规则、永不触发上限、预设回高亮）及 tinymind（五组件、分钟步进算下次运行），2026-12-31 搜索核对要点后原创改写；https://hairlineui.com/ui/cron-input ；https://webdevpuneet.com/ui-snippets/cron-expression-builder/ ；https://tinymind.eu/blog/cron-builder.html"
}
```

#### Shop the Look 图片热点：编号圆点+边缘翻转商品卡+同图商品清单 (`ecom-shop-the-look-hotspots`)

```json
{
 "id": "ecom-shop-the-look-hotspots",
 "title": "Shop the Look 图片热点：编号圆点+边缘翻转商品卡+同图商品清单",
 "category": "电商零售",
 "styles": [
  "图片热点",
  "Lookbook",
  "可购物图片"
 ],
 "scenario": "一张穿搭/家居场景图里的单品要能直接点开买，而不是让用户自己去搜时",
 "prompt": "Design a 'shop the look' section: a large editorial photo (portrait 4:5 on desktop, full-width on mobile) with four to five numbered hotspot dots placed by percentage coordinates so each stays glued to its garment or object at any size. Dots are small frosted discs that grow into numbered discs on hover/focus and always show their number on touch screens; a gentle pulse ring stops entirely under prefers-reduced-motion. Tapping, clicking or hovering a dot opens a compact product card (thumbnail, name, colour pictured, price, size selector when needed, Add to bag) that flips to open leftwards for dots on the right side of the photo and upwards near the bottom edge so it never runs off the image; Escape or an outside tap closes it and returns focus to the dot, and the card stays open while the pointer moves onto it. Beside or below the photo, list every product again as ordinary numbered rows (name, price, link) synced both ways: hovering a row highlights its dot, tapping a dot scrolls only the list — never the page — to its row. Add an 'Add all N items' button with the combined total that announces its result in a status message, and if an item needs a size first, say so in text instead of failing silently. Accessibility is structural, not decorative: each dot is a real button at least 24px with a product name label ('Show product: Linen overshirt') and aria-expanded, a visible focus outline, at least 3:1 contrast against busy photos via a white ring plus dark border, dots ordered top-to-bottom for keyboard travel, and the photo's alt text describes the scene in one sentence without repeating product names and prices. Only tag items in stock. Editorial fashion aesthetic, serif display plus clean sans, one accent colour.",
 "prompt_zh": "Shop the Look 区块：大图（桌面竖版 4:5、移动端全宽）上 4–5 个编号热点圆点按百分比坐标定位、任意尺寸都贴住对应单品；圆点平时小而磨砂、悬停/聚焦长大成编号盘、触屏常显编号，脉冲环在 reduced-motion 下完全停止；点按/点击/悬停圆点弹出紧凑商品卡（缩略图、名称、图中颜色、价格、需要时选尺码、加入购物袋），靠右的点向左开、靠底的点向上开永不出图，Esc 或点外部关闭并把焦点还给圆点，指针移上卡片不消失；图旁/图下再把全部商品列成普通编号行（名称、价格、链接）双向同步——悬停行高亮圆点、点圆点只滚列表不滚页面；「全部加入 N 件」按钮带合计价、结果用状态消息播报，需先选尺码的用文字说明不静默失败；无障碍是结构性的：圆点是至少 24px 的真按钮、带商品名标签（「查看商品：亚麻衬衫」）与 aria-expanded、焦点框可见、白环加深边保证在繁杂照片上至少 3:1 对比、键盘顺序自上而下、图片 alt 一句话描述场景不复述商品名价格；只标有库存的单品；时尚编辑风、衬线标题配无衬线正文、单一强调色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T09:12:00+08:00",
 "source": "同类收集，非原作摘录：webdevpuneet Shop the Look 模板（百分比定位、边缘翻转卡、脉冲点与 reduced-motion）与 Altwise 可购物图片无障碍指南（真按钮 24px、3:1 对比、自上而下顺序、普通清单兜底）及 Badger Commerce 可购物图片文档（编号清单双向同步、只滚列表、全加按钮），2026-12-31 搜索核对要点后原创改写；https://webdevpuneet.com/website-section-templates/shop-the-look/ ；https://www.getaltwise.com/guides/shop-the-look-lookbook-shoppable-image-hotspots-social-gallery-accessibility ；https://docs.bdgr.co.uk/features/shoppable-images/"
}
```

#### 信用分模拟器：五因素权重条+What-if 开关+分数区间而非假精确 (`fin-credit-score-simulator`)

```json
{
 "id": "fin-credit-score-simulator",
 "title": "信用分模拟器：五因素权重条+What-if 开关+分数区间而非假精确",
 "category": "金融",
 "styles": [
  "信用分模拟",
  "What-if 推演",
  "因素权重"
 ],
 "scenario": "想知道还清卡债/开新卡/逾期一次大概会把信用分推向哪边、幅度多大时",
 "prompt": "Design an educational credit-score simulator that shows direction and rough magnitude, never fake precision. Left panel: a simplified current profile — estimated score slider (300-850), on-time payment rate and missed payments in the last 24 months, card balances and limits as editable rows so overall utilization is computed (balances divided by limits) rather than typed, average account age, credit types held, and hard inquiries in the last 6 months. Center: a gauge showing the estimated score as a range band (e.g. 656-706, 'Good') with the current band and the simulated band both marked, so the delta reads as a shift, not a promise. Below it, five factor bars with their published weights — payment history 35%, amounts owed/utilization 30%, length of history 15%, credit mix 10%, new credit 10% — each bar scored within its factor and animating when a scenario changes, with threshold hints in plain words ('under 30% utilization is good, under 10% is ideal; paying before the statement date lowers the reported balance'). Right panel: what-if toggles that can combine — pay off all card debt, pay down $X (a dollar-to-points slider), open a new card, close the oldest card, miss one payment, raise a limit — each toggle instantly re-running the model and listing which factors moved and why ('closing the oldest card cuts average age and total limit at once'). A 12/24-month timeline shows late payments and inquiries fading with time. State plainly, in the UI and not in fine print, that real scoring formulas are proprietary, this is a simplified educational model using published factor weights, no bureau data is touched, nothing leaves the browser, and using it cannot affect a real score. Calm fintech aesthetic, tabular numerals, one accent colour, colour never the only signal on the gauge.",
 "prompt_zh": "教育型信用分模拟器，只给方向与大致幅度、绝不假精确：左栏简化当前画像——估计分滑杆（300–850）、近 24 个月准时率与逾期次数、卡余额/额度逐行可编辑使总使用率由「余额÷额度」算出而非手填、平均账龄、持有信用类型、近 6 个月硬查询；中间仪表盘把估计分显示为区间带（如 656–706「良好」），当前带与模拟带同图标记，变化读作平移而非承诺；其下五因素权重条——还款记录 35%、欠款/使用率 30%、历史长度 15%、信用组合 10%、新信用 10%，每条在因素内打分、场景变化时动画，并用大白话给阈值提示（「使用率 30% 以下好、10% 以下理想；账单日前还款降低上报余额」）；右栏可组合的 What-if 开关——还清全部卡债、还 $X（金额换分数滑杆）、开新卡、关最老卡、逾期一次、提额，每个开关即时重跑模型并列出哪些因素动了、为什么（「关最老卡同时砍平均账龄与总额度」）；12/24 个月时间线显示逾期与查询随时间淡化；在界面正文而非小字里明说真实评分公式不公开、这是用已公布权重的简化教育模型、不碰征信数据、数据不离浏览器、用它不会影响真实分数；沉稳金融科技风、等宽数字、单一强调色、仪表盘不只靠颜色传意。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T09:12:00+08:00",
 "source": "同类收集，非原作摘录：itsmyideas 信用分模拟器设想（五因素权重、场景表、免责口径）与 freecreditscoresimulator（画像输入、What-if 开关、区间估计、浏览器内运行）及 shobfree 因素模拟器（分数区间带、12/24 个月、账单日前还款提示），2026-12-31 搜索核对要点后原创改写；https://itsmyideas.com/ideas/personal-credit-score-simulator/ ；https://freecreditscoresimulator.com/ ；https://shobfree.com/credit-score-factor-simulator"
}
```

#### 乐观更新回滚：先上屏后确认+失败不静默弹回+就地重试 (`detail-optimistic-rollback`)

```json
{
 "id": "detail-optimistic-rollback",
 "title": "乐观更新回滚：先上屏后确认+失败不静默弹回+就地重试",
 "category": "细节优化",
 "styles": [
  "乐观更新",
  "失败回滚",
  "就地重试"
 ],
 "scenario": "勾选/点赞/改状态要秒响应，但请求失败时不能让界面悄悄变回去装没事时",
 "prompt": "Design the optimistic-update pattern for a task checklist / issue list so it feels instant without ever lying. On action, apply the change to the screen in the same tick (well under 50ms) but render it as pending, not fact: slightly reduced opacity plus a small 'saving' affordance on that row, and keep the confirmed server state and the optimistic overlay as separate layers so rollback is simply dropping the pending layer, never overwriting real data. Snapshot the previous value before applying, not after. On success, the pending styling fades and nothing else moves. On failure, never silently snap back: animate the row reverting so the causality is visible, mark it with a subtle amber edge, and put the server's reason next to the item itself ('Couldn't close — this issue was reassigned') with a one-click Retry that replays the same action; a toast may accompany it but must not be the only place the reason lives, because toasts disappear. Queue rapid repeat actions on the same item so a slow failure cannot undo a newer success, and guard double-submit while pending even though the UI already looks done. Draw the boundary explicitly in the design: cheap reversible actions (tick, like, rename, reorder) are optimistic; irreversible or high-stakes ones (ship, pay, delete permanently, trade) wait for the server with a pending state, and a pending optimistic item can never be the input to an irreversible step (the Ship button stays disabled while any task is still open on the server, whatever the screen shows). Offline, queue the mutation and show a 'will sync' state instead of an error banner. Include a small demo toggle that forces the next save to fail so the rollback path is reviewable. Restrained product aesthetic, motion under 300ms, reduced-motion respected.",
 "prompt_zh": "为任务清单/工单列表设计乐观更新：操作当帧上屏（远低于 50ms）但渲染成「待确认」而非事实——该行略降透明度加小「保存中」标记，已确认的服务端状态与乐观覆盖层分开存，回滚只是丢掉待确认层、永不覆盖真实数据；快照在应用修改之前拍、不是之后；成功时待确认样式淡去、其余纹丝不动；失败时绝不静默弹回——行以动画回退让因果可见、加 subtle 琥珀色边、把服务端原因写在条目旁边（「无法关闭——该工单已被转派」）并给一键重试重放同一操作，Toast 可陪衬但不能是原因的唯一存放处（Toast 会消失）；同一条目的快速连操作排队执行，慢失败不能撤销新成功；界面看着已完成也要防重复提交；在设计里明画边界——便宜可逆操作（勾选/点赞/改名/排序）走乐观，不可逆或高风险操作（发货/付款/永久删除/交易）等服务端确认并显示待处理态，待确认条目永不能成为不可逆步骤的输入（只要服务端还有未完成任务，Ship 按钮就禁用，不管屏幕显示什么）；离线时把变更排队并显示「待同步」而非报错横幅；附一个强制下次保存失败的演示开关让回滚路径可评审；克制产品风、动效 300ms 内、尊重 reduced-motion。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2026-12-31T09:12:00+08:00",
 "source": "同类收集，非原作摘录：BuiltUX 乐观 UI 回滚工效学（静默弹回是原罪、琥珀边+可操作重试 Toast、离线队列、高风险不乐观）与 Frontend Casebook（待确认层与真实状态分离、原因写在条目旁、排队防慢失败撤销新成功、Ship 按钮口径）及 Praxis 模式（先快照后应用、双击防护），2026-12-31 搜索核对要点后原创改写；https://builtux.com/optimistic-ui-rollback-ergonomics-saas/ ；https://frontendcasebook.com/optimistic-ui-rollback/ ；https://praxis.devstash.me/learn/data-layer/optimistic-ui-implementation-patterns"
}
```

## 2027-01-01 · 公开渠道收集（正则测试器/Diff 查看器/填字游戏/文档抽取校对/温控周排程）

- 状态：2027-01-01 搜索核对各来源要点后按统一格式原创改写，标注「同类收集，非原作摘录」；与正式库及待验证区去重，五主题库内均无同类条目。
- 说明：本批 5 条均为待验证候选，未进 prompts.json 正式库；验证通过后转入并补 verified 与 previews 效果图。

### 本批新增待验证条目（5 条）

#### 正则表达式测试器：实时匹配高亮+捕获组清单+替换预览+回溯超时防护 (`tool-regex-tester`)

```json
{
 "id": "tool-regex-tester",
 "title": "正则表达式测试器：实时匹配高亮+捕获组清单+替换预览+回溯超时防护",
 "category": "效率工具",
 "styles": [
  "正则测试",
  "开发者工具",
  "实时高亮"
 ],
 "scenario": "写或接手一条正则，要立刻确认它匹配了什么、捕获组抓到了什么、替换后变成什么样时",
 "prompt": "Design a regex tester that explains itself while you type. Top: one monospace pattern field between slashes with flag toggles beside it (g, i, m, s, u, y), each flag labelled with what it does in plain words ('m: ^ and $ match at line starts'), not just its letter. Below left, a test-text area where matches highlight live in alternating colours so neighbours are distinguishable, zero-length matches render as a thin caret bar instead of disappearing, and capture groups inside a match get their own dashed outline — nested groups included, so the highlighting must be built from match indices, not string replacement. Below right, a match list: each row shows match number, character offset ('#3 @ 47'), the matched text, and every numbered and named group with its value, an optional group that did not participate shown as '(did not participate)' rather than blank or undefined. A replace field previews the substitution live supporting $1, $<name> and $&, with the changed spans marked in the result. Errors are first-class: an invalid pattern shows the engine's own message next to the field while the last good highlighting stays visible, dimmed, instead of blanking. Run matching in a worker with a hard timeout (about 1.5s) so a catastrophic-backtracking pattern like (a+)+b reports 'timed out — likely catastrophic backtracking' instead of freezing the tab, and warn when u is off and the text contains emoji or CJK, since . then matches half a character and \\w never matches Chinese. Preset chips (email, URL, UUID, ISO date, hex colour) load pattern plus sample text together, with a note that presets check shape, not meaning (2026-02-31 passes the date shape). Everything runs in the browser, nothing is uploaded; copy buttons for pattern and result with confirmation states. Quiet developer-tool aesthetic, tabular numerals, one accent colour.",
 "prompt_zh": "边打边自解释的正则测试器：顶部等宽模式框夹在斜杠之间、旁边是带大白话说明的标志开关（g/i/m/s/u/y，如「m：^ 与 $ 匹配行首行尾」）不只给字母；左下测试文本里匹配实时高亮、相邻匹配交替配色、零长度匹配画成细竖条不消失，捕获组在匹配内有自己的虚线框（含嵌套组，高亮须按索引构建而非字符串替换）；右下匹配清单每行给序号、字符偏移（「#3 @ 47」）、匹配文本与每个编号/命名组的值，未参与的可选组写「（未参与）」而非空白或 undefined；替换框实时预览、支持 $1/$<name>/$& 并标记改动片段；错误是一等公民——模式非法时在框旁显示引擎原话、上一版正确高亮变淡保留不清空；匹配跑在 Worker 里带约 1.5 秒硬超时，(a+)+b 这类灾难性回溯报「超时——疑似灾难性回溯」而不是冻死标签页；未开 u 且文本含 emoji/中文时提醒「. 会匹配半个字符、\\w 永不匹配中文」；预设 chips（邮箱/URL/UUID/ISO 日期/十六进制颜色）同时载入模式与样例文本，并注明预设只查形状不查含义（2026-02-31 能过日期形状）；全在浏览器跑、不上传，模式与结果复制按钮带确认态；安静开发者工具风、等宽数字、单一强调色。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-01T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Xerobit 正则测试器（标志说明、捕获组 $0/$1、替换 $&、灾难性回溯、命名组）与 SimpleToolsDaily（引擎原话报错、偏移量、未参与组、u 标志切半 emoji、零长度推进）及 Letvr（交替配色高亮、零长度细条、Worker 1.5 秒超时、\\w 不匹配中文、预设只查形状），2027-01-01 搜索核对要点后原创改写；https://xerobit.dev/tools/regex-tester/ ；https://www.simpletoolsdaily.com/textdev/regex/ ；https://letvr.com/regex-tester/"
}
```

#### 代码 Diff 查看器：统一/分栏双视图+词级高亮+折叠未变更+忽略空白 (`detail-diff-viewer`)

```json
{
 "id": "detail-diff-viewer",
 "title": "代码 Diff 查看器：统一/分栏双视图+词级高亮+折叠未变更+忽略空白",
 "category": "细节优化",
 "styles": [
  "Diff 查看",
  "代码评审",
  "词级高亮"
 ],
 "scenario": "评审代码或配置变更，要一眼看清改了哪几行、每行里到底改了哪个词时",
 "prompt": "Design a code diff viewer computed from two texts, not pre-baked patch data. Header: file name, +N / −N stats counted from the diff itself, and controls — Unified | Split toggle, word-highlight switch, ignore-whitespace / ignore-case switches. Unified view is the git-style single column with dual line-number gutters (old and new), a +/−/space sign column, low-alpha green/red row tints with matching tinted gutters; split view puts old left and new right, row-aligned by change block, with a dimmed empty cell opposite unpaired additions or deletions so alignment never drifts. Both views render from the same paired op stream, so toggling is a pure re-render. Inside paired replacement lines, highlight only the changed words (a second word-level diff pass), never the whole line; when a change block replaces unequal numbers of lines, fall back to line-level shading rather than inventing misleading pairings. Long unchanged runs collapse into an 'Expand N unchanged lines' bar keeping three context lines around each change; fold bars are real buttons, keyboard-focusable, expandable with Enter, and expand-all / collapse-all act on every region at once; fold state resets when the data changes so old positions cannot point at new content. Ignore-whitespace normalises runs and trims line edges for comparison while still displaying the original text. Additions and deletions are conveyed by sign, background and accessible name together, never colour alone; the viewport is a single Tab stop with arrow-key row navigation. Identical inputs show 'Both sides are identical' with every row kept; huge diffs cap the edit distance and degrade to block replacement with a visible notice instead of blocking the main thread. On narrow containers split view degrades to unified so neither side becomes unreadable. Restrained developer-tool aesthetic, monospace code, tabular numerals.",
 "prompt_zh": "由两段文本实算的代码 Diff 查看器（不是预烘焙补丁数据）：文件头给文件名、由 Diff 本身数出的 +N/−N 统计与控制项——统一/分栏切换、词级高亮开关、忽略空白/忽略大小写开关；统一视图是 git 式单栏、双行号槽（旧/新）、+/−/空格符号列、低透明度绿/红行底配同色行号槽；分栏视图旧左新右、按变更块行对齐，未配对的增删对面留变淡空单元格对齐永不漂移；两视图共用同一配对操作流，切换只是重渲染；配对的替换行内只高亮改动的词（第二遍词级 diff），绝不整行涂色，变更块增删行数不等时退回行级着色、不编造误导配对；长未变更段折叠成「展开 N 行未变更」条、每处变更保留三行上下文，折叠条是真按钮可键盘聚焦、Enter 展开，全部展开/全部折叠一次作用所有区域，数据变化时折叠状态重置、旧位置不指向新内容；忽略空白时比较前归一化空白串并修剪行首尾、显示仍是原文；增删由符号+背景+无障碍名共同传达、绝不只靠颜色，视口是单个 Tab 停靠点、方向键逐行导航；两边相同显示「两边完全相同」并保留所有行；超大 Diff 封顶编辑距离、降级为整块替换并明示，不阻塞主线程；窄容器下分栏自动降级统一视图、两边都不至不可读；克制开发者工具风、等宽代码、等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-01T09:12:00+08:00",
 "source": "同类收集，非原作摘录：webdevpuneet 代码 Diff（LCS 实算、双行号槽、词级高亮、折叠未变更、+6/−4 统计）与 OAS-UI DiffViewer（不等行数不硬配对、折叠条键盘可达、数据变化重置折叠、符号+颜色+无障碍名、窄屏降级统一、编辑距离封顶）及 Fluxo UI（统一/分栏/内联变体、忽略空白/大小写/空行开关），2027-01-01 搜索核对要点后原创改写；https://webdevpuneet.com/ui-snippets/code-diff-viewer/ ；https://www.oas-ui.dev/en/components/diff-viewer ；https://fluxo-ui.utilsware.com/components/diff-viewer/"
}
```

#### 填字游戏：当前词高亮+线索条常驻+检查/揭示分级+铅笔模式 (`game-crossword-puzzle`)

```json
{
 "id": "game-crossword-puzzle",
 "title": "填字游戏：当前词高亮+线索条常驻+检查/揭示分级+铅笔模式",
 "category": "游戏娱乐",
 "styles": [
  "填字游戏",
  "报纸风",
  "键盘导航"
 ],
 "scenario": "做一个能认真玩完的每日填字：格子、线索、键盘手感和求助分级都要对时",
 "prompt": "Design a daily crossword that plays like a newspaper puzzle, not a form. A symmetric grid (11x11 to 15x15) with black squares, small clue numbers in cell corners, and separators for hyphenated or multi-word answers. Three highlight levels at once: the cursor cell strongest, its whole current word tinted, and the crossing clue edged in the clue list — so you always know which word you are in and what crosses it. A clue bar pinned above the grid always shows the active clue with previous/next buttons, so on mobile the clue stays in view while the keyboard is up; beside or below, Across and Down clue lists where clues are buttons, the active one marked, completed ones struck through softly, and pressing a clue jumps the cursor to its first empty cell. Typing a letter advances within the word in the same frame, skipping already-filled cells; Space or tapping the cursor cell again switches Across/Down; Tab moves to the next clue (Shift+Tab back, Escape leaves the grid); arrows move cell to cell and an arrow across the current direction turns it first; Backspace clears then steps back along the typing path. Help is graded and honest: Check letter / word / puzzle marks wrong cells without filling them, Reveal letter / word fills and locks those cells in a distinct style, and the completion state reports whether help was used ('Solved' vs 'Solved with reveals') plus time, with the timer hideable and the grid hidden while paused. Pencil mode renders tentative letters smaller and grey, excluded from checking. Smart clear: clearing a word keeps letters shared with crossing answers already in progress. One hidden text input keeps focus so phone keyboards stay up; a polite live region announces clue, position in answer and cell contents for screen readers. Newsprint aesthetic: warm paper, black ink, one highlighter accent, serif clue type.",
 "prompt_zh": "像报纸填字一样能认真玩完的每日填字：对称网格（11×11 至 15×15）带黑格、格角小线索编号、连字符/多词答案分隔线；三级高亮同时存在——光标格最强、当前整词染色、线索列表里交叉线索描边，永远知道自己在哪个词、被什么交叉；网格上方常驻线索条显示当前线索带上一条/下一条，移动端键盘弹起时线索不消失；旁/下方横向与纵向线索列表，线索是按钮、当前条标记、已完成条柔和划掉，点线索跳到其第一个空格；打字同帧在词内前进并跳过已填格，空格或再点光标格切换横/纵，Tab 跳下一条线索（Shift+Tab 回退、Esc 离开网格），方向键逐格移动且横切当前方向时先转向，退格先清除再沿打字路径回退；求助分级且诚实——检查字母/整词/全图只标记错格不填答案，揭示字母/整词填入并以区别样式锁定，完成态报告是否用过求助（「独立完成」对「借助揭示完成」）与用时，计时器可隐藏、暂停时网格隐藏；铅笔模式暂定字母更小更灰且不参与检查；智能清除——清一个词时保留与进行中交叉答案共享的字母；单个隐藏输入框保持焦点使手机键盘不收起，礼貌 live region 为读屏播报线索、词内位置与格内字母；新闻纸风：暖纸底、黑墨、单一荧光笔强调色、衬线线索字体。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-01T09:12:00+08:00",
 "source": "同类收集，非原作摘录：mycrossword（线索选中高亮、Tab 循环线索、智能清除保留交叉字母、检查/揭示、live region 播报）与 FeelGood Crossword（线索条常驻、三级高亮、空格切换方向、退格回退、单输入框保键盘、完成态区分是否求助）及 Crossword Classic（铅笔模式、检查格/词/全图、跳过已填格、暂停隐藏网格、计时器可隐藏），2027-01-01 搜索核对要点后原创改写；https://npm.io/package/mycrossword ；https://www.feelgood.sh/components/crossword ；https://www.appbrain.com/app/crossword-classic-daily-puzzle/com.seventysevendevelopers.crosswordclassic"
}
```

#### AI 文档抽取校对：字段与原文区域双向高亮+逐段确认+一致性校验 (`ai-document-extraction-review`)

```json
{
 "id": "ai-document-extraction-review",
 "title": "AI 文档抽取校对：字段与原文区域双向高亮+逐段确认+一致性校验",
 "category": "AI产品",
 "styles": [
  "文档 AI",
  "人机协同校对",
  "原文定位"
 ],
 "scenario": "AI 从发票/合同/报表里抽了字段，人要快速核对每个值是不是从对的地方读的时",
 "prompt": "Design a human-in-the-loop review screen for AI document extraction where verification is visual, not re-typing. Left pane: the document page itself, zoomable, with each extracted value's source region outlined on the page (outline style, so dense text stays readable under it). Right pane: extracted fields in stable schema order on every document, grouped into sections, each field showing label, value, and a confidence indicator where available. The link between the panes is two-way: selecting or hovering a field highlights its exact source line or table cell and turns to the right page; hovering a region highlights every field read from it. This catches the error class a score cannot — a plausible value read from the wrong place (header instead of service line, line 1 instead of line 2) — so a value the model cannot ground to a real region is flagged 'not found in document' rather than pointing at a fake box. Review is keyboard-first and override-only: arrow keys move field to field with the highlight following, Enter edits, Esc leaves, an untouched field is accepted as extracted so confirming costs one keystroke, and retyping the same value does not count as a correction. Confirmation is per section, never whole-document-at-once: each section has a confirm button whose state says what it will do (confident values ready / only low-confidence left / section done), and deterministic consistency checks run alongside — line items sum to the total, assets equal liabilities plus equity, dates in range — with warnings pinned to the failing field group, and section-confirm skipping fields in groups that fail a check. Low-confidence and validation-failing fields are queued first, but every field remains reachable; nothing is auto-approved by a threshold alone. Every correction is logged with old value, new value, reviewer and time, and the original extraction stays immutable beside the corrected layer. Calm operations aesthetic, tabular numerals, one accent colour, colour never the only signal for confidence.",
 "prompt_zh": "AI 文档抽取的人机协同校对屏，核对靠看、不靠重打：左栏是文档页本身（可缩放），每个抽取值在页上的来源区域以描边框标出（描边而非填充，框下密排文字仍可读）；右栏抽取字段在每份文档里都按稳定 schema 顺序分组排列，每字段给标签、值与（有则）置信度指示；两栏双向联动——选中/悬停字段高亮其确切来源行或表格单元格并翻到对应页，悬停区域高亮所有从该处读出的字段；这能抓分数抓不到的那类错——数值看着对、却读错了地方（读了页眉而非服务行、读了第 1 行而非第 2 行），模型无法定位到真实区域的值标记「文档中未找到」、不指假框；校对键盘优先且只改不确认——方向键逐字段移动高亮跟随、Enter 编辑、Esc 退出，未动字段即视为接受、确认只花一次击键，重打相同值不算修正；确认按段进行、绝不整份一键确认，每段确认按钮状态说明它将做什么（有高置信值可确认/只剩低置信/该段已完成），确定性一致性校验并行运行——明细加总等于总额、资产等于负债加权益、日期在范围内，警告钉在不通过的字段组上，段确认跳过校验失败组内的字段；低置信与校验失败字段排队在前，但每个字段都可达、没有任何字段仅凭阈值自动通过；每次修正记录旧值、新值、校对人与时间，原始抽取层保持不可变、与修正层并存；沉稳运营风、等宽数字、单一强调色、置信度不只靠颜色传意。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-01T09:12:00+08:00",
 "source": "同类收集，非原作摘录：side-by-side-document-review（双向高亮+连接线、原文引用定位、无法定位不给假框、逐段确认按钮三态、一致性校验跳过失败组）与 LandingAI 人机协同校对指南（来源与值并排、键盘优先、只改不确认、稳定字段顺序、描边高亮）及 SchemaCare OCR 人工校对（逐字段置信度、来源链接、阈值排队、修正日志、读错位置这类错），2027-01-01 搜索核对要点后原创改写；https://github.com/ondrej-novak/side-by-side-document-review ；https://landing.ai/guides/building-human-in-the-loop-review-workflows-for-document-ai ；https://schemacare.com/blog/ocr-with-human-review"
}
```

#### 智能温控周排程：在家/离家双时间线+15 分钟时间块+手动覆盖恢复 (`smart-home-thermostat-schedule`)

```json
{
 "id": "smart-home-thermostat-schedule",
 "title": "智能温控周排程：在家/离家双时间线+15 分钟时间块+手动覆盖恢复",
 "category": "智能家居",
 "styles": [
  "温控排程",
  "周时间线",
  "在家离家"
 ],
 "scenario": "给每个房间的温控器排一周温度，又要能临时手动改、改完自动回到排程时",
 "prompt": "Design a weekly thermostat schedule editor built around two timelines per room: Home and Away. Top: room picker showing each thermostat's room, current temperature and today's schedule at a glance, plus a presence control (Auto / Home / Away) — Auto follows household presence and says so ('Away because nobody is home'), manual override is explicit and reversible. The week renders as seven day rows (Monday to Sunday), each a 24-hour coloured timeline that expands into its time blocks; blocks sit on a 15-minute grid, each block set to a target temperature in half-degree steps or Off — and where a device cannot truly turn off, Off is labelled as frost protection with its floor temperature, not pretending. Editing a block (tap to change start, end, temperature; drag edges to resize) shortens or replaces overlapping neighbours the way calendar apps do, and the day can never contain a gap or an overlap — the timeline is always fully covered, which the UI states. An 'Every day' mode edits one 24-hour card applied to all seven days; 'By day' gives each day its own, and switching modes explains what will happen before it happens. Copy one day and paste it onto others, or copy a whole room's schedule to other rooms, with the target days/rooms named in the confirmation. Manual changes are a first-class state, not an error: when someone turns the thermostat by hand, the room card shows what it was set to, when, how long the hold lasts (until next block / set duration / until restored, chosen per room) and a one-tap 'Restore schedule'; quick holds like 'Comfort 2h' and 'Eco 2h' cover the unexpected stay-home or shopping trip and return to the plan by themselves. The plan card always answers 'what happens next' in words ('Following the plan — next: Eco 18° at 22:00'). Celsius/Fahrenheit toggle converts every value including block labels; temperature is never conveyed by colour alone — every block carries its number. Calm home aesthetic, tabular numerals, one warm accent for heating and one cool for eco, AA contrast.",
 "prompt_zh": "围绕每房间两条时间线（在家/离家）的温控周排程编辑器：顶部房间选择器一览每个温控器的房间、当前温度与今日排程，另有在场控制（自动/在家/离家）——自动跟随家庭在场状态并说明原因（「因无人在家而离家」），手动覆盖明确且可撤销；一周渲染为周一至周日七行、每行是可展开为时间块的 24 小时彩色时间线，时间块落在 15 分钟网格上、每块设目标温度（半度步进）或关闭，设备无法真关时「关闭」标注为防冻保护并给下限温度、不装样子；编辑时间块（点按改起止与温度、拖边缘改时长）像日历应用一样缩短或替换重叠邻块，一天之内永无空缺也永无重叠——时间线始终全覆盖且界面明说；「每天相同」模式编辑一张 24 小时卡应用到七天，「按天」模式各天独立，切换模式前先说明将发生什么；可复制一天粘贴到其他天、或把整间房排程复制到其他房间，确认框里点名目标天/房间；手动改温是一等状态而非错误——有人手调温控器时房间卡显示调到了多少、何时调的、保持多久（到下一时间块/固定时长/直到恢复，按房间选）与一键「恢复排程」，「舒适 2 小时」「节能 2 小时」快捷保持应付临时在家或出门购物、到期自动回排程；排程卡永远用文字回答「接下来发生什么」（「跟随排程——下一步：22:00 节能 18°」）；摄氏/华氏切换转换所有数值含时间块标签，温度绝不只靠颜色传达、每块带数字；沉稳家居风、等宽数字、制热暖色与节能冷色各一强调、AA 对比。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-01T09:12:00+08:00",
 "source": "同类收集，非原作摘录：Smart Heating Schedule（在家/离家双周排程、七天彩色时间线、15 分钟时间块、重叠缩短/替换、复制天/复制房间、在场自动切换、手动覆盖恢复与保持时长）与 AktIOme 气候页（舒适/节能/关闭、周计划卡「下一步」文字、舒适 2h/节能 2h、半度步进、保存前不生效），2027-01-01 搜索核对要点后原创改写；https://github.com/talhaucar/smart-heating-schedule ；https://community.home-assistant.io/t/smart-heating-schedule-weekly-home-away-heating-schedules-for-any-climate-entity/1034569 ；https://www.aktiome.com/docs/en/app_climate.html"
}
```

#### 塔防游戏 HUD：波次预告+建造卡四态+塔检视面板+射程环 (`game-tower-defense-hud`)

```json
{
 "id": "game-tower-defense-hud",
 "title": "塔防游戏 HUD：波次预告+建造卡四态+塔检视面板+射程环",
 "category": "游戏娱乐",
 "styles": [
  "塔防",
  "游戏 HUD",
  "波次预告"
 ],
 "scenario": "做塔防游戏局内界面，玩家要一眼看清资源、下一波敌人和每座塔的升级取舍时",
 "prompt": "Design an in-match tower-defense HUD. Top bar: lives, gold, wave x/y with enemies remaining, score and a wave timer, each with gain/loss/urgent flash states; boss waves get a segmented boss health bar. Bottom build tray: tower cards (arrow, cannon, frost, fire, lightning, support) each with cost, hotkey and four states — normal, hover, armed for placement, disabled when unaffordable (cost shown in red with the shortfall). Placing a tower shows its range ring on the map, green on valid tiles and red on blocked ones, with a ghost footprint; support towers show their aura radius separately. Selecting a placed tower opens an inspector panel: portrait, tier stars, damage/range/fire-rate pips, targeting toggle (first / last / strongest / closest), upgrade A/B buttons previewing exactly what the next tier adds, and sell with its refund value. A wave-preview strip shows the next wave's enemy-type chips with counts (fast, armored, flying, healer, boss) so the player can prepare counters, plus a 'call next wave early' button showing the bonus gold for starting now. Controls: pause, game speed x1/x2/x3, next wave, abilities with radial cooldown sweep and ready glow. Notifications are animated banners: wave incoming, low lives, not enough gold, perfect wave. All numbers are live text over text-free art, tabular numerals, readable at a glance mid-battle.",
 "prompt_zh": "塔防局内 HUD：顶栏生命/金币/波次 x/y 与剩余敌人/分数/波次计时，带增减与紧急闪烁态，Boss 波有分段血条；底部建造栏塔卡（箭/炮/冰/火/电/支援）带造价、热键与四态——正常/悬停/已选中待放置/买不起置灰（造价标红并写差多少）；放置时地图显示射程环，合法格绿、非法格红带幽灵占位，支援塔另显光环半径；选中已建塔开检视面板：头像、阶级星、伤害/射程/射速刻度、索敌切换（最前/最后/最强/最近）、升级 A/B 预览下一阶到底加什么、出售带返还额；波次预告条给下一波敌人类型 chips 带数量（快速/重甲/飞行/治疗/Boss）方便备克制，另有「提前开波」按钮写清奖励金币；控制含暂停、倍速 x1/x2/x3、下一波、技能径向冷却扫过+就绪发光；通知是动画横幅（波次来袭/生命告急/金币不足/完美波次）；所有数字是活文字叠在无字美术上、等宽数字、战斗中一眼可读。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-02T08:10:00+08:00",
 "source": "同类收集，非原作摘录：Runeforged Tower Defense HUD（建造卡四态、波次预告图标、射程环、索敌四档、Boss 警告）与 Faction Wars（顶栏+底部建造栏+右侧塔面板、提前开波倒计时）及 WW2 Tower Defense UI Kit（塔面板下一阶预览、出售），2027-01-02 搜索核对要点后原创改写；https://deltacorestudio.itch.io/runeforged-tower-defense-hud ；https://zotgame.com/games/faction-wars ；https://yupigame.itch.io/ww2-tower-defense-ui-kit"
}
```

#### 车机辅助驾驶环境视图：车道与周围车辆感知+变道计划预告+状态分级 (`car-adas-environment-view`)

```json
{
 "id": "car-adas-environment-view",
 "title": "车机辅助驾驶环境视图：车道与周围车辆感知+变道计划预告+状态分级",
 "category": "车机出行",
 "styles": [
  "辅助驾驶",
  "环境感知",
  "车机 HMI"
 ],
 "scenario": "做智能驾驶中控/仪表视图，要让驾驶员一眼看懂车看到了什么、打算做什么时",
 "prompt": "Design an ADAS environment visualization for a car cockpit. Center: the ego car seen from behind-above on a multi-lane road rendered in calm 3D — detected lane markings, the current lane highlighted, and surrounding vehicles, trucks, motorcycles and bicycles as simple models at their real relative positions, drawn only as far ahead and to the sides as perception is confident, fading out where sensor range ends rather than inventing empty road. A navigation 'carpet' — a highlighted path flowing along the correct lane — removes ambiguity at complex junctions. Automation transparency is the core: the display always states what the system perceives, what it is doing and what it expects next, with an explicit state machine (OFF / STANDBY / ACTIVE / TRANSITIONING / FAILED) mapped to icon, text and colour together. When the system plans a lane change, show the plan before moving: the target lane tinted, a curved path bending into it and a box marking where the car will end up, including a vehicle approaching from behind in the target lane even if hidden by a pillar; during the change the path follows the car across the line. Adaptive cruise shows whether a lead vehicle is locked and the set gap; traffic-sign recognition shows the current limit. Warnings are tiered — informational blue, cautionary amber, warning red with chime — and a takeover request gives a minimum 5-10 seconds with a countdown bar. Map-based detail (lane geometry from map data) fades smoothly to sensor-only view when map confidence drops, and the UI says which mode it is in. Glanceable in under two seconds: draw less, no decoration, large type.",
 "prompt_zh": "车机辅助驾驶环境视图：中央自车后上方视角的平静 3D 多车道道路——识别到的车道线、当前车道高亮、周围轿车/货车/摩托/自行车按真实相对位置以简模呈现，只画感知有把握的范围、传感器边缘淡出而不编造空路；导航「地毯」高亮路径沿正确车道流动，复杂路口不含糊；核心是自动化透明——界面永远说明系统看到了什么、正在做什么、接下来期望什么，状态机明确（关闭/待命/激活/过渡/故障）以图标+文字+颜色共同映射；系统计划变道时先展示计划再动：目标车道染色、弯曲路径弯入、框标记落点，目标车道后方来车即使被 A 柱挡住也画出来，变道中路径跟随车辆跨线；自适应巡航显示是否锁定前车与设定跟车距离，交通标志识别显示当前限速；警告分级——信息蓝、提醒琥珀、警告红加提示音，接管请求至少提前 5–10 秒带倒计时条；地图级细节（地图车道几何）在地图置信度下降时平滑淡出为纯传感器视图，并明说当前模式；两秒内一瞥可读：少画、无装饰、大字号。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-02T08:10:00+08:00",
 "source": "同类收集，非原作摘录：CARIAD/Audi IFA 环境视图（地图级 HIGH 与传感器 LOW 双模式、导航地毯、约 200 米感知）与 ADAS 界面设计（自动化透明、状态机、警告三级、接管提前量）及极越驾驶视图（先展示变道计划、目标车道落点框、被柱遮挡的后车），2027-01-02 搜索核对要点后原创改写；https://cariad.technology/de/en/news/stories/see-what-the-car-sees.html ；https://cstopics.com/encyclopedia/hci/mobile-and-responsive-design/cross-platform-and-automotive/adas-interface-design ；https://peixinyao.com/work/driving-states/"
}
```

#### 弃购挽回邮件：确切商品图+单一 CTA+三封序列分工 (`email-abandoned-cart-recovery`)

```json
{
 "id": "email-abandoned-cart-recovery",
 "title": "弃购挽回邮件：确切商品图+单一 CTA+三封序列分工",
 "category": "邮件模板",
 "styles": [
  "弃购挽回",
  "电商邮件",
  "单栏布局"
 ],
 "scenario": "给电商店铺做购物车挽回邮件，要把人带回结账而不是训练他们等折扣时",
 "prompt": "Design an abandoned-cart recovery email as a three-email sequence with distinct jobs. Email 1 (30-60 minutes after abandonment) is a pure reminder, no discount — discounting first trains shoppers to abandon for offers. Single column, mobile-first: small logo only (no nav bar pushing the product down), one-line headline, then the exact abandoned product as the hero — large image (400-600px) in the correct colour and variant, product name, variant details, quantity and visible price. One primary CTA directly below the product, the highest-contrast element in the layout, full-width on mobile with at least 44px height, linking back to the cart with items preserved; body copy under 150 words, one trust line (free returns / shipping speed) below the CTA. Email 2 (24 hours) addresses objections: one or two short reviews with star rating under the product title, return policy, still one CTA. Email 3 (72 hours) closes with a time-limited offer: discount code in a dashed-border coupon box directly above the CTA, original price struck through beside the discounted price, expiry stated plainly. Multiple items use anchor-and-list: the highest-value item as the large hero, the rest as a compact thumbnail list. Urgency must be genuine — real stock counts only ('only 3 left' when true), never manufactured scarcity. Subject lines name the product. Dark-mode safe, minimum 14px body text, unsubscribe and physical address in the footer.",
 "prompt_zh": "弃购挽回邮件做成三封分工明确的序列：第 1 封（弃购后 30–60 分钟）纯提醒、不给折扣——先给折扣会训练顾客为优惠而弃购；单栏移动优先：只有小 logo（无导航栏把商品往下推）、一行标题，然后确切的弃购商品当主角——大图（400–600px）正确颜色与规格、商品名、规格细节、数量与可见价格；商品正下方一个主 CTA，是版面里对比最强的元素、移动端全宽至少 44px 高，链回保留商品的购物车；正文 150 词以内，CTA 下方一行信任信息（免费退货/发货速度）；第 2 封（24 小时）处理顾虑：商品名下星级评分、一两条短评价、退货政策，仍只有一个 CTA；第 3 封（72 小时）以限时优惠收尾：折扣码放在 CTA 正上方的虚线边框优惠券框里，原价划线与折后价并排，到期时间明说；多件商品用锚点+列表：最高价值一件大图主角、其余紧凑缩略图列表；紧迫感必须真实——只用真实库存数（真剩 3 件才写），绝不制造稀缺；主题行点名商品；深色模式安全、正文至少 14px、页脚退订与实体地址。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-02T08:10:00+08:00",
 "source": "同类收集，非原作摘录：弃购邮件模板指南（三封序列 30 分钟/24 小时/72 小时、首封不给折扣、五要素）与 Geysera 弃购邮件设计（单栏、商品图为核心、CTA 44px、正文 150 词）及 NeuroAds 版式（锚点+列表、虚线优惠券框、真实紧迫），2027-01-02 搜索核对要点后原创改写；https://dev.to/marcus_the_architect/abandoned-cart-email-templates-that-actually-convert-2026-59hh ；https://www.geysera.com/blog/abandoned-cart-email/abandoned-cart-email-design-templates-layout-and-cta-best-practices-for-2026 ；https://neuroads.ai/articles/cart-abandonment-email-visual-layouts"
}
```

#### K 歌舞台：逐字歌词高亮+音高引导线+逐行评级+点歌队列 (`content-karaoke-stage`)

```json
{
 "id": "content-karaoke-stage",
 "title": "K 歌舞台：逐字歌词高亮+音高引导线+逐行评级+点歌队列",
 "category": "内容社交",
 "styles": [
  "K 歌",
  "逐字歌词",
  "音高评分"
 ],
 "scenario": "做家庭/聚会 K 歌界面，唱的人要跟得上词、看得见音准，排队的人要知道轮到谁时",
 "prompt": "Design a karaoke stage screen for a living-room party. Center stage: word-by-word lyrics in large type (classic 2-line or immersive 4-line layout), the current word filling with colour exactly as it is sung, the next line dimmed below; after instrumental gaps, count-in dots appear before the entry so nobody misses the first word. A live pitch guide runs beside the lyrics: the melody drawn as note bars on a pitch lane with the singer's detected pitch as a moving trail, so flat or sharp is visible at a glance; each finished line gets an instant rating — PERFECT / GREAT / GOOD / MISS — and a running score. The queue is always visible: reserved songs with who requested them and position (R:1, R:2), next song announced, priority push-to-top for urgent requests, and a QR code so guests can queue from their phones without an account. Controls that never block the lyrics: key shift -6 to +6 semitones, tempo 50-150%, guide vocal toggle, microphone reverb/echo, skip and restart. Duet and relay modes colour-code each singer's lines and score them separately with a team total. After the song, a score card breaks down pitch, stability, rhythm and long notes with a reason per line, then flows straight into the next reserved track. Wrong lyrics can be swapped from the queue or stage; readings (pinyin/furigana) toggle per singer. Neon-but-readable aesthetic, lyrics legible from across the room, tabular score numerals.",
 "prompt_zh": "客厅聚会 K 歌舞台：中央大字逐字歌词（经典双行或沉浸四行），当前字随演唱精确填色、下一行在下方变淡，间奏后进唱前出现倒数点、没人错过第一个字；歌词旁实时音高引导——旋律画成音高泳道上的音符条、演唱者检测音高是移动轨迹，偏低偏高一眼可见，每行唱完即时评级 PERFECT/GREAT/GOOD/MISS 并累计分数；点歌队列常驻可见：已点歌曲带点歌人与顺位（R:1、R:2）、下一首预告、紧急请求置顶、二维码让客人手机点歌免账号；控制项永不遮歌词：升降调 ±6 半音、速度 50–150%、原唱引导开关、麦克风混响/回声、切歌与重唱；对唱与接力模式按歌手给歌词行配色、分别评分加团队总分；唱完评分卡拆解音准/稳定/节奏/长音并逐行给原因，然后直接进入下一首已点歌曲；歌词错了可从队列或舞台更换，拼音/注音按歌手开关；霓虹但可读、歌词隔屋可辨、分数等宽数字。",
 "tools": [
  "v0",
  "Lovable",
  "Cursor"
 ],
 "added_at": "2027-01-02T08:10:00+08:00",
 "source": "同类收集，非原作摘录：KeyUp 自托管 K 歌（逐字歌词、音高引导、逐行评级、接力/对唱、扫码点歌）与 KaraOkeGO（双行/四行歌词、升降调 ±6、预订队列 R:1/R:2、置顶）及 SingZ（逐字高亮、进唱倒数点、音符条钢琴卷帘），2027-01-02 搜索核对要点后原创改写；https://github.com/owenliu0924/KeyUp ；https://apps.apple.com/sg/app/karaokego/id6822927089 ；https://github.com/lexasoft123/SingZ"
}
```
