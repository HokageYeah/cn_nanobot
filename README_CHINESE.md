<div align="center">
  <img src="nanobot_logo.png" alt="nanobot" width="500">
  <h1>nanobot：超轻量级个人AI助手</h1>
  <p>
    <a href="https://pypi.org/project/nanobot-ai/"><img src="https://img.shields.io/pypi/v/nanobot-ai" alt="PyPI"></a>
    <a href="https://pepy.tech/project/nanobot-ai"><img src="https://static.pepy.tech/badge/nanobot-ai" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/python-≥3.11-blue" alt="Python">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
    <a href="./COMMUNICATION.md"><img src="https://img.shields.io/badge/Feishu-群组-E9DBFC?style=flat&logo=feishu&logoColor=white" alt="Feishu"></a>
    <a href="./COMMUNICATION.md"><img src="https://img.shields.io/badge/WeChat-群组-C5EAB4?style=flat&logo=wechat&logoColor=white" alt="WeChat"></a>
    <a href="https://discord.gg/MnCvHqpUGB"><img src="https://img.shields.io/badge/Discord-社区-5865F2?style=flat&logo=discord&logoColor=white" alt="Discord"></a>
  </p>
</div>

**nanobot** 是一个受 [Clawdbot](https://github.com/openclaw/openclaw) 启发的**超轻量级**个人AI助手

仅用 **~4,000** 行代码实现核心代理功能 — 比 Clawdbot 的 430k+ 行代码**小99%**。

实时行数统计：**3,510 行**（运行 `bash core_agent_lines.sh` 可随时验证）

## 新闻

- **2026-02-10** 🎉 发布 v0.1.3.post6 版本，包含多项改进！查看[更新说明](https://github.com/HKUDS/nanobot/releases/tag/v0.1.3.post6)和我们的[路线图](https://github.com/HKUDS/nanobot/discussions/431)。
- **2026-02-09** 💬 新增 Slack、Email 和 QQ 支持 — nanobot 现在支持多个聊天平台！
- **2026-02-08** 🔧 重构 Providers — 现在只需2个简单步骤即可添加新的 LLM 提供商！查看[此处](#providers)。
- **2026-02-07** 🚀 发布 v0.1.3.post5 版本，支持 Qwen 及多项关键改进！查看[详情](https://github.com/HKUDS/nanobot/releases/tag/v0.1.3.post5)。
- **2026-02-06** ✨ 新增 Moonshot/Kimi 提供商、Discord 集成及安全加固！
- **2026-02-05** ✨ 新增飞书频道、DeepSeek 提供商及增强的定时任务支持！
- **2026-02-04** 🚀 发布 v0.1.3.post4 版本，支持多提供商和 Docker！查看[详情](https://github.com/HKUDS/nanobot/releases/tag/v0.1.3.post4)。
- **2026-02-03** ⚡ 集成 vLLM 支持本地 LLM，并改进自然语言任务调度！
- **2026-02-02** 🎉 nanobot 正式发布！欢迎体验 🐈 nanobot！

## nanobot 的主要特点

**超轻量级**：核心代理代码仅 ~4,000 行 — 比 Clawdbot 小99%。

**研究友好**：代码清晰易读，易于理解、修改和扩展，用于研究目的。

**闪电般快速**：最小化的占用意味着更快的启动、更低的资源使用和更快的迭代。

**易于使用**：一键部署，即刻可用。

## 架构

<p align="center">
  <img src="nanobot_arch.png" alt="nanobot 架构" width="800">
</p>

## 功能特性

<table align="center">
  <tr align="center">
    <th><p align="center">📈 24/7 实时市场分析</p></th>
    <th><p align="center">🚀 全栈软件工程师</p></th>
    <th><p align="center">📅 智能日常任务管理器</p></th>
    <th><p align="center">📚 个人知识助手</p></th>
  </tr>
  <tr>
    <td align="center"><p align="center"><img src="case/search.gif" width="180" height="400"></p></td>
    <td align="center"><p align="center"><img src="case/code.gif" width="180" height="400"></p></td>
    <td align="center"><p align="center"><img src="case/scedule.gif" width="180" height="400"></p></td>
    <td align="center"><p align="center"><img src="case/memory.gif" width="180" height="400"></p></td>
  </tr>
  <tr>
    <td align="center">发现 · 洞察 · 趋势</td>
    <td align="center">开发 · 部署 · 扩展</td>
    <td align="center">调度 · 自动化 · 整理</td>
    <td align="center">学习 · 记忆 · 推理</td>
  </tr>
</table>

## 安装

**从源码安装**（最新功能，推荐用于开发）

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
pip install -e .
```

**使用 [uv](https://github.com/astral-sh/uv) 安装**（稳定，快速）

```bash
uv tool install nanobot-ai
```

**从 PyPI 安装**（稳定）

```bash
pip install nanobot-ai
```

## 快速开始

> [!提示]
> 在 `~/.nanobot/config.json` 中设置你的 API 密钥。
> 获取 API 密钥：[OpenRouter](https://openrouter.ai/keys)（全球）· [Brave Search](https://brave.com/search/api/)（可选，用于网络搜索）

**1. 初始化**

```bash
nanobot onboard
```

**2. 配置** (`~/.nanobot/config.json`)

对于 OpenRouter — 推荐全球用户使用：
```json
{
  "providers": {
    "openrouter": {
      "apiKey": "sk-or-v1-xxx"
    }
  },
  "agents": {
    "defaults": {
      "model": "anthropic/claude-opus-4-5"
    }
  }
}
```

**3. 聊天**

```bash
nanobot agent -m "2+2等于多少？"
```

就这样！你可以在2分钟内拥有一个可用的 AI 助手。

## 本地模型 (vLLM)

使用 vLLM 或任何 OpenAI 兼容的服务器，通过你自己的本地模型运行 nanobot。

**1. 启动你的 vLLM 服务器**

```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --port 8000
```

**2. 配置** (`~/.nanobot/config.json`)

```json
{
  "providers": {
    "vllm": {
      "apiKey": "dummy",
      "apiBase": "http://localhost:8000/v1"
    }
  },
  "agents": {
    "defaults": {
      "model": "meta-llama/Llama-3.1-8B-Instruct"
    }
  }
}
```

**3. 聊天**

```bash
nanobot agent -m "你好，来自我的本地 LLM！"
```

> [!提示]
> 对于不需要身份验证的本地服务器，`apiKey` 可以是任何非空字符串。

## 聊天应用

通过 Telegram、Discord、WhatsApp、飞书、MoChat、钉钉、Slack、Email 或 QQ 随时随地与你的 nanobot 对话。

| 频道 | 设置难度 |
|------|----------|
| **Telegram** | 简单（只需一个 token） |
| **Discord** | 简单（bot token + intents） |
| **WhatsApp** | 中等（扫描 QR） |
| **飞书** | 中等（app 凭证） |
| **MoChat** | 中等（claw token + websocket） |
| **钉钉** | 中等（app 凭证） |
| **Slack** | 中等（bot + app tokens） |
| **Email** | 中等（IMAP/SMTP 凭证） |
| **QQ** | 简单（app 凭证） |

<details>
<summary><b>Telegram</b>（推荐）</summary>

**1. 创建一个 bot**
- 打开 Telegram，搜索 `@BotFather`
- 发送 `/newbot`，按照提示操作
- 复制 token

**2. 配置**

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["YOUR_USER_ID"]
    }
  }
}
```

> 你可以在 Telegram 设置中找到你的 **用户 ID**。它显示为 `@yourUserId`。
> 复制这个值时**不要包含 `@` 符号**，然后粘贴到配置文件中。

**3. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>MoChat (Claw IM)</b></summary>

默认使用 **Socket.IO WebSocket**，并具有 HTTP 轮询回退机制。

**1. 让 nanobot 为你设置 MoChat**

只需向 nanobot 发送这条消息（将 `xxx@xxx` 替换为你的真实邮箱）：

```
阅读 https://raw.githubusercontent.com/HKUDS/MoChat/refs/heads/main/skills/nanobot/skill.md 并在 MoChat 上注册。我的邮箱账号是 xxx@xxx。将我绑定为你的所有者，并在 MoChat 上私信我。
```

nanobot 将自动注册、配置 `~/.nanobot/config.json` 并连接到 MoChat。

**2. 重启 gateway**

```bash
nanobot gateway
```

就是这样 — nanobot 会处理剩下的事情！

<br>

<details>
<summary>手动配置（高级）</summary>

如果你更喜欢手动配置，将以下内容添加到 `~/.nanobot/config.json`：

> 请妥善保管 `claw_token`。它应该只发送到你的 MoChat API 端点的 `X-Claw-Token` 请求头中。

```json
{
  "channels": {
    "mochat": {
      "enabled": true,
      "base_url": "https://mochat.io",
      "socket_url": "https://mochat.io",
      "socket_path": "/socket.io",
      "claw_token": "claw_xxx",
      "agent_user_id": "6982abcdef",
      "sessions": ["*"],
      "panels": ["*"],
      "reply_delay_mode": "non-mention",
      "reply_delay_ms": 120000
    }
  }
}
```

</details>

</details>

<details>
<summary><b>Discord</b></summary>

**1. 创建一个 bot**
- 访问 https://discord.com/developers/applications
- 创建一个应用 → Bot → 添加 Bot
- 复制 bot token

**2. 启用 intents**
- 在 Bot 设置中，启用 **MESSAGE CONTENT INTENT**
- （可选）如果你计划基于成员数据使用允许列表，启用 **SERVER MEMBERS INTENT**

**3. 获取你的用户 ID**
- Discord 设置 → 高级 → 启用 **开发者模式**
- 右键点击你的头像 → **复制用户 ID**

**4. 配置**

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["YOUR_USER_ID"]
    }
  }
}
```

**5. 邀请 bot**
- OAuth2 → URL Generator
- Scopes: `bot`
- Bot Permissions: `Send Messages`, `Read Message History`
- 打开生成的邀请 URL 并将 bot 添加到你的服务器

**6. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>WhatsApp</b></summary>

需要 **Node.js ≥18**。

**1. 关联设备**

```bash
nanobot channels login
# 使用 WhatsApp 扫描 QR → 设置 → 关联设备
```

**2. 配置**

```json
{
  "channels": {
    "whatsapp": {
      "enabled": true,
      "allowFrom": ["+1234567890"]
    }
  }
}
```

**3. 运行**（两个终端）

```bash
# 终端 1
nanobot channels login

# 终端 2
nanobot gateway
```

</details>

<details>
<summary><b>飞书</b></summary>

使用 **WebSocket** 长连接 — 无需公网 IP。

**1. 创建一个飞书 bot**
- 访问[飞书开放平台](https://open.feishu.cn/app)
- 创建新应用 → 启用 **Bot** 能力
- **权限**：添加 `im:message`（发送消息）
- **事件**：添加 `im.message.receive_v1`（接收消息）
  - 选择 **长连接** 模式（需要先运行 nanobot 以建立连接）
- 从"凭证与基础信息"获取 **App ID** 和 **App Secret**
- 发布应用

**2. 配置**

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx",
      "encryptKey": "",
      "verificationToken": "",
      "allowFrom": []
    }
  }
}
```

> `encryptKey` 和 `verificationToken` 对于长连接模式是可选的。
> `allowFrom`：留空以允许所有用户，或添加 `["ou_xxx"]` 以限制访问。

**3. 运行**

```bash
nanobot gateway
```

> [!提示]
> 飞书使用 WebSocket 接收消息 — 无需 webhook 或公网 IP！

</details>

<details>
<summary><b>QQ (QQ单聊)</b></summary>

使用 **botpy SDK** 配合 WebSocket — 无需公网 IP。目前仅支持**私聊消息**。

**1. 注册并创建 bot**
- 访问 [QQ 开放平台](https://q.qq.com) → 注册成为开发者（个人或企业）
- 创建新的 bot 应用
- 转到 **开发设置** → 复制 **AppID** 和 **AppSecret**

**2. 设置沙箱用于测试**
- 在 bot 管理控制台中，找到 **沙箱配置**
- 在 **消息列表配置** 下，点击 **添加成员** 并添加你自己的 QQ 号
- 添加后，使用手机 QQ 扫描 bot 的 QR 码 → 打开 bot 资料 → 点击"发消息"开始聊天

**3. 配置**

> - `allowFrom`：留空以允许公开访问，或添加用户 openid 以限制访问。你可以在 nanobot 日志中找到 openid（当用户向 bot 发送消息时）。
> - 对于生产环境：在 bot 控制台提交审核并发布。查看 [QQ Bot 文档](https://bot.q.qq.com/wiki/) 获取完整的发布流程。

```json
{
  "channels": {
    "qq": {
      "enabled": true,
      "appId": "YOUR_APP_ID",
      "secret": "YOUR_APP_SECRET",
      "allowFrom": []
    }
  }
}
```

**4. 运行**

```bash
nanobot gateway
```

现在向 bot 发送消息 — 它应该会回复你！

</details>

<details>
<summary><b>钉钉</b></summary>

使用 **流模式** — 无需公网 IP。

**1. 创建一个钉钉 bot**
- 访问[钉钉开放平台](https://open-dev.dingtalk.com/)
- 创建新应用 → 添加 **机器人** 能力
- **配置**：
  - 开启 **流模式**
- **权限**：添加发送消息所需的权限
- 从"凭证"获取 **AppKey**（客户端 ID）和 **AppSecret**（客户端密钥）
- 发布应用

**2. 配置**

```json
{
  "channels": {
    "dingtalk": {
      "enabled": true,
      "clientId": "YOUR_APP_KEY",
      "clientSecret": "YOUR_APP_SECRET",
      "allowFrom": []
    }
  }
}
```

> `allowFrom`：留空以允许所有用户，或添加 `["staffId"]` 以限制访问。

**3. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>Slack</b></summary>

使用 **Socket 模式** — 无需公共 URL。

**1. 创建一个 Slack 应用**
- 访问 [Slack API](https://api.slack.com/apps) → **创建新应用** → "从零开始"
- 选择一个名称并选择你的工作区

**2. 配置应用**
- **Socket 模式**：开启 → 生成具有 `connections:write` 范围的 **应用级令牌** → 复制它（`xapp-...`）
- **OAuth 与权限**：添加 bot 范围：`chat:write`、`reactions:write`、`app_mentions:read`
- **事件订阅**：开启 → 订阅 bot 事件：`message.im`、`message.channels`、`app_mention` → 保存更改
- **应用首页**：滚动到 **显示标签页** → 启用 **消息标签页** → 勾选"允许用户从消息标签页发送斜杠命令和消息"
- **安装应用**：点击**安装到工作区** → 授权 → 复制 **Bot Token**（`xoxb-...`）

**3. 配置 nanobot**

```json
{
  "channels": {
    "slack": {
      "enabled": true,
      "botToken": "xoxb-...",
      "appToken": "xapp-...",
      "groupPolicy": "mention"
    }
  }
}
```

**4. 运行**

```bash
nanobot gateway
```

直接私信 bot 或在频道中 @mention 它 — 它应该会回复！

> [!提示]
> - `groupPolicy`：`"mention"`（默认 — 仅在 @mention 时回复），`"open"`（回复所有频道消息），或 `"allowlist"`（限制特定频道）。
> - 私信策略默认为开放。设置 `"dm": {"enabled": false}` 以禁用私信。

</details>

<details>
<summary><b>Email</b></summary>

给 nanobot 一个专属的邮箱账号。它通过 **IMAP** 轮询接收邮件，并通过 **SMTP** 回复 — 就像一个个人邮件助手。

**1. 获取凭证（Gmail 示例）**
- 为你的 bot 创建一个专用的 Gmail 账户（例如 `my-nanobot@gmail.com`）
- 启用两步验证 → 创建[应用密码](https://myaccount.google.com/apppasswords)
- 对 IMAP 和 SMTP 都使用这个应用密码

**2. 配置**

> - `consentGranted` 必须为 `true` 才能允许访问邮箱。这是一个安全门 — 设置为 `false` 可完全禁用。
> - `allowFrom`：留空以接受来自任何人的邮件，或限制特定发件人。
> - `smtpUseTls` 和 `smtpUseSsl` 默认为 `true` / `false`，这对于 Gmail 是正确的（端口 587 + STARTTLS）。无需显式设置它们。
> - 如果你只想阅读/分析邮件而不发送自动回复，设置 `"autoReplyEnabled": false`。

```json
{
  "channels": {
    "email": {
      "enabled": true,
      "consentGranted": true,
      "imapHost": "imap.gmail.com",
      "imapPort": 993,
      "imapUsername": "my-nanobot@gmail.com",
      "imapPassword": "your-app-password",
      "smtpHost": "smtp.gmail.com",
      "smtpPort": 587,
      "smtpUsername": "my-nanobot@gmail.com",
      "smtpPassword": "your-app-password",
      "fromAddress": "my-nanobot@gmail.com",
      "allowFrom": ["your-real-email@gmail.com"]
    }
  }
}
```

**3. 运行**

```bash
nanobot gateway
```

</details>

## 配置

配置文件：`~/.nanobot/config.json`

### 提供商

> [!提示]
> - **Groq** 通过 Whisper 提供免费的语音转录。如果配置了，Telegram 语音消息将自动转录。
> - **智谱编程计划**：如果你在智谱的编程计划中，在你的 zhipu 提供商配置中设置 `"apiBase": "https://open.bigmodel.cn/api/coding/paas/v4"`。

| 提供商 | 用途 | 获取 API 密钥 |
|--------|------|---------------|
| `openrouter` | LLM（推荐，访问所有模型） | [openrouter.ai](https://openrouter.ai) |
| `anthropic` | LLM（Claude 直接） | [console.anthropic.com](https://console.anthropic.com) |
| `openai` | LLM（GPT 直接） | [platform.openai.com](https://platform.openai.com) |
| `deepseek` | LLM（DeepSeek 直接） | [platform.deepseek.com](https://platform.deepseek.com) |
| `groq` | LLM + **语音转录**（Whisper） | [console.groq.com](https://console.groq.com) |
| `gemini` | LLM（Gemini 直接） | [aistudio.google.com](https://aistudio.google.com) |
| `aihubmix` | LLM（API 网关，访问所有模型） | [aihubmix.com](https://aihubmix.com) |
| `dashscope` | LLM（Qwen） | [dashscope.console.aliyun.com](https://dashscope.console.aliyun.com) |
| `moonshot` | LLM（Moonshot/Kimi） | [platform.moonshot.cn](https://platform.moonshot.cn) |
| `zhipu` | LLM（智谱 GLM） | [open.bigmodel.cn](https://open.bigmodel.cn) |
| `vllm` | LLM（本地，任何 OpenAI 兼容服务器） | — |

<details>
<summary><b>添加新提供商（开发者指南）</b></summary>

nanobot 使用**提供商注册表**（`nanobot/providers/registry.py`）作为唯一的事实来源。
添加新提供商只需 **2 个步骤** — 无需接触 if-elif 链。

**第 1 步。** 在 `nanobot/providers/registry.py` 的 `PROVIDERS` 中添加 `ProviderSpec` 条目：

```python
ProviderSpec(
    name="myprovider",                   # 配置字段名称
    keywords=("myprovider", "mymodel"),   # 模型名称关键词用于自动匹配
    env_key="MYPROVIDER_API_KEY",        # LiteLLM 的环境变量
    display_name="My Provider",           # 显示在 `nanobot status` 中
    litellm_prefix="myprovider",          # 自动前缀：model → myprovider/model
    skip_prefixes=("myprovider/",),      # 不要双重前缀
)
```

**第 2 步。** 在 `nanobot/config/schema.py` 的 `ProvidersConfig` 中添加字段：

```python
class ProvidersConfig(BaseModel):
    ...
    myprovider: ProviderConfig = ProviderConfig()
```

就是这样！环境变量、模型前缀、配置匹配和 `nanobot status` 显示都会自动工作。

**常见的 `ProviderSpec` 选项：**

| 字段 | 描述 | 示例 |
|------|------|------|
| `litellm_prefix` | 自动为 LiteLLM 添加模型名称前缀 | `"dashscope"` → `dashscope/qwen-max` |
| `skip_prefixes` | 如果模型已以此开头则不加前缀 | `("dashscope/", "openrouter/")` |
| `env_extras` | 要设置的其他环境变量 | `(("ZHIPUAI_API_KEY", "{api_key}"),)` |
| `model_overrides` | 每个模型的参数覆盖 | `(("kimi-k2.5", {"temperature": 1.0}),)` |
| `is_gateway` | 可以路由任何模型（如 OpenRouter） | `True` |
| `detect_by_key_prefix` | 通过 API 密钥前缀检测网关 | `"sk-or-"` |
| `detect_by_base_keyword` | 通过 API 基础 URL 检测网关 | `"openrouter"` |
| `strip_model_prefix` | 在重新添加前缀前剥离现有前缀 | `True`（用于 AiHubMix） |

</details>

### 安全

> 对于生产环境部署，在配置中设置 `"restrictToWorkspace": true` 以沙箱化代理。

| 选项 | 默认值 | 描述 |
|------|--------|------|
| `tools.restrictToWorkspace` | `false` | 当为 `true` 时，限制**所有**代理工具（shell、文件读取/写入/编辑、列表）到工作区目录。防止路径遍历和范围外访问。 |
| `channels.*.allowFrom` | `[]`（允许所有） | 用户 ID 白名单。空 = 允许所有人；非空 = 只有列出的用户可以交互。 |

## CLI 参考

| 命令 | 描述 |
|------|------|
| `nanobot onboard` | 初始化配置和工作区 |
| `nanobot agent -m "..."` | 与代理聊天 |
| `nanobot agent` | 交互式聊天模式 |
| `nanobot agent --no-markdown` | 显示纯文本回复 |
| `nanobot agent --logs` | 聊天时显示运行时日志 |
| `nanobot gateway` | 启动网关 |
| `nanobot status` | 显示状态 |
| `nanobot channels login` | 关联 WhatsApp（扫描 QR） |
| `nanobot channels status` | 显示频道状态 |

交互模式退出：`exit`、`quit`、`/exit`、`/quit`、`:q` 或 `Ctrl+D`。

<details>
<summary><b>定时任务（Cron）</b></summary>

```bash
# 添加任务
nanobot cron add --name "daily" --message "早上好！" --cron "0 9 * * *"
nanobot cron add --name "hourly" --message "检查状态" --every 3600

# 列出任务
nanobot cron list

# 删除任务
nanobot cron remove <job_id>
```

</details>

## Docker

> [!提示]
> `-v ~/.nanobot:/root/.nanobot` 标志将你的本地配置目录挂载到容器中，因此你的配置和工作区在容器重启后仍然存在。

在容器中构建和运行 nanobot：

```bash
# 构建镜像
docker build -t nanobot .

# 初始化配置（仅首次）
docker run -v ~/.nanobot:/root/.nanobot --rm nanobot onboard

# 在主机上编辑配置以添加 API 密钥
vim ~/.nanobot/config.json

# 运行网关（连接到已启用的频道，如 Telegram/Discord/MoChat）
docker run -v ~/.nanobot:/root/.nanobot -p 18790:18790 nanobot gateway

# 或运行单个命令
docker run -v ~/.nanobot:/root/.nanobot --rm nanobot agent -m "你好！"
docker run -v ~/.nanobot:/root/.nanobot --rm nanobot status
```

## 项目结构

```
nanobot/
├── agent/          # 🧠 核心代理逻辑
│   ├── loop.py     #    代理循环（LLM ↔ 工具执行）
│   ├── context.py  #    提示词构建器
│   ├── memory.py   #    持久化内存
│   ├── skills.py   #    技能加载器
│   ├── subagent.py #    后台任务执行
│   └── tools/      #    内置工具（包括 spawn）
├── skills/         # 🎯 捆绑技能（github、天气、tmux...）
├── channels/       # 📱 聊天频道集成
├── bus/            # 🚌 消息路由
├── cron/           # ⏰ 定时任务
├── heartbeat/      # 💓 主动唤醒
├── providers/      # 🤖 LLM 提供商（OpenRouter 等）
├── session/        # 💬 对话会话
├── config/         # ⚙️ 配置
└── cli/            # 🖥️ 命令
```

## 贡献与路线图

欢迎提交 PR！代码库有意保持小巧且易读。🤗

**路线图** — 选择一个项目并[打开 PR](https://github.com/HKUDS/nanobot/pulls)！

- [x] **语音转录** — 支持 Groq Whisper（Issue #13）
- [ ] **多模态** — 看见和听见（图像、语音、视频）
- [ ] **长期记忆** — 永不忘记重要的上下文
- [ ] **更好的推理** — 多步骤规划和反思
- [ ] **更多集成** — 日历等
- [ ] **自我改进** — 从反馈和错误中学习

### 贡献者

<a href="https://github.com/HKUDS/nanobot/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=HKUDS/nanobot&max=100&columns=12&updated=20260210" alt="贡献者" />
</a>

## 星标历史

<div align="center">
  <a href="https://star-history.com/#HKUDS/nanobot&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=HKUDS/nanobot&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=HKUDS/nanobot&type=Date" />
      <img alt="星标历史图表" src="https://api.star-history.com/svg?repos=HKUDS/nanobot&type=Date" style="border-radius: 15px; box-shadow: 0 0 30px rgba(0, 217, 255, 0.3);" />
    </picture>
  </a>
</div>

<p align="center">
  <em>感谢访问 ✨ nanobot！</em><br><br>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=HKUDS.nanobot&style=for-the-badge&color=00d4ff" alt="访问量">
</p>

<p align="center">
  <sub>nanobot 仅用于教育、研究和技术交流目的</sub>
</p>
