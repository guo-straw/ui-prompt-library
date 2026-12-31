# SaaS后台

## Linear 风 SaaS 数据后台 (`saas-dashboard-linear`)

- 风格：极简 / 深色 / 专业
- 场景：项目管理/协作类 SaaS 首页仪表盘
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a clean SaaS analytics dashboard in the style of Linear: dark sidebar navigation, light content area, compact data tables, KPI cards with sparklines, a line chart and a bar chart, status badges, subtle borders instead of heavy shadows, 8px spacing system, Inter font, primary color indigo #5E6AD2, rounded-lg corners, professional and information-dense but uncluttered.
```

**中文说明**：Linear 风极简 SaaS 仪表盘：深色侧边栏、紧凑表格、KPI 卡片+迷你趋势图、状态徽章、细边框少阴影、靛蓝主色、信息密集但不乱。

## 浅色企业管理系统 (`saas-admin-light`)

- 风格：浅色 / 企业级 / 表格密集
- 场景：订单/用户/权限等后台管理 CRUD
- 适用工具：v0、Cursor、Qoder

**EN prompt（复制用）**

```
Build an enterprise admin panel UI: top header with search and user avatar, left collapsible menu, breadcrumb, filter bar with date range and dropdowns, a paginated data table with row selection, status pills and action buttons, a slide-over detail drawer and a modal form. White and light gray palette, blue primary #1677FF, clear hierarchy, designed for daily heavy use, no decorative gradients.
```

**中文说明**：企业级浅色后台：顶栏+可折叠菜单、筛选条、分页表格、状态标签、详情抽屉和弹窗表单，蓝色主色，耐看实用不要花哨渐变。

## 看板协作工具 (`saas-kanban`)

- 风格：卡片 / 协作 / 彩色标签
- 场景：任务看板/项目进度管理
- 适用工具：v0、Lovable

**EN prompt（复制用）**

```
Create a Kanban project board UI like Trello/Linear: horizontal columns (Backlog, In Progress, Review, Done) with drag-ready cards, each card shows title, colored labels, assignee avatars, due date and comment count; top bar with board switcher, filter and members; soft gray background #F4F5F7, white cards with subtle shadow, friendly but professional.
```

**中文说明**：看板协作 UI：横向列+可拖拽卡片，卡片带彩色标签、成员头像、截止日期，浅灰底白卡片。

## 设置页主从布局 (`saas-settings-master-detail`)

![生成验证效果图](../previews/saas-settings-master-detail.png)

生成验证：✅ 2026-11-17 通过 — 生成图为设置页：左侧六项导航 Notifications 高亮，右侧分组卡片行式设置（左标题说明、右开关/下拉），底部 Unsaved changes 吸底条与红色 Danger zone 卡片均出现，通过

- 风格：主从布局 / 表单 / 设置
- 场景：产品设置/账户/团队管理页
- 适用工具：v0、Cursor、Lovable

**EN prompt（复制用）**

```
Design a settings page in a master-detail layout: left vertical nav (Profile, Account, Notifications, Billing, Security, Team) with the active item highlighted; right panel shows the active section as grouped cards, each setting as one row — title and helper text on the left, the control (toggle, select or button) on the right, comfortable 56px row height. Save per section and show a sticky 'Unsaved changes' bar at the bottom only when edits are pending. Put destructive actions in a separate red-bordered 'Danger zone' card at the very bottom. Calm neutral palette, one accent, no endless ungrouped scroll.
```

**中文说明**：设置页主从布局：左侧分组导航、右侧按卡分组的设置行（标题+说明+右侧控件）、有改动才吸底保存条、危险操作单独红框放最底。

## SpicyTater：后台菜单交互 8 类选型 (`spt-admin-menu`)

![生成验证效果图](../previews/spt-admin-menu.png)

生成验证：✅ 2026-11-19 通过 — 生成图为 Orbit 后台：滑动高亮块选中 Dashboard、Projects 就地展开子菜单、顶部页签带高亮、⌘K 命令面板搜索条、Inbox 12 徽标+状态点、底部悬浮停靠栏齐全，通过

- 风格：后台菜单、交互选型、章节摘录
- 场景：做后台/侧栏导航菜单，不知道用哪种展开方式时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Choose admin menu patterns by structure: sliding highlight block for sidebar nav and top tabs; expand-in-place submenus for hierarchical project/file trees; top drop-down panel when there are few sections but multiple entries (mouse and keyboard); floating bottom dock for frequent entries (magnify on hover, neighbours make room); command palette when entries are many (search + keyboard selection); status dots and count badges for new messages and pending items, animating the number when it changes. Pick the combination by section count, hierarchy depth and usage frequency; entries must stay obvious and reachable.
```

**中文说明**：SpicyTater 第22集（2062赞）：滑动高亮块/就地展开/顶部下落面板/底部悬浮停靠栏/命令面板/状态点徽标等 8 类后台菜单，按栏目数量、层级、频率选组合。

## 费纸张：设置页三步排版（原作版） (`saas-settings-three-steps`)

![生成验证效果图](../previews/saas-settings-three-steps.png)

生成验证：✅ 2026-11-22 通过 — 生成图为 Acme 设置页：一项一行（左名右控件）、无最外层卡片框、Profile/Notifications/Billing 分组加标题且组间留白大于组内、行间细线分隔，三步全部呈现，通过（Timezone 一处拼写为 Tizezone，小瑕疵）

- 风格：设置页、排版、原作摘录
- 场景：AI 做的设置页杂乱、框套框时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Lay out this settings page in three steps: 1) one setting per row — name on the left, control on the right; 2) remove the outermost frame — the page itself needs no extra card wrapper; 3) group settings under group titles with generous spacing between groups, tight spacing within groups and only hairline dividers between rows. Note: for registration/checkout forms instead put labels above full-width inputs, in fill order, leaving room for error messages and longer content.
```

**中文说明**：费纸张第5集原作三步：一项一行（左名右控件）、去掉最外层框、分组加标题（组间多留白、组内少留白、行间细线）；并对比表单场景：名称在上、全宽输入。与设置页主从布局同属设置页风格组。

## 登录页：社交登录优先+单主按钮 (`auth-login-page`)

![生成验证效果图](../previews/auth-login-page.png)

生成验证：✅ 2026-11-26 通过 — 生成图为 SaaS 登录页：Google/Apple/GitHub 三按钮在前、Passkey/Magic Link、or with email 分隔线、邮箱+单个密码框带显示切换、密码旁 Forgot password?、具体报错文案'That password is not right. Reset it'、蓝色 Log in 主按钮带加载态'Logging in...'、按钮下隐私说明与 New here? Create an account 链接、左上 Back to site，中性底+单强调色、无紫色渐变，通过

- 风格：登录 / 表单 / 极简
- 场景：做登录页、默认模板总把注册和登录混在一起时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a login page for a SaaS product: sign-in providers first — Google, Apple and GitHub buttons plus a passkey/magic-link option above an 'or with email' divider, so most returning users never type a password. The form: email and one password field with a show-password toggle; no confirm-password field. One primary action: a single solid Log in button; demote sign up to a quiet 'New here? Create an account' link. A 'Forgot password?' link right beside the password field. Specific error copy ('That password is not right. Reset it') and a loading state on the button. Style: neutral base, one accent color on the primary button only, named headline/body typefaces, no purple gradient. A short privacy note under the button and a clear path back to the marketing site.
```

**中文说明**：登录页：社交/密钥登录放最前、邮箱+单个密码框带显示切换、一个 Log in 主按钮、注册降级为链接、密码旁放找回链接、写清具体报错与加载态，中性底+单强调色。
## 通知中心+Toast 双面系统 (`saas-notification-center`)

![生成验证效果图](../previews/saas-notification-center.png)

生成验证：✅ 2026-11-28 通过 — 生成图为 SaaS 通知双面系统：右上堆叠 Toast 三种类型（成功/错误/警告，各带强调色与图标、2px 倒计时进度条、悬停暂停提示、错误不自动消失、Paused 徽标）+ 持久通知中心（4 未读角标、Mark all read、头像+相对时间+已读/未读圆点、Scroll for 23 more），两面共用 notifications_stream 数据源，通过（小瑕疵：Toast 与通知中心面板重叠处“4 unread”角标被部分遮挡、底部三张 KPI 卡为空白；不影响验证特征）

- 风格：通知 / Toast / 消息中心
- 场景：SaaS 产品需要既即时提醒又可回查的通知系统时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Build a notification system as two surfaces sharing one data source: (1) ephemeral toasts — stacked vertically top-right with 10px gaps, four types (success, error, warning, info) each with its own accent color, icon, title and message; a 2px auto-dismiss progress bar at the bottom of each toast shrinking from 100% to 0% over its duration, hover pauses the countdown, errors never auto-dismiss, each toast has a close button and a simple show API. (2) a persistent notification center — a panel listing every event with read/unread state, actor avatar, relative time, unread count badge, mark-read and mark-all-read actions, and infinite scroll. Keep the visual language consistent across both surfaces and announce new toasts to screen readers without stealing focus.
```

**中文说明**：通知双面系统：右上堆叠 Toast（四种类型各有强调色、2px 倒计时进度条、悬停暂停、错误不自动消失）+ 持久通知中心（已读/未读态、未读角标、一键已读、无限滚动），两面共用同一数据源。
## 搜索结果页：筛选侧栏+已选 chips (`search-results-filters`)

![生成验证效果图](../previews/search-results-filters.png)

生成验证：✅ 2026-11-28 通过 — 生成图为搜索结果页：顶部搜索框+查询词与 1,248 results 计数、左侧筛选侧栏（Category/Date/Type/Status 可折叠分组带数量）、已选条件 chips 可逐个移除+Clear all、结果列表关键词加粗、Sort by Relevance 排序与分页，通过（小瑕疵：摘要中匹配词两侧出现字面 ** 标记；不影响验证特征）

- 风格：搜索 / 筛选 / 列表
- 场景：做内容/商品/文档搜索结果页，需要侧栏筛选时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a search results page with a filter sidebar: a search bar at the top with the query and result count ('128 results for "…"'); a left filter sidebar with collapsible checkbox groups (category, date, type, status), each group showing counts; active filters shown as removable chips above the results with a 'Clear all' action; results as a clean list (title, snippet with the matching text in bold, source and date) or an image grid toggle; a sort control (relevance/newest) and pagination or infinite scroll. On mobile the sidebar collapses into a filter button opening a bottom sheet. Full keyboard navigation, visible focus, and never let filters push results below the fold on desktop.
```

**中文说明**：搜索结果页：顶部搜索框+结果数、左侧可折叠复选框筛选分组（带数量）、已选条件以 chips 显示可逐个移除+清空全部、结果列表关键词加粗或图片网格切换、排序与分页，移动端筛选项收进底部浮层。

## 三栏收件箱：文件夹+会话列表+阅读窗 (`saas-inbox-three-pane`)

![生成验证效果图](../previews/saas-inbox-three-pane.png)

生成验证：✅ 2026-12-03 通过 — 生成图为三栏收件箱：左栏文件夹（Inbox 12/Starred 3/Assigned to me 2/Archived）+筛选与 Compose 按钮、中栏会话列表（头像/发件人/主题/摘要/时间/未读点，选中会话高亮、未读加粗）、右栏阅读窗气泡+底部回复框齐全，通过（小瑕疵：附件行 Download 文字右缘略被裁切；不影响验证特征）

- 风格：收件箱、三栏布局、消息
- 场景：做客服/团队收件箱或消息中心，希望文件夹、会话列表、阅读窗三栏并行时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a three-pane inbox / messaging screen for a support or team workspace: a narrow left rail of folders and filters with unread counts (Inbox, Starred, Assigned to me, Archived), a middle conversation list where each row shows avatar, sender, subject, a one-line preview snippet, timestamp and an unread dot, and a right reading pane showing the selected thread as message bubbles with a reply composer at the bottom. The selected conversation is highlighted in the list; unread rows are bold. Include a search box above the list and a compose button. Clean, dense but scannable layout with subtle dividers, one accent color for the active selection.
```

**中文说明**：三栏收件箱：左窄栏文件夹/筛选带未读数，中栏会话列表（头像/发件人/主题/摘要/时间/未读点），右栏阅读窗+底部回复框；选中会话高亮、未读加粗。

## 数据表格：可排序筛选+多选批量操作 (`saas-data-table`)

![生成验证效果图](../previews/saas-data-table.png)

生成验证：✅ 2026-12-03 通过 — 生成图为后台数据表格：5 列（Name/Email/Role/Status/Last Active）+5 行、表头带排序指示、多选 3 行后出现批量操作栏（Delete/Export/Archive）、上方搜索+列筛选、下方 Showing 1–10 of 234 分页齐全，通过（小瑕疵：Last Active 列头重复出现一次、Marcus Delgado 邮箱拼为 delhoo、14:18 后多写 PM；不影响验证特征）

- 风格：数据表格、排序筛选、批量操作
- 场景：后台需要一张能排序、筛选、多选批量处理的数据表时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a web data table for an admin workspace: a table header with 5 column titles and 5 rows of realistic data. Columns are sortable by clicking the header; rows show a hover state; a checkbox column enables multi-select with a bulk-action bar appearing when rows are selected. Above the table, a search bar and column filters; below, pagination reading 'Showing 1-10 of 234' with page controls. Professional, data-dense design with tabular numerals, sticky header, generous row height for readability, and one accent color for sort indicators and selected states.
```

**中文说明**：后台数据表格：5 列可点击表头排序、行悬停、复选框多选后出现批量操作栏，上方搜索+列筛选，下方“显示 1-10 / 共 234 条”分页；等宽数字、吸顶表头、信息密集但可读。

## 在线会议工具：主讲/网格视频+聊天/实时摘要/时间轴 (`saas-video-meeting`)

![生成验证效果图](../previews/saas-video-meeting.png)

生成验证：✅ 2026-12-06 通过 — 生成图为在线会议工具主页面：中央 2×2 视频网格（Sarah 主讲蓝框高亮、Michael Speaking、Priya、David 摄像头关闭灰色 DJ 占位）、Grid View / Speaker View 切换钮、底部悬浮控制条（静音/摄像头/共享屏幕+红色 Leave 按钮单独分隔）、右侧 Participants 4 / Chat 3 双标签栏、聊天消息含表情与 Figma 链接、Live Summary 实时要点面板（3 条要点+展开全文）、底部全宽时间轴带关键时刻标记与悬停提示（42:12 — Now live: Discussing launch timeline & Figma link shared）与右侧 Now 按钮、右上角新消息 toast，通过（小瑕疵：Participants 标签页未展开，逐人菜单与未入会受邀人列表不可见；时间轴提示气泡与标记点略有重叠）

- 风格：极简、浅色、圆角
- 场景：在线会议工具主会议页（视频区+右侧聊天/摘要+底部时间轴）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a modern online meeting tool main page (1440x900, responsive to mobile) in a minimalist light style: white and soft greys with one blue or green accent, soft shadows and rounded corners. Central area: the video feed, scalable between single-speaker view and a multi-participant tile grid; a floating control bar at the bottom of the video with mute/unmute, camera on/off, screen share and leave — the red leave button visually separated from the rest. Right side: a collapsible sidebar split into two tabs, Participants (avatar, name, mic state, per-person menu for mute/remove/roles, invited-but-not-joined listed separately) and Chat (message history with smooth scrolling, text, emoji and links). Directly below the chat, a live summary panel that updates in real time with the key points being discussed, expandable for detail and collapsible to keep the interface clean. Along the very bottom, a thin full-width timeline bar: a current-time marker draggable to rewind or fast-forward, a 'Now' button on the right to jump back to the live moment, small markers on key moments, and a hover tooltip showing time and the key event summary; scrubbing the timeline highlights the chat messages from that point in time. Non-intrusive toast notifications for new chat messages and important updates only. Every panel visually distinct, nothing competing with the video.
```

**中文说明**：在线会议主页面：中央视频主讲/网格切换+底部悬浮控制条，右侧参与者/聊天双标签栏配实时要点摘要，底部可拖动时间轴带关键时刻标记与 Now 回到直播按钮。

## SaaS 团队角色与权限：成员列表+邀请+权限矩阵 (`saas-team-roles`)

![生成验证效果图](../previews/saas-team-roles.png)

生成验证：✅ 2026-12-09 通过 — 生成图为 Settings/Team 页：成员列表（首字母头像/姓名邮箱/Owner·Admin·Member·Viewer·Billing 角色徽章/Active·Pending Invited 3d ago·Suspended 状态/上次活跃/溢出菜单）、四步邀请抽屉（邮箱/带一行说明的角色选择默认 Member/可选留言/Using 8 of 10 seats 席位检查）、权限矩阵（按 Data & Export 分组、单元格文字 Allowed/Not allowed/Own items only/Assigned projects only）、自定义角色与 Billing Admin/Content Editor/Auditor 模板、系统角色只读说明与 Audit log，通过（小瑕疵：表头 MEMBER 拼为 HEMBER、侧栏 Documentation 拼为 Documuntation、邀请步骤编号重复出现 4、Jake Liu 行状态列多一个 Admin 徽章）

- 风格：团队权限、角色、后台设置
- 场景：做 B2B SaaS 的团队成员与权限管理，希望谁能干什么一目了然时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a B2B SaaS team roles and permissions area under Settings → Team: a member list where each row shows avatar (initials), name and email, a role badge (Owner / Admin / Member / Viewer / Billing), status (Active / Pending with 'Invited 3d ago' / Suspended) and last active, with actions Change role, Resend invite and Remove in an overflow menu. An invite flow in four steps — email(s), role picker with a one-line description per role (default Member), optional message, then a seat check ('Using 8 of 10 seats') that blocks or upsells at the limit. A permissions matrix as a live screen: one row per permission worded as a customer would say it ('Export customer data'), grouped by product area, one column per role with the number of people assigned; cell values in words — Allowed, Not allowed, Own items only, Assigned projects only — never colour alone. Offer custom roles (built on a default role, with grouped permission toggles and search) and preset templates (Billing Admin, Content Editor, Auditor) to duplicate; system roles are view-only. Gate destructive actions (remove member, change to Admin, transfer ownership) with confirmation and re-authentication; add a per-person view answering 'why can she do this?' and log every change to an audit log.
```

**中文说明**：团队角色与权限：成员列表（头像/姓名邮箱/角色徽章/待激活与上次活跃/操作菜单）+四步邀请（邮箱/带说明的角色选择/可选留言/席位占用检查）+权限矩阵（按产品区分组、单元格用文字而非仅颜色）+自定义角色与预设模板，危险操作需确认与二次验证并记审计日志。

## 协作文档编辑器：工作区/文件夹/富文本+实时协作 (`saas-doc-editor-collab`)

![生成验证效果图](../previews/saas-doc-editor-collab.png)

生成验证：✅ 2026-12-09 通过 — 生成图为协作文档编辑器：左侧工作区/文件夹/页面可折叠树（Workspace/Product/Q4 Launch Plan 3 editing/Roadmap/Design/Engineering/Private）、富文本正文（H1 标题/Overview/无序与编号列表/JavaScript 代码块/引用块）、斜杠命令菜单（Heading 1/2、Bullet list、Numbered list、Code block、Quote）与浮动格式工具栏、顶部在线头像组与 Sarah is typing 实时光标、全页搜索框、Private·Team only 与 Public link 分享、Last edited 2 min ago·Edited by Alex Morgan，通过（小瑕疵：正文 toolips 拼写应为 tooltips）

- 风格：极简、协作、文档
- 场景：10 人小团队的协作文档/知识库，Notion 风格
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a collaborative document editor for a 10-person team, clean and minimal like Notion: workspaces containing folders containing pages, shown as a collapsible sidebar tree; a rich text editor with H1/H2/H3 headings, bullet and numbered lists, bold, italic, code blocks and blockquotes, plus a slash-command menu and floating format toolbar; live cursors and presence avatars when teammates edit the same page; search across all pages by title and content; page sharing set to private (team only) or public link; each page shows last-edited timestamp and editor name. White background, soft gray text, one restrained accent color, generous whitespace.
```

**中文说明**：协作文档编辑器：工作区→文件夹→页面的侧边树+富文本（标题/列表/代码块/引用）+斜杠菜单+实时光标与在线头像，全文搜索、私有/公开链接分享，Notion 式极简。

## 电子签名工具：上传 PDF 拖字段发签署 (`saas-esignature-send-sign`)

![生成验证效果图](../previews/saas-esignature-send-sign.png)

生成验证：✅ 2026-12-09 通过 — 生成图为电子签名工具：New Contract 粗按钮、PDF 文档预览上拖放的 Signature/Date/Text 字段框带 Snapping guides 对齐虚线、右侧 Fields 字段面板、签署人列表三人带 Sent/Viewed/Signed 状态 pill、底部 Recipient Signing View 只留合同预览+高亮签名框+Sign Document — Type or Draw 大按钮，Notion/Linear 式冷静清晰，通过

- 风格：极简、效率、商务
- 场景：自由职业者/小团队每月发少量合同的轻量签署工具
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a lightweight e-signature tool for freelancers who send a handful of contracts each month: a calm dashboard with one bold 'New Contract' button; after uploading a PDF, drag signature, date and text fields onto the document preview with snapping guides; below the preview, a signer list showing each signer's email and a status pill (Sent, Viewed, Signed); a signing view for recipients that is stripped down to the contract preview, highlighted fields and one big button to sign by typing or drawing. Notion/Linear-inspired style: white space, soft grays, clean typography, subtle shadows, rounded buttons; big tap targets on mobile. Every step should feel obvious and stress-free.
```

**中文说明**：轻量电子签名：上传 PDF 后拖签名/日期字段到预览上，签署人列表带已发送/已查看/已签署状态；对方签署页只留合同预览+高亮字段+一个大签署按钮，Notion/Linear 式冷静清晰。

## 在线表单构建器：拖拽字段+条件逻辑 (`saas-form-builder`)

![生成验证效果图](../previews/saas-form-builder.png)

生成验证：✅ 2026-12-10 通过 — 三栏工作区齐全：左字段库（文本/复选/单选/下拉/日期/上传/评分带拖拽柄）、中画布联系表单带插入虚线与 Drop field here、右属性面板（Label/Placeholder/Required 开关/校验规则/选项），顶栏 Templates/Conditional Logic/Live Preview/Responses 与 Desktop/移动切换均出现。小瑕疵：Textarea 拼作 Tareava、placeholder 拼作 placelolder。

- 风格：效率 / 拖拽 / 模块化
- 场景：个人/小团队用的类 JotForm 表单搭建工具
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a personal form builder app that rivals JotForm: a three-column workspace — left sidebar with draggable field types (text input, textarea, checkbox, radio, dropdown, date, file upload, rating), center canvas where fields are dropped, reordered and resized, right properties panel for label, placeholder, required and validation rules; templates gallery to start from; conditional logic that shows or hides fields based on earlier answers; live preview toggle (desktop/mobile) and a responses view with a simple table; local-first storage with clear privacy wording. Modern, modular design: clean neutrals, one accent color, clear drag handles and drop indicators, fully responsive and keyboard-accessible.
```

**中文说明**：表单构建器：左侧字段库拖拽到中间画布、右侧属性面板改校验与必填，模板库起步、按答案显示/隐藏字段的条件逻辑，实时预览+回收数据表，本地优先、隐私明确。

## 弹窗与对话框系统：三种尺寸底座+确认框+移动端底部抽屉 (`saas-modal-dialog-system`)

![生成验证效果图](../previews/saas-modal-dialog-system.png)

生成验证：✅ 2026-12-10 通过 — 三种尺寸底座并排展示（Small/Medium/Large，各带 Purpose 标题、关闭钮、Cancel+单一主按钮），Confirm Dialog 带红色 Delete 破坏性操作，Mobile Bottom Sheet 带拖拽柄与开关项；中性底、12px 圆角、柔和阴影，无装饰插画。无可见瑕疵。

- 风格：系统化 / 弹窗 / 无障碍
- 场景：已有应用里第一次出现确认、编辑或删除弹窗之前，先统一弹窗系统
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design one modal and dialog system for the whole app, before the first confirm, edit or delete dialog is built: a base modal in 3 sizes (small, medium, large) with a shared header, body and footer layout, plus a confirm dialog variant with a clear destructive action; shared rules for focus trapping, Escape to dismiss, click-outside behaviour, and what happens to unsaved input when the dialog closes; on mobile the same dialogs become bottom sheets. Every dialog states its purpose in the title, keeps one primary action, and returns focus to the element that opened it. Clean, calm style: neutral surfaces, one accent colour, 12px radius, subtle shadow, generous padding; no decorative illustration inside dialogs.
```

**中文说明**：全应用只用一套弹窗系统：三种尺寸底座+确认框变体，统一焦点、关闭与未保存输入规则，移动端变底部抽屉，标题说清目的、只留一个主操作。

## 响应式导航栏：单配置模块+768px 以下抽屉+键盘无障碍 (`saas-responsive-navbar`)

![生成验证效果图](../previews/saas-responsive-navbar.png)

生成验证：✅ 2026-12-11 通过 — 桌面导航 logo 左/链接居中/操作右，Dashboard 下划线+加粗为当前页；手机 mockup 展示 Sheet 抽屉同链接+Account 区；底部标注 Desktop 1440px / Mobile 375px、Sticky、aria-label。瑕疵：抽屉顶部 Product 与关闭 X 轻微重叠；底部标注一行拼写 Server-rentered；桌面内容区为空白占位卡（导航壳本身无功能页）。

- 风格：导航 / 响应式 / 无障碍
- 场景：新项目先搭的页面框架：服务端渲染导航，之后所有功能页继承它
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Build a responsive navbar for a web app from one config module, as the first piece of the app shell before any feature screen: desktop shows the logo left, navigation links centre and user actions right, with the active page shown by underline and heavier weight; below 768px it becomes a mobile Sheet drawer with the same links and actions; the navbar is server-rendered, sticky, and fully keyboard and screen-reader accessible with visible focus states and proper aria labels. Clean minimal style: neutral background, one accent colour, 8px spacing grid, 48px bar height on desktop; no hamburger on desktop, no duplicated navigation in the footer.
```

**中文说明**：先搭响应式导航再做功能页：单配置模块驱动桌面导航与 768px 以下抽屉，当前页以下划线+加粗标示，全键盘与读屏无障碍。

## 文件上传+打标签：拖拽上传、五种文件状态、可检索标签库 (`saas-file-upload-tagging`)

![生成验证效果图](../previews/saas-file-upload-tagging.png)

生成验证：✅ 2026-12-11 通过 — 虚线拖拽区+私有空间+100MB 与类型说明；服务端校验横幅；五种状态齐全（排队/上传中 45% 进度条/处理中/就绪/失败带 Retry）；列表含缩略图/名称/大小/日期/标签/状态，文件名与标签搜索+三组筛选，规范化标签 chips。瑕疵：失败行拼写 Unsuplorted；状态区 5 个文件而列表只列 3 个、「Showing 3 of 3 files」计数不一致；提示词要求不放示例文件，图里仍有示例文件。

- 风格：文件 / 拖拽 / 标签
- 场景：用户把自己的文件带进应用的个人资料库/素材库
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a file upload and tagging UI for a personal library: drag-and-drop uploads into a private per-user bucket, with five named file states shown clearly — queued, uploading with progress, processing, ready, and failed with a retry action; server-side checks for file type and size with plain-language error messages; after upload, files get normalised tags from a shared tag list so the library can be filtered by tag, type and date; a list view shows thumbnail, name, size, upload date and tags, with search across file names and tags. Clean, calm style: neutral surfaces, one accent colour, clear drop zone with a dashed border, generous spacing; no fake sample files.
```

**中文说明**：文件上传加标签：拖拽进个人私有空间，五种状态（排队/上传中/处理中/就绪/失败可重试）一目了然，服务端校验类型大小，统一标签库供筛选检索。

## SEO 元标签编辑器：导入站点地图+实时搜索结果预览+重复标记 (`saas-seo-meta-editor`)

![生成验证效果图](../previews/saas-seo-meta-editor.png)

生成验证：✅ 2026-12-11 通过 — 左页列表 4 页（sitemap.xml 导入），重复标题/描述标记、过长 72/60 与过短 22/30 警告；右编辑器含字符与像素宽度（58/60·523/600px，103/160·512/920px，等宽数字）、实时搜索结果预览+截断提示、修订历史 v3/v2/v1 带 Restore、导入/导出 CSV/JSON 与 Saved 状态。瑕疵：修订历史底部 v1 行被截断。

- 风格：SEO / 编辑器 / 效率
- 场景：上线前给待发布页面写标题与描述的内部工具
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an internal SEO meta tag editor for page titles and meta descriptions: import pages from a sitemap, edit title and description per page with live character and pixel-width clipping shown against a realistic search-result preview; flag duplicate titles and descriptions across pages, warn when a title is too long or too short, and keep a revision history per page so earlier versions can be restored; export the finished set as CSV or JSON. Clean, efficient style: two-column layout with the page list left and the editor plus live preview right, neutral surfaces, one accent colour, mono type for pixel counts, clear save state; no invented rankings or traffic numbers.
```

**中文说明**：SEO 元标签内部编辑器：导入站点地图逐页改标题描述，实时搜索结果预览+像素宽度截断提示，重复标题标记、可回滚修订历史，导出 CSV/JSON。

## 客服工单系统：表单+邮件进线、四态流转、一键认领 (`saas-support-ticketing`)

![生成验证效果图](../previews/saas-support-ticketing.png)

生成验证：✅ 2026-12-11 通过 — 三栏布局——左工单列表（Unassigned (2) 队列、#1247 等客户带 Claim、#1248 新建、已解决 #1246）、中 #1247 详情（等客户状态、P2、邮件进线、SLA 暂停说明、客户消息、黄色内部备注块“仅客服可见·不发给客户”、客服回复、回复框注明将邮件发送、Add internal note/Send reply）、右 Metrics（首响 18m 超 15m 目标·Breach、解决 4.2h 超 4h·Breach、分客服 FRT/RT、按优先级目标）。瑕疵：内部备注两处拼写 checkackend、whilce；底部目标行 P15m 应为 P2 15m。

- 风格：客服 / 工单 / 系统化
- 场景：2-15 人客服团队处理来自表单与邮件的客户请求，需要每单有人负责、不丢失时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Build a customer support ticketing tool for a team of 2 to 15 agents. Intake: requests arrive from a web form and a forwarded email address and become tickets with a status and an owner — no request gets lost between agents. Lifecycle: new, open, waiting on customer, resolved; replying changes status automatically and waiting on customer pauses the response clock; replying to a resolved ticket reopens it. Assignment: one owner per ticket, an unassigned queue visible to all, one-click Claim. Replies and internal notes: replies email the requester; internal notes render in a separate yellow block and can never be sent to the requester. Metrics: first-response and resolution time per agent and overall, with a soft target per priority highlighted on breach. Clean, calm style: neutral surfaces, one accent colour, clear status chips, generous spacing; the ticket list, the ticket detail with its reply thread, and the metrics view must all read from the same ticket records.
```

**中文说明**：客服工单系统：表单与邮件进线自动成单、新建/处理中/等客户/已解决四态流转、一单一人+待认领队列一键认领、内部备注黄色块永不外发、首响与解决时长按优先级设目标并标出超期。

## 面试安排：候选人选时段锁定+确认+面试官简报+评分卡 (`saas-interview-scheduling`)

![生成验证效果图](../previews/saas-interview-scheduling.png)

生成验证：✅ 2026-12-12 通过 — 看板 Slots Offered/Confirmed/Interviewed/Decided、候选人选时段锁定释放其余、None of these work、48小时提醒、确认日历、阶段/面板/时段/评分卡表格、自动化规则、面试官简报（CV+本轮问题）+面后1小时评分卡齐全。瑕疵：Interviewed 列重复出现两列（David Park 卡标 Confirmed 却在 Interviewed 列下）；日历数字乱序；表格 Slot 列错位。

- 风格：招聘、日程、自动化
- 场景：招聘协调员不用邮件来回约面试：给候选人几个面试官已确认的时段、选定即锁定并自动通知时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Build an interview scheduling app. For each candidate and stage, offer a short list of times the interview panel has confirmed they can make, let the candidate pick one, and lock that slot while releasing the others. Send confirmations with the meeting link to the candidate and the panel; email each interviewer their brief (the candidate's CV and the stage-specific questions) the evening before, and prompt them for a scorecard an hour after the interview. Views: a board moving candidates through Slots Offered, Confirmed, Interviewed, Decided; a calendar of every confirmed interview across all open roles; a table of stage, panel, slot and scorecard status side by side. Automations: choosing a slot confirms to all parties and creates calendar entries; a candidate who has not chosen within 48 hours gets a nudge; a 'none of these work' option returns their constraints instead of starting an email thread. Clean, professional style: neutral surfaces, one accent colour, clear status chips, readable tables; every record carries its role, stage, panel and time zone.
```

**中文说明**：面试安排：每位候选人每轮只给面试官已确认的几个时段、选定即锁定其余释放、自动发确认与会议链接、前一晚发面试官简报（简历+本轮问题）、面后一小时催评分卡，看板/日历/表格三视图，48 小时未选自动提醒。

## 甘特图项目时间线：阶段分栏+依赖+关键路径 (`saas-gantt-chart`)

![生成验证效果图](../previews/saas-gantt-chart.png)

生成验证：✅ 2026-12-15 通过 — 左侧阶段分组任务表（负责人头像+进度条、BLOCKED 红色风险注），右侧周列网格阶段配色条+Today 红线+依赖箭头+里程碑菱形，顶部 Week/Month、团队筛选、8 of 12 汇总、Critical Path 开关（金色高亮链）。瑕疵：Week 6 列重复、行号重复、QA 阶段被裁切。

- 风格：甘特图、项目管理、时间线、依赖
- 场景：做项目管理工具的时间线/甘特图视图，需要阶段、依赖与关键路径同屏时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a Gantt chart project timeline view: left task list grouped into phases (Research, Design, Development, QA, Launch) with owner avatars and progress bars per task; right timeline grid with one row per task, one column per week, bars coloured per phase and a today line cutting across; dependencies drawn as arrows between bars, blocked tasks flagged in red with a short risk note; milestones as diamonds at phase ends; a critical-path toggle that highlights the chain of tasks that decides the launch date; a top bar to switch week/month zoom, filter by team (Engineering, Design, Marketing, QA) and show a mini progress summary (X of Y tasks done, N days to launch). When a date slips, dependent bars shift automatically and at-risk items surface in a side panel with suggested buffer time. Clean SaaS look, one accent colour per phase, readable at 100+ tasks without horizontal scrolling chaos — freeze the task list while the timeline scrolls.
```

**中文说明**：甘特图时间线：左侧阶段分组任务表（负责人+进度条）、右侧周列时间网格（阶段配色条+今日线）、依赖箭头与阻塞标红、里程碑菱形、关键路径开关、顶部周/月缩放与团队筛选，日期一拖依赖自动顺延、风险项进侧栏提示缓冲期。

## 帮助中心/知识库：搜索优先+六分类+文章页目录 (`saas-help-center-kb`)

![生成验证效果图](../previews/saas-help-center-kb.png)

生成验证：✅ 2026-12-16 通过 — 搜索优先首页（How can we help? 大搜索框+即时结果+热门词 chips）、六分类网格各带文章数、Popular articles 榜；右侧文章页吸顶目录（ON THIS PAGE）、编号分步正文、Was this helpful? 投票+感谢态、Related articles 与联系客服面板，暖白底+墨字+一抹蓝。瑕疵：产品内「?」侧栏与 AI 问答未同屏呈现。

- 风格：帮助中心、知识库、搜索优先、自助服务
- 场景：给 SaaS 产品做帮助中心，用户带着问题来、想 30 秒内找到答案时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a help center / knowledge base for a SaaS product, search-first: a home page with one large instant-search card at the top (focused within five seconds of arrival), a six-category grid below it with article counts per category, and a popular-articles strip; category pages list their articles with the search kept in context; article pages use a sticky table-of-contents rail, short skimmable sections with numbered steps in plain words, a 'Was this helpful?' vote with a thank-you state, related articles, and a contact-support panel that says honestly what happens next. Add an in-product '?' button in the app header that opens the same knowledge base as a slide-in sidebar (380-420px) with contextual article suggestions based on the page the user is on, plus AI-powered Q&A over the docs that cites its sources and falls back to ticket creation when uncertain. Calm utility look: warm white ground, ink text, one dependable blue accent, hairlines instead of heavy cards. Every article earns its place by being skimmable — a slightly annoyed customer mid-task should reach the step they need within thirty seconds, or a human in two clicks.
```

**中文说明**：帮助中心：搜索优先首页（大搜索框+六分类网格带文章数+热门文章）、分类页保留搜索上下文、文章页吸顶目录+可扫读分步正文+有用投票+相关文章+联系客服面板；产品内「?」按钮滑出同库侧栏并按当前页推荐文章，AI 问答引用来源、不确定时转工单，暖白底+墨字+一抹蓝的冷静工具风。

## SaaS 账单与订阅管理页 (`saas-billing-subscription`)

![生成验证效果图](../previews/saas-billing-subscription.png)

生成验证：✅ 2026-12-20 通过 — 账单页：当前套餐卡（续费日/8 of 10 席位/升级与降级取消路径）、用量 84% 橙色近限告警、发票表 Paid/Failed 徽章+下载、VAT ID 与默认卡过期信息同屏；瑕疵四档套餐对比表与加载/空态未同屏。

- 风格：企业级、表格密集、浅色
- 场景：B2B SaaS 产品内「设置 → 账单/订阅」页：看当前套餐、用量、付款方式与发票记录
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a billing and subscription settings page for a B2B SaaS product (React + shadcn/ui, Stripe as payment provider): a current-plan card showing plan name, renewal date, seat count (e.g. using 8 of 10 seats) and a clear cancel/downgrade path; a usage meter showing consumption vs plan limit with an at-risk warning state when usage passes 80%; a plan comparison table for Starter / Pro / Business / Enterprise with upgrade CTAs and a proration note; a payment-methods section to add, set default and remove cards, with a card-expiry warning; a billing-history table with status badges (paid / pending / failed) and downloadable invoices, plus a tax ID field for EU VAT reverse charge. Include loading, empty and failed-payment states; mobile-responsive and keyboard accessible. Calm enterprise look: light neutral canvas, one indigo accent, hairline separators, tabular numerals for all amounts, 8px spacing grid.
```

**中文说明**：SaaS 账单订阅页：当前套餐卡片（续费日/席位数/降级路径）+ 用量表（超 80% 告警）+ 四档套餐对比表 + 付款方式管理（过期提醒）+ 发票记录表（状态徽章/可下载），含加载、空态与支付失败态。

## Cmd+K 命令面板（含 AI 问答） (`saas-command-palette`)

![生成验证效果图](../previews/saas-command-palette.png)

生成验证：✅ 2026-12-22 通过 — 暗色居中浮层：大搜索框、Pages/Actions 分组、Dashboard 高亮、每行快捷键 chips，底部 Tab Ask AI 条注明带引用回答；瑕疵 Recent 分组与 AI 流式答案未同屏。

- 风格：极简、深色、效率工具
- 场景：SaaS/效率工具内的全局快捷操作入口：按 Cmd+K 呼出，搜页面、跑操作或直接问 AI
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a global command palette for a SaaS app, opened anywhere with Cmd+K / Ctrl+K: a centered floating panel (max-width 640px) with a large search input at the top, grouped results below (Pages, Actions, Recent) with one icon, label and keyboard shortcut per row; arrow keys move the highlight, Enter runs the highlighted command, Esc closes, and focus is trapped inside while open. Add an Ask AI mode: pressing Tab switches to AI mode, where the answer streams in place with numbered source citations and runnable next-step actions (e.g. file a Linear issue, post to Slack); when no local result matches, fall back to an AI answer instead of an empty state. Dark floating surface with backdrop blur, 12px radius, subtle shadow, kbd-style shortcut chips, 150ms scale-and-fade open animation, full keyboard and screen-reader support (aria-activedescendant, roles).
```

**中文说明**：Cmd+K 全局命令面板：分组搜索结果+快捷键提示+上下键导航，Tab 切 AI 问答模式，答案流式呈现并带编号引用与可执行下一步，暗色浮层+模糊背景。

## 动态时间线 / 审计日志 (`saas-activity-feed`)

![生成验证效果图](../previews/saas-activity-feed.png)

生成验证：✅ 2026-12-22 通过 — 按天时间线：筛选行（日期/人/动作/来源/导出）、动词短句+对象+相对时间、状态图标配文字标签、AI 智能体轮次单独成条；瑕疵详情抽屉与空态未同屏、各条精确时刻为同一占位。

- 风格：极简、表格密集、专业
- 场景：协作类 SaaS 里「谁在什么时候做了什么」的动态流：团队动态、审计历史或 AI 智能体操作记录
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an activity feed / audit log page for a SaaS product: a chronological timeline grouped by day, each entry written as one plain-language sentence — actor, action verb, object with a link to it, and relative time with the exact timestamp on hover (e.g. 'Ava Patel sent Invoice INV-00789 · 2h ago'). Entries carry compact status icons and labels (created / updated / deleted / failed / reverted), never color alone; group AI-agent runs into collapsible run cards showing the original request, who started it and the overall result, with nested tool calls one level deeper. Filters for date range, actor, action type and source (UI / API / system), plus full-text search and CSV/JSON export. A detail drawer for any event shows before/after diffs side by side. Include loading, empty and partial-data states. Clean professional look: light neutral canvas, hairline timeline spine, one accent color, tabular numerals for times and counts.
```

**中文说明**：动态时间线/审计日志：按天分组的“谁做了什么”时间线，动词短句+对象链接+相对时间，状态图标配文字，AI 智能体操作按轮次折叠分组，支持按人/动作/来源筛选与导出。

## 客服聊天悬浮窗 (`saas-support-chat-widget`)

![生成验证效果图](../previews/saas-support-chat-widget.png)

生成验证：✅ 2026-12-22 通过 — 右下客服面板：头像/在线状态/预计回复、来往气泡分明+已读标记、AI 引用账户席位数据答清账单差额、快捷回复 chips 与输入框；瑕疵圆形入口、输入中指示与转人工未同屏，左侧卡片文字底部略裁。

- 风格：圆润、浅色、对话式
- 场景：网站/产品右下角的客服聊天入口：先由 AI 客服回答，答不上来转人工，附带转人工与工单
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a floating customer-support chat widget for a website: a round launcher button docked 24px from the bottom-right corner (16px on mobile) with an unread badge; tapping it opens a 380px-wide chat panel with a header (agent avatar, name, 'typically replies in ~20 min', online status dot), a message thread with clearly distinct incoming/outgoing bubbles, timestamps and read ticks, a three-dot typing indicator while the agent or AI replies, quick-reply chips for the three most-asked questions (billing, seats, exports), and a composer with attach-file and send buttons. The AI assistant answers first from the account context (real numbers for billing holds and seat counts, never a link to a help article) and, when it cannot answer, hands the thread to a human agent with the full transcript attached and says honestly when the human will reply. On mobile the panel becomes a full-height drawer. Calm trustworthy look: white panels, one blue accent, 16-22px radii, soft shadows, visible focus states, respects prefers-reduced-motion. Note: differs from saas-support-ticketing (工单列表管理) — this is the visitor-facing live chat widget.
```

**中文说明**：客服聊天悬浮窗：右下角圆形入口+380px 对话面板，AI 先答（引用账户真实数据）、答不上来带完整记录转人工，快捷回复 chips、输入中指示器与已读标记，移动端变全高抽屉。

## SaaS 新手引导清单：常驻任务清单推向首次价值 (`saas-onboarding-checklist`)

![生成验证效果图](../previews/saas-onboarding-checklist.png)

生成验证：✅ 2026-12-23 通过 — 新手引导清单常驻侧栏：进度 2/5、已完成打勾、未完成深链任务与“跳过不锁”提示，主区首个仪表盘已可用、邀人放在首见价值之后；瑕疵全做完庆祝与收起态未同屏。

- 风格：新手引导、任务清单、激活
- 场景：B2B SaaS 新用户首次进入产品、需要几步配置才能用到核心价值时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a first-run onboarding checklist for a B2B SaaS product that lives as a persistent widget near the primary navigation (not a blocking modal): 4-7 tasks, each deep-linking to where it gets done, with a progress bar that counts only real value steps — never filler like 'add a profile photo'. Tasks: connect a data source (offer CSV upload, API/OAuth connection, manual entry, plus sample datasets so value shows before work); create the first project/dashboard with live data (the activation metric); invite teammates only after the first success (bulk email invite, shareable link, role per invitee). Each completed task gets a check and a short confirmation; finishing all shows a small celebration and next-step suggestions, then the checklist collapses away. Rules: never gate product access behind completed onboarding, every wizard step skippable, no mandatory video tutorials, contextual help as tooltips not modals, checklist content adapts by role.
```

**中文说明**：SaaS 新手引导清单：导航旁常驻 4–7 项任务+进度条（只计真实价值步骤），接数据源/建首个项目/首见价值后再邀人，全做完小庆祝后收起；绝不拿引导挡住产品入口、每步都可跳过。

## 订阅数据分析仪表盘 (`saas-subscription-analytics`)

![生成验证效果图](../previews/saas-subscription-analytics.png)

生成验证：✅ 2026-12-28 通过 — 订阅数据分析：深色侧栏，MRR/流失率/试用转化/活跃账户按决策优先级排 KPI 带文字状态，日期对比筛选、MRR 趋势虚线对比上期、数据表露出图表数值；瑕疵骨架屏/空态/报错态未同屏。

- 风格：订阅分析、KPI、数据看板
- 场景：增长负责人要看 MRR、流失、试用转化等订阅指标并据此做决策时
- 适用工具：v0、Cursor、ChatGPT

**EN prompt（复制用）**

```
Build a responsive subscription analytics dashboard for a growth manager using React, TypeScript, Tailwind CSS, and Recharts. Rank the KPIs by decision priority: MRR, churn rate, trial conversion, then active accounts. On desktop use a collapsible sidebar and a 12-column content grid; on mobile use a top bar and stack the KPI cards. Add a date-range filter with a comparison period, a loading skeleton, an empty state, an API error state, keyboard-visible focus, a text label for every status color, and a data table that exposes the chart values. Return the page component, typed sample data, and a short verification checklist.
```

**中文说明**：订阅数据分析仪表盘：按 MRR/流失/试用转化/活跃账户排 KPI 优先级，桌面可折叠侧栏+12 列网格、移动端堆叠卡片，带日期对比、骨架屏、空态与报错态，状态颜色一律配文字标签。

## 实时运维监控仪表盘 (`saas-realtime-ops-dashboard`)

![生成验证效果图](../previews/saas-realtime-ops-dashboard.png)

生成验证：✅ 2026-12-28 通过 — 实时运维监控：深色主题，顶部 6 个服务状态 tile 圆点加文字标签，60 秒请求量流式折线、p95 延迟与错误率、等宽日志流标注 aria-live；瑕疵脉冲动效未在静态图呈现。

- 风格：实时监控、运维、深色
- 场景：运维值班要一眼看到各服务健康状态、实时曲线和日志流时
- 适用工具：Cursor、v0、ChatGPT

**EN prompt（复制用）**

```
Build a realtime operations dashboard in Next.js with Tailwind and Recharts. Dark theme: background #09090b, panels #131316 with 1px #26262b borders, 8px radius. Status semantics: healthy #22c55e, degraded #f59e0b, down #ef4444, each shown as a dot plus a text label, never color alone. Layout: a top status strip of 6 service tiles, a large streaming line chart with a 60-second window, and a log feed in JetBrains Mono 13px with #a1a1aa timestamps. Use aria-live=polite on the log feed, 16px grid gaps, and a pulsing dot animation limited to transform and opacity for performance.
```

**中文说明**：实时运维监控仪表盘：深色主题，顶部 6 个服务状态 tile，60 秒窗口流式折线图加等宽字体日志流，健康/降级/故障一律圆点加文字标签，日志区 aria-live 播报，脉冲动效只用 transform 与 opacity。

## 仪表盘信息架构简报 (`saas-dashboard-ia-brief`)

![生成验证效果图](../previews/saas-dashboard-ia-brief.png)

生成验证：✅ 2026-12-29 通过 — 仪表盘信息架构简报：实体 Invoice 与用户任务先行，只出 1 个主列表、4 张 KPI 卡（各带定义与空态文案）、3 个筛选器、1 个空态 CTA，底部红条列明禁用世界地图/假实时图/聊天挂件/深色主题。

- 风格：信息架构、需求简报、KPI
- 场景：生成仪表盘之前，先定核心实体、KPI 上限和筛选器，不让 AI 乱发明图表时
- 适用工具：ChatGPT、v0、Cursor

**EN prompt（复制用）**

```
Act as a product designer for a B2B dashboard. Entity: [Invoice / Task / Campaign]. User job: [job-to-be-done]. Propose exactly: 1 primary list view; 4 KPI cards max, each with a name, a plain-English definition, and empty-state text; 3 filters; 1 empty state CTA. Ban: world maps, fake realtime graphs, chat widgets, and dark theme unless requested. Output as a bullet information architecture I can paste into v0.
```

**中文说明**：仪表盘信息架构简报：先定核心实体与用户任务，只出 1 个主列表、最多 4 张 KPI 卡（各带定义与空态文案）、3 个筛选器、1 个空态 CTA，禁世界地图、假实时图与聊天挂件，输出可直接贴进 v0 的要点架构。

## 设计交付标注页：红线标注+状态矩阵+切图导出 (`saas-design-handoff`)

![生成验证效果图](../previews/saas-design-handoff.png)

生成验证：✅ 2026-12-31 通过 — 中央标注稿红线可开关、右侧 Token 色值/字阶/间距、七态状态矩阵、断点规则、1x/2x/3x 切图与验收清单齐全；瑕疵勾选框字形部分缺失。

- 风格：设计交付、标注规范、开发对接
- 场景：设计稿要交给开发实现，需要一页说清标注、状态与切图时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a design-handoff / developer spec page for one screen: a large annotated mockup in the center with redline measurements (spacing, sizes, radii) that can be toggled on and off; a right panel listing the design tokens used on this screen (colors with hex codes, type scale, spacing units); a state matrix table covering default, hover, focus, disabled, loading, error and empty states for every interactive element; responsive rules per breakpoint; and an assets panel with exportable icons and images at 1x/2x/3x, each with format and file size. End with an acceptance checklist a reviewer can tick. Clean documentation aesthetic, monospace for values, subtle dividers, one accent color.
```

**中文说明**：设计交付标注页：中央大图标注稿、红线尺寸可开关，右侧列本屏用到的设计 Token（色值/字阶/间距单位），状态矩阵覆盖默认/悬停/聚焦/禁用/加载/报错/空态，断点响应式规则+1x/2x/3x 切图包，末尾附验收清单。
