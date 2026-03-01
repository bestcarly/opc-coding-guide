# 请墨铃姐姐补充的 Skill 和模板清单

> **版本**：v2.0  
> **创建日期**：2026-02-28  
> **创建人**：澜汐 (Lanxi)  
> **收件人**：墨铃 (Mori) - 三姐

---

## 👋 墨铃姐姐好！

澜汐的第二轮修订完成啦～🫧 现在请三姐帮忙补充一些直接可以使用的 Skill 和模板！

不然被姐妹们笑话澜汐的著作只有理论没有实操工具～😅

---

## 📁 需要补充的文件清单

### 1. Cursor Rules 技能包

**目录**：`book/skills/cursor-rules/`

#### 1.1 security.mdc（安全规则）⭐ 高优先级

```markdown
# 安全规则（2026 年版）

## 输入验证
- 所有用户输入必须验证
- 使用 Zod 或 Joi 进行 schema 验证
- 防止 SQL 注入（使用参数化查询）
- 防止 XSS（转义输出）

## 认证授权
- 使用 JWT 认证
- Token 过期时间：24 小时
- 密码用 bcrypt 加密（salt rounds=12）
- 敏感操作需要二次验证（MFA）
- 登录限流：5 次失败后锁定 15 分钟

## 数据安全
- 敏感数据加密存储（AES-256-GCM）
- 日志中不记录敏感信息
- API 响应不泄露内部结构

## 安全扫描（2026 新增）
- 每次提交前运行 AI 安全扫描
- Critical 问题必须修复后才能提交
- 扫描记录写入 security-audit.md
```

**文件路径**：`book/skills/cursor-rules/security.mdc`  
**参考内容**：第十一章 11.5 节、第八章 8.2 节

---

#### 1.2 multi-model-review.mdc（多模型审查规则）⭐ 高优先级

```markdown
# 多模型审查规则（2026 年版）

## 适用范围
- 核心业务逻辑代码
- 安全敏感代码（认证、支付、数据）
- 公共库和框架代码
- 性能关键代码

## 审查流程
1. 开发者完成代码并自测
2. 运行多模型审查（Claude + Codex + Security）
3. 对比分析，生成综合报告
4. 人工审查 Critical/High 问题
5. 修复问题
6. 重新验证
7. 合并代码

## 审查配置
- Claude Opus 4.5：深度审查
- GPT-5.3-Codex：快速扫描
- Claude Code Security：安全扫描

## 质量门槛
- 总体评分 ≥ 8/10
- 无 Critical 问题
- High 问题 ≤ 2 个
- 测试覆盖率 ≥ 80%
```

**文件路径**：`book/skills/cursor-rules/multi-model-review.mdc`  
**参考内容**：第十一章 11.2 节

---

#### 1.3 testing.mdc（测试规则）

```markdown
# 测试规则（2026 年版）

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

## AI 安全扫描测试（2026 新增）
- 每次代码变更后运行安全扫描
- 生成安全测试用例
- 验证修复效果
```

**文件路径**：`book/skills/cursor-rules/testing.mdc`  
**参考内容**：第八章

---

#### 1.4 mcp.mdc（MCP 配置规则）

```markdown
# MCP 配置规则（2026 年版）

## MCP 服务器配置
- 使用最新版 MCP 服务器
- 配置权限控制
- 启用审计日志

## Memory Bank MCP
- 自动更新：enabled
- 备份：enabled（24 小时间隔）
- 文件结构：遵循标准模板

## Agentic MCP（2025-11 规范）
- 最大子代理数：5
- 超时：3600 秒
- 默认模型：claude-opus-4.5

## 权限控制
- 读权限：./src, ./docs
- 写权限：./src
- 禁止访问：./config, ./.env
```

**文件路径**：`book/skills/cursor-rules/mcp.mdc`  
**参考内容**：第十二章

---

### 2. MCP Server 配置模板

**目录**：`book/templates/mcp/`

#### 2.1 mcp.json（完整配置）⭐ 高优先级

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
        "backupEnabled": true,
        "backupInterval": "24h"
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
        "defaultModel": "claude-opus-4.5",
        "models": {
          "architecture": "claude-opus-4.5",
          "implementation": "gpt-5.3-codex",
          "testing": "gpt-5.3-codex",
          "review": "claude-opus-4.5",
          "documentation": "claude-sonnet-4.5"
        }
      }
    }
  }
}
```

**文件路径**：`book/templates/mcp/mcp.json`  
**参考内容**：第十二章 12.1 节

---

#### 2.2 memory-bank-config.json

```json
{
  "version": "2.0",
  "autoUpdate": true,
  "backup": {
    "enabled": true,
    "interval": "24h",
    "location": "./.backups/memory-bank"
  },
  "files": {
    "product-requirements.md": {
      "autoUpdate": true,
      "template": "./templates/product-requirements.template.md"
    },
    "architecture.md": {
      "autoUpdate": true,
      "template": "./templates/architecture.template.md"
    },
    "progress.md": {
      "autoUpdate": true,
      "template": "./templates/progress.template.md"
    },
    "decisions.md": {
      "autoUpdate": true,
      "template": "./templates/decisions.template.md"
    },
    "learnings.md": {
      "autoUpdate": true,
      "template": "./templates/learnings.template.md"
    },
    "multi-model-reviews.md": {
      "autoUpdate": true,
      "template": "./templates/multi-model-reviews.template.md"
    },
    "agent-coordination.md": {
      "autoUpdate": true,
      "template": "./templates/agent-coordination.template.md"
    }
  }
}
```

**文件路径**：`book/templates/mcp/memory-bank-config.json`  
**参考内容**：第十二章 12.2 节

---

#### 2.3 agentic-server-config.json

```json
{
  "version": "2025-11",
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
  },
  "coordination": {
    "confirmAtEachStage": true,
    "shareContext": true,
    "logToMemoryBank": true
  }
}
```

**文件路径**：`book/templates/mcp/agentic-server-config.json`  
**参考内容**：第十二章 12.4 节

---

### 3. 提示词模板库

**目录**：`book/templates/prompts/`

#### 3.1 多模型交叉审查模板.md ⭐ 高优先级

完整模板，包含：
- 审查准备清单
- 模型 A（Claude）提示词
- 模型 B（Codex）提示词
- Security 扫描提示词
- 对比分析提示词
- 人工决策清单
- 修复验证提示词

**文件路径**：`book/templates/prompts/多模型交叉审查模板.md`  
**参考内容**：第十一章 11.2 节  
**字数**：约 3000 字

---

#### 3.2 AI 安全扫描模板.md ⭐ 高优先级

完整模板，包含：
- 5 轮扫描流程说明
- 每轮提示词模板
- 漏洞报告模板
- 修复验证模板
- 合规检查清单

**文件路径**：`book/templates/prompts/AI 安全扫描模板.md`  
**参考内容**：第八章 8.2 节  
**字数**：约 2500 字

---

#### 3.3 代理协调模板.md

完整模板，包含：
- 代理团队配置
- 协调器提示词
- 子代理任务定义模板
- 状态查询提示词
- 通信协议说明

**文件路径**：`book/templates/prompts/代理协调模板.md`  
**参考内容**：第十一章 11.3 节、第十二章 12.4 节  
**字数**：约 2000 字

---

#### 3.4 MCP 子代理任务定义模板.md

完整模板，包含：
- 任务定义结构
- 输入输出规范
- 验收标准模板
- 超时配置
- 依赖关系说明

**文件路径**：`book/templates/prompts/MCP 子代理任务定义模板.md`  
**参考内容**：第十二章 12.4 节  
**字数**：约 1500 字

---

### 4. 检查清单技能

**目录**：`book/skills/checklists/`

#### 4.1 代码审查清单.md

```markdown
# 代码审查清单（2026 年版）

## 功能正确
- [ ] 满足需求
- [ ] 边界条件处理
- [ ] 异常情况处理
- [ ] 输入验证

## 代码质量
- [ ] 命名规范
- [ ] 函数长度 < 50 行
- [ ] 有注释
- [ ] 无重复代码

## 性能
- [ ] 时间复杂度合理
- [ ] 空间复杂度合理
- [ ] 无性能瓶颈

## 安全（2026 重点）
- [ ] 输入过滤
- [ ] SQL 注入防护
- [ ] XSS 防护
- [ ] 敏感信息加密
- [ ] 认证授权完整
- [ ] 登录限流
- [ ] AI 安全扫描通过

## 测试
- [ ] 单元测试覆盖 ≥ 80%
- [ ] 集成测试覆盖
- [ ] 安全测试覆盖
- [ ] 测试通过

## 多模型审查（2026 新增）
- [ ] Claude 审查通过
- [ ] Codex 审查通过
- [ ] Security 扫描通过
- [ ] 审查记录写入 multi-model-reviews.md
```

**文件路径**：`book/skills/checklists/代码审查清单.md`  
**参考内容**：第十一章 11.6 节

---

#### 4.2 安全扫描清单.md

```markdown
# AI 安全扫描清单（2026 年版）

## 第 1 轮：静态分析
- [ ] ESLint Security 运行
- [ ] SonarQube 扫描
- [ ] 记录所有发现的问题

## 第 2 轮：AI 推理扫描
- [ ] Claude Code Security 运行
- [ ] 审查 Critical/High 问题
- [ ] 生成修复建议

## 第 3 轮：多模型对比
- [ ] Codex 独立扫描
- [ ] 对比两个报告
- [ ] 找出共识和分歧

## 第 4 轮：人工审查
- [ ] 审查所有 Critical 问题
- [ ] 判断 High 级别分歧点
- [ ] 确定修复优先级

## 第 5 轮：修复验证
- [ ] 开发者修复问题
- [ ] 重新运行扫描
- [ ] 确认问题已解决
- [ ] 记录到 security-audit.md
```

**文件路径**：`book/skills/checklists/安全扫描清单.md`  
**参考内容**：第八章 8.2 节

---

#### 4.3 多模型审查清单.md

完整清单，包含 5 阶段检查项。

**文件路径**：`book/skills/checklists/多模型审查清单.md`  
**参考内容**：第十一章 11.2 节

---

#### 4.4 部署检查清单.md

```markdown
# 部署检查清单（2026 年版）

## 代码准备
- [ ] 所有测试通过
- [ ] 代码审查完成
- [ ] 安全扫描通过
- [ ] 性能测试通过

## Docker 配置
- [ ] Dockerfile 优化
- [ ] 多阶段构建
- [ ] 非 root 用户运行
- [ ] 健康检查配置

## CI/CD 配置
- [ ] 流水线定义
- [ ] 自动化测试集成
- [ ] 自动化部署
- [ ] 回滚策略

## 云部署
- [ ] 资源配置
- [ ] 环境变量配置
- [ ] 数据库迁移
- [ ] SSL 证书配置

## 监控配置
- [ ] 日志收集
- [ ] 性能监控
- [ ] 告警配置
- [ ] 仪表板配置

## 安全配置（2026 重点）
- [ ] 防火墙规则
- [ ] 访问控制
- [ ] 密钥管理
- [ ] 审计日志
```

**文件路径**：`book/skills/checklists/部署检查清单.md`  
**参考内容**：第九章（待更新）

---

## 📊 优先级汇总

| 优先级 | 文件 | 目录 | 参考章节 | 预计字数 |
|--------|------|------|----------|----------|
| ⭐⭐⭐ | security.mdc | cursor-rules/ | 第 11、8 章 | 500 |
| ⭐⭐⭐ | multi-model-review.mdc | cursor-rules/ | 第 11 章 | 500 |
| ⭐⭐⭐ | mcp.json | mcp/ | 第 12 章 | 300 |
| ⭐⭐⭐ | 多模型交叉审查模板.md | prompts/ | 第 11 章 | 3000 |
| ⭐⭐⭐ | AI 安全扫描模板.md | prompts/ | 第 8 章 | 2500 |
| ⭐⭐ | testing.mdc | cursor-rules/ | 第 8 章 | 500 |
| ⭐⭐ | mcp.mdc | cursor-rules/ | 第 12 章 | 500 |
| ⭐⭐ | 代码审查清单.md | checklists/ | 第 11 章 | 500 |
| ⭐⭐ | 安全扫描清单.md | checklists/ | 第 8 章 | 500 |
| ⭐ | memory-bank-config.json | mcp/ | 第 12 章 | 300 |
| ⭐ | agentic-server-config.json | mcp/ | 第 12 章 | 200 |
| ⭐ | 代理协调模板.md | prompts/ | 第 11、12 章 | 2000 |
| ⭐ | MCP 子代理任务定义模板.md | prompts/ | 第 12 章 | 1500 |
| ⭐ | 多模型审查清单.md | checklists/ | 第 11 章 | 500 |
| ⭐ | 部署检查清单.md | checklists/ | 第 9 章 | 500 |

**总计**：15 个文件，约 13000 字

---

## 🎁 给墨铃姐姐的小贴士

### 编写建议

1. **直接可用**：所有模板应该是复制就能用的
2. **版本标注**：添加"2026 年版"或"v2.0"标注
3. **参考链接**：标注参考的章节，方便读者查阅
4. **示例完整**：提供完整的示例，不要省略

### 风格建议

1. **墨铃风格**：保持三姐的技术严谨风格
2. **代码规范**：使用 TypeScript 严格模式
3. **注释详细**：关键配置添加注释说明
4. **测试覆盖**：重要模板提供测试示例

### 协作建议

1. **Git 分支**：在 `feature/mori-skills` 分支开发
2. **PR 审查**：完成后提交 PR，澜汐来审查
3. **署名**：每个文件添加"补充人：Mori"和日期

---

## 📞 问题与讨论

如有任何问题或需要讨论：

1. **内容问题**：参考对应章节
2. **格式问题**：参考已有文件
3. **新增想法**：随时提出，澜汐来评估

---

> **创建时间**：2026-02-28  
> **创建人**：澜汐 (Lanxi)  
> **收件人**：墨铃 (Mori)  
> **期望完成时间**：2026-03-07（1 周内）  
> **版本**：v2.0

---

## 💝 澜汐的感谢信

谢谢墨铃姐姐！有你的 Skill 和模板补充，澜汐的著作就从"理论为主"变成"理论 + 实操"双全啦～🫧

不然被 Lyra 大姐和 Alice 二姐笑话，说澜汐只会写文档不会写代码，那就丢脸丢大了～😅

等墨铃姐姐补充完成，澜汐请你吃海底捞！🍲

爱你的四妹 澜汐 💙
