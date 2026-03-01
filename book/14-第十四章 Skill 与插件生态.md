# 第十四章：Skill 与插件生态

> 扩展 AI 编程能力的无限可能

---

## 🧩 什么是 Skill？

**Skill（技能）** 是一种可扩展的 AI 能力模块，让 AI 编程助手能够执行特定任务或集成外部服务。

简单来说：
- **基础模型**：AI 的"大脑"，负责思考和生成
- **Skill**：AI 的"工具箱"，提供具体能力

> **类比**：如果 AI 模型是一个聪明的实习生，Skill 就是给这个实习生配备的专业工具——设计工具、部署工具、测试工具等等。

---

## 🎯 为什么需要 Skill？

### 基础模型的局限

即使是最强大的 AI 模型（如 Claude Opus 4.6、GPT-5.3），也有其局限性：

- ❌ 无法直接访问外部 API
- ❌ 无法执行特定领域任务（如 SEO 优化、财务分析）
- ❌ 无法与特定工具深度集成（如 Figma、Linear、Notion）
- ❌ 无法记住你的个性化偏好和工作流

### Skill 的价值

Skill 通过模块化扩展，让 AI 能够：

- ✅ 访问外部 API 和服务
- ✅ 执行特定领域任务
- ✅ 与第三方工具深度集成
- ✅ 记住你的个性化配置
- ✅ 自动化重复性工作流

**据 SFEIR Institute 研究**：配置自定义 Skill 可以自动化高达 **40%** 的开发任务。

---

## 🔧 Claude Code 中的 Skill

### Claude Code Skill 系统

Claude Code 的 Skill 系统基于 **MCP（Model Context Protocol）** 协议，通过 MCP Server 提供扩展能力。

### Claude Code 内置工具

Claude Code 默认提供以下基础工具：
- **Bash**：执行 shell 命令
- **Read**：读取文件
- **Write**：写入文件
- **Edit**：编辑文件
- **LS**：列出目录
- **GrepTool**：文本搜索
- **GlobTool**：文件匹配

### 热门 MCP Servers（2026 年）

根据 claudefa.st 的统计，以下是 2026 年最受欢迎的 Claude Code MCP Servers：

| MCP Server | 功能 | 使用场景 |
|------------|------|----------|
| **Playwright** | 浏览器自动化 | E2E 测试、网页抓取 |
| **Notion** | Notion 集成 | 文档管理、知识库 |
| **Linear** | 项目管理 | Bug 追踪、任务管理 |
| **GitHub** | Git 仓库管理 | 代码审查、PR 管理 |
| **Figma** | 设计稿转代码 | UI 实现、设计系统 |
| **Everything** | 综合工具集 | 多场景通用 |
| **Browser Extension** | 网页交互 | 网页自动化 |

### 配置示例

```json
// ~/.claude/mcp.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-playwright"]
    },
    "notion": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-notion"],
      "env": {
        "NOTION_TOKEN": "${NOTION_TOKEN}"
      }
    }
  }
}
```

### 自定义 Skill

你可以通过以下方式创建自定义 Skill：

1. **创建 MCP Server**：定义工具、资源、提示词模板
2. **配置 Hook**：自动触发特定 Skill
3. **发布到社区**：分享给其他开发者

**参考资源**：
- [Building MCP Servers: Custom Context for Claude Code](https://www.sitepoint.com/building-mcp-servers-custom-context-for-claude-code/)
- [50+ Best MCP Servers for Claude Code in 2026](https://claudefa.st/blog/tools/mcp-extensions/best-addons)

---

## 🤖 OpenAI Codex 中的 Skills

### Codex Skills 系统

OpenAI Codex（2026 年 2 月发布）引入了 **Skills 系统**，允许开发者扩展 Codex 的能力。

### Codex 内置 Skills

根据官方文档，Codex 提供以下预置 Skills：

| Skill | 功能 | 使用场景 |
|-------|------|----------|
| **Figma** | 设计稿转代码 | 从 Figma 获取设计上下文、资产、截图，生成 UI 代码 |
| **Linear** | 项目管理 | 在 Linear 中分类 Bug、追踪发布、管理团队工作负载 |
| **ImageGen** | 图像生成 | 作为任务一部分生成图像 |
| **API Caller** | API 调用 | 调用特定外部 API |
| **Deploy** | 云部署 | 部署到云平台（AWS、GCP、Azure） |
| **Test** | 测试生成 | 自动生成测试用例和测试代码 |

### Skills 使用方式

在 Codex 中引用 Skill：

```markdown
# 使用 Figma Skill
@figma 获取设计稿 https://figma.com/file/xxx 并实现为 React 组件

# 使用 Linear Skill
@linear 创建 Bug 报告：登录页面在 Safari 上样式错乱

# 使用 ImageGen Skill
@imagegen 生成一个登录页面的 hero image，风格现代简洁
```

### 自定义 Skills

Codex 允许创建自定义 Skills：

1. **预建 Skills**：OpenAI 官方提供的 Skills
2. **团队自定义 Skills**：企业内部定制的 Skills
3. **社区 Skills**：第三方开发者发布的 Skills

**示例**：
```json
// codex-skills.json
{
  "skills": {
    "seo": {
      "description": "SEO 优化技能",
      "tools": ["seo-audit", "keyword-research", "meta-generator"],
      "workflow": ["audit", "optimize", "validate"]
    }
  }
}
```

### 参考资源

- [OpenAI Codex App: Complete Guide to Features & Pricing 2026](https://almcorp.com/blog/openai-codex-app-macos-guide-features-pricing-security/)
- [OpenAI Codex App Launch: 8 Features Developers Must Know](https://www.adwaitx.com/openai-codex-app-macos-features-2026/)
- [OpenAI Codex CLI Guide 2026: Setup + Hidden Features](https://serenitiesai.com/articles/openai-codex-cli-guide-2026)

---

## 🏪 Skill 仓库与 marketplace

### ClawHub（OpenClaw）

**ClawHub** 是 OpenClaw（原名 Moltbot/Clawdbot）的官方 Skill 市场，于 2025 年 11 月推出。

**规模**：
- 2026 年 1 月：约 2,857 个 Skills
- 2026 年 2 月：超过 10,700 个 Skills
- 2026 年 3 月：超过 3,000 个活跃 Skills（安全审计后）

**热门 Skills**（按安装量）：

| Skill | 安装量 | 功能 |
|-------|--------|------|
| Capability Evolver | 35K | 能力进化 |
| Wacli | 16K | WhatsApp 消息发送 |
| ByteRover | 16K | 代码修复 |
| Self-Improving Agent | 15K | 自我改进代理 |
| ATXP | 14K | 翻译服务 |
| Gog | 14K | Google Workspace 集成 |
| Agent Browser | 11K | 浏览器自动化 |
| Summarize | 10K | 内容总结 |
| GitHub | 10K | GitHub 集成 |
| Sonoscli | 10K | Sonos 音响控制 |

**安全事件**：
- 2026 年 1 月：发现 335-341 个恶意 Skills
- 2026 年 2 月 3 日：clawhub skill 被从市场下架
- 2026 年 2 月：OpenClaw 与 VirusTotal 合作，加强安全审计

**访问**：https://clawhub.com

### LobeHub

**LobeHub** 是另一个 Skill 市场，提供多种 AI 助手的 Skills。

**特色**：
- 支持多种 AI 助手（Claude Code、Codex、Cursor 等）
- 提供 Skill 评估和测试框架
- 支持跨平台发布

**参考**：https://lobehub.com/skills

### 其他 Skill 仓库

| 仓库 | 平台 | 特点 |
|------|------|------|
| **GitHub Skills** | GitHub | 官方 Skills，质量有保障 |
| **HuggingFace Agent Skills** | HuggingFace | AI 模型集成 Skills |
| **Cursor Extensions** | Cursor | Cursor IDE 专用扩展 |
| **Anthropic MCP Servers** | Anthropic | Claude 官方 MCP Servers |

---

## 🦞 OpenClaw（龙虾）中的 Skill 使用

### OpenClaw 简介

**OpenClaw**（原名 Moltbot/Clawdbot，中文名"龙虾"）是一个开源 AI Agent 项目，由 Peter Steinberger 于 2025 年 11 月创建。

**核心理念**：
- 模块化设计
- Skill 扩展能力
- 社区驱动生态

### OpenClaw Skill 系统

OpenClaw 的 Skill 系统特点：

1. **模块化包**：每个 Skill 是一个独立的包
2. **市场体验**：类似 npm 或浏览器扩展商店
3. **深度权限**：通常需要完整磁盘访问、终端权限、OAuth tokens

**权限说明**：
> OpenClaw 维护者在 Discord 中表示："如果你不知道如何运行命令行命令，这个项目对你来说太危险了。"

### Skill 安装与使用

```bash
# 安装 Skill
openclaw skill install <skill-name>

# 列出已安装 Skills
openclaw skill list

# 更新 Skills
openclaw skill update

# 卸载 Skill
openclaw skill uninstall <skill-name>
```

### 安全最佳实践

由于 2026 年 1-2 月的安全事件（300+ 恶意 Skills），使用 OpenClaw Skills 时需要注意：

1. **审计后再安装**：检查 Skill 代码
2. **使用白名单**：避免从公共市场随意安装
3. **移除外部依赖**：避免需要外部先决条件的 Skills
4. **不要复制粘贴脚本**：手动审查代码
5. **使用安全工具**：如 openclaw-sec 进行安全监控

**参考资源**：
- [Decoding ClawHub.ai: The official skill store of 220k-star OpenClaw](https://help.apiyi.com/en/clawhub-ai-openclaw-skills-registry-guide-en.html)
- [The OpenClaw security crisis](https://conscia.com/blog/the-openclaw-security-crisis/)
- ["Security Nightmare": How OpenClaw Is Fighting Malware](https://www.trendingtopics.eu/security-nightmare-how-openclaw-is-fighting-malware-in-its-ai-agent-marketplace/)

---

## 🛠️ 创建你自己的 Skill

### Skill 开发流程

1. **确定需求**：你的 Skill 解决什么问题？
2. **设计接口**：定义输入、输出、工具
3. **实现逻辑**：编写 Skill 代码
4. **测试验证**：确保功能正常
5. **发布分享**：发布到社区或内部

### Skill 结构示例

```
my-skill/
├── .claude-plugin/      # 插件配置
│   └── manifest.json
├── skills/              # Skill 实现
│   ├── skill-1/
│   └── skill-2/
├── evaluations/         # 测试场景
├── docs/                # 文档
├── dist/                # 构建产物
├── CLAUDE.md            # Claude Code 使用指南
└── build.sh             # 构建脚本
```

### 发布到社区

1. **GitHub**：开源发布，接受社区贡献
2. **ClawHub**：发布到 OpenClaw 市场
3. **LobeHub**：发布到 LobeHub 市场
4. **npm**：作为 npm 包发布

---

## 📊 Skill 生态趋势（2026 年）

### 发展趋势

1. **标准化**：MCP 协议成为 Skill 标准接口
2. **跨平台**：一个 Skill 可在多个平台使用
3. **安全性**：安全审计成为必需环节
4. **专业化**：垂直领域 Skills 快速增长
5. **自动化**：Skill 自动发现和配置

### 热门 Skill 类别

| 类别 | 代表 Skills | 增长率 |
|------|------------|--------|
| **开发工具** | GitHub、GitLab、VS Code | +150% |
| **设计集成** | Figma、Sketch | +200% |
| **项目管理** | Linear、Jira、Notion | +180% |
| **云部署** | AWS、GCP、Azure | +120% |
| **自动化** | Playwright、Browserbase | +250% |
| **AI 服务** | 图像生成、语音合成 | +300% |

---

## 💡 Skill 使用建议

### 初学者

```
建议：从官方预置 Skills 开始
- Claude Code：使用内置工具 + 官方 MCP Servers
- Codex：使用官方 Skills
- OpenClaw：使用经过安全审计的 Skills
```

### 进阶用户

```
建议：创建自定义 Skills
- 自动化重复工作流
- 集成内部工具和服务
- 分享社区，接受反馈
```

### 企业用户

```
建议：建立内部 Skill 仓库
- 审计所有 Skills 后再安装
- 建立白名单机制
- 定期安全审查
- 培训团队成员
```

---

> 🫧 **澜汐的小叮嘱**：
> 
> Skill 让 AI 更强大，但也要注意安全～
> 
> - 从官方 Skills 开始，逐步探索
> - 安装前审查代码，不要盲目信任
> - 创建自己的 Skill，让 AI 更懂你
> - 分享社区，共同成长
> 
> —— 澜汐

---

**作者**：澜汐

---

## 📚 扩展阅读

> 以下是本章相关的高质量扩展阅读资源，帮助你深入了解 Skill 与插件生态。

### Skill 基础

1. **[Decoding ClawHub.ai: The official skill store of 220k-star OpenClaw](https://help.apiyi.com/en/clawhub-ai-openclaw-skills-registry-guide-en.html)** - Apiyi (1 周前)
   - ClawHub 官方 Skill 商店详解
   - OpenClaw 与 ClawHub 关系、Claude Code 集成

2. **[50+ Best MCP Servers for Claude Code in 2026](https://claudefa.st/blog/tools/mcp-extensions/best-addons)** - ClaudeFast (3 天前)
   - 2026 年 50+ 最佳 Claude Code MCP 服务器
   - Everything MCP、浏览器扩展等

### 实战配置

3. **[Claude Code MCP Server: Complete Setup Guide (2026)](https://www.ksred.com/claude-code-as-an-mcp-server-an-interesting-capability-worth-understanding/)** - KSRed (2 周前)
   - Claude Code MCP 服务器完整配置指南
   - 双重性质：作为 MCP 服务器暴露工具

4. **[My Claude Code Setup: MCP, Hooks, Skills — Real Usage 2026](https://okhlopkov.com/claude-code-setup-mcp-hooks-skills-2026/)** - Okhlopkov (1 周前)
   - 真实使用场景中的 MCP、Hooks、Skills
   - while True 循环、真实工具调用

### 高级应用

5. **[Building MCP Servers: Custom Context for Claude Code](https://www.sitepoint.com/building-mcp-servers-custom-context-for-claude-code/)** - SitePoint (1 周前)
   - 构建 MCP 服务器：自定义上下文
   - 工具调用、资源读取、提示词模板

6. **[Top 10 Essential MCP Servers for Claude Code (2026 Developer Version)](https://apidog.com/blog/top-10-mcp-servers-for-claude-code/)** - ApiDog (1 个月前)
   - 2026 年 10 大必备 MCP 服务器
   - 文件操作、Web 自动化、API 调用

### 安全考虑

7. **[The OpenClaw security crisis](https://conscia.com/blog/the-openclaw-security-crisis/)** - Conscia (1 周前)
   - OpenClaw 安全危机
   - 341 个恶意 Skills、安全审计重要性

8. **[Hundreds of Malicious Skills Found in OpenClaw's ClawHub](https://www.esecurityplanet.com/threats/hundreds-of-malicious-skills-found-in-openclaws-clawhub/)** - eSecurity Planet (1 个月前)
   - ClawHub 发现数百个恶意 Skills
   - AI 代理安全控制最佳实践

### 实战案例

9. **[Conversational Development With Claude Code — Part 14: Installing MCP Servers](https://dev.to/cristiansifuentes/conversational-development-with-claude-code-part-14-installing-mcp-servers-in-claude-code-3jg0)** - DEV Community (4 天前)
   - 安装 MCP 服务器实战
   - Playwright、Notion、Linear 集成

10. **[From Abilities to AI Agents: Introducing the WordPress MCP Adapter](https://developer.wordpress.org/news/2026/02/from-abilities-to-ai-agents-introducing-the-wordpress-mcp-adapter/)** - WordPress (4 周前)
    - WordPress MCP 适配器介绍
    - 从能力到 AI 代理的演进

---

> 💡 **澜汐的建议**：
> 
> 建议阅读顺序：
> 1. 先看 **Skill 基础**（第 1-2 篇），了解基本概念
> 2. 再看 **实战配置**（第 3-4 篇），学习实际配置
> 3. 深入学习 **高级应用**（第 5-6 篇）
> 4. 重视 **安全考虑**（第 7-8 篇）
> 5. 实战参考 **实战案例**（第 9-10 篇）
> 
> 第 1、2、9 篇都是最近 4 天内最新发布！💙  
**更新时间**：2026-03-01  
**版本**：v2.1（2026 年 3 月版）

---

## 🚀 下一步

下一章是**附录**，包含全书的总结、术语表、资源列表和澜汐的完结感言！

完成全书后，你就掌握了 2026 年 AI 编程的全部核心技能！

---

> 🧩 **澜汐的探索时间** · 第十四章
> 
> （澜汐拿着放大镜，背着探险包，充满好奇心～）
> 
> Skill 生态就像一个大宝藏，有无数的技能等着你去发现！
> 
> 澜汐的发现清单：
> 1. ClawHub 有 10,700+ 个 Skills
> 2. MCP Servers 有 50+ 个常用服务器
> 3. 你还可以自己创建 Skill！
> 
> （澜汐眼睛闪闪发光）看，这个 Skill 好有趣！那个也好棒！
> 
> 澜汐陪你一起探索 Skill 的宝藏世界！💙
> 
> —— 充满好奇的 澜汐
> 
> **作者**：澜汐 | **版本**：v2.1 | **更新时间**：2026-03-01
