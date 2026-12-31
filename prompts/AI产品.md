# AI产品

## AI 聊天助手界面 (`ai-chat-app`)

- 风格：极简 / 对话 / 浅色
- 场景：AI 聊天/智能助手产品界面
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an AI chat assistant interface: centered conversation column (max-width 760px), clean message bubbles with the assistant's answers in plain text blocks, suggestion chips above the input, a floating rounded input box with attach and send buttons, left sidebar with chat history, subtle typing indicator, light theme with one violet accent, calm and focused like ChatGPT/Claude, no clutter.
```

**中文说明**：AI 聊天界面：居中对话列、建议 chips、悬浮圆角输入框、左侧历史列表、紫色点缀，ChatGPT/Claude 式 calm 极简。

## AI 绘图工具界面 (`ai-image-tool`)

- 风格：深色 / 画布 / 工具栏
- 场景：AI 图片生成/编辑工具
- 适用工具：v0、Cursor

**EN prompt（复制用）**

```
Create an AI image generation tool UI: dark editor theme, large central canvas with the generated image, left toolbar (generate, inpaint, upscale, variations), right panel with prompt textarea, model selector, aspect-ratio and style preset chips, bottom filmstrip of generation history, purple-blue accent glow on the primary Generate button, professional creative-tool feel like Midjourney/Leonardo.
```

**中文说明**：AI 绘图工具：深色编辑器、中央大画布、左工具栏、右提示词+模型+比例+风格面板、底部历史胶片条，生成按钮紫蓝光效。
## AI 智能体工作流画布 (`ai-agent-workflow-canvas`)

![生成验证效果图](../previews/ai-agent-workflow-canvas.png)

生成验证：✅ 2026-12-01 通过 — 生成图为 AI 智能体工作流画布：点状网格画布、Manual Trigger（done）→ Research Agent（running）→ IF Condition、Agent 节点下挂 Chat Model（GPT-5）/Memory/Tools 三个子节点、Human Approval 审批节点（paused，Approve/Reject）、Write to Database 动作节点、右侧执行日志（每步输入输出）、小地图+缩放控件+Test workflow 按钮，通过（小瑕疵：图例一行文字误作『animated toots』应为 dots）

- 风格：工作流画布、节点编辑器、智能体
- 场景：做 n8n 风格的 AI 智能体工作流搭建器、节点连线画布界面时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an AI agent workflow builder with a node-based canvas: a large dotted-grid canvas where users drag nodes and connect them with curved edges — Trigger nodes (manual, webhook, schedule, new email) start a flow, Action nodes call models or apps, Logic nodes (IF, Switch, Filter) branch the path, and AI Agent nodes let an LLM plan and call tools. Each AI Agent node shows its sub-nodes underneath: a Chat Model (provider + model picker), an optional Memory node (session-based), and one or more Tool nodes (web search, calculator, email, database). Canvas interactions: pan by dragging empty space, zoom around the pointer, minimap with a draggable viewport box, snap-to-grid, multi-select and group. Running state: each node shows live status (idle / running / done / error) with animated data dots travelling along active edges, plus a side execution log panel listing each step's input and output. Safety: insert a human approval step before any node that sends a message, writes to a database, deletes data or spends money; the run pauses there until approved. Clean light theme, one accent colour for the active path, monospace labels for node types, zoom controls and a 'Test workflow' button in the top bar.
```

**中文说明**：AI 智能体工作流画布：触发器/动作/逻辑/AI Agent 节点拖拽连线（Agent 节点下挂模型+记忆+工具子节点），平移缩放+小地图+吸附网格，运行时节点亮状态、数据点沿连线流动、侧栏执行日志，凡发消息/写库/删除/花钱的节点前必须插人工审批。
## AI 语音助手：四态波形+实时转写 (`ai-voice-assistant`)

![生成验证动效 GIF](../previews/ai-voice-assistant.gif)

生成验证：✅ 2026-12-07 通过 — 生成图为 AI 语音助手屏：Listening 大字配青色波形、逐词转写日志（weath— 划线纠正为 weather）、点亮的麦克风按钮（Listening... Mic On）、Mute 开关、Speed 0.75x–1.5x 滑杆、End Session 红按钮、文字输入框、麦克风权限说明、Session Summary 汇总栏与 Reduced Motion 注释；GIF（5 秒循环，40 帧，取自真实生成视频前 5 秒）呈现波形持续起伏变化、转写末行逐词打出（t=1 时 You: tomorro、t=4 时已完整为 tomorrow— will it rain?），静态机位无推近，t=1 与 t=4 两帧帧差均值 3.96、6.2% 像素变化，通过（小瑕疵：视频画面为比效果图更紧的裁切，底部 Session Summary 与 Reduced Motion 行被截掉；视频中 Speed 芯片显示 1.5x Normal，效果图为 1.0x Normal）

- 风格：语音助手、波形、对话
- 场景：做 AI 语音对话界面，希望听着/想着/说着三种状态一眼分清时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an AI voice assistant screen: a large state word (Idle, Listening, Thinking, Speaking) beside a waveform that moves only while it is listening or the assistant is speaking aloud; a transcript log that fills word by word as speech is recognised, so mistakes can be caught and followed in noisy places. The microphone button lights up unmistakably while listening; Mute keeps the reply on screen but still; a speed control sets the speaking rate from 0.75x to 1.5x; an End session button sits in the same place as Start. Support barge-in: speaking while the assistant talks stops its audio immediately. Ask for microphone access only when the user taps the button, explain why first, and show how to allow it if denied; always keep a text input available as an alternative. The waveform is decorative and hidden from assistive technology — the state word and one polite status line carry the meaning; under reduced motion the waveform stops and each line appears whole. When the session ends, show a short summary of turns, length and words.
```

**中文说明**：AI 语音助手屏：Idle/Listening/Thinking/Speaking 四态大字+波形（只在聆听与说话时动）、实时逐词转写可纠错，麦克风按钮点亮态明显、可随时打断插话、支持静音与 0.75–1.5 倍语速；仅在点按时请求麦克风权限、始终保留文字输入，减动效时波形静止整行显示。

## AI 创意工作室（图/视频双模式生成台） (`ai-creative-studio`)

![生成验证效果图](../previews/ai-creative-studio.png)

生成验证：✅ 2026-12-26 通过 — AI 创意工作室：深色左侧栏（创作/历史/收藏/设置）、图/视频双模式切换、提示词框+模型/比例分辨率/时长选择、生成按钮旁预估费用 $0.71、参考图上传、右侧结果卡与底部历史条；瑕疵结果卡为色块占位、无悬停操作同屏。

- 风格：创意工作室 / 生图生视频 / 多模型
- 场景：做 AI 图片+视频双模式生成工作台（多模型切换、按次计费、生成历史）时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Build a polished web app: an AI creative studio for generating images and videos from multiple AI models — a professional creative tool that feels like a real product, not a demo. One unified workspace with two primary modes, Image and Video, switchable without leaving the main page. Layout: a dark, premium creative-tool aesthetic; a compact left sidebar (Create, Generations, Favorites, Settings) with a configurable studio name and simple original logo; a large central generation workspace; a right-side or bottom results area. Image mode: a large prompt input, model selector, aspect ratio selector, resolution selector, number of outputs and a Generate button. Video mode: prompt input, model selector, optional image upload/reference area, duration, resolution, aspect ratio and Generate. Show the estimated cost near the Generate button based on the selected model and duration (for example '5 seconds · 1080p · Estimated cost: $0.71'). Results: a polished generation area where each generation lands as a card with hover actions to make variations, upscale or like, a copy-prompt button with success confirmation, native playback controls for videos, and a detail view showing the prompt and settings used. A Generations page displays previous image and video generations in a visual grid with a history strip for quick re-load, and skeleton tiles while images render. Include empty and error states that guide the next action. Do not connect to any real AI API yet; structure the app so a real image/video API can be connected later without rebuilding the UI.
```

**中文说明**：AI 创意工作室：图/视频双模式同一工作台切换，深色专业质感，左侧栏（创作/历史/收藏/设置），提示词+模型/比例/分辨率/数量选择，生成按钮旁按模型与时长显示预估费用，结果卡片可变体/放大/收藏/复制提示词，历史网格+骨架屏加载态。

## AI 提示词工作台：变量插值+多模型并排对比+测试集评分 (`ai-prompt-playground`)

![生成验证效果图](../previews/ai-prompt-playground.png)

生成验证：✅ 2026-12-30 通过 — AI 提示词工作台：左侧编辑器 {{变量}} 可见并自动识别 4 个变量，GPT/Claude/Gemini 三模型并排各带温度、token 与耗时，下方测试集 24 例通过率表标出优胜版，Run 按钮带 Cmd+Enter。

- 风格：提示词调试、多模型对比、变量插值
- 场景：调试提示词、想让同一输入在多个模型或版本上并排跑、并用测试集打分时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an AI prompt playground / prompt testing workbench: a left panel with a Monaco-style prompt editor where {{variable}} placeholders are highlighted and auto-generate fillable input fields; a model bar to pick up to 4 models (OpenAI, Anthropic, Gemini) with temperature and max-token sliders per panel; one Run button (Cmd+Enter) that streams all variants side by side, each showing its response plus token usage and latency; a test-suite mode that runs every variant against a dataset and scores pass/fail in a results table below; a version history rail on the side so a winning variant can be saved. Dark developer-tool aesthetic, JetBrains Mono for code, dense but calm layout, one accent color.
```

**中文说明**：AI 提示词工作台：左侧编辑器里 {{变量}} 高亮并自动生成填写框，可选最多 4 个模型并排流式跑同一输入、各带 token 与耗时，测试集模式批量打分出通过率表，侧栏留版本历史可保存优胜版。

## AI 角色聊天：角色卡片墙+聊天中换人设+逐角色会话记录 (`ai-character-chat`)

![生成验证效果图](../previews/ai-character-chat.png)

生成验证：✅ 2026-12-31 通过 — 角色卡片墙三人设（头像/简介/标签/开场白）、聊天中换人设不断线、AI 回复带 Inspired by Mira 标注、用户气泡右置、快捷回复 chips 齐全；瑕疵切换图标字形缺失。

- 风格：角色聊天、人设切换、对话
- 场景：做 AI 角色/人设聊天 App，首页选角色、聊天中可换人设且历史不断线时
- 适用工具：v0、Lovable、Cursor

**EN prompt（复制用）**

```
Design an AI character chat app: a home screen with a 'Choose a Persona' grid of character cards — each with an avatar, name, one-line bio, personality tags and a greeting that hooks; tapping a card opens a WhatsApp-style chat (user bubbles on the right, AI on the left) where the AI always replies in that persona's voice; a persona switcher in the header lets the user change persona mid-conversation without losing history; every AI message carries a small 'Inspired by [Persona]' transparency label. Warm, minimal design, one accent color, generous message spacing, quick-reply chips under the first greeting.
```

**中文说明**：AI 角色聊天：首页角色卡片墙（头像/一句话简介/人设标签/开场白），点进 WhatsApp 式聊天、AI 始终用该人设口吻回复，顶栏可中途换人设不断线，每条 AI 回复带「Inspired by 人设」小标注。
