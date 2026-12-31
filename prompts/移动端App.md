# 移动端App

## 移动端金融 App (`mobile-fintech`)

- 风格：深色 / 高级感 / 数字突出
- 场景：钱包/记账/理财 App 首页
- 适用工具：v0、Midjourney、即梦

**EN prompt（复制用）**

```
Design a premium mobile fintech app home screen (390x844): dark navy background, total balance in large bold numerals, income/expense summary, quick action row (transfer, pay, top-up, more), a spending chart card, recent transactions list with merchant icons. Gold accent #D4AF37 used sparingly, glassmorphism cards, smooth rounded corners 20px, trustworthy and luxurious feel.
```

**中文说明**：高级感金融 App 首页：深海军蓝底、余额大数字、快捷操作、支出图表卡、交易列表，金色点缀+玻璃拟态卡片。

## 健康运动 App (`mobile-health`)

- 风格：清新 / 圆环 / 浅色
- 场景：运动记录/健康数据 App
- 适用工具：v0、Lovable、即梦

**EN prompt（复制用）**

```
Create a fresh mobile health app UI: light background, greeting header with avatar, activity rings showing steps/calories/distance, weekly bar chart, sleep and heart-rate cards with soft gradients (mint green, sky blue, lavender), large rounded cards, playful micro-illustrations, SF Pro style typography, encouraging and clean.
```

**中文说明**：清新健康 App：活动圆环、周数据柱状图、睡眠/心率卡片，薄荷绿+天蓝柔和渐变，大圆角，干净治愈。

## 外卖点餐 App (`mobile-food`)

- 风格：食欲感 / 暖色 / 图片主导
- 场景：外卖/点餐类 App 首页与点单页
- 适用工具：v0、即梦、Midjourney

**EN prompt（复制用）**

```
Design a food delivery app: warm off-white background, location header and search bar, horizontal category chips with food icons, large appetizing food photo cards with rating, delivery time and price, sticky cart bar at bottom showing total and checkout button. Orange-red primary #FF4D2E, big imagery, minimal text, fast scanning layout for hungry users.
```

**中文说明**：外卖 App：大图食物卡片、分类 chips、评分/时效/价格，底部吸底购物车条，橙红主色，食欲感优先、文字极少。

## 新手引导：4 步可跳过流程 (`mobile-onboarding-flow`)

![生成验证效果图](../previews/mobile-onboarding-flow.png)

生成验证：✅ 2026-11-18 通过 — 生成图为4步引导同屏：每屏一插图、标题≤4词、正文≤20词讲收益、单一主按钮、右上角常驻Skip、按钮上方进度点、第4步通知开关+Get started且标注进度已保存可续做，通过

- 风格：新手引导 / 流程 / 转化
- 场景：新用户首次打开 App，需要讲清价值并引导完成关键设置时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a 4-step mobile onboarding flow: each screen has one full-bleed illustration or product visual, a headline of at most 6 words, body copy of at most 20 words focused on the user's benefit (not features), and a single primary button; a 'Skip' link is always visible in the top corner and skipped steps are recorded. Progress dots sit above the button; step 4 ends on the one setup action that matters most (e.g. enable notifications or pick interests) with a 'Get started' button. Use the app's real brand color and type scale, keep copy short and warm, and make the whole flow resumable if the user leaves mid-way.
```

**中文说明**：4 步新手引导：每屏一图一标题（≤6 词）一短文案（≤20 词、只讲用户收益）、常驻跳过入口、进度点+最后一屏落到关键设置动作，可中途退出续做。

## 旅行预订 App：沉浸式搜索+预订 (`mobile-travel-booking`)

![生成验证效果图](../previews/mobile-travel-booking.png)

生成验证：✅ 2026-11-25 通过 — 生成图为三屏旅行预订：首页大图+底部搜索条（目的地/日期/人数）+目的地横滑卡片含起价+Trending now 行；详情页照片墙+日期选择+人数步进+底部常驻总价 $1,640 与 Book now；航班页发光路线图 JFK→JTR+最便宜/最快切换，衬线标题+陶土强调色齐全，通过（小瑕疵：详情页日历星期缩写有个别拼写错乱，不影响功能特征）

- 风格：旅行预订 / 沉浸式 / 图片主导
- 场景：做机票/酒店预订 App，想要图片主导的沉浸式预订流程时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile travel booking app: home opens with a large immersive destination photo and a clean search bar (destination, dates, travellers) overlaid at the bottom; below, horizontally scrolling destination cards with price-from labels and a 'Trending now' row. Tapping a destination opens a detail screen with a photo gallery, a date picker, guest stepper and a sticky bottom bar showing total price and a single 'Book now' button. Flight results show a glowing route line on a small map, departure/arrival times and one clear cheapest-fastest toggle. Use elegant serif headlines with clean sans-serif body text, warm neutral palette with one terracotta accent, generous whitespace, 16px corner radius on cards. Every step must answer in one tap — no dead-end screens.
```

**中文说明**：旅行预订 App：大图沉浸式首页+底部搜索条、目的地横滑卡片、详情页含日期选择与常驻总价预订栏，航班结果带路线图与最便宜/最快切换，衬线标题+陶土强调色。

## 日历/日程：月周切换+彩色事件 (`mobile-calendar-schedule`)

![生成验证效果图](../previews/mobile-calendar-schedule.png)

生成验证：✅ 2026-11-27 通过 — 生成图为手机竖屏日历：Month/Week 切换、前后翻页箭头、November 2024、Today 按钮与 + 新建、左侧 NOV 2024 小月历、7 列日期网格、彩色事件 chips（Workout/Team Meeting/Design Review/Birthday/Gym/Client Sync/Doctor/Holiday 各一色）、14 号蓝色圆圈标今天、月外日期灰显，通过（小瑕疵：星期头缺 THU 一列、部分日期数字错乱如 78、19 重复，不影响版式与功能特征）

- 风格：日历 / 日程 / 移动端
- 场景：做日历/排班/内容计划界面时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a calendar/scheduling screen: a top bar with month/week toggle, prev/next arrows, current period label, a Today button and a create-event button; an optional mini-month on the left for navigation; the main grid — a 7-column month grid with weekday headers and date cells, or time-slotted columns for week view. Place color-coded event chips across several cells with one color per event type, one day highlighted as today; use realistic event titles. Today, selected and out-of-month days are visually distinct; event chips keep accessible contrast. Responsive and mobile-first, large tap targets, real form labels and visible focus states.
```

**中文说明**：日历/日程屏：顶栏月周切换+前后翻页+今天+新建、左侧可选小月历、主网格 7 列日期格或周视图时间列、事件按类型配色、今天高亮，移动端优先、大点击区。
## 宠物领养滑动匹配 App (`mobile-pet-adoption-swipe`)

![生成验证效果图](../previews/mobile-pet-adoption-swipe.png)

生成验证：✅ 2026-11-29 通过 — 生成图为宠物领养滑动页：宠物卡片堆叠（柯基大图+Peanut, 2y/Corgi Mix/一句俏皮介绍）、顶部筛选 chips（Dogs/Cats/Age/Size）、Pass/星标 Super Like/爱心 Like 三按钮、Swipe/Matches 顶部切换、奶油底+珊瑚/琥珀强调色、圆角卡片，通过

- 风格：滑动卡片 / 活泼 / 图片主导
- 场景：宠物领养/收容所 App，用左右滑动匹配心仪宠物
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile pet adoption app with a Tinder-style swipe experience: a stack of pet cards, each with a large pet photo, name, age, breed and a short funny one-line bio; drag a card left to pass or right to like — the card flies off with a slight rotation — or use the big heart and cross buttons below the stack. Liked pets go to a Matches tab; when both sides match, show a full-screen 'It's a match!' celebration with confetti and a 'Meet them' button. Add a Super Like star button that sends the card flying upward and marks the pet with a star in Matches. Warm, playful design: cream background, coral and amber accents, rounded 24px cards, friendly rounded type. Include filter chips (dog/cat, age, size) above the stack and a pet detail sheet (temperament, health status, shelter, adoption fee) on tap.
```

**中文说明**：宠物领养滑动 App：左右滑动选宠物（照片+名字年龄品种+一句俏皮介绍），右滑喜欢进 Matches、双向匹配弹出庆祝屏，星标超喜欢可上滑飞出；顶部筛选 chips，点卡片看性格/健康/收容所/领养费详情，暖色活泼风。
## 在线课程单节课播放页 (`edu-course-lesson-player`)

![生成验证效果图](../previews/edu-course-lesson-player.png)

生成验证：✅ 2026-11-29 通过 — 生成图为在线课程播放页：16:9 视频区带大播放键、1x 倍速与章节刻度进度条、课名+课程/讲师头像、Lesson 3 of 12 + 25% 进度条、概览/笔记/资料/讨论四 tabs（概览含课程简介+3 条要点+下一课卡片）、底部吸底 Mark Complete 按钮、白底+深蓝强调色，通过（小瑕疵：视频区背景文字为模糊帧，不影响版式特征）

- 风格：教育 / 视频播放 / 学习
- 场景：在线教育 App 的单节课学习页（视频+笔记+讨论）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile online-course lesson screen: a 16:9 video player area on top with a large play button overlay, playback speed control and a progress bar with chapter markers; below it the lesson title, course name and instructor with avatar; a progress line 'Lesson 3 of 12' with a thin progress bar; a tab bar with four tabs — Overview, Notes, Resources, Discussion. Overview tab shows the lesson description, 3 key takeaways as bullets and a 'Next lesson' card; Notes tab has a timestamped note editor (tap a timestamp to jump the video); Resources tab lists downloadable files; Discussion tab shows a short Q&A thread. A sticky 'Mark Complete' button sits at the bottom. Clean academic design: white background, one deep-blue accent, readable 16px body text, generous spacing, no decorative gradients.
```

**中文说明**：在线课程播放页：16:9 视频区带章节刻度进度条，下方课名/讲师/第 3/12 节进度，概览/笔记/资料/讨论四 tabs（笔记带时间戳可跳视频），底部吸底「标记完成」按钮，干净学术风。
## 健身房训练记录 App：动作库+组数+休息计时 (`mobile-gym-workout-logger`)

![生成验证效果图](../previews/mobile-gym-workout-logger.png)

生成验证：✅ 2026-11-29 通过 — 生成图为健身房训练记录页：深色+荧光绿、Active Workout（Bench Press 胸肌/杠铃/Set 2 of 3）、组间休息计时大圆环 1:28 带 Auto-advances 提示、组数表（组/重量/次数步进器，当前组高亮）、Quick weight 快捷按钮、大号 Finish Set 按钮，通过（小瑕疵：第 3 组行组号重复显示为两个 3，不影响功能特征）

- 风格：健身 / 力量训练 / 深色
- 场景：力量训练/去健身房时，边练边记录组数次数和组间休息
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a gym workout logger app for strength training: an exercise library screen with categories (Chest, Back, Legs, Arms) and filters, each exercise row showing name, muscle group and a small demo thumbnail; an active workout screen where the current exercise shows a large set table — set number, weight, reps — with tap-to-increment reps and quick weight stepper, a prominent rest timer between sets that counts down from 90s with a circular progress ring and auto-advances to the next set, and a big 'Finish set' button; a session summary with total volume, duration and personal records highlighted; a progress screen with weekly volume bar chart and strength trend lines. Dark theme with electric lime-green accent, huge glanceable numbers (reps/sets/time), minimum 56px tap targets, minimal typing — users are sweating and mid-workout. Distinct from a general health app: this is about logging sets and rest, not daily activity rings or sleep.
```

**中文说明**：健身房训练记录：动作库按肌群分类筛选、训练中大字组数表（组/重量/次数点按递增）、90 秒组间休息计时圆环自动进下一组、练后总容量与 PR 汇总、周容量柱状图，深色+荧光绿大字大按钮，出汗时也能单手操作；与库里 mobile-health（日常活动圆环+睡眠）场景不同。

## 房地产看房 App：AI 搜房+约看房 (`mobile-real-estate-viewing`)

![生成验证效果图](../previews/mobile-real-estate-viewing.png)

生成验证：✅ 2026-11-30 通过 — 生成图为四屏房产 App：发现页大图房源卡+预算/卧室/必备筛选 chips 与地图切换、AI 搜索说人话提问（quiet, two bedrooms, near a park, under $400k）后追问一句并转成可编辑 criteria chips、详情页价格/卧室/面积/设施/社区说明+Book a viewing、约看房选日期时间与到场/视频方式后显示 Request sent 待中介确认，米白底+暖橙强调色，通过（小瑕疵：发现页一处地址拼写为 neighborhoud）

- 风格：房产、图片主导、简洁
- 场景：找房/买房 App：搜房、看房源详情、预约实地看房
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile real estate app for finding and viewing homes: a photo-led discovery home screen with large property photos, price, bedrooms, area and location on each card, plus filter chips for budget, bedrooms and must-haves and a map toggle that shows listings as pins; an AI-assisted search where the user describes their ideal home in plain words ('quiet, two bedrooms, near a park, under $400k'), the assistant asks one focused follow-up and turns the answer into editable criteria chips the user can review — no unexplained match scores; a property detail screen that presents the essentials first (price, rooms, area, amenities, neighbourhood notes) before a prominent 'Book a viewing' button; a short viewing flow asking for preferred date, time and visit type (in person / video call), ending on a confirmation screen that says the request was sent and the agent still needs to confirm. Warm minimal design: pale surfaces, rounded property cards, one warm-orange accent for primary actions, restrained typography, quiet and trustworthy.
```

**中文说明**：房产看房 App：照片主导的房源发现+地图找房、说人话的 AI 搜房（追问一句后转成可编辑的条件 chips，不给玄学匹配分）、详情页先给关键信息再约看房、选日期时间与看房方式后确认待中介回复，米白底+暖橙强调色。
## 睡眠呼吸助眠屏：4-7-8 呼吸光球+环形时长拨盘 (`mobile-sleep-breath`)

![生成验证动效 GIF](../previews/mobile-sleep-breath.gif)

生成验证：✅ 2026-12-02 通过 — 生成图为睡眠呼吸助眠屏：近黑底、银蓝发光呼吸球、300° 细环配象牙拨盘钮、21:30 · NIGHT、20 min · ends 21:50、Breathe · 4—7—8、雨声/白噪音/海港三枚音效芯片（Rain 已选）、Start 大按钮与 End session 齐全；GIF（5 秒循环，40 帧，取自真实生成视频前 5 秒）呈现呼吸球由小变大、亮度增强的吸气 swell，静态机位无推近，通过

- 风格：睡眠、呼吸、助眠
- 场景：做睡眠 App 的睡前放松屏，希望一屏只做呼吸引导、慢慢淡出时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design the wind-down screen of a sleep app called Hushwell: one rich material — a lit breathing sphere — sits on near-black. The orb swells and shrinks through a 4-7-8 breath (4 seconds in, 7 held, 8 out) and its colours follow the hour: moonlit silver-blue at night, amber at dusk, peach at dawn, pale gold by day. A thin 300° ring around the orb doubles as the session dial: drag its ivory knob from 5 to 45 minutes and the end time updates beneath. Three sound chips (Rain, Brown noise, Harbour). Start lets the chrome dissolve over 1.4 seconds, leaving only the orb, the breath cue, a remaining time and one quiet "End session"; in the last stretch the screen, the orb and the sound fade down together. iOS-style restraint: serif italics for the voice, a grotesk for the facts, one primary button. Initial state: 21:30 · Night, dial set to 20 minutes, "20 min · ends 21:50", Rain selected.
```

**中文说明**：睡眠助眠屏：近黑底上一颗发光呼吸球做 4-7-8 呼吸（吸 4/屏 7/呼 8），颜色随夜/暮/晨/昼变化；球外 300° 细环是时长拨盘（5–45 分钟拖动），配雨声/白噪音/海港三枚音效芯片；开始后界面 1.4 秒淡出只剩呼吸球与剩余时间，结尾一起淡暗。

## 菜谱详情页：大图+配料勾选+步骤分签 (`mobile-recipe-detail`)

![生成验证效果图](../previews/mobile-recipe-detail.png)

生成验证：✅ 2026-12-02 通过 — 生成图为菜谱详情页：菜品大图（柠檬蒜香帕玛森鸡）、作者 Emma Clarke+头像、35 min/4 人份/Easy、4.7 · 128 reviews、配料/步骤/评价三签（配料已选）、8 种配料带勾选框（3 项已勾），通过

- 风格：食谱、菜谱详情、美食
- 场景：做菜谱/食谱 App 的菜品详情页，希望做菜时能边看边勾选配料时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an iOS recipe detail screen: a large hero image of the dish at the top, recipe name, author with avatar, stats row (cooking time, servings, difficulty), rating with stars and review count. Tabs below: Ingredients, Instructions, Reviews. The Ingredients tab lists 8 ingredients with checkboxes so the cook can tick items off while shopping or cooking. Save/bookmark and share buttons in the header. Clean, food-focused design with warm appetizing colors, generous spacing, and large readable type for use in the kitchen.
```

**中文说明**：菜谱详情页：菜品大图+作者+时长/份量/难度/评分，配料/步骤/评价三签切换，配料带勾选框可边做边打勾，厨房场景下字要大、间距要宽。


## 订阅追踪：续费日历+月度支出汇总 (`mobile-subscription-tracker`)

![生成验证效果图](../previews/mobile-subscription-tracker.png)

生成验证：✅ 2026-12-03 通过 — 生成图为订阅追踪 App：顶部 Cost Summary（月 $47.92/年 $575.04）+ 四分类小计、续费日历标出 Netflix $15.00（10/18）等扣费日、订阅列表含图标/价格/周期/付款方式/续费日与取消状态（Spotify Cancelling）、Add subscription 按钮与分类筛选齐全，通过（小瑕疵：续费日历星期与日期错一位，跳过 10/16；不影响验证特征）

- 风格：订阅管理、续费日历、支出汇总
- 场景：流媒体/会员/软件订阅太多，想一眼看清每月花多少、下一次续费是哪天时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a personal subscription tracker app: a cost summary card at the top showing total monthly spend and total yearly spend, with a small breakdown by category (streaming, software, fitness, news). Below, a renewal calendar marking each upcoming renewal date with the service logo and amount. The subscription list shows each service with its icon, name, price, billing cycle (monthly/yearly), payment method and renewal date, plus a cancellation status. Include a prominent 'Add subscription' action and a filter by category or billing cycle. Clean, trustworthy design with one accent color; amounts in tabular numerals so totals line up.
```

**中文说明**：个人订阅追踪：顶部月/年总支出汇总卡+分类小计，下方续费日历标出每次扣费日期，订阅列表含图标/价格/周期/付款方式/续费日，金额用等宽数字对齐。


## 打车 App：夜间叫车三态 (`mobile-ride-hailing-night`)

![生成验证效果图](../previews/mobile-ride-hailing-night.png)

生成验证：✅ 2026-12-04 通过 — 生成图为夜间打车主界面：近黑地图+酸黄虚线路线、白圈上车点与黄方目的地、18 MIN 标签，上下车点行+互换按钮、三档车型单选（Car 5 min·4 seats·$11.80 已选）、VISA ···· 4417 与酸黄 Request Car 大按钮齐全，通过（小瑕疵：Car 行 SELECTED 小字与 Car 标签轻微重叠；图只呈现选车态，找司机/已接单两态未同屏呈现；不影响验证特征）

- 风格：深色、地图主导、底部面板
- 场景：打车/共享出行 App 叫车主界面（选车→找司机→司机已接单）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a night ride-hailing app screen (390x844): a near-black map fills the whole phone with a dashed acid-yellow route from a white ring pickup pin to a yellow square destination pin, and a small '18 MIN' trip-time tag on the drop pin. A flat dark bottom sheet holds two place rows in one box (Pickup / Destination) with a 44px swap button that rotates 180° when tapped, three ride options as a radio group (Moto 3 min · 1 seat $6.40, Car 5 min · 4 seats $11.80 selected, XL 9 min · 6 seats $17.20) each showing wait time, seats and price in monospace, a payment row (VISA ···· 4417 · Change), and one big acid-yellow button whose label names the selected ride ('Request Car' becomes 'Request XL' when XL is picked). Include the three states: plan, finding (radar rings spreading from the pickup pin, progress bar, 'Finding your driver', Cancel), and found (driver card with photo, name, 4.92 rating, trips count, plate in large mono like a real plate, Message/Call buttons). Industrial night look: near-black greys #0d0e0f/#121314, white type, one acid accent #d7ff2e, condensed caps for names, IBM Plex Mono for every number, 8px corners, 1px hairlines, no shadows, no glass. Hit targets 44px or larger.
```

**中文说明**：夜间打车主界面：近黑地图+酸黄虚线路线、上下车点可互换、三档车型单选、主按钮文案跟着选中车型变，含选车/找司机/已接单三态与司机卡片车牌。


## 天气 App：全屏动态天空+玻璃数据卡 (`mobile-weather-app`)

![生成验证效果图](../previews/mobile-weather-app.png)

生成验证：✅ 2026-12-04 通过 — 生成图为雨天天气首页：全屏雨天动态天空、San Francisco 与超大 48°、Rain 与 H:54° L:43°、玻璃逐小时卡片（降水百分比蓝色、温度）与 10 日预报卡片（冷暖渐变温度区间条）、UV/日落/风速/降水/体感/湿度/能见度/气压 8 格指标、底部地图圆+页点+列表圆齐全，通过（小瑕疵：逐小时行 3 PM 重复一次；10 日卡片只呈现 5 行；UV 图标下标有小字重影；不影响验证特征）

- 风格：沉浸、玻璃拟态、数据可视化
- 场景：天气 App 首页（当前天气+逐小时+10 日预报+指标网格）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a polished native-style weather app home screen (390x844): a full-screen animated sky fills the background behind everything (rain streaks, sun glow, drifting clouds, snowflakes or a starry night, matched to the condition). Centered header with the city name, a huge thin temperature (100pt, e.g. 48°), the condition word and H/L range; the header collapses on scroll to a compact pinned line '48° | Rain'. Below, a glass Conditions card (20pt corners, thin white border) with a 24-column hourly row (hour, weather icon, precipitation % in blue when ≥30%, temperature), a next-hour precipitation bar chart when it is raining, a 10-day forecast card with one row per day (day, icon, low, a temperature-range bar filled with a cold-to-hot gradient, high), and a 2-column grid of square glass tiles: UV index, sunset curve, wind compass, precipitation, feels like, humidity, visibility, pressure — each with an icon header, one big value and a one-line caption. Bottom bar: a glass map circle left, a page-dot capsule in the centre, a glass list circle right. White text, glass cards over a sky-tinted background, one accent color per sky, springy 300ms transitions, pressed states scale 0.97. Include a locations list screen (live mini-sky cards per city with temperature and H/L) and a day-detail sheet with a 24-hour temperature line chart.
```

**中文说明**：天气 App 首页：全屏动态天空背景、超大细体温度、玻璃质感逐小时卡片、10 日温度区间条、UV/日落/风速等指标玻璃格，滚动时标题收起。


## 新闻资讯 App：纸感头版+离线收藏 (`mobile-news-reader`)

![生成验证效果图](../previews/mobile-news-reader.png)

生成验证：✅ 2026-12-04 通过 — 生成图为纸感新闻头版：米白纸底、THE DAILY RECORD 衬线刊头+日期、栏目 chips（Top stories 深色填充）、CSS 风景头条卡（渐变天空+日盘+双丘）、红 kicker 与衬线标题、作者/阅读时长/绿色 saved 元信息、Latest 下 6 条细线分隔列表（72px 缩略图+衬线标题+收藏按钮，saved 状态写进元信息行）、底部 Today/Sections/Saved（角标 3）/Me 导航齐全，通过（小瑕疵：首条收藏按钮为空心圆而非书签轮廓；不影响验证特征）

- 风格：纸感、衬线标题、编辑排版
- 场景：新闻资讯 App 首页（头条卡片+栏目筛选+文章列表+离线收藏）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a news app front page (390x844) with a paper-toned editorial look: cream paper background #FAF6EE, a 30px serif masthead with the date, a horizontally scrolling row of section chips (Top stories, World, Climate, Technology, Culture, Sport) with the pressed chip filled dark ink and the rest outlined. A lead card with a CSS-drawn landscape illustration (gradient sky, sun disc, two hills, no photos), a red kicker, a 26px serif headline, a one-line dek, and a meta line with author, reading time and a green 'saved' mark. Below, a 'Latest' section label and a hairline-separated story list of six stories: 72px thumbnail, 17px serif headline, meta line with section and reading time, and a 40px round bookmark button on the right; saved stories show '· saved' in green inside the meta line (not a separate icon column) and update the badge on the Saved tab. Bottom nav with four items (Today, Sections, Saved with count badge, Me), 64px tall. Serif headlines (Newsreader/Georgia), Inter for UI text, one red accent #A83A2A plus one green #2F6B4F for saved state only, hairlines instead of cards, 280ms dip animation when switching sections, focus rings visible, no horizontal scroll.
```

**中文说明**：新闻头版：米白纸感底、30px 衬线刊头、横滑栏目 chips、纯 CSS 风景头条卡、细线分隔的文章列表，收藏状态直接写进元信息行并同步更新 Saved 角标。


## 冥想/正念 App：今日一课+呼吸播放器 (`mobile-meditation-app`)

![生成验证效果图](../previews/mobile-meditation-app.png)

生成验证：✅ 2026-12-04 通过 — 生成图为冥想 App 今日页：暖白底+鼠尾草面、Good morning 问候、Today's session 主卡（Focus & Calm 水彩画、10 min、单播放钮）、7-day streak 与 124 min 本周行、Quick picks（1-minute breath 等 3 项）、Day 4 of 10 继续课程卡齐全，通过（小瑕疵：底部 Day 4 of 10 课程卡被底部导航轻微裁切；不影响验证特征）

- 风格：治愈、低饱和、留白
- 场景：冥想/正念 App（目标选择→今日推荐→播放→完成→进度）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a 7-screen iOS meditation app (393x852): Welcome (one breathing animation and the line 'Let's take a minute for you'), Goal picker (4-6 large tappable goal chips: sleep, stress, focus, anxiety, habit), Home/Today (time-aware greeting, one hero 'Today's session' card with artwork, duration and a single play button, a small streak/minutes row, 3-5 quick picks like '1-minute breath', and a 'Day 4 of 10' continue-course card), Session detail (title, teacher, 5/10/20-minute duration selector, description, download), Player (one huge ≥64pt play/pause button centred and reachable without looking, a slow progress ring or breathing circle, skip back 15s, timer, ambient-sound volume slider in a sheet, no bright flashes), Completion (calm animation, minutes added, optional mood check-in), Progress (mindful days per week instead of punishing streaks, total minutes, calendar). Warm off-white #F7F4EE background, soft sage #E3EBE3 surfaces, muted teal #2F7D78 primary action, dark navy #0F1729 sleep theme; rounded humanist sans, 34pt large title, 22pt section titles, 17pt body; 20-24pt side margins, 16-24pt card radii, slow ease-in-out motion ≥400ms for ambient elements, breathing animation timed to real breath cycles, Reduce Motion fallback to gentle fades, 44pt minimum tap targets. Get the user into their first session within about a minute of opening the app; defer account creation, reminders and payment until after the first completed session.
```

**中文说明**：冥想 App 全套 7 屏：呼吸欢迎页→目标选择→今日一课主卡+温和打卡→可闭眼操作的超大播放键呼吸播放器→完成心情签到→按周统计进度，暖白+鼠尾草+深夜藏青睡眠主题。

## 求职 App：薪资前置的职位列表首页 (`mobile-job-search-home`)

![生成验证效果图](../previews/mobile-job-search-home.png)

生成验证：✅ 2026-12-05 通过 — 生成图为求职首页：Jobly 紫色字标、12 new jobs for you、一个搜索框 Product designer, remote 带筛选图标、Remote 激活 chips 横滑（末 chip 截断）、最佳匹配单独成块（A 字母 tile、Senior Product Designer、Airloop · Remote (US)、$120k–$150k 加粗、96% match、Easy Apply 全宽按钮+Save）、其余职位三行扁平列表（标题/公司地点/加粗薪资+书签）、Try Premium, 50% off 单行文字、四 tab 栏齐全，通过（小瑕疵：搜索框与最佳匹配块带轻微阴影，提示词要求无阴影；不影响验证特征）

- 风格：列表、信息层级、极简
- 场景：求职/招聘 App 首页（搜索+筛选+最佳匹配+职位列表）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a job search app home screen (390x844) built around one rule: the number candidates compare — pay — must be visible in the list, never hidden behind a tap. Top: wordmark and a line '12 new jobs for you', then ONE 44px search field (radius 10, #F2F2F2 fill) reading 'Product designer, remote' with a filter icon inside; category, part-time, entry-level and sort live behind that filter icon, not on screen. Below, a horizontally swiping row of 32px filter chips (Remote, Full-time, $100k+, Easy Apply) with the active filter filled in ink so the current state is obvious, the last chip cut off by the screen edge as the swipe cue. Then the best match gets its own block: 48px logo tile, 16px job title, company and place, the pay range in bold at the same weight as the title (e.g. $120k–$150k), a violet 96% match line, and one full-width Easy Apply button beside a Save bookmark. Every other job is a flat three-line row separated by a hairline: title, company and place, pay range in bold — one bookmark only, no Apply button per row. One margin (20px both sides), one violet accent #5D2EEA used for the wordmark, Easy Apply, the match line and the active tab only; no cards, no shadows, no photos; logos are plain letter tiles radius 8; a four-tab bar in one icon style with a hairline. The sale offer is a single text row under the list ('Try Premium, 50% off'), never a banner above the results.
```

**中文说明**：求职首页：一个搜索框+横滑筛选 chips、最佳匹配单独成块带薪资与一键申请、其余职位三行扁平列表且每行都明码标薪，一个边距、一个紫色强调色、无卡片无阴影。

## 语言学习 App：游戏化课程路径+爱心/XP (`mobile-language-learning`)

![生成验证效果图](../previews/mobile-language-learning.png)

生成验证：✅ 2026-12-05 通过 — 生成图为语言学习三屏拼贴：LingoLeap 狐狸吉祥物、蜿蜒金绿课程路径（START 气泡、锁住的宝箱与奖杯）、顶部火焰 27 天+3 颗爱心+1240 XP、每日目标环 60/100 XP、课堂四选一（The cat is small → El gato es pequeño）配绿色 Nice job! 反馈条与 CHECK 按钮、庆祝页 TOTAL XP +80、AMAZING 7/8、SPEEDY 1:24、连胜 27→28 齐全，通过（小瑕疵：题干 Spanish 一处渲染为 S aninsh；单词拼句第二种题型未同屏呈现；底部爱心扣减文案与顶部 3 颗爱心计数不一致；不影响验证特征）

- 风格：游戏化、明亮活泼、圆润
- 场景：语言学习 App 首页（课程路径+连胜+爱心/XP）与课堂练习（四选一+单词拼句）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a gamified language learning app (390x844) with a bright, playful look and its own name, mascot, colours and logo — do not copy any existing brand. Home: a winding lesson path of five gold and green nodes down the screen, a bouncing START bubble on the current node, a locked chest and a trophy at the end; a top bar with a flame streak counter (e.g. 27 days), three hearts and an XP total. A daily goal ring at the top fills up as XP is earned today and resets each day. A lesson has eight exercises of two kinds only: pick the right translation from four choices, and build the sentence by tapping word tiles that fly from the bank to the answer line in 0.3s. After each answer show a full-width green or red feedback bar ('Nice job!' / correct answer) with a CHECK button; a wrong answer costs one heart, and losing all hearts opens a refill-and-retry screen instead of a dead end. Finish with a celebration screen: TOTAL XP, AMAZING and SPEEDY boxes, the flame lighting up as the streak rolls from 27 to 28. Rounded bold type (Nunito or similar), 52px minimum tap targets, lime green for correct, soft red for wrong, one purple for XP and one orange for streak — colour always means the same thing. Progress saves locally so a reload keeps streak, hearts and XP.
```

**中文说明**：语言学习 App：蜿蜒金绿课程路径+连胜火焰+爱心/XP，每课 8 道四选一与单词拼句练习，词块 0.3 秒飞入答案行，答错扣爱心、通关点亮连胜火焰，附每日 XP 目标环。

## 充电桩查找 App：三态应急/计划/旅途+可靠度优先 (`mobile-ev-charging-finder`)

![生成验证效果图](../previews/mobile-ev-charging-finder.png)

生成验证：✅ 2026-12-05 通过 — 生成图为充电桩应急态：EMERGENCY 5-20% 已选、PLANNED 20-50% 与 ROAD TRIP 50%+ 三态切换、EMERGENCY MODE ACTIVE 5 秒决策横幅、最佳选项 Ionity Services M5 North（0.8 km·2 min drive·Open 24/7）、3 of 4 ports FREE 与 4 闪电+红叉实时条、CCS2·350kW·£0.65/kWh·98% Reliability、黑色 NAVIGATE TO NEAREST AVAILABLE 大按钮、CCS2/50kW+/Free Ports≥1 筛选 chips、地图 YOU 定位+绿色桩 pin 与颜色图例齐全，通过（小瑕疵：FILTERS ACTIVE 行 CHAARGERS 一处拼写错误；地图标签 IONITY M5 N 被裁切；计划/旅途两态未同屏呈现；不影响验证特征）

- 风格：高对比、地图、应急优先
- 场景：电动车充电桩查找 App（地图+列表：应急找桩/计划停靠/旅途规划）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an EV charging finder app (390x844) built for high-stress outdoor use: one interface that adapts to three mental states. Emergency mode (battery 5-20%): the nearest WORKING charger wins — one huge 'Navigate to nearest available' action, distance and live availability first, decision in 5 seconds. Planned stop (20-50%): compare speed, price per kWh and reliability side by side, with a 'Recommended' badge that ends choice paralysis and a 'Filling fast' urgency note. Road trip (50%+): route integration with corridor fast chargers, amenities and ratings. Every charger shows reliability, not just location: live free/total port count (e.g. 3 of 4 free), connector types (CCS2, Type 2), price, and a four-lightning-bolt availability pattern (⚡⚡⚡⚡❌) readable in half a second. Map pins and list rows share one availability colour system; colour is reserved for meaning only — green safe, orange urgency, black action, nothing decorative. 56px tap targets, per-card actions instead of a sticky button (the sticky button wastes map space), high contrast for sunlight readability, filter by connector type so no one arrives at the wrong plug. Black/white/green/orange palette only, no decorative colour.
```

**中文说明**：充电桩查找 App：应急 5 秒直达最近可用桩、计划停靠比价比可靠度、旅途规划看配套设施，可靠度（空闲桩数/接口/电价）优先于位置，56px 大触区、颜色只表意。

## 咖啡点单 App：自提卡+积分进度+行式菜单 (`mobile-coffee-order`)

![生成验证效果图](../previews/mobile-coffee-order.png)

生成验证：✅ 2026-12-05 通过 — 生成图为咖啡点单首页：奶油底 #F5EFE4、Good morning, Leo 大问候+圆形铃铛、Pickup at Downtown 自提卡（0.3 mi·Open until 9 pm、蓝色 Change 链接）、深蓝积分卡（1,250 points、250 points to a free drink、黄油进度条约 83%、A free drink at 1,500 points）、恰好放得下的 4 个分类 chips（All 已选填蓝）、热门单品行式列表（60px 图+名称+灰色说明+价格+圆形蓝色 + 按钮右对齐）、Home/Menu/Rewards/Account 四 tab 齐全，通过（小瑕疵：问候折成两行；不影响验证特征）

- 风格：暖色、奶油底、行式列表
- 场景：咖啡点单 App 首页（自提门店+积分进度+分类+热门单品）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a coffee ordering app home screen (390x844) on a cream ground #F5EFE4 where one thing is read per block and one action per row. Top: a large 'Good morning, Leo' greeting with a round bell button, then ONE pickup card: 'Pickup at Downtown' as the title, one grey line '0.3 mi · Open until 9 pm' beneath it, and a blue 'Change' link at the right — the street address is not on the home screen. Below, one deep blue rewards card: 'Rewards' and '1,250 points' on top, the large line '250 points to a free drink', a butter progress bar filled 83% (1,250 of 1,500), and a small line 'A free drink at 1,500 points' — show the distance to the reward, not just the balance. Category row: exactly four chips that fit on screen (All, Coffee, Cold drinks, Bakery), the selected one filled cafe blue with white text; the rest of the menu lives one tap away in the Menu tab. Popular items are rows, not a grid: each row has a 60px photo, name, one grey line and price, with ONE round blue '+' button (44pt tap target) at the right — when every item has the same action, the action stays small and aligned so names and prices line up on one edge. One 20px side margin, 16px between blocks, iOS type scale 11-28pt, four-tab bar (Home, Menu, Rewards, Account). Palette of four only: cafe cobalt #2342A8, deep blue #15276B, butter #F3C77A, cream #F5EFE4; no gradients, no shouting banners.
```

**中文说明**：咖啡点单首页：自提门店一张卡+积分进度讲清离免费饮品还差多少、恰好放得下的 4 个分类 chips、热门单品用 60px 图行式列表配单个圆形加号键，奶油底+钴蓝+黄油四色。

## 交友 App 滑动卡组与匹配页 (`mobile-dating-swipe`)

![生成验证动效 GIF](../previews/mobile-dating-swipe.gif)

生成验证：✅ 2026-12-06 通过 — 生成图为交友 App 滑动卡组：Discover 页、顶部卡片倾斜（Maya, 26，产品设计师，2 英里，奶油色信息板含个性问答）、绿色 LIKE 印章、下一张卡（Leo, 29）在下方露出、匹配页 It's mutual（双圆头像、消息框、Keep Browsing 按钮）、底部 Pass / Super Like / Like 三钮；GIF（5 秒循环，40 帧，取自真实生成视频前 5 秒）呈现卡片由正变倾斜约 16°、绿色 LIKE 印章显现、下一张卡露出，静态机位无推近，t=1 与 t=4 两帧帧差均值 45.2、50.2% 像素变化，通过（小瑕疵：Leo 卡信息板文字重复且末行被 Super Like 按钮遮挡截断；匹配页为拼贴式同屏展示，非独立页面；视频 t=1→t=5 间为切到新卡而非同一张卡的连续拖动；兴趣标签行在卡边被截断）

- 风格：社交、卡片滑动、动效
- 场景：做交友/婚恋 App 的滑动匹配卡片组时（动效类）
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design the Discover tab of a dating app as a swipeable card deck (390x844): a stack of full-bleed profile photo cards, each with a cream info plate at the bottom holding name, age, job, distance and one personality prompt with its answer. Dragging the top card tilts it around a low pivot (up to ±16°), a LIKE or PASS stamp inks in with drag distance, and the next card grows from 0.95 to 1 beneath it. A fast flick flings the card off at release velocity; a slow short drag springs it home over 420ms. Tapping the right half of the photo steps to the next photo, the left half goes back. Liking the third profile opens a calm match screen: two round photos sliding in, 'It's mutual', a message field and a keep-browsing button — no countdowns, no likes-left counter. Below the deck, three round action buttons: Pass (64px), Super Like (52px), Like (64px). iOS-style language: 26px card radius, 44px round header buttons, spring motion, one sans family.
```

**中文说明**：交友 App 滑动卡组：全幅照片卡+底部信息板，拖动倾斜±16°、LIKE/PASS 印章随距离显现、下一张卡由 0.95 放大，快甩按速度飞出、慢拖 420ms 回弹，点照片左右半区切换照片，第三张喜欢后开安静匹配页，底部 Pass/Super Like/Like 三钮。动效类，验证需 GIF。

## 在线直播刷题 QuizFlix：房间码+分屏白板 (`edu-live-quiz`)

![生成验证效果图](../previews/edu-live-quiz.png)

生成验证：✅ 2026-12-06 通过 — 生成图为大学生直播刷题 QuizFlix：标题+LIVE 徽标、Room: 8472-K9Q、Q 3/10、计时器 00:22；计时选择题（导数题，4 选项，B 已选，+12 pts 计分）；排行榜（you 230 pts 第一、sarah_m 210、dev_22 195）；上题下白板分屏，白板含 Pen / Eraser / Undo、Personal whiteboard · Local only · Never shared、Swipe up to expand whiteboard；底部 Synced via Firebase · Real-time，极简风，通过（小瑕疵：白板手写推导中乘积法则写错：(u·v)′ 写成 u′·v′ + u·v′，应为 u′v + uv′，其余推导与最终答案正确）

- 风格：教育、直播答题、极简
- 场景：做大学生直播刷题/考试练习 App 时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design QuizFlix, a mobile live-quiz app for university students: join a quiz by entering a room code, no host required. Timed multiple-choice questions with real-time scoring and a live leaderboard. Split-screen layout — the question on top, a personal whiteboard below for solving problems independently (pen, eraser, undo; local only, never shared), swiping up expands the whiteboard. Minimalist design to keep focus. Real-time sync via Firebase or WebSocket for rooms, questions, answers and scores. Target academic reinforcement and exam practice; keep the MVP to live participation, the whiteboard and the leaderboard.
```

**中文说明**：大学生直播刷题 App：房间码入场、无主持人，计时选择题+实时计分与排行榜，上题下白板分屏（画笔/橡皮/撤销、仅本地、上滑展开），极简专注风。
## 家政保洁预约 App：冬季大扫除 (`mobile-home-cleaning-booking`)

![生成验证效果图](../previews/mobile-home-cleaning-booking.png)

生成验证：✅ 2026-12-07 通过 — 生成图为家政保洁预约页：深青色顶栏配雪花图标与 Book a Winter Cleaning 白字标题、搜索框 Search cleaning, laundry, tidying、Deep Clean（已选深青）/Kitchen/Bathroom/Laundry 四枚服务 chips、整洁客厅照片大卡片配 Deep Clean · 2 hours 与 $59 及 Book Now 按钮、时间段 Today 2:00 PM 已选、保洁员 Ava 头像配 4.9 星与 128 jobs done、底部 Home/Bookings/Messages/Profile 四栏导航，深青+暖米配色，通过

- 风格：家政、预约、暖色
- 场景：做上门保洁/家政服务预约 App 时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile home-cleaning booking app screen (portrait phone, soft warm cream background): a deep teal header with the white title 'Book a Winter Cleaning' and a small snowflake icon, a search bar reading 'Search cleaning, laundry, tidying'. Below, a horizontal row of service chips — Deep Clean, Kitchen, Bathroom, Laundry — with Deep Clean selected in teal. A large featured card shows a bright photo of a tidy living room, 'Deep Clean · 2 hours', price '$59', and a teal 'Book Now' button. Below it, a time-slot row with 'Today 2:00 PM' selected, and a cleaner profile row with a friendly avatar, the name 'Ava', 4.9 stars and '128 jobs done'. Bottom navigation: Home, Bookings, Messages, Profile. Short readable English labels only, generous spacing, deep teal and warm cream palette, crisp modern UI.
```

**中文说明**：家政保洁预约页：深青+暖米配色，服务 chips（深度清洁/厨房/浴室/洗衣），大卡片配 2 小时 $59 与 Book Now，时间段选择+保洁员 Ava 4.9 星 128 单，底部四栏导航。
## 共享单车 App：站点地图+扫码开锁 (`mobile-bike-sharing`)

![生成验证效果图](../previews/mobile-bike-sharing.png)

生成验证：✅ 2026-12-07 通过 — 生成图为共享单车 App 五步流程：地图首页（Elm & 4th / Mark St 等站点气泡标余量 12/5/8 bikes、Location on · showing stations with bikes available、空站隐藏说明）、站点详情（Elm & 4th Station、12 Bikes Available、$0.18/min、Reserve for $0.18/min、No specific bike needed — assigned when you scan QR）、扫码开锁（Reserved · Ready to unlock、QR 扫描框、Open Camera to Scan QR）、骑行中实时追踪（Ride Active · Bike #4531、08:32/1.4 km/$1.58、End Ride）、还车完成（Ride Complete!、Locked successfully、Ride Summary、Credits deducted $1.58 · Remaining $23.42、Lock failed?/Bike defective? 兜底提示），通过（小瑕疵：Ride Summary 中 Duration 一行重复出现两次）

- 风格：出行、地图、扫码
- 场景：做共享单车/城市骑行 App 的找车开锁还车流程时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a bike-sharing app around the rider's journey: a map home screen showing nearby stations, highlighting only stations with available bikes when location is shared, and hiding empty ones. Tapping a station shows the number of available bikes and the rate per minute so riders can compare by proximity, price and availability. Accepting a rate reserves a bike at that station (no need to pick a specific bike yet, and no need to be at the station to start). To unlock, the rider scans the QR code on the station hardware to prove presence; the station then assigns and unlocks a specific bike. During the ride show live time, distance and cost. To end, the rider returns the bike to a station slot, the hardware locks it and the ride stops, price is calculated and credits deducted, with clear feedback at every step (unlock success/failure, return confirmation) and graceful handling when a lock fails or a bike is defective. Clean map-first design with strong availability and price transparency.
```

**中文说明**：共享单车全流程：地图首页只显示有车站点、点站看余量与每分钟价，接受价格即预留，到站扫码开锁，骑行中显示时间里程费用，还车落锁计费扣款，全程状态反馈明确。

## 停车找位 App：地图找位+预约+扫码进出 (`mobile-parking-finder`)

![生成验证效果图](../previews/mobile-parking-finder.png)

生成验证：✅ 2026-12-08 通过 — 生成图为停车找位 App 地图首页：Driving mode 横幅（3 closest lots shown）、搜索框带语音输入、Filters/Price/Available now 筛选 chips、地图三处 P 图钉标余量与时价（12·$3/hr、22·$4/hr、8·$5/hr）、设施卡片（Downtown Plaza Parking、22 spots left、0.3 mi·5 min walk、Open 24/7、$4/hr、Reserve a slot 选日期时间、No double bookings、Reserve & Pay $8.00、Find my car view、底部 Pass 二维码入口），通过（小瑕疵：地图街道名有个别错字如 PlG9 Ave）

- 风格：停车、地图、出行
- 场景：做停车找位/预约 App，希望开车时一眼看清最近最便宜的空位时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile parking finder app: a map-first home screen showing nearby parking facilities as pins with live availability and price per hour, searchable and filterable by location, distance, price and availability; tapping a pin shows the facility card (spots left, rate, walking distance, open hours) and lets the driver reserve a slot for a date and time with no double bookings; after payment the driver gets a unique QR parking pass for entry and exit; a 'Find my car' view guides the driver back to the parked spot. Keep it driver-safe: minimal text, big touch targets, voice input for the vehicle, icons over words, and only the closest lots shown while driving. Light theme, one blue accent (#1978E5), Inter type, 8px radii, clean minimalist layout.
```

**中文说明**：停车找位 App：地图首页显示附近停车场空位与时价、可按位置距离价格筛选，点图钉看余量费率并预约时段，支付后得二维码通行证进出，另有「找回我的车」导航；驾驶场景下字少键大、可语音输入。

## 航班动态/登机牌：状态卡片+登机牌 (`mobile-flight-status`)

![生成验证效果图](../previews/mobile-flight-status.png)

生成验证：✅ 2026-12-08 通过 — 生成图为航班动态卡+登机牌：Delayed 状态 pill、LAX→JFK 航线（城市名+飞机图标+两点虚线）、计划时间划线（08:30/16:45）、实际时间变色（09:10 +40m、17:35 +50m）、Terminal T4/Gate B23（Changed from B21）/Seat 14A、登机牌（乘客 Jordan Lee、航班 AA1842、虚线撕口、条码），通过（小瑕疵：状态卡标题为 Flight Status 未直接写航班号，航班号见登机牌）

- 风格：航班、登机牌、出行
- 场景：做航班动态查询或登机牌界面，希望延误、登机口变化一眼可读时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a flight status tracker card plus a boarding pass: the status card shows the flight number, two airport codes with city names on either end of a route line with an inline SVG plane icon between two dots, and a status pill in the top-right (On Time / Delayed / Boarding / Departed). Below the route, departure and arrival times in two columns, each showing scheduled and actual time — the scheduled time gets a strikethrough and the actual time recolors when the flight is delayed. A meta row shows terminal, gate and seat; the gate value can change independently (reassigned when boarding starts). Drive all state from a single data-status attribute on the outer card so every color change keys off it. The boarding pass below is a clean card: passenger name, flight, gate, seat, date and times, a perforated dotted tear line and a scannable barcode strip. Dark-mode ready, high contrast, tabular numerals for times.
```

**中文说明**：航班动态卡+登机牌：航线两端机场代码与城市、飞机图标航线、右上状态 pill（准点/延误/登机/已出发），计划与实际时间并列（延误时计划时间划线、实际时间变色），航站楼/登机口/座位行可独立变更；下方登机牌带虚线撕口与条码，深色模式可用。

## 用药提醒 App：今日时间线+一键确认+余量追踪 (`mobile-medication-reminder`)

![生成验证效果图](../previews/mobile-medication-reminder.png)

生成验证：✅ 2026-12-08 通过 — 生成图为用药提醒 App 今日时间线：MORNING/NOON/EVENING/NIGHT 四段配色、每段药片照片+药名剂量、Take/Skip/Snooze 10min 大按钮、Taken 8:02 AM 时间戳记录、Interaction Checker（Warfarin + Aspirin 警告、Call Pharmacy Now）、照护者视图与服药日历（92% 依从、1 missed dose），通过（小瑕疵：底部服药日历日期数字行略有错位）

- 风格：用药提醒、健康、无障碍
- 场景：做用药提醒/服药管理 App，用户多为长辈或需同时管多种药时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a medication reminder app for elderly patients and caregivers managing complex regimens: the home screen is today's schedule as a timeline, color-coded by time of day (morning / noon / evening / night), each dose showing a photo of the pill for visual identification plus name and dosage. One-tap confirmation: large Take / Skip / Snooze buttons (minimum 48px targets) with a satisfying confirmation animation and timestamp logging. Medication setup asks name, dosage, photo, schedule and refill count; a refill tracker counts pills remaining, warns when low and offers a pharmacy quick-call; an interaction checker warns when a new medication conflicts with existing ones. A caregiver view shares adherence reports and missed-dose alerts; history shows an adherence calendar (taken / missed / skipped) exportable as a PDF for doctor visits. Maximum clarity, minimum cognitive load: 18px+ body type, 24px+ headings, high contrast, no thin fonts, no complex setup wizards, no social or gamification features — this is medical, not a game.
```

**中文说明**：用药提醒 App：今日时间线按早中晚夜配色、药片照片识别，一键服药/跳过/稍后（≥48px 大按钮、带时间戳记录），余量倒数+药房快捷拨打、药物相互作用警告、照护者视图与可导出 PDF 的服药日历；大字高对比、无游戏化。

## 儿童早教学习 App：拼音/数学/阅读游戏+星球按钮+家长面板 (`mobile-kids-learning`)

![生成验证效果图](../previews/mobile-kids-learning.png)

生成验证：✅ 2026-12-12 通过 — 太空吉祥物小队、星形四科目键（Math/Phonics/Spelling/Reading）、星球年级键 Grade2-5、火箭科目、Count the Planets 数学题（7个行星选 C)6 正确）、旅行日志日历+Mastery Galaxy、徽章、PIN 家长面板齐全。瑕疵：日历星期重复 Wed/Fri、日期重复；右上 Parent 标签拼写乱码 PA..DARD；Galaxy 一词被星标隔断。

- 风格：儿童早教、游戏化、太空
- 场景：给 7-11 岁孩子做拼音、数学、拼写、阅读练习 App，学起来像游戏、家长能看进度时
- 适用工具：v0、Lovable、即梦

**EN prompt（复制用）**

```
Design a fun, colorful, mobile-first kids learning app for ages 7-11, covering math, phonics, spelling, writing and reading comprehension, where learning feels like a game. Home screen: a playful mascot squad in a space setting with four big star-shaped subject buttons. Grade selector: four planet-shaped buttons for grades 2 to 5 leading to rocket-shaped subject buttons. Practice screens: math missions with space-themed quizzes (e.g. count-the-planets multiplication), phonics quizzes with read-aloud pronunciation, spelling games, sentence building and reading logs. Progress: a space travel-log calendar and a mastery galaxy chart; badges unlock rewards. Parent dashboard (password-protected) shows the same progress. Visual system: bright blue main colour with pink, sunshine yellow and grass green accents on a light lavender starry background; rounded playful fonts; every touch target big enough for small fingers; cheerful sound feedback for correct and wrong answers. Use only original mascot characters, no copyrighted characters.
```

**中文说明**：儿童早教 App：7-11 岁数学/拼音/拼写/阅读游戏化练习，星形科目键+星球年级键+火箭科目键、太空旅行日志与掌握星系进度、徽章奖励、密码保护家长面板，大按钮+圆润字体+亮蓝粉黄绿配色。

## 学生课表规划 App：今日课程+周课表+作业考试+番茄钟+成绩 (`mobile-student-planner`)

![生成验证效果图](../previews/mobile-student-planner.png)

生成验证：✅ 2026-12-12 通过 — 五屏：首页问候+Classes/Exams/Tasks Due 药丸+今日课程照片卡+Up Next+可勾选学习计划60%、日历月视图+日时间线 now-line+周一至周五课表、Activities 按 Overdue/Today/Tomorrow 分组+考试倒计时、深色番茄钟发光环24:18、Profile 统计+周专注图+科目成绩+AI Study Coach 齐全。瑕疵：月历日期乱序（Meek1、17后接9等）；Focus 屏 Pause/End 按钮重复两组；Subjects 拼作 Subjucts。

- 风格：学生规划、课表、学习
- 场景：给中学生做课表+作业+考试+专注+成绩一体化的学习规划 App 时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a student planner app for high-school students. Home: a greeting with the student's name and date, pill chips switching between Classes, Exams and Tasks Due, today's classes as photo cards with subject in coloured condensed caps, topic, time and an Up Next / Tasks Due pill, plus a tickable daily study plan with a progress bar. Calendar: a day timeline (hour grid with a now-line), a month grid, and a Monday-Friday timetable of solid coloured blocks. Activities: tasks grouped Overdue / Today / Tomorrow / This Week / Later with a progress line and subtasks, exams with countdowns and scores, clubs and events. Focus: a dark screen with a glowing ring timer (focus and break modes) that logs sessions. Profile: stats tiles, a weekly focus bar chart, subjects with letter grades and a grade calculator. An AI study coach reads the planner and proposes study blocks on the calendar. Visual system: light pale-blue UI with white cards, brand blue #1E5BFF, bright cyan #1CE3F0 for selected chips and progress, navy #14197A headings; subject names in heavy condensed caps in the subject's colour.
```

**中文说明**：学生规划 App：首页今日课程照片卡+待办药丸+可勾选学习计划、日历（日时间线/月视图/周一至周五课表）、作业按截止分组+考试倒计时与分数、深色番茄钟、成绩计算器、AI 学习教练排学习块，浅蓝底+品牌蓝+亮青。

## 医生预约挂号：选科室+医生卡+7 天时段网格 (`mobile-doctor-appointment`)

![生成验证效果图](../previews/mobile-doctor-appointment.png)

生成验证：✅ 2026-12-13 通过 — 科室下拉 Cardiology、医生卡（照片/姓名/科室/星级评分/最近可约时间）、预约弹层 7 天日历条、时段网格可约描边/已约置灰带锁、选中汇总行、Book Appointment 主按钮、保险提示与确认态 Add to calendar 齐全，蓝白大点击区。瑕疵：选了 Cardiology 后列表仍混有 Neurology/Pediatrics 医生。

- 风格：医疗、预约、挂号
- 场景：做医生预约/挂号 App，需要选科室、医生、日期时段时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an iOS doctor appointment booking app: a specialty dropdown at the top, then a doctor list of cards — photo, name, specialty, star rating and next available time. Tapping a doctor opens a booking sheet: a 7-day calendar strip, a time-slot grid where available slots are tinted and booked ones are gray, and a summary line of the selected doctor, date and time. One primary 'Book Appointment' button, an insurance note below it, and a confirmation state with Add to calendar. Professional blue and white palette, large tap targets, clear empty-day handling when no slots are free.
```

**中文说明**：医生预约 App：顶部选科室、医生卡（照片/姓名/科室/评分/最近可约时间）、7 天日历条+时段网格（可约着色、已约置灰）、选中汇总行+预约主按钮与保险提示、确认态可加入日历，专业蓝白、大点击区。

## 外卖订单追踪：地图骑手+42px 大字 ETA+四步进度 (`mobile-delivery-tracking`)

![生成验证效果图](../previews/mobile-delivery-tracking.png)

生成验证：✅ 2026-12-13 通过 — 上半扁平地图厚红框、餐厅到 Home 路线已走实线/未走虚线、骑手图标在途、大字 Arriving at 7:12pm + 红色 12 min remaining、四步进度 Confirmed/Preparing/On the way/Delivered 当前步高亮、骑手卡 JA/Jordan Alvarez/Call/Message、可折叠订单小票与 Help with this order，奶油纸+番茄红包装风。瑕疵：骑手为图标而非圆点，动效（滑行/倒计时/脉冲）静态图未呈现。

- 风格：外卖、配送追踪、地图
- 场景：做外卖/快递订单追踪页，需要地图+骑手位置+ETA 倒计时时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a food delivery order-tracking screen: the top half is a flat stylized map with a thick frame, a courier dot riding a route from restaurant to home — driven part solid, remaining part dotted; the courier dot glides forward and the ETA counts down in real time. Below the map, the answer is the biggest thing on screen in 42px type: arrival clock time on one line, minutes remaining in the brand color on the next. A four-step progress bar — Confirmed, Preparing, On the way, Delivered — with the current step pulsing; a courier card with avatar initials, name, call and message buttons; a folding order summary and a 'Help with this order' link. Loud food-packaging look: cream paper, tomato red, near-black ink, heavy rounded type, 20px corners, no glass or blur.
```

**中文说明**：外卖订单追踪页：上半扁平地图+骑手圆点沿路线滑行（已走实线、未走虚线）、42px 大字 ETA（到达时刻+剩余分钟）、四步进度条当前步脉冲、骑手卡（电话/消息）+可折叠订单小票，奶油纸+番茄红+近黑墨水的包装风大字设计。

## 心情日记 App：每日提示+情绪选择+情绪日历+趋势洞察 (`mobile-mood-journal`)

![生成验证效果图](../previews/mobile-mood-journal.png)

生成验证：✅ 2026-12-14 通过 — 三屏：首页晨间意图每日提示+Skip、表情情绪量表 Mood: Calm、标签、照片记忆与富文本、Save entry；日历月视图情绪色点+点选回读条目+7 天墨迹 streak；洞察 30 天趋势折线、常用标签、写作频率、感恩三件事与感恩罐，本地优先/加密/生物锁与无社交无广告标注齐全，暖纸+手写标题。瑕疵：日历日期重复乱序（2、5、9、18 等重复）、写作频率周行字形乱码、streak 带火焰图标略游戏化、日历屏底部 Home 仍高亮。

- 风格：心情日记、心理健康、日记
- 场景：做私密心情日记/情绪记录 App，需要每日打卡、情绪日历与趋势洞察时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a private mood journal and diary app for young adults seeking self-reflection: home opens with a time-aware daily prompt (morning intention, evening reflection, skippable), then a mood selector on a gentle emoji scale with soft animation, tags (grateful, anxious, happy…), an optional photo memory and a rich-text entry. A calendar month view shows mood-colored dots per day — tap to reread that entry — with a gentle ink-fill streak indicator. An insights tab shows mood trends over time as a line chart, most common tags and writing frequency; a gratitude section offers a daily 'three things' prompt and a gratitude jar that fills over time. Local-first with optional encrypted cloud backup, biometric lock, warm paper textures, soft ink colors, handwriting-inspired headers with a clean serif body and generous line height. No social features, no gamification of feelings, no ads, no unencrypted sync.
```

**中文说明**：心情日记 App：按时段的每日提示（晨间意图/晚间反思、可跳过）、表情情绪选择+标签+照片记忆与富文本、月历按情绪着色打点可回读、趋势折线图+常用标签+感恩罐，本地优先+加密备份+生物锁，暖纸质感+墨色+手写风标题，禁社交/禁情绪游戏化/禁广告。

## 跑步运动追踪 App：实时配速+路线回放 (`mobile-running-tracker`)

![生成验证效果图](../previews/mobile-running-tracker.png)

生成验证：✅ 2026-12-14 通过 — 三屏：Record 深色地图珊瑚橙路线+LIVE、超大 4:32 PACE/KM、Elapsed/Distance/Calories 三数、Pause/Stop 大按钮；Run Summary 路线图、每公里分段表、海拔剖面、配速曲线、成就徽章；Activities 好友动态路线缩略图+距离/配速/时长+Kudos，深黑+珊瑚橙只用于实时数据与成就。瑕疵：海拔图横轴 0 重复、Record 顶栏头像图标压住标题栏。

- 风格：运动追踪、跑步、深色、数据仪表
- 场景：做跑步 App，需要实时记录、配速分段与跑后路线回放时
- 适用工具：v0、Lovable、即梦

**EN prompt（复制用）**

```
Design a running tracker app (390x844): a Record screen with a live GPS route drawing itself on a dark map as you run, huge current pace in condensed bold numerals (Barlow Condensed style), elapsed time, distance and calories in a row below, and a big pause/stop control in the thumb zone; a run-summary screen with the full route map, per-kilometre splits table, elevation profile, pace-over-time chart and achievements badges; an Activities feed of friends' runs with route thumbnails, distance/pace/time stats and Kudos buttons that pop on tap. Deep near-black background #0D0D0F, coral-orange primary #FF5733 reserved for live data, actions and achievements only, carbon-fibre-like dark cards with razor-thin borders, Inter body text, energetic and precise like a Garmin watch face brought to life as a full app.
```

**中文说明**：跑步追踪 App：记录屏实时 GPS 路线自绘+超大当前配速数字、跑后总结含每公里分段表与海拔曲线、好友跑步动态带路线缩略图与 Kudos 点赞，深黑底+珊瑚橙只用于实时数据与成就。

## 户外徒步路线详情：三数分栏+海拔填色+路况一行 (`mobile-hiking-trail`)

![生成验证效果图](../previews/mobile-hiking-trail.png)

生成验证：✅ 2026-12-15 通过 — 全宽森林步道大图、Ridge Creek Loop 大标题+评分/难度/环线/可带狗一行，三数分栏（5.2 mi/980 ft/2h 30m），海拔填色形状+峰顶 Ridge Summit 3,120 ft+起终点海拔，路况一行警示（雨后泥泞），Start Hike 主按钮+收藏/分享圆钮，米白+森林绿。无明显瑕疵。

- 风格：徒步、户外、路线详情、地图
- 场景：做徒步/户外 App 的路线详情页，用户出门前要快速判断这条线今天能不能走时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a hiking trail detail screen that answers 'is this the right trail today' in one glance: a full-width trail photo with the trail name in 24px bold and one quiet line under it (rating, difficulty, loop type, dogs allowed); three numbers a hiker compares between trails — distance, elevation gain and estimated time — each in its own column at 20px semibold with a small label beneath; an elevation profile drawn as a filled shape (light forest green fill, darker line on top, summit named with its height, start/end elevations at the bottom corners) instead of a thin grey line; conditions collapsed to a single 44px row with a chevron that warns about the one thing that matters today (e.g. mud after rain); one 48px Start Hike primary button plus two 48px circular secondary buttons (bookmark, share). Warm ivory background, forest green (#1F5E3B) accent, outdoor photography, generous spacing, large tap targets, offline-friendly — the facts a hiker came for must never be the smallest text on the page.
```

**中文说明**：徒步路线详情页：大图+24px 粗体路线名、三数分栏（里程/爬升/用时 20px 半粗体各占一列）、海拔画成填色形状并标出峰顶高度、路况缩成一行 44px 警示条、48px 开始徒步主按钮，米白+森林绿户外配色，关键数字绝不做成最小字。

## 植物养护 App：今日待浇+一键记浇水+紧急度配色 (`mobile-plant-care`)

![生成验证效果图](../previews/mobile-plant-care.png)

生成验证：✅ 2026-12-16 通过 — 问候 Good morning, Mia+龟背竹头像，主卡龟背竹大图+Water in 2 days 倒计时圆环+Water Now 按钮，Today's care 列表按紧急度配色（Overdue 红/Due today 黄/Upcoming 绿）带时间窗，Quick actions 五项（Water/Fertilize/Repot/Prune/Mist），养护小贴士卡与 Home/Plants/Reminders/Profile 底栏齐全。无明显瑕疵。

- 风格：植物养护、提醒、生活方式、绿色
- 场景：做植物养护/浇水提醒 App，家里植物总因浇水不规律养死时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a plant care app in a fresh green and cream palette: top greeting ('Good morning, Mia') with a small leaf avatar; a hero card with a monstera photo and a circular progress ring labelled 'Water in 2 days' plus a green 'Water Now' button; below, a 'Today's care' list of plant rows — each with a small round thumbnail, plant nickname, and the next action with its time window (e.g. 'Water today, Evening') — sorted by urgency with colour coding (red overdue, yellow due today, green upcoming); one tap on a plant logs the watering and moves its next date on, and a quick-action menu offers Water, Fertilize, Repot, Prune and Mist; a plant detail page shows its schedule, a care-history timeline and a strip of growth photos over time; a calendar tab shows the next fourteen days of care. A care-tip card reads 'Care tip: Rotate plants weekly for even growth'. Bottom tab bar: Home, Plants, Reminders, Profile. Clean spacing, rounded cards, real plant photos, legible short labels — and state plainly that schedules are user-supplied, not plant diagnoses.
```

**中文说明**：植物养护 App：问候+头像、主卡大图+浇水倒计时圆环+立即浇水按钮、今日养护列表按紧急度配色排序（逾期红/今日黄/将至绿）、一键记浇水自动顺延下次日期、详情页含养护时间线与生长照片、14 天养护日历，提醒是用户自定日程而非植物诊断。

## 航班值机：选座+登机牌两屏 (`mobile-flight-checkin`)

![生成验证效果图](../previews/mobile-flight-checkin.png)

生成验证：✅ 2026-12-19 通过 — 两屏对照：值机屏含 OPEN 徽章、CKG-PVG 航程与本地时间、乘客护照已核行、3-3 五态座位图（12A 已选）与图例、行李附加项、01:47 锁座倒计时；登机牌含航司与预订号、大字机场代码、登机口/座位/舱位/日期、可扫码区与加钱包/分享。瑕疵：码区为示意图案。

- 风格：值机、登机牌、选座
- 场景：做航司 App 的在线值机流程，需要从确认乘客到登机牌的完整两屏时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile airline check-in flow as two screens. Screen 1 — Check-in: a check-in status badge and a flight summary (route, date, flight number, departure/arrival local times on a 24-hour clock with terminals); passenger rows each showing name and a 'passport checked' line; a seat map grid for the cabin (3-3 on narrow-body) with five seat states — available, selected, reserved, extra legroom, exit-row disabled — plus a legend, per-passenger seat assignment, and a 120-second hold countdown once a seat is picked; optional extras (checked bags, priority boarding) as add-on rows with prices, then one primary 'Confirm check-in' button. Screen 2 — Boarding pass: a ticket-style card with the airline wordmark and booking reference (with copy button), big airport codes with local times and a dashed route line with a plane icon and flight duration, gate, date, seat and class, and a scannable code area at the bottom; wallet ('Add to Wallet') and share buttons below. Keep the pass legible offline at the gate: high contrast, no reliance on color alone to convey seat state, and all times shown in each airport's own local time.
```

**中文说明**：航班值机两屏：值机屏（状态徽章+航程摘要+乘客护照已核行+五态座位图+120 秒锁座倒计时+行李附加项）→登机牌卡（航司+预订号可复制、大字机场代码与本地时间、登机口座位舱位、可扫码区、加钱包/分享），离线可读、不只靠颜色区分座位态。

## 健身团课预约：课表+名额+候补 (`mobile-fitness-class-booking`)

![生成验证效果图](../previews/mobile-fitness-class-booking.png)

生成验证：✅ 2026-12-19 通过 — 周课表当日屏：课包余额 6 credits、分类筛选、四节课各带教练/教室/按器械定的剩余名额（15 垫/单车满员候补 2 人/10 台核心床剩 1），满员课为 Waitlist 而非 Book，底部注明提前 1 小时取消返还课时与教练点名入口。瑕疵：选具体车位与我的预约列表未同屏。

- 风格：团课预约、课表、健身
- 场景：给健身房/瑜伽/普拉提工作室做团课预约 App，课有名额上限、要管候补和课包时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Build a fitness class booking app around a weekly timetable with a live counter on every class: each class row shows class type, coach (with photo), time, duration, room, and spots left out of capacity — capacity set by what actually limits it (15 mats, 24 bikes in four rows, 10 reformers), and for spin/Pilates let members pick a specific bike or mat spot from a room map. Filters by class type, coach and time of day; a class detail page with places left, a Book button, and a waitlist when full — when someone cancels, the first person on the waitlist is promoted automatically with a push notification, up to a cutoff (e.g. 1 hour before class), after which the spot stays open for walk-ins. Payment by drop-in, class packs (e.g. 10-class pack, 3-month expiry) or unlimited monthly membership, with a visible credit balance that drops per booking; cancellation before the cutoff returns the credit, later cancels and no-shows lose it. A 'My bookings' screen lists upcoming and past bookings with cancel and add-to-calendar actions, and coaches get a per-class check-in list with client notes (e.g. injuries). Keep booking to a few taps and never let a full class accept a booking silently.
```

**中文说明**：团课预约：周课表每节课带实时剩余名额（名额按垫子/单车/器械数定，动感单车可选具体车位），满员进候补（有人取消按序自动递补+推送，截止前 1 小时停止递补）、课包余额随订课扣减（截止前取消返还、逾期与爽约扣课时）、教练端点名表带学员备注。

## 移动优先数据分析仪表盘 (`mobile-analytics-dashboard`)

![生成验证效果图](../previews/mobile-analytics-dashboard.png)

生成验证：✅ 2026-12-29 通过 — 移动优先数据分析：手机端全宽指标卡堆叠、图表卡带横滑提示、底部四项导航，右侧对照 md 以上可折叠侧栏+12 列网格，单靛蓝强调色、坐标轴标签齐全；瑕疵桌面侧 Sun 标签贴边、手机底栏下角为直角。

- 风格：移动优先、数据分析、响应式
- 场景：手机上看数据分析，先定移动端形态、再扩展到桌面时
- 适用工具：v0、Cursor、ChatGPT

**EN prompt（复制用）**

```
Create a mobile-first analytics dashboard with shadcn/ui. On mobile: a bottom tab bar with 4 items, 56px tall, 44px minimum touch targets; stacked full-width metric cards; and horizontally scrollable chart cards with scroll-snap. On md and up: switch to a 12-column grid with a collapsible left sidebar. Palette: background #fafafa, cards #ffffff with border #e5e5e5, a single accent indigo #4f46e5 for active states and chart lines. Typography: Inter, 14px body, 24px card values. Charts must include visible axis labels at 12px #737373 and pass 4.5:1 contrast for all text.
```

**中文说明**：移动优先数据分析仪表盘：手机端 56px 底部导航、44px 最小触点、指标卡全宽堆叠、图表卡横向滚动吸附；md 以上切 12 列网格加可折叠侧栏，单靛蓝强调色，图表坐标轴 12px 标签、全文 4.5:1 对比度。

## 地图导航：全屏地图+路线卡片+ETA+可拖拽行程单 (`mobile-map-navigation`)

![生成验证效果图](../previews/mobile-map-navigation.png)

生成验证：✅ 2026-12-31 通过 — 全屏地图主路线蓝粗线+备选灰线、起终点互换搜索栏、300m 右转机动卡含车道指引与下一步、ETA 09:42/18min/6.4km、可拖拽分步行程单提示、回中与图层浮钮齐全；瑕疵转向箭头字形缺失呈方框。

- 风格：地图导航、路线规划、底部抽屉
- 场景：做出行类 App 的进行中导航页，全屏地图上要路线、ETA 与分步指引时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile turn-by-turn map navigation screen: a full-screen base map with the active route drawn as a thick accent line and the alternative route in grey; a top search bar with origin and destination fields and a swap button; a routing card showing the current maneuver (direction arrow icon, distance, street name) plus lane guidance and the next step; an ETA card with arrival time, minutes remaining and remaining distance; a draggable bottom sheet listing step-by-step directions that expands on drag; recenter and traffic-layer buttons floating on the right. Keep the map uncluttered: no more than one accent color, large touch targets, high-contrast text over the map.
```

**中文说明**：地图导航页：全屏地图上主路线粗强调色、备选路线灰色，顶部起终点可互换搜索栏，路线卡片含当前转向/车道指引/下一步，ETA 卡片给到达时间与剩余里程，底部可拖拽行程单展开看分步指引。

## 酒店预订详情：全幅图库+房型选择+价格明细+预订 CTA (`mobile-hotel-booking`)

![生成验证效果图](../previews/mobile-hotel-booking.png)

生成验证：✅ 2026-12-31 通过 — 全幅图库带 24 photos 角标、五星评分与评论数、设施 chips、日期范围与人数步进、两档房型床型/人数/每晚价/余房、价格明细小计税费服务费总价、免费取消与 Book now 齐全。

- 风格：酒店预订、房型选择、价格明细
- 场景：做酒店/民宿预订 App 的房源详情与下单页时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design a mobile hotel booking detail screen: a full-bleed photo gallery with a photo-count pill and swipe dots; hotel name, star rating and review count; amenity chips (WiFi, Pool, Breakfast, Parking); a date-range picker and guest stepper; room-type cards showing bed type, max guests, nightly price and how many rooms are left; a sticky bottom bar with the total price and a 'Book now' button; tapping it opens a checkout sheet with a price breakdown — subtotal, taxes, service fee, total — plus free-cancellation terms and a confirm button. Clean travel-app look, warm neutral palette, one accent color for price and CTA.
```

**中文说明**：酒店预订详情页：全幅图库带照片数角标，星级评分+设施 chips，日期范围与人数步进器，房型卡给床型/可住人数/每晚价/余房数，底部吸底总价+预订按钮，点开结算抽屉列小计/税费/服务费/总价与免费取消条款。
