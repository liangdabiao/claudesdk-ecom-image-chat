# EcomImageChat — 技术方案文档

## 一、项目概述

基于 **Claude Agent SDK** 构建的 AI 电商视觉创作 Web 应用。用户通过自然语言描述产品信息，AI 自动匹配 25 个电商场景模板，生成专业的图片 Prompt，并可选调用 GPT-Image-2 API 直接生成商品图片。

### 核心价值

| 对比项 | 传统方式 | EcomImageChat |
|--------|----------|---------------|
| 电商图片制作 | 设计师手工作图 + 反复沟通 | 自然语言描述 → AI 生成 Prompt/图片 |
| Prompt 撰写 | 需精通 GPT-Image-2 规则 | 25 个专业模板自动匹配 |
| 多图一致性 | 人工逐张调整 | Campaign Style Lock 自动锁定风格 |
| 详情页设计 | 设计师排版 + 反复修改 | 9 屏信息图自动生成 |

---

## 二、技能架构（核心）

### 2.1 单一技能：ecom-details-image

这是一个**超级技能**，包含完整的电商视觉创作体系：

| 维度 | 内容 |
|------|------|
| 名称 | ecom-details-image |
| 两种模式 | Brief/Prompt 模式（只出 Prompt）+ Generate 模式（调用 API 生图） |
| 模板系统 | 25 个电商场景模板（JSON 文件） |
| 生成 API | apimart.ai GPT-Image-2（异步轮询）或 OpenAI 兼容 API（同步） |
| Python 脚本 | `scripts/generate_image.py` — 统一的图片生成脚本 |
| 输出 | 图片文件（PNG/JPEG/WEBP）+ Markdown Prompt 文档 |

### 2.2 25 个场景模板

| # | 模板 | 触发词 |
|---|------|--------|
| 01 | hero-image | 白底图、主图、hero image |
| 02 | lifestyle-scene | 场景图、生活图、lifestyle |
| 03 | flat-lay | 平铺图、俯拍、flat lay |
| 04 | detail-macro | 细节图、微距、特写 |
| 05 | poster-banner | 海报、banner、促销 |
| 06 | social-media | 社交媒体、小红书、Instagram |
| 07 | ugc-style | UGC、买家秀、GRWM |
| 08 | model-showcase | 模特、人物展示 |
| 09 | before-after | 对比、前后 |
| 10 | packaging | 包装、礼盒 |
| 11 | infographic | 信息图、A+、详情页 |
| 12 | creative-concept | 创意、概念 |
| 13 | size-spec | 尺寸、规格、使用步骤 |
| 14 | multi-product | 套装、组合 |
| 15 | livestream | 直播 |
| 16 | try-on-virtual | 试穿、融入 |
| 17 | exploded-view | 拆解图、爆炸图 |
| 18 | ghost-mannequin | 隐形模特、3D服装 |
| 19 | multi-angle-grid | 多角度、网格、多色展示 |
| 20 | magazine-editorial | 杂志、封面、editorial |
| 21 | seasonal-campaign | 季节、四季、campaign |
| 22 | luxury-atmospherics | 奢华、氛围、烟雾 |
| 23 | device-mockup | 设备模型、界面、mockup |
| 24 | storefront | 店铺、门面、空间 |
| 25 | sports-campaign | 运动、健身 |

### 2.3 核心工作流

```
用户输入产品信息和图片需求
        ↓
① 判断视觉任务类型 → 匹配模板（从25个中选取）
        ↓
② 读取模板 JSON（prompt_template + variants + category_tips）
        ↓
③ 收集关键信息 → 构建视觉简报
        ↓
④ 多图任务 → 建立 Campaign Style Lock（风格一致性合同）
        ↓
⑤ 商品/营销任务 → 转化驱动力诊断（视觉/痛点/情感）
        ↓
⑥ 输出可执行 Prompt（遵循 GPT-Image-2 铁律）
        ↓
⑦ 用户要求生图 → 调用 Python 脚本 → GPT-Image-2 API
        ↓
⑧ 返回 Prompt + 生成图片路径
```

### 2.4 allowedTools 设计

```typescript
allowedTools: [
  "Skill",      // 调用自身技能（递归场景）
  "Bash",       // 关键！调用 Python 生图脚本 + 文件操作
  "Read",       // 读取模板 JSON + 参考图片路径 + .env 配置
  "Write",      // 保存 Prompt 文件 + 输出目录创建
  "Glob",       // 查找模板文件
  "Grep",       // 搜索模板内容
]
```

**Bash 是关键工具**：调用 `python3 scripts/generate_image.py` 执行图片生成。

### 2.5 图片生成脚本

```bash
# 基本用法
python3 scripts/generate_image.py --prompt "..." --size 1:1 --resolution 2k

# 使用文件 Prompt（长 Prompt 推荐）
python3 scripts/generate_image.py --prompt-file prompt.txt --output-dir generated-images/product-pdp

# 带参考产品图（提升产品一致性）
python3 scripts/generate_image.py --prompt-file prompt.txt --image data/product.jpg --size 2:3

# 支持的参数
--prompt / --prompt-file   # Prompt 输入方式
--output-dir               # 输出目录，默认 generated-images/
--size                     # 14种比例：1:1, 16:9, 2:3, 4:5 等
--resolution               # 1k / 2k（默认） / 4k
--image                    # 参考产品图片路径
--format                   # png（默认） / jpeg / webp
--poll-interval            # 异步轮询间隔（默认5s）
--timeout                  # 异步超时（默认180s）
```

### 2.6 环境变量（图片生成 API）

```env
# 方案 A：apimart.ai（GPT-Image-2，异步轮询）
IMG_BASE_URL=https://api.apimart.ai/v1
IMG_MODEL=gpt-image-2
IMG_API_KEY=your-api-key

# 方案 B：OpenAI 兼容 API（同步模式）
# IMG_BASE_URL=https://api.openai.com/v1
# IMG_MODEL=gpt-image-1.5
# IMG_API_KEY=your-openai-api-key
```

---

## 三、系统架构

### 3.1 整体架构图

```
┌──────────────────────────────────────────────────────────────┐
│                     用户浏览器 (React)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ 图片画廊     │  │  对话主区域   │  │  Prompt预览面板  │   │
│  │ (左侧 280px) │  │  (中间 flex)  │  │ (右侧 220px)    │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
└────────────────────────┬─────────────────────────────────────┘
                         │ WebSocket + REST API
┌────────────────────────┴─────────────────────────────────────┐
│                  Express Server (port 3006)                    │
│  ┌──────────┐  ┌───────────────┐  ┌──────────────────────┐  │
│  │ REST API │  │ WebSocket Hub │  │ AgentSession (SDK)    │  │
│  │ /api/*   │  │ /ws           │  │ query() + MessageQueue│  │
│  └──────────┘  └───────────────┘  └──────────────────────┘  │
└────────────────────────┬─────────────────────────────────────┘
                         │ Claude Agent SDK
┌────────────────────────┴─────────────────────────────────────┐
│             Claude AI + ecom-details-image Skill              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  25 Templates (JSON) → Prompt 构建                      │  │
│  │  Python 脚本 (Bash) → 图片生成                           │  │
│  │  GPT-Image-2 API → 实际图片输出                          │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端 | React 18 + Tailwind CSS 4 + Vite 6 | 同系列项目统一技术栈 |
| 后端 | Express + WebSocket (ws) | 实时双向通信 |
| AI | Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`) | `query()` + MessageQueue 模式 |
| 图片生成 | GPT-Image-2 (apimart.ai) / OpenAI 兼容 API | Python 脚本调用 |
| 模板 | 25 个 JSON 场景模板 | references/templates/ |

---

## 四、后端设计

### 4.1 server/agent-client.ts

```typescript
allowedTools: ["Skill", "Bash", "Read", "Write", "Glob", "Grep"],

systemPrompt: `你是 EcomImageChat，一个专业的 AI 电商视觉创作助手。

你拥有 1 个超级技能：

ecom-details-image — 电商视觉创作引擎
- 25 个专业电商场景模板（白底主图、场景图、信息图等）
- GPT-Image-2 Prompt 铁律（hex颜色、数字占比、显式留白、否定清单）
- Campaign Style Lock 多图风格一致性系统
- 转化驱动力诊断（视觉/痛点/情感）
- 完整 PDP 详情页图片序列（5主图 + 7-9详情图）

两种模式：
- Brief/Prompt 模式：只输出 Prompt，不调用生图 API
- Generate 模式：用户明确要求「生图、生成图片、出图」时，调用 Python 脚本

工作原则：
1. 匹配正确的场景模板，基于模板 prompt_template 构建 Prompt
2. 遵守 GPT-Image-2 铁律：hex颜色、数字占比、显式留白、否定清单
3. 多图任务必须先建立 Campaign Style Lock
4. 商品/营销任务必须做转化驱动力诊断
5. 详情页图片必须是电商信息图格式（E-commerce infographic 开头）
6. 用中文回复用户

生图脚本位置：.claude/skills/ecom-details-image/scripts/generate_image.py
模板位置：.claude/skills/ecom-details-image/references/templates/
生图配置：.claude/skills/ecom-details-image/.env`,

maxTurns: 60,
permissionMode: "bypassPermissions",
```

### 4.2 server/index.ts

端口 `3006`，关键路由：

| 路由 | 方法 | 功能 |
|------|------|------|
| `/ws` | WebSocket | 实时双向通信 |
| `/api/upload` | POST | 文件上传（支持 .jpg, .jpeg, .png, .webp, .gif, .txt, .md） |
| `/api/images` | GET | 生成图片文件树（扫描 generated-images/） |
| `/api/sessions` | GET | 活跃会话列表 |
| `/api/health` | GET | 健康检查 + 环境变量状态 |
| `/generated-images/*` | Static | 生成图片静态服务 |

### 4.3 文件上传支持

| 格式 | 用途 |
|------|------|
| .jpg/.jpeg/.png/.webp/.gif | 产品参考图片（传入 `--image` 参数提升一致性） |
| .txt/.md | Prompt 文件、产品描述 |

### 4.4 图片目录扫描

扫描 `generated-images/` 目录，支持子目录（按产品 slug 组织的图片包）。

---

## 五、前端设计

### 5.1 三栏布局

```
┌──────────────┬──────────────────────────┬──────────────┐
│  图片画廊     │        对话主区域          │ Prompt 面板  │
│  (280px)     │        (flex-1)           │ (220px)      │
│             │                          │             │
│ 📁 product/ │  🟣 EcomImageChat        │ ✅ Bash      │
│  🖼 hero.png│                          │ ✅ Write     │
│  🖼 detail  │  [AI消息 / 工具调用卡片]   │ ⏳ Python    │
│ 📁 pdp/     │                          │             │
│  🖼 img1    │                          │             │
│             │                          │             │
│ ┌─────────┐│                          │             │
│ │图片预览  ││  ─────────────────────── │             │
│ │(底部展开)││  📎 [输入框] [发送]       │             │
│ └─────────┘│                          │             │
└──────────────┴──────────────────────────┴──────────────┘
```

### 5.2 欢迎页模板

4 个快速启动模板：

| 模板 | 图标 | Prompt |
|------|------|--------|
| 商品主图 | 🖼 | 「帮我设计一款产品的白底主图」 |
| PDP详情页 | 📋 | 「帮我生成完整的电商详情页图片」 |
| 社媒图 | 📱 | 「帮我做一组小红书风格的产品图」 |
| 批量生图 | 🚀 | 「帮我生成一组营销图片」 |

### 5.3 图片画廊特殊处理

左侧边栏展示生成的图片，与纯文本报告不同：
- **图片文件**显示缩略图预览（`<img>` 标签而非 `<pre>` 文本）
- 点击图片在底部面板中放大预览
- 支持 PNG、JPEG、WEBP 格式

### 5.4 配色方案

采用 **紫色系** 主题（呼应 AI 创意工具的定位）：

- 主色调: `purple-600` / `purple-500`
- 发送按钮: `bg-purple-600 hover:bg-purple-500`
- Focus ring: `focus:ring-purple-500`

---

## 六、与已有项目的差异对比

| 特性 | data-chat | seedance | stock | amazon | **ecom-image** |
|------|-----------|----------|-------|--------|----------------|
| 端口 | 3002 | 3003 | 3004 | 3005 | **3006** |
| 技能数 | 1 | 1 | 7 | 5 | **1（超级技能）** |
| Bash工具 | ✅ | ❌ | ❌ | ✅ | **✅（Python脚本生图）** |
| 外部API | ❌ | ❌ | ❌ | Sorftime MCP | **GPT-Image-2** |
| 输出格式 | 文本 | 脚本文档 | Markdown | MD+HTML+CSV | **PNG/JPEG图片** |
| 文件上传 | txt/md | txt/md | pdf/xlsx | csv/xlsx | **jpg/png/webp/gif** |
| 左侧边栏 | 文件树 | 文件列表 | 报告树 | 报告树 | **图片画廊+缩略图** |
| 预览方式 | 文本预览 | 文本预览 | 文本预览 | 文本预览 | **图片预览** |
| 配色 | 蓝色 | 紫色 | 绿色 | 橙色 | **紫色** |

**核心差异**：
1. 唯一输出**真实图片文件**的项目（其他项目都是文本/报告）
2. 左侧边栏需要**图片缩略图**而非纯文件名
3. 文件上传支持**图片格式**（作为参考产品图传入 `--image`）
4. 静态文件服务 `/generated-images/*` 返回的是图片而非文本

---

## 七、项目结构

```
ecom-image-chat/
├── .claude/skills/
│   └── ecom-details-image/         # AI 电商视觉创作技能
│       ├── SKILL.md                 # 技能定义（完整 Prompt 工程体系）
│       ├── .env                     # 图片生成 API 配置
│       ├── scripts/
│       │   └── generate_image.py    # 统一图片生成脚本
│       └── references/
│           └── templates/           # 25 个场景模板 (JSON)
├── server/
│   ├── index.ts                     # Express + WebSocket (port 3006)
│   ├── agent-client.ts              # SDK 封装 + systemPrompt
│   ├── message-queue.ts             # 异步消息队列（生成对象格式）
│   └── logger.ts                    # 文件日志
├── src/
│   ├── App.tsx                      # 三栏布局（图片画廊+对话+工具日志）
│   ├── types.ts                     # TypeScript 类型定义
│   └── hooks/
│       ├── useWebSocket.ts          # WebSocket 连接管理
│       └── useFileUpload.ts         # 文件上传管理（支持图片格式）
├── generated-images/                # 生成图片输出目录（自动创建）
├── uploads/                         # 上传目录（自动创建）
├── package.json
├── tsconfig.json / tsconfig.server.json
├── vite.config.ts                   # 代理 → localhost:3006
├── .env                             # Claude API + 图片 API 配置
└── README.md
```

---

## 八、实施步骤

1. **创建项目骨架** — package.json, tsconfig, vite.config, tailwind, .env
2. **创建后端** — server/ 目录（agent-client.ts 定制 systemPrompt + allowedTools）
3. **创建前端** — src/ 目录（三栏布局，紫色主题，图片画廊+缩略图预览）
4. **部署 Skills** — 复制 ecom-details-image/ 全部内容到 `.claude/skills/`
5. **安装依赖并验证** — npm install + npm run build + 端到端测试

---

## 九、注意事项

1. **图片 API Key**：需要 apimart.ai 或 OpenAI 兼容的图片生成 API Key，配置在 `.claude/skills/ecom-details-image/.env`
2. **Python 环境**：图片生成脚本需要 Python 3，确保运行环境已安装
3. **图片文件服务**：`/generated-images/*` 静态服务需要正确配置 MIME 类型
4. **大文件处理**：4K 图片可能较大（>10MB），上传和预览需考虑性能
5. **异步轮询**：apimart.ai 是异步 API，单张图可能需要 15-30 秒，整套 PDP 图片可能需要数分钟
6. **MessageQueue 格式**：使用 amazon-chat 中修复的对象格式 `{ type: "user", message: { role: "user", content } }`，避免 SDK 崩溃
