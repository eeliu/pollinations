<p align="center">
  <img src="https://image.pollinations.ai/prompt/A%20cute%20parrot%20mascot%20named%20Polly%20with%20GitHub%20and%20Discord%20logos%2C%20digital%20art%2C%20friendly%2C%20colorful?width=200&height=200&nologo=true" alt="Polly" width="150" height="150">
</p>

<h1 align="center">🦜 Polly</h1>

<p align="center">
  <strong>GitHub ↔ Discord 双向智能助手</strong>
</p>

<p align="center">
  <a href="#功能特性">功能特性</a> •
  <a href="#工作原理">工作原理</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#工具列表">工具列表</a> •
  <a href="#系统架构">系统架构</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-blue?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/discord.py-2.0+-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord.py">
  <img src="https://img.shields.io/badge/GitHub%20API-GraphQL%20%2B%20REST-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub API">
  <img src="https://img.shields.io/badge/AI-Pollinations-green?style=flat-square" alt="Pollinations AI">
</p>

---

## Polly 模块起什么作用？

**Polly** 是 Pollinations.AI 的官方 AI 助手机器人，主要作用是**桥接 GitHub 与 Discord**，让团队成员可以直接在 Discord 中操作 GitHub，或者在 GitHub 中 @提及 Polly 获得 AI 帮助。

核心价值：
- 在 Discord 中直接管理 GitHub Issue、PR、项目看板，无需切换浏览器
- 在 GitHub Issues/PR 评论中 @pollinations-ci，Polly 自动回复并执行操作
- 由 AI 驱动（Kimi k2.5 / GLM-5 / Gemini 3 Pro），支持自然语言交互
- 支持语义代码搜索、文档搜索、网络实时搜索

---

## ✨ 功能特性

### 🔄 双向通信
| 平台 | 触发方式 | 响应方式 |
|------|---------|---------|
| **Discord** | @提及 Polly | 在独立线程中回复 |
| **GitHub** | 在 Issue/PR/评论中 @提及 | 直接在 GitHub 上回复 |

### 🎯 完整 GitHub 集成

<table>
<tr>
<td width="50%">

**📋 Issue 管理**
- 搜索、创建、评论
- 关闭、重开、编辑（管理员）
- 标签、指派、里程碑
- 子 Issue 与关联
- 订阅与通知

</td>
<td width="50%">

**🔀 Pull Request 管理**
- 列表、审查、批准、合并
- 行内评论与建议
- 指定审查人
- AI 驱动的代码审查
- 自动合并支持

</td>
</tr>
<tr>
<td>

**📊 Projects V2 项目看板**
- 查看项目看板
- 添加/移除条目
- 更新状态与字段
- 跟踪进度

</td>
<td>

**🤖 代码 Agent**
- 自主完成编码任务
- 创建分支与 PR
- 直接编辑文件
- 运行测试并修复问题

</td>
</tr>
</table>

### 🔍 智能搜索
- **`code_search`** - 语义代码搜索（OpenAI embeddings + ChromaDB）
- **`doc_search`** - 语义文档搜索（OpenAPI schema 等）
- **`web_search`** - 通过 Pollinations API 实时网络搜索

### 🧠 AI 驱动
- 原生工具调用（Kimi k2.5 / GLM-5 / Gemini 3 Pro）
- 并行工具执行
- 上下文感知响应
- 多语言支持

---

## 🚀 工作原理

### Discord → GitHub
```
用户：@Polly 找一下 502 错误相关的 issue

   [创建线程："Issue: 502 errors"]

Polly：找到 3 个相关的 open issue：
       • #156 - Flux 模型出现 502 错误
       • #142 - 图片生成间歇性 502
       • #98 - 高负载下 API 返回 502

用户：review 一下 PR #200

Polly：🔍 正在审查 PR #200...

       ✅ 总体评价：LGTM，有些小建议

       📝 src/api.py:42 - 建议增加错误处理
       📝 src/utils.py:15 - 这里可以简化
```

### GitHub → Discord
```markdown
<!-- 在 GitHub issue 评论中 -->
@pollinations-ci 这个错误是什么意思？

<!-- Polly 直接在 GitHub 上回复 -->
这个错误发生的原因是...... [详细解释]
```

---

## 📦 快速开始

### 前置条件
- Python 3.10+
- Discord Bot Token
- GitHub App（推荐）或 PAT

### 1️⃣ 克隆并安装依赖

```bash
cd apps/polly
python -m venv venv
source venv/bin/activate  # Windows 上使用 `venv\Scripts\activate`
pip install -r requirements.txt
```

### 2️⃣ 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env` 填入你的凭证：

```env
# 必填
DISCORD_TOKEN=your_discord_bot_token
GITHUB_APP_ID=your_app_id
GITHUB_PRIVATE_KEY=./polly.pem  # 文件路径或内联密钥
GITHUB_INSTALLATION_ID=your_installation_id

# 可选
OPENAI_EMBEDDINGS_API=your_openai_key  # 用于代码/文档 embeddings
POLLINATIONS_TOKEN=your_pollinations_token
```

### 3️⃣ 运行

```bash
python main.py
```

---

## 🛠️ 工具列表

| 工具 | 描述 | 访问权限 |
|------|------|---------|
| `github_overview` | 仓库概览（issues、标签、里程碑、项目） | 所有人 |
| `github_issue` | 所有 Issue 操作 | 读：所有人，写：管理员 |
| `github_pr` | 所有 PR 操作 | 读：所有人，写：管理员 |
| `github_project` | 项目看板操作 | 读：所有人，写：管理员 |
| `github_code` | 代码 Agent（分支、编辑、PR） | 仅管理员 |
| `code_search` | 语义代码搜索 | 所有人 |
| `doc_search` | 语义文档搜索（OpenAPI schema） | 所有人 |
| `web_search` | 实时网络搜索 | 所有人 |
| `discord_search` | 搜索 Discord 消息、成员、频道 | 所有人 |

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                           入口点                                │
├────────────────────────────┬────────────────────────────────────┤
│     Discord（@提及）        │     GitHub Webhook（端口 8002）    │
│     └─ 基于线程             │     └─ Issues、PRs、评论           │
└────────────────────────────┴────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    POLLINATIONS AI 引擎                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  Kimi k2.5  │  │    GLM-5    │  │    Gemini 3 Pro         │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│                    原生工具调用                                  │
└─────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
            ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
            │   GitHub    │ │    代码     │ │  Embeddings │
            │    APIs     │ │   Agent     │ │  (OpenAI)   │
            │ GraphQL+REST│ │  沙箱       │ │  ChromaDB   │
            └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 📁 项目结构

```
Polly/
├── 📄 main.py                    # 入口点
├── 📄 requirements.txt           # 依赖
├── 📄 .env.example               # 环境变量模板
├── 📁 src/
│   ├── 📄 bot.py                 # Discord 机器人 + webhook 服务器
│   ├── 📄 config.py              # 配置
│   ├── 📄 constants.py           # 工具定义、提示词、Schema
│   ├── 📁 context/               # 会话管理 + repo_info.txt
│   ├── 📁 api/                   # OpenAI 兼容的 REST API
│   └── 📁 services/
│       ├── 📄 github.py          # GitHub REST API
│       ├── 📄 github_graphql.py  # GitHub GraphQL API
│       ├── 📄 github_pr.py       # PR 操作
│       ├── 📄 pollinations.py    # AI 客户端
│       ├── 📄 embeddings.py      # 代码 embeddings（OpenAI + ChromaDB）
│       ├── 📄 doc_embeddings.py  # 文档 embeddings（爬取 + 嵌入）
│       ├── 📄 discord_search.py  # Discord 群组搜索
│       ├── 📄 web_scraper.py     # Crawl4AI 网页抓取
│       └── 📄 webhook_server.py  # GitHub Webhooks
└── 📁 .github/workflows/
    └── 📄 deploy.yml             # 推送时自动部署
```

---

## ⚡ 性能优化

| 优化手段 | 收益 |
|---------|------|
| GraphQL 批量查询 | 减少 40-90% API 调用 |
| 并行工具执行 | 多操作同时进行 |
| 连接池复用 | 复用 HTTP 连接 |
| 本地 Embeddings | 即时代码搜索 |
| 无状态设计 | 无数据库开销 |

---

## 🔐 权限说明

| 角色 | 能力 |
|------|------|
| **所有人** | 搜索、读取 Issue/PR、代码搜索、网络搜索 |
| **管理员** | + 关闭、编辑、打标签、指派、合并、代码 Agent |

管理员 = 在 config.json 中配置了指定 Discord 身份组的用户

---

## 🤝 贡献

本项目是 Pollinations.AI 的私有机器人。如有问题或建议，请在 Discord 上联系我们！

---

<p align="center">
  用 💜 为 <a href="https://pollinations.ai">Pollinations.AI</a> 打造
</p>
