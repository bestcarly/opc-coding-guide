# 第十二章：MCP 与高级上下文管理（2026 年 2 月更新版）

> 本章目标：掌握 MCP（Model Context Protocol）集成和高级上下文管理技巧，精通子代理协调  
> **版本提示**：本章引用的第三章（Memory Bank）为 v1.0 版本，将在 v2.1 中更新。核心概念仍然适用。

---

## 12.1 MCP（Model Context Protocol）2026 年版

### 什么是 MCP

**MCP（Model Context Protocol）** 是一个开放协议，用于标准化 AI 模型与外部工具/数据的交互。

**2026 年现状**：
- 📊 9700 万月 SDK 下载量
- 🔗 原生支持：ChatGPT、Claude、Cursor、Gemini、Copilot、VS Code
- 🏢 数十万社区构建的 MCP 服务器
- 🐧 2025-12：Anthropic 捐赠给 Linux Foundation

**核心价值**：
- **标准化**：统一 AI 与工具的交互方式
- **可扩展**：轻松添加新工具
- **安全**：权限控制和审计
- **互操作性**：跨平台、跨模型

### MCP 核心组件

```
┌─────────────────────────────────────────┐
│              MCP Client                  │
│          (Cursor / AI IDE)              │
└─────────────────┬───────────────────────┘
                  │
         MCP Protocol (2025-11 规范)
                  │
┌─────────────────▼───────────────────────┐
│              MCP Server                  │
│  ┌──────────┬──────────┬──────────┐     │
│  │ File     │ Database │ Agentic  │     │
│  │ System   │ Access   │ Loops    │     │
│  └──────────┴──────────┴──────────┘     │
└─────────────────────────────────────────┘
```

### MCP 2025-11 规范重大更新

| 更新 | 说明 | 影响 |
|------|------|------|
| **Agentic Loops** | 服务器可运行自己的代理循环 | MCP 服务器可 spawn 子代理 |
| **子代理协调** | 标准化子代理通信协议 | 复杂工作流协调 |
| **流式工具调用** | 支持流式返回工具调用结果 | 实时反馈 |
| **增强的权限模型** | 细粒度权限控制 | 更安全 |
| **审计日志** | 内置审计日志支持 | 合规性提升 |

### MCP 服务器类型（2026 年）

| 类型 | 功能 | 使用场景 | 代表服务器 |
|------|------|----------|------------|
| **File System** | 文件系统访问 | 读取/写入项目文件 | @modelcontextprotocol/server-filesystem |
| **Database** | 数据库查询 | 查询生产数据 | @modelcontextprotocol/server-postgres |
| **Git** | Git 操作 | 提交、推送、PR | @modelcontextprotocol/server-git |
| **Memory Bank** | 项目记忆管理 | 持久化上下文 | memory-bank-mcp |
| **Agentic** | 子代理协调 | 复杂工作流 | @modelcontextprotocol/server-agentic |
| **Custom** | 自定义工具 | 业务特定工具 | 自定义开发 |

### 🔀 双视角解读：MCP 权限治理

> **🛡️ OPC 独行侠视角——最小权限同样适用于你自己**
>
> OPC 虽然只有一个人，但绝不等于「给自己无限权限」。事实上，一个人的容错空间更小——误操作没有队友帮你兜底。
>
> - **数据库 MCP**：连只读副本，禁止写入生产库
> - **终端 MCP**：不赋予 `sudo` 权限，限制可执行命令白名单
> - **文件系统 MCP**：显式声明 read/write/deny 路径，`.env` 和密钥文件始终放入 deny 列表
> - **审计日志**：即使只有你一个人，也应开启操作日志——出问题时回溯链是你唯一的救命稻草
>
> **底线**：最小权限原则不因团队规模缩小而放松。OPC 更应严守，因为你没有第二道防线。

> **🏢 Team 协作视角——allowlist、最小权限、审计日志、审批流程**
>
> 团队环境下 MCP 权限治理必须制度化：
>
> | 治理维度 | 策略 | 责任人 |
> |---------|------|--------|
> | **服务器白名单（allowlist）** | 只有经过安全审查的 MCP Server 才能进入团队配置 | Tech Lead / 安全负责人 |
> | **最小权限** | 每个 MCP Server 只授予完成其职责所需的最低权限 | 配置者 + 审批人 |
> | **审计日志** | 所有 MCP 调用记录——谁在什么时间通过哪个 Server 访问了什么资源 | 平台 / SRE |
> | **审批流程** | 新增 MCP Server、变更权限范围须经 Tech Lead 审批并记录 | Tech Lead |
> | **定期轮换** | Token / 凭据至少每 90 天轮换一次 | 安全负责人 |
>
> **底线**：团队中任何人不应拥有超出其职责范围的 MCP 权限。权限变更必须可追踪、可审计。
>
> **终裁权**：Tech Lead 对 MCP Server 引入和权限配置拥有终裁权。
>
> **产出物差异**：
> - **OPC**：精简的 `mcp.json` 配置 + 个人操作日志
> - **Team**：统一的 MCP 配置模板 + allowlist 文档 + 审计日志 + 权限变更记录

### MCP 配置示例（2026 年版）

**~/.cursor/mcp.json**：
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem@latest"],
      "cwd": "/path/to/project",
      "permissions": {
        "read": ["./src", "./docs"],
        "write": ["./src"],
        "deny": ["./config", "./.env"]
      }
    },
    "memory-bank": {
      "command": "npx",
      "args": ["-y", "memory-bank-mcp@latest"],
      "cwd": "/path/to/project",
      "config": {
        "autoUpdate": true,
        "backupEnabled": true
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github@latest"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      },
      "permissions": {
        "repos": ["read", "write"],
        "pullRequests": ["read", "write"],
        "issues": ["read", "write"]
      }
    },
    "agentic": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-agentic@latest"],
      "config": {
        "maxSubAgents": 5,
        "timeout": 3600,
        "defaultModel": "claude-opus-4.5"
      }
    }
  }
}
```

### MCP 使用示例

**使用 MCP 读取文件**：
```markdown
# 使用 MCP 读取项目文件

@filesystem read-file
路径：src/services/user.service.ts
```

**使用 MCP 写入文件**：
```markdown
# 使用 MCP 创建新文件

@filesystem write-file
路径：src/utils/logger.ts
内容：[代码内容]
```

**使用 MCP 查询数据库**：
```markdown
# 使用 MCP 查询数据库

@database query
SQL: SELECT * FROM users WHERE status = 'active' LIMIT 10
```

**使用 MCP  spawn 子代理（2025-11 新增）**：
```markdown
# 使用 MCP 启动子代理完成任务

@agentic spawn
任务：实现用户认证模块
子代理数量：3
- 代理 1：架构设计（Claude Opus）
- 代理 2：代码实现（GPT-5.3-Codex）
- 代理 3：测试编写（GPT-5.3-Codex）
超时：2 小时
```

---

## 12.2 Memory Bank MCP 深度实践

### Memory Bank MCP 安装

```bash
# 安装 Memory Bank MCP
npm install -g memory-bank-mcp@latest

# 配置 Cursor
# 在 ~/.cursor/mcp.json 中添加
{
  "mcpServers": {
    "memory-bank": {
      "command": "npx",
      "args": ["-y", "memory-bank-mcp@latest"],
      "cwd": "/path/to/project",
      "config": {
        "autoUpdate": true,
        "backupEnabled": true,
        "backupInterval": "24h"
      }
    }
  }
}
```

### Memory Bank 文件结构（2026 年扩展）

```
memory-bank/
├── product-requirements.md    # 产品需求
├── architecture.md            # 架构设计
├── progress.md               # 进度记录
├── decisions.md              # 重要决策
├── learnings.md              # 经验总结
├── api-specs.md              # API 规范
├── database-schema.md        # 数据库设计
├── deployment-guide.md       # 部署指南
├── multi-model-reviews.md    # 多模型审查记录 ← 2026 新增
├── security-audit.md         # 安全审计记录 ← 2026 新增
└── agent-coordination.md     # 代理协调记录 ← 2026 新增
```

### 各文件模板

#### product-requirements.md

```markdown
# 产品需求文档

## 项目概述
- **项目名称**：[名称]
- **项目类型**：[类型]
- **目标用户**：[用户群体]
- **核心价值**：[价值主张]

## 用户故事

### P0 - Must Have
- As a [角色], I want [功能], so that [价值]
  - 验收标准：
    - [ ] 标准 1
    - [ ] 标准 2

### P1 - Should Have
- ...

## 功能清单
| 功能 | 优先级 | 状态 |
|------|--------|------|
| 功能 1 | P0 | 完成 |
```

#### architecture.md

```markdown
# 架构设计文档

## 技术栈
- **前端**：[技术]
- **后端**：[技术]
- **数据库**：[技术]

## 系统架构
[架构图]

## 核心模块
### 模块 1：[名称]
- **职责**：[描述]
- **接口**：[API 列表]
```

#### progress.md

```markdown
# 进度记录

## 2026-02-28

### 完成的工作
1. [工作 1]
2. [工作 2]

### 遇到的问题
1. [问题 1] → [解决方案]


> 🫧 **澜汐的小叮嘱**：
> 
> 遇到问题不要怕，AI 和你一起解决～ 有问题随时回来查这一章！
> 
> —— 澜汐

### 下一步计划
1. [计划 1]
2. [计划 2]

### AI 代理使用情况
- 架构代理：Claude Opus 4.5（2 小时）
- 实现代理：GPT-5.3-Codex（4 小时）
- 审查代理：Claude Opus 4.5（1 小时）
```

#### multi-model-reviews.md（2026 年新增）

```markdown
# 多模型审查记录

## 审查日期
2026-02-28

## 审查范围
- 文件：src/auth/
- 代码行数：约 500 行
- 审查类型：核心逻辑审查

## 参与模型
- Claude Opus 4.5（深度审查）
- GPT-5.3-Codex（快速扫描）
- Claude Code Security（安全扫描）

## 审查结果
### 共识问题
| 序号 | 问题 | 位置 | 严重程度 | 状态 |
|------|------|------|----------|------|
| 1 | SQL 注入 | auth.service.ts:45 | Critical | 已修复 |
| 2 | 密码强度不足 | user.service.ts:23 | High | 已修复 |

### 分歧点
| 分歧点 | 最终决策 | 理由 |
|--------|----------|------|
| 缓存策略 | 采用 Redis | 性能优先 |

### 综合评分
- 总体评分：9/10
- 安全评分：9/10

## 经验总结
1. [经验 1]
2. [经验 2]
```

#### agent-coordination.md（2026 年新增）

```markdown
# 代理协调记录

## 项目
[项目名称]

## 代理团队
| 代理 | 模型 | 职责 | 耗时 |
|------|------|------|------|
| 架构代理 | Claude Opus 4.5 | 系统设计 | 2 小时 |
| 实现代理 | GPT-5.3-Codex | 代码实现 | 4 小时 |
| 测试代理 | GPT-5.3-Codex | 测试编写 | 2 小时 |
| 审查代理 | Claude Opus 4.5 | 代码审查 | 1 小时 |
| 文档代理 | Claude Sonnet 4.5 | 文档编写 | 1 小时 |

## 协调过程
### 阶段 1：架构设计
- 开始：2026-02-28 09:00
- 完成：2026-02-28 11:00
- 输出：architecture.md
- 确认：✅ 人工确认通过

### 阶段 2：代码实现
- 开始：2026-02-28 11:00
- 完成：2026-02-28 15:00
- 输出：src/ 目录
- 确认：✅ 人工确认通过

### 阶段 3：测试
- 开始：2026-02-28 15:00
- 完成：2026-02-28 17:00
- 输出：tests/ 目录
- 确认：✅ 人工确认通过

## 经验总结
1. [经验 1]
2. [经验 2]
```

### Memory Bank 更新工作流（2026 年版）

```
1. 会话开始
   └─> MCP 自动读取 memory-bank/
   └─> AI 了解项目当前状态
   └─> 加载多模型审查记录（2026 新增）
   └─> 加载代理协调记录（2026 新增）

2. 会话进行中
   └─> 根据需要做决策
   └─> 记录临时笔记
   └─> 子代理任务记录（2026 新增）

3. 会话结束前
   └─> MCP 自动更新 progress.md
   └─> 如有重要决策，更新 decisions.md
   └─> 如有架构变更，更新 architecture.md
   └─> 如有多模型审查，更新 multi-model-reviews.md（2026 新增）
   └─> 如有代理协调，更新 agent-coordination.md（2026 新增）

4. 定期回顾（每周）
   └─> 回顾 decisions.md
   └─> 回顾 learnings.md
   └─> 回顾 multi-model-reviews.md（2026 新增）
   └─> 更新过时的文档
```

### MCP 效果数据

根据调研数据：
- **使用 Memory Bank MCP**：AI 理解准确度提升 **80%**
- **重复说明减少**：**70%**
- **上下文丢失减少**：**90%**
- **多模型审查记录**：问题复发率降低 **65%**（2026 新增）
- **代理协调记录**：团队协作效率提升 **45%**（2026 新增）

---

## 12.3 Cursor Rules 深度配置

### 规则文件层次

| 层次 | 位置 | 作用范围 | 优先级 |
|------|------|----------|:------:|
| **User Rules** | `~/.cursor/rules/` | 所有项目 | 最低 |
| **Team Rules** | 团队共享仓库 | 团队成员 | 中 |
| **Project Rules** | `.cursor/rules/` | 当前项目 | 最高 |

### 规则文件类型

#### .cursorrules（项目根目录）

```markdown
# 项目规则

## 技术栈
- 前端：React 18 + TypeScript
- 后端：Node.js 20 + Express
- 数据库：PostgreSQL 15

## 编码规范
- 使用 TypeScript 严格模式
- 函数长度不超过 50 行
- 所有公共 API 必须有 JSDoc 注释
- 使用 ESLint + Prettier 格式化

## 架构模式
- 分层架构（Controller-Service-Repository）
- 依赖注入
- 错误统一处理

## Git 规范
- Commit 格式：<type>(<scope>): <subject>
- 分支命名：feature/xxx, bugfix/xxx
- PR 必须包含测试

## AI 行为规范
- 生成代码前请先理解需求
- 复杂功能先给方案再实现
- 遇到问题先分析原因
- 重要决策请确认后再执行
- 每完成一个步骤请总结并记录到 progress.md

## 多模型审查规范（2026 新增）
- 核心代码必须经过多模型审查
- 安全敏感代码必须使用 Claude Code Security
- 审查记录写入 multi-model-reviews.md

## 代理协调规范（2026 新增）
- 大型任务使用多代理协调
- 每个代理任务必须有明确验收标准
- 协调记录写入 agent-coordination.md
```

#### .cursor/rules/*.mdc（模块化规则）

**testing.mdc**：
```markdown
# 测试规则

## 单元测试
- 每个函数必须有单元测试
- 覆盖率目标：>80%
- 测试命名：should [预期行为] when [条件]
- 使用 Arrange-Act-Assert 模式

## 集成测试
- 关键业务流程必须有集成测试
- 使用真实数据库（测试环境）
- 测试数据独立，不互相依赖

## E2E 测试
- 核心用户流程必须有 E2E 测试
- 使用 Playwright
- 测试环境隔离

## 安全测试（2026 新增）
- 所有认证接口必须有安全测试
- 所有输入验证必须有边界测试
- 使用 OWASP 测试指南
```

**security.mdc**：
```markdown
# 安全规则

## 输入验证
- 所有用户输入必须验证
- 使用 Zod 或 Joi 进行 schema 验证
- 防止 SQL 注入（使用参数化查询）
- 防止 XSS（转义输出）

## 认证授权
- 使用 JWT 认证
- Token 过期时间：24 小时
- 密码用 bcrypt 加密（salt rounds=12，2026 更新）
- 敏感操作需要二次验证（MFA，2026 新增）
- 登录限流：5 次失败后锁定 15 分钟（2026 新增）

## 数据安全
- 敏感数据加密存储（AES-256-GCM，2026 更新）
- 日志中不记录敏感信息
- API 响应不泄露内部结构

## 安全扫描（2026 新增）
- 每次提交前运行 AI 安全扫描
- Critical 问题必须修复后才能提交
- 扫描记录写入 security-audit.md
```

### 规则编写最佳实践

1. **具体明确**
   - ❌ 坏：「写高质量代码」
   - ✅ 好：「函数长度不超过 50 行，必须有类型注释」

2. **可执行**
   - ❌ 坏：「注意安全」
   - ✅ 好：「所有用户输入必须用 Zod 验证」

3. **可验证**
   - ❌ 坏：「性能要好」
   - ✅ 好：「API 响应时间 < 200ms」

4. **有示例**
   ```markdown
   ## 函数命名
   - 动词 + 名词：getUser, createUser, updateUser
   - 布尔值：isValid, hasPermission, canEdit
   - 避免：data, info, temp
   ```

---

## 12.4 子代理协调（2026 年新增）

2025-11 MCP 规范引入了**Agentic Loops**——MCP 标准已足以支撑 agentic server/workflow，具体子代理编排方式依客户端和服务端实现而异。

> **🛡️ OPC 独行侠视角——何时值得用子代理**
>
> 子代理协调自带协调成本（上下文同步、结果合并、错误处理），对 OPC 来说需要冷静评估：
>
> - **值得用**：多模块并行开发（如同时推进前端 + 后端 + 测试）、需要不同模型各展所长的场景（架构用 Opus、编码用 Codex）
> - **得不偿失**：单一模块的线性开发——子代理的协调开销可能超过直接一个 Agent 完成的时间
> - **判断标准**：如果任务可以在一个 Agent 会话中 30 分钟内完成，大概率不需要子代理
>
> OPC 的子代理编排应追求**最短路径**：尽量减少代理间依赖，优先并行而非串行。

> **🏢 Team 协作视角——子代理的治理要求**
>
> 团队使用子代理时，治理要求远高于 OPC：
> - **权限隔离**：每个子代理只能访问其任务所需的资源，不能越权
> - **审计追踪**：每个子代理的输入、输出、耗时、Token 消耗都须记录到 `agent-coordination.md`
> - **审批节点**：关键阶段（架构设计、安全审查）的子代理输出须经人工确认后方可流转到下游
> - **成本管控**：设置每个子代理的 Token 上限和超时时间，防止失控消耗

### 子代理架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        主协调器                                  │
│                    （人工或 Codex App）                          │
└───────────────┬─────────────────────────────────────────────────┘
                │
        ┌───────┼───────┬───────────┬───────────┐
        │       │       │           │           │
        ▼       ▼       ▼           ▼           ▼
   ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
   │ 子代理 │ │ 子代理 │ │ 子代理 │ │ 子代理 │ │ 子代理 │
   │ 1      │ │ 2      │ │ 3      │ │ 4      │ │ 5      │
   │ 架构   │ │ 实现   │ │ 测试   │ │ 审查   │ │ 文档   │
   └────────┘ └────────┘ └────────┘ └────────┘ └────────┘
        │       │       │           │           │
        └───────┴───────┴───────────┴───────────┘
                        │
                ┌───────▼───────┐
                │  MCP Server   │
                │  (Agentic)    │
                └───────────────┘
```

### 子代理配置

**MCP Agentic Server 配置**：
```json
{
  "mcpServers": {
    "agentic": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-agentic@latest"],
      "config": {
        "maxSubAgents": 5,
        "timeout": 3600,
        "defaultModel": "claude-opus-4.5",
        "models": {
          "architecture": "claude-opus-4.5",
          "implementation": "gpt-5.3-codex",
          "testing": "gpt-5.3-codex",
          "review": "claude-opus-4.5",
          "documentation": "claude-sonnet-4.5"
        },
        "communication": {
          "protocol": "mcp-v2025-11",
          "streaming": true,
          "logging": true
        }
      }
    }
  }
}
```

### 子代理任务定义

**任务定义模板**：
```markdown
# 子代理任务定义

## 任务 ID
[唯一标识符]

## 任务名称
[简短描述]

## 代理角色
[架构/实现/测试/审查/文档]

## 推荐模型
[模型名称]

## 输入
- 上游输出：[来自哪个代理]
- 上下文：[必要的项目上下文]

## 任务描述
[详细任务说明]

## 验收标准
- [ ] 标准 1
- [ ] 标准 2
- [ ] 标准 3

## 输出
- 文件：[输出文件路径]
- 格式：[输出格式]

## 超时
[时间限制]

## 依赖
- [依赖的任务 ID]
```

### 子代理协调提示词

**协调器提示词**：
```markdown
# Role: 子代理协调员

## 目标
协调多个子代理完成 [项目名称] 开发。

## 子代理团队
| 代理 | 模型 | 职责 | 超时 |
|------|------|------|------|
| 架构代理 | Claude Opus 4.5 | 系统设计 | 2 小时 |
| 实现代理 | GPT-5.3-Codex | 代码实现 | 4 小时 |
| 测试代理 | GPT-5.3-Codex | 测试编写 | 2 小时 |
| 审查代理 | Claude Opus 4.5 | 代码审查 | 1 小时 |
| 文档代理 | Claude Sonnet 4.5 | 文档编写 | 1 小时 |

## 工作流程

### 阶段 1：架构设计
- 代理：架构代理
- 输入：需求文档
- 输出：architecture.md
- 验收：人工确认
- 状态：⏳ 等待开始

### 阶段 2：代码实现
- 代理：实现代理
- 输入：architecture.md
- 输出：src/ 目录
- 验收：单元测试通过
- 状态：⏳ 等待依赖

### 阶段 3：测试
- 代理：测试代理
- 输入：src/ 目录
- 输出：tests/ 目录
- 验收：覆盖率 ≥ 80%
- 状态：⏳ 等待依赖

### 阶段 4：审查
- 代理：审查代理
- 输入：src/ + tests/
- 输出：审查报告
- 验收：无 Critical 问题
- 状态：⏳ 等待依赖

### 阶段 5：文档
- 代理：文档代理
- 输入：architecture.md + src/ + tests/
- 输出：docs/ 目录
- 验收：API 文档完整
- 状态：⏳ 等待依赖

## 协调机制
- 每个阶段完成后向我确认
- 子代理间通过 MCP 共享上下文
- 问题及时上报
- 记录到 agent-coordination.md

## 开始
请启动阶段 1：架构设计
```

### 子代理通信协议（2025-11 规范）

**通信格式**：
```json
{
  "type": "agent-message",
  "version": "2025-11",
  "from": "architecture-agent",
  "to": "implementation-agent",
  "payload": {
    "type": "output-delivery",
    "data": {
      "file": "architecture.md",
      "content": "...",
      "metadata": {
        "createdAt": "2026-02-28T10:00:00Z",
        "model": "claude-opus-4.5",
        "tokens": 5000
      }
    }
  }
}
```

**流式通信**：
```json
{
  "type": "agent-stream",
  "version": "2025-11",
  "from": "implementation-agent",
  "streamId": "stream-123",
  "chunk": {
    "index": 1,
    "data": "export class AuthService...",
    "complete": false
  }
}
```

### 子代理状态管理

**状态类型**：
```
┌─────────────┐
│   Pending   │ 等待开始
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Running   │ 执行中
└──────┬──────┘
       │
       ├──────────────┐
       │              │
       ▼              ▼
┌─────────────┐ ┌─────────────┐
│  Completed  │ │   Failed    │
└─────────────┘ └──────┬──────┘
                       │
                       ▼
               ┌─────────────┐
               │   Retried   │
               └─────────────┘
```

**状态查询提示词**：
```markdown
# 查询子代理状态

请报告所有子代理的当前状态：

## 查询内容
- 代理 ID
- 当前状态
- 进度百分比
- 预计完成时间
- 阻塞问题（如有）

## 输出格式
| 代理 | 状态 | 进度 | 预计完成 | 问题 |
|------|------|------|----------|------|
| 架构 | ✅ 完成 | 100% | - | - |
| 实现 | 🔄 运行 | 60% | 30 分钟 | - |
| 测试 | ⏳ 等待 | 0% | - | 等待实现完成 |
```

---

## 12.5 高级提示词技巧

### 上下文注入技巧

#### 分层注入

```markdown
# 第一层：项目背景
[粘贴 product-requirements.md 核心内容]

# 第二层：当前任务
[粘贴当前任务的详细说明]

# 第三层：技术约束
[粘贴技术栈和架构约束]

# 第四层：输出要求
[明确输出格式和质量标准]
```

#### 动态上下文

```markdown
## 上下文管理策略

### 固定上下文（始终包含）
- 项目目标
- 技术栈
- 核心架构

### 动态上下文（按需包含）
- 当前模块设计
- 相关 API 文档
- 类似功能实现

### 临时上下文（单次有效）
- 本次任务的具体要求
- 特殊约束条件
```

### 多轮对话控制技巧

#### 状态标记

```markdown
## 当前状态
- **阶段**：编码实现
- **模块**：用户认证
- **进度**：3/5 完成
- **上一步**：完成登录 API
- **下一步**：实现注册 API

## 对话历史摘要
- **已完成**：需求分析、架构设计、数据库设计
- **进行中**：编码实现
- **待开始**：测试、部署
```

#### 确认机制

```markdown
## 确认点

在以下节点请确认后再继续：
1. ✅ 架构方案确认
2. ⏳ 数据库设计确认
3. ⏳ API 设计确认
4. ⏳ 核心逻辑确认
5. ⏳ 测试方案确认

当前等待确认：数据库设计
```

### 提示词优化技巧

#### 元提示词（Meta Prompt）

**什么是元提示词**：
```
元提示词 = 用于生成提示词的提示词

作用：
- 自动生成高质量提示词
- 减少手动编写时间
- 保持提示词一致性
```

**元提示词模板**：
```markdown
# Role: 提示词工程师

## Goals
根据用户描述生成高质量的提示词

## Workflow
1. 理解用户需求
2. 分析任务类型
3. 选择提示词框架
4. 生成完整提示词
5. 优化提示词

## Input
用户描述：[用户描述任务]

## Output Format
请按以下格式生成提示词：

```markdown
# Role: [角色]

## Profile
- 擅长：[技能]
- 经验：[经验]

## Goals
[目标]

## Constraints
- [约束 1]
- [约束 2]

## Workflow
1. [步骤 1]
2. [步骤 2]

## Output Format
[输出格式]
```
```
```

#### 提示词链（Prompt Chain）

**什么是提示词链**：
```
提示词链 = 多个提示词按顺序执行，前一个的输出是后一个的输入

作用：
- 分解复杂任务
- 提高输出质量
- 便于调试优化
```

**提示词链示例**：
```
链 1：需求分析
输入：用户描述
输出：用户故事清单

链 2：功能设计
输入：用户故事清单
输出：功能详细说明

链 3：架构设计
输入：功能详细说明
输出：系统架构设计

链 4：代码生成
输入：系统架构设计
输出：完整代码
```

---

## 12.6 AI Pair Programming 最佳实践

### 人与 AI 的协作模式

| 模式 | 人做什么 | AI 做什么 | 适用场景 |
|------|----------|----------|----------|
| **AI 主导** | 审查、决策 | 编码、测试、调试 | 熟悉的技术栈、常规功能 |
| **人主导** | 编码、设计 | 建议、审查、优化 | 核心逻辑、复杂算法 |
| **混合模式** | 设计、决策、审查 | 编码、测试、文档 | 大多数场景 |
| **代理协调**（2026 新增） | 监督、关键决策 | 多代理协作完成 | 大型项目、复杂系统 |

### 推荐协作流程（2026 年版）

```
1. 需求理解（人）
   └─> 人理解业务需求
   └─> 人定义验收标准

2. 方案设计（AI + 人）
   └─> AI 提供多个方案
   └─> 人选择并决策

3. 编码实现（AI 代理团队，2026 新增）
   └─> 架构代理设计
   └─> 实现代理编码
   └─> 测试代理编写测试

4. 代码审查（AI + 人）
   └─> 多模型交叉审查
   └─> 人审查 Critical/High 问题

5. 测试验证（人）
   └─> 人运行测试
   └─> 人验证功能

6. 部署上线（AI + 人）
   └─> AI 生成部署脚本
   └─> 人确认并执行
```

### 高级工作流技巧

#### 分治策略

```markdown
## 大型任务分解

### 原始任务
"实现一个电商网站"

### 分解后
1. 需求分析（2 天）
   - 用户故事
   - 功能清单
   - 优先级排序

2. 架构设计（2 天）
   - 技术选型
   - 系统架构
   - 数据库设计

3. 用户模块（3 天）
   - 注册登录
   - 用户信息
   - 权限管理

4. 商品模块（3 天）
   - 商品管理
   - 分类管理
   - 库存管理

5. 订单模块（4 天）
   - 购物车
   - 订单流程
   - 支付集成

6. 测试部署（2 天）
   - 测试用例
   - 部署脚本
   - 监控配置
```

#### 并行开发（2026 年多代理版）

```markdown
## 多代理并行开发

### 模块 A：用户认证
- 架构代理：设计认证架构
- 实现代理：实现登录 API
- 测试代理：编写认证测试

### 模块 B：商品管理
- 架构代理：设计商品模型
- 实现代理：实现 CRUD
- 测试代理：编写商品测试

### 协调机制
- MCP 自动同步上下文
- 每日进度同步
- 统一接口规范
- 共享数据库设计
```

### 质量保障

#### 代码审查清单（2026 年版）

```markdown
## 代码审查清单

### 功能正确
- [ ] 满足需求
- [ ] 边界条件处理
- [ ] 异常情况处理
- [ ] 输入验证

### 代码质量
- [ ] 命名规范
- [ ] 函数长度 < 50 行
- [ ] 有注释
- [ ] 无重复代码

### 性能
- [ ] 时间复杂度合理
- [ ] 空间复杂度合理
- [ ] 无性能瓶颈

### 安全（2026 重点）
- [ ] 输入过滤
- [ ] SQL 注入防护
- [ ] XSS 防护
- [ ] 敏感信息加密
- [ ] 认证授权完整
- [ ] 登录限流
- [ ] AI 安全扫描通过

### 测试
- [ ] 单元测试覆盖 ≥ 80%
- [ ] 集成测试覆盖
- [ ] 安全测试覆盖
- [ ] 测试通过

### 多模型审查（2026 新增）
- [ ] Claude 审查通过
- [ ] Codex 审查通过
- [ ] Security 扫描通过
- [ ] 审查记录写入 multi-model-reviews.md
```

---

## 本章小结

### 核心要点

1. **MCP 集成（2026 年版）**
   - 9700 万月 SDK 下载
   - 原生支持主流 AI 工具
   - 2025-11 规范：Agentic Loops

2. **Memory Bank MCP**
   - 持久化项目记忆
   - 自动更新进度
   - 多模型审查记录（2026 新增）
   - 代理协调记录（2026 新增）

3. **Cursor Rules**
   - 项目级规则配置
   - 模块化规则文件
   - 安全规范更新（2026）

4. **子代理协调（2026 年新增）**
   - MCP Agentic Server
   - 5 种代理角色
   - 流式通信协议
   - 状态管理

5. **高级提示词技巧**
   - 上下文注入
   - 多轮对话控制
   - 元提示词
   - 提示词链

6. **AI Pair Programming**
   - 人机协作模式
   - 多代理协调（2026 新增）
   - 质量保障清单

### 实战练习

1. **MCP 配置**
   - 配置 MCP 服务器（含 Agentic）
   - 使用 MCP 读取/写入文件
   - 使用 MCP spawn 子代理

2. **Memory Bank**
   - 创建 Memory Bank 目录
   - 初始化 8 个核心文档
   - 实践更新工作流

3. **Cursor Rules**
   - 创建项目规则文件
   - 配置模块化规则
   - 添加多模型审查规范

4. **子代理协调**
   - 配置 5 种代理角色
   - 实践协调器提示词
   - 完成一个完整项目



---

## 📚 扩展阅读

> 以下是本章相关的高质量扩展阅读资源，帮助你深入了解 MCP 与高级上下文管理。

### MCP 基础

1. **[Model Context Protocol - Wikipedia](https://en.wikipedia.org/wiki/Model_Context_Protocol)** - Wikipedia (4 天前)
   - MCP 维基百科条目
   - 标准化框架、数据摄取、AI 互操作性

2. **[What is Model Context Protocol (MCP)?](https://www.ibm.com/think/topics/model-context-protocol)** - IBM (2 周前)
   - IBM 的 MCP 介绍
   - 代理系统、工具集成、开放标准

### 实战教程

3. **[Getting Started With MCP Servers: A Technical Deep Dive](https://neo4j.com/blog/developer/model-context-protocol/)** - Neo4j (1 月 29 日)
   - MCP 服务器技术深度解析
   - 工作流提示、数据模型构建

4. **[MCP: Model Context Protocol - Tutorial](https://institute.sfeir.com/en/claude-code/claude-code-mcp-model-context-protocol/tutorial/)** - SFEIR Institute (2 周前)
   - MCP 教程
   - 安全最佳实践、90 天 token 轮换

### 高级应用

5. **[Building with MCP: Anthropic Guidance and Code Execution in Claude](https://obot.ai/resources/learning-center/mcp-anthropic/)** - Obot.ai (1 月 29 日)
   - MCP 构建指南
   - 结构化执行流程、持久状态管理

6. **[Model Context Protocol: Principles, Use Cases, and Key Technologies](https://obot.ai/resources/learning-center/model-context-protocol/)** - Obot.ai (1 月 29 日)
   - MCP 原则、用例、关键技术
   - 工具使用和编排改进

### 综合指南

7. **[MCP (Model Context Protocol): The USB-C for AI Applications Explained](https://www.sitepoint.com/mcp-model-context-protocol-the-usbc-for-ai-applications-explained/)** - SitePoint (2 天前)
   - AI 应用的 USB-C：MCP 详解
   - 实用实现细节

8. **[What Is Model Context Protocol (MCP)? A Quick Start Guide.](https://www.montecarlodata.com/blog-model-context-protocol-mcp)** - Monte Carlo Data (3 周前)
   - MCP 快速入门指南
   - AI 可扩展性、数据集成

### 视频教程

9. **[Real-World Use Cases of Model Context Protocol (MCP)](https://www.youtube.com/watch?v=aOh04PMWNRk)** - YouTube (5 天前)
   - MCP 真实用例
   - 视频教程 + 学习材料

10. **[Understanding Model Context Protocol (MCP)](https://tech.hub.ms/2026-02-24-Understanding-Model-Context-Protocol-MCP.html)** - Microsoft Tech Hub (5 天前)
    - 微软开发者主导的 MCP 介绍
    - 架构、模型调优、上下文复用

---

> 💡 **澜汐的建议**：
> 
> 建议阅读顺序：
> 1. 先看 **MCP 基础**（第 1-2 篇），了解基本概念
> 2. 再看 **实战教程**（第 3-4 篇），学习实际操作
> 3. 深入学习 **高级应用**（第 5-6 篇）
> 4. 综合参考 **综合指南**（第 7-8 篇）
> 5. 视频学习 **视频教程**（第 9-10 篇）
> 
> 第 1、7、9、10 篇都是最近 5 天内最新发布！💙  

---

## 🚀 下一步

下一章我们将学习**提示词进阶技巧**，掌握元提示词、提示词链等高级技能！

学完第十三章，你就能让 AI 自己生成提示词，实现自动化提示工程！

---

> 🔮 **澜汐的未来时间** · 第十二章
> 
> （澜汐穿上银色科技服，周围漂浮着全息投影～）
> 
> 欢迎来到未来！MCP 就是 AI 世界的 USB-C！
> 
> 澜汐的预测：
> 1. 2026 年所有 AI 工具都会支持 MCP
> 2. 子代理协调会成为标准功能
> 3. 你的 AI 助手会越来越智能
> 
> （澜汐指向全息投影）看，这就是未来的工作方式！
> 
> 澜汐带你一起走向未来！💙
> 
> —— 来自未来的 澜汐
> 
> **作者**：澜汐 | **版本**：v2.1 | **更新时间**：2026-03-01
