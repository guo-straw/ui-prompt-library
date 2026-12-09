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
