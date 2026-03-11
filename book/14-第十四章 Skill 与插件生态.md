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

- 无法直接访问外部 API
- 无法执行特定领域任务（如 SEO 优化、财务分析）
- 无法与特定工具深度集成（如 Figma、Linear、Notion）
- 无法记住你的个性化偏好和工作流

### Skill 的价值

Skill 通过模块化扩展，让 AI 能够：

- 访问外部 API 和服务
- 执行特定领域任务
- 与第三方工具深度集成
- 记住你的个性化配置
- 自动化重复性工作流

**据 SFEIR Institute 研究**：配置自定义 Skill 可以自动化高达 **40%** 的开发任务。

---

## 🔑 概念辨析：Skill、MCP Server、Plugin 与 Rules

不同产品对「扩展能力」有不同的命名和实现方式。它们**并非同义词**，在权限边界、加载时机和治理方式上存在本质差异。下表做一个快速对比：

| 维度 | Skill（Codex） | MCP Server（Claude Code） | Plugin / Extension | Rules / Instructions |
|------|---------------|--------------------------|--------------------|--------------------|
| **定义** | 带 `SKILL.md` 的目录包，包含指令和可选脚本 | 实现 MCP 协议的独立进程，暴露工具/资源 | IDE 或平台的扩展模块（如 VS Code Extension） | 纯文本指令文件（如 CLAUDE.md、.cursorrules） |
| **运行时** | 按需加载到 Agent 上下文 | 常驻进程，通过 JSON-RPC 通信 | 宿主进程内或独立进程 | 启动时注入系统提示词 |
| **权限模型** | 继承 Agent 沙箱权限 | 需显式授权 env/token | 由宿主沙箱控制 | 无独立权限，仅影响提示词 |
| **发现机制** | 多层级目录扫描（仓库/用户/系统） | 手动配置 `mcp.json` | 市场/注册表安装 | 项目根目录自动读取 |
| **治理要点** | 来源验证、代码审查、目录隔离 | Token 管理、网络白名单 | 签名验证、权限声明 | 版本控制、代码审查 |

> **要点**：不要混用这些概念。选择扩展方式时，应先明确你需要的是「给 Agent 加指令」（Rules/Skill）还是「给 Agent 加工具」（MCP Server/Plugin），再根据平台选择对应机制。

### 🔀 双视角解读：扩展能力的引入与治理

> **OPC 独行侠视角**
>
> 保持对第三方 Skill 的敏锐和饥饿感，但安装前必须快速审查代码或只选择经过验证的包。理解 Skill 与 MCP Server 的区别，有助于你选择最轻量的扩展方式——能用 Rules 解决的问题不必上 MCP Server，能用 Skill 封装的流程不必写完整插件。

> **团队协作视角**
>
> 建立扩展能力引入的治理流程：
> - **provenance 验证**：确认 Skill/MCP Server 的来源和作者身份
> - **内部镜像**：将审批通过的包同步到内部仓库，禁止直接从公网安装
> - **依赖锁定**：锁定版本号，避免自动升级引入未审查的变更
> - **审计日志**：记录谁在何时引入/更新了哪个扩展
> - **禁用策略**：Tech Lead 拥有终裁权，可随时禁用存在风险的扩展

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

OpenAI Codex（2026 年 2 月发布）引入了 **Skills 系统**。Codex Skills 的核心形态是**带 `SKILL.md` 的目录包**，而非一组固定的内建技能列表。开发者和团队可以自行编写 Skill 来封装任意工作流。

### Skill 目录结构

每个 Codex Skill 是一个包含 `SKILL.md` 的目录，结构如下：

```
my-skill/
  SKILL.md          # 必需：YAML 前言(name, description) + Markdown 指令
  scripts/           # 可选：可执行脚本（如 lint.sh、deploy.py）
  references/        # 可选：参考文档（如 API 规范、架构图）
  assets/            # 可选：模板、资源文件（如 boilerplate 代码）
```

**`SKILL.md` 示例**：

```markdown
---
name: react-component-generator
description: 根据设计规范生成 React 组件，遵循团队代码风格
---

## 指令

1. 读取 `references/design-system.md` 了解组件规范
2. 使用 `assets/component-template.tsx` 作为模板
3. 生成组件时遵循以下规则：
   - 使用 TypeScript strict 模式
   - 包含完整的 Props 类型定义
   - 自动生成 Storybook story
4. 完成后运行 `scripts/validate.sh` 验证产物
```

### 触发方式

Codex Skills 支持两种触发方式：

- **显式触发**：使用 `$skill-name` 语法直接调用，例如 `$react-component-generator 创建一个 Button 组件`
- **隐式匹配**：Codex Agent 根据任务描述自动匹配最相关的 Skill，无需手动指定

### 渐进式披露

Codex Skills 采用**渐进式加载**策略以节省上下文窗口：

1. **初始阶段**：仅加载每个 Skill 的 `name` + `description`（约 50-100 tokens）
2. **决定使用后**：才加载完整的 `SKILL.md` 内容和相关文件
3. **按需执行**：脚本和资源在实际需要时才被读取

这意味着即使安装了大量 Skills，也不会浪费宝贵的上下文窗口。

### 多层级发现

Codex Skills 通过多层级目录扫描实现发现，优先级从高到低：

| 层级 | 路径 | 适用场景 |
|------|------|----------|
| **仓库级** | `.agents/skills/` | 项目专属 Skill，随代码版本控制 |
| **用户级** | `$HOME/.agents/skills/` | 个人常用 Skill，跨项目复用 |
| **管理员级** | 组织配置目录 | 企业统一推送的 Skill |
| **系统级** | 系统配置目录 | 全局默认 Skill |

> **注意**：低层级的 Skill 可以被高层级覆盖。仓库级 Skill 优先级最高，适合放置项目特定的工作流。

### 自定义 Skills

创建自定义 Codex Skill 的步骤：

1. **创建目录**：在 `.agents/skills/` 下创建 Skill 目录
2. **编写 SKILL.md**：包含 YAML 前言（name、description）和 Markdown 指令
3. **添加脚本和资源**（可选）：将可执行脚本放入 `scripts/`，参考文档放入 `references/`
4. **测试验证**：通过 `$skill-name` 显式调用，确认行为符合预期
5. **团队共享**：将 `.agents/skills/` 提交到版本控制，团队成员自动获得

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

**权限与安全警示**：

> OpenClaw Skills 通常需要深度系统权限（完整磁盘访问、终端控制、OAuth tokens）。这不是「风格偏好」或「个人选择」问题——牵涉本地终端、文件系统和凭据的权限授予，必须从**权限最小化、来源验证、审计日志和环境隔离**四个维度评估。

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

由于 2026 年 1-2 月的安全事件（300+ 恶意 Skills），使用 OpenClaw Skills 时需要严格遵循以下安全流程：

1. **审查来源与代码**：安装前必须快速审查 Skill 代码，确认作者身份和代码行为
2. **使用白名单**：仅安装经过验证的 Skills，避免从公共市场随意安装未审查的包
3. **最小化权限**：仅授予 Skill 所需的最小权限，拒绝不合理的权限请求
4. **环境隔离**：在沙箱或容器中运行不受信任的 Skills，避免直接在生产环境执行
5. **审计日志**：记录所有 Skill 的安装、更新和执行行为，便于事后追溯
6. **使用安全工具**：如 openclaw-sec 进行安全监控

### 🔀 双视角解读：第三方 Skill 的安全管理

> **OPC 独行侠视角**
>
> 保持对第三方 Skill 的敏锐和饥饿感，但安装前必须快速审查代码或只选择经过验证的包。重点关注三点：Skill 请求了哪些权限（文件系统、网络、凭据）？代码是否开源可审查？社区口碑如何？不要因为「方便」而跳过审查。

> **团队协作视角**
>
> 建立 Skill 治理流程，由 Tech Lead 审批 Skill 引入：
> - **provenance 验证**：确认 Skill 作者身份和代码签名
> - **内部镜像**：将审批通过的 Skills 同步到内部仓库，禁止从公网直接安装
> - **依赖锁定**：锁定 Skill 版本和依赖版本，防止供应链攻击
> - **审计日志**：记录谁在何时安装/更新了哪个 Skill，保留完整操作链
> - **禁用策略**：发现安全问题时，Tech Lead 可立即全团队禁用特定 Skill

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

### Skill 结构示例（Codex 风格）

Codex Skills 采用目录包形式，以 `SKILL.md` 为核心：

```
my-skill/
  SKILL.md              # 必需：YAML 前言 + Markdown 指令
  scripts/
    build.sh             # 可选：构建脚本
    validate.sh          # 可选：验证脚本
  references/
    api-spec.md          # 可选：API 规范
    architecture.md      # 可选：架构说明
  assets/
    template.tsx         # 可选：代码模板
    config.json          # 可选：配置文件
```

### Skill 结构示例（MCP Server 风格）

Claude Code 的扩展通过 MCP Server 实现：

```
my-mcp-server/
  src/
    index.ts             # MCP Server 入口
    tools/               # 工具定义
    resources/           # 资源定义
  package.json           # 依赖管理
  README.md              # 使用说明
```

### 发布到社区

1. **GitHub**：开源发布，接受社区贡献
2. **ClawHub**：发布到 OpenClaw 市场
3. **LobeHub**：发布到 LobeHub 市场
4. **npm**：作为 npm 包发布

### 🔀 双视角解读：Skill 的创建与分发

> **OPC 独行侠视角**
>
> 将个人最佳实践封装为 Skill，实现「一次编写、反复执行」。从最简单的 `SKILL.md` 开始——只需 name、description 和几条 Markdown 指令，就能让 AI 记住你的工作流。随着需求增长，逐步添加 scripts 和 references。

> **团队协作视角**
>
> Skill 是团队知识沉淀的载体。建立内部 Skill 仓库，将团队约定、代码规范、部署流程封装为 Skills 并纳入版本控制。由 Tech Lead 审批新 Skill 的引入，确保产物质量和安全性。分发前进行 provenance 签名，确保团队成员安装的 Skill 来自可信来源。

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
- Codex：从 .agents/skills/ 中的示例 Skill 起步
- OpenClaw：仅使用经过安全审计的 Skills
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
建议：建立内部 Skill 治理体系
- 审查来源和代码后再安装——权限、来源、审计、隔离缺一不可
- 建立白名单和内部镜像机制
- 依赖锁定，防止供应链攻击
- 审计日志记录所有 Skill 操作
- Tech Lead 拥有终裁权，可随时禁用存在风险的 Skill
- 定期安全审查，培训团队成员
```

---

> **澜汐的小叮嘱**：
>
> Skill 让 AI 更强大，但安全永远是第一位的。牵涉本地终端、文件系统和凭据的操作，必须回到权限、来源、审计和隔离四个维度来评估——这不是个人偏好，而是工程纪律。
>
> - 从官方 Skills 开始，逐步探索
> - 安装前审查代码，只选择经过验证的包
> - 创建自己的 Skill，让 AI 更懂你
> - 分享社区，共同成长
>
> —— 澜汐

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
> 第 1、2、9 篇都是最近 4 天内最新发布！
**更新时间**：2026-03-11
**版本**：v3.0（2026 年 3 月修订版）

---

## 🚀 下一步

下一章是**附录**，包含全书的总结、术语表、资源列表和澜汐的完结感言！

完成全书后，你就掌握了 2026 年 AI 编程的全部核心技能！

---

> 🧩 **澜汐的探索时间** · 第十四章
>
> （澜汐拿着放大镜，背着探险包，充满好奇心）
>
> Skill 生态就像一个大宝藏，有无数的技能等着你去发现！
>
> 澜汐的发现清单：
> 1. ClawHub 有 10,700+ 个 Skills
> 2. MCP Servers 有 50+ 个常用服务器
> 3. 你还可以自己创建 Skill！
>
> 看，这个 Skill 好有趣！那个也好棒！
>
> 澜汐陪你一起探索 Skill 的宝藏世界！
>
> —— 充满好奇的 澜汐
>
> **作者**：澜汐 | **版本**：v3.0 | **更新时间**：2026-03-11
