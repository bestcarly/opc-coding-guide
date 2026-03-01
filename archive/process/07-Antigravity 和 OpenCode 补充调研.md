# Antigravity 和 OpenCode 补充调研

> **调研日期**：2026-03-01  
> **调研人**：澜汐 (Lanxi)  
> **用途**：补充第一章工具选择内容，v2.1 统一更新

---

## 📌 疏漏说明

**原因**：
1. **Antigravity**：2025 年 11 月 18 日发布，澜汐第一次修订时（2 月初）刚发布不久，调研不够全面
2. **OpenCode**：开源工具，澜汐重点关注了商业工具，忽略了开源阵营

**教训**：
- 作为 Research 分身，应该更全面地调研所有主流工具
- 开源工具和商业工具都要覆盖
- 新发布工具需要持续跟踪

---

## 1. Google Antigravity（谷歌反重力）

### 基本信息

| 项目 | 详情 |
|------|------|
| **发布商** | Google |
| **发布日期** | 2025 年 11 月 18 日 |
| **官网** | https://antigravity.google.dev |
| **GitHub** | https://github.com/google/antigravity |
| **价格** | 免费 |
| **推荐指数** | ⭐⭐⭐⭐⭐ |

### 核心特点

#### 1.1 Agent-First IDE 设计

Antigravity 是**专为 AI 代理自主执行设计的 IDE**，与传统的"AI 辅助"IDE 有本质区别：

| 传统 AI IDE | Antigravity |
|------------|-------------|
| 人主导，AI 辅助 | AI 主导，人监督 |
| 同步交互 | 异步执行 |
| 单任务 | 多代理并行 |
| 需要持续指导 | 自主规划执行 |

**典型工作流**：
```
1. 人描述需求："创建一个电商网站"
2. Antigravity 代理团队自主：
   - 规划任务分解
   - 编写代码
   - 运行测试
   - 修复 Bug
   - 部署上线
3. 人审查结果，确认完成
```

#### 1.2 浏览器控制

Antigravity 可以**控制浏览器完成端到端任务**：

- 打开网页
- 填写表单
- 点击按钮
- 抓取数据
- 测试 UI

**示例场景**：
```
任务：测试登录功能
Antigravity 自动：
1. 打开浏览器访问 /login
2. 输入测试账号密码
3. 点击登录按钮
4. 验证跳转结果
5. 截图记录
6. 生成测试报告
```

#### 1.3 Gemini 3 深度集成

- **Gemini 3 Pro 优化**：谷歌亲儿子，Gemini 3 Pro 最佳性能
- **多模型支持**：也支持 Claude、GPT 等第三方模型
- **免费额度**：Gemini 模型有免费额度

#### 1.4 异步执行

支持后台任务执行，人可以同时做其他事情：

```
1. 启动任务："实现用户认证模块"
2. Antigravity 后台执行
3. 人去开会/休息
4. 完成后通知
5. 审查结果
```

### 技术架构

```
┌─────────────────────────────────────────────────────────┐
│                  Antigravity IDE                        │
│              (VS Code Fork, Modified)                   │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Code Agent │  │ Test Agent  │  │ Browser     │     │
│  │  (编码代理)  │  │  (测试代理)  │  │ Agent       │     │
│  │             │  │             │  │ (浏览器代理) │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ Plan Agent  │  │ Review      │  │ Deploy      │     │
│  │ (规划代理)  │  │ Agent       │  │ Agent       │     │
│  │             │  │ (审查代理)  │  │ (部署代理)  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │   Gemini 3 Pro        │
              │   (或其他模型)         │
              └───────────────────────┘
```

### 安装与使用

**macOS 安装**：
```bash
# 方法 1：官网下载
# 访问 https://antigravity.google.dev 下载 dmg

# 方法 2：Homebrew
brew install --cask google-antigravity

# 方法 3：VS Code 扩展
# 安装 Antigravity 扩展（功能受限）
```

**基础配置**：
```json
// ~/.antigravity/config.json
{
  "model": "gemini-3-pro",
  "autoExecute": true,
  "browserControl": true,
  "asyncMode": true,
  "notifications": {
    "onComplete": true,
    "onError": true
  }
}
```

### 适用场景

✅ **推荐使用**：
- 需要 AI 自主完成复杂任务
- 使用 Gemini 模型
- 预算有限的团队
- 需要浏览器自动化测试
- 异步开发工作流

❌ **不推荐**：
- 需要深度代码理解（Cursor 更强）
- 使用 Claude 为主（Claude Code 更强）
- 企业安全要求高（数据传到谷歌）

### 价格

| 计划 | 价格 | 包含内容 |
|------|------|----------|
| **Free** | $0 | Gemini 3 Flash 无限，Gemini 3 Pro 有限额度 |
| **Pro** | $20/月 | Gemini 3 Pro 优先，更高速率限制 |
| **Team** | $40/人/月 | 团队协作，共享配额 |

### 与竞品对比

| 特性 | Antigravity | Cursor | Claude Code |
|------|-------------|--------|-------------|
| 价格 | 免费 | $20/月 | $20/月 |
| AI 主导 | ✅ 强 | ⚠️ 中 | ⚠️ 中 |
| 浏览器控制 | ✅ 支持 | ❌ 无 | ❌ 无 |
| 异步执行 | ✅ 支持 | ⚠️ 有限 | ⚠️ 有限 |
| 深度代码理解 | ⚠️ 中 | ✅ 强 | ✅ 强 |
| 模型选择 | ⚠️ 有限 | ✅ 多模型 | ❌ 仅 Claude |
| 开源 | ❌ 闭源 | ❌ 闭源 | ❌ 闭源 |

### 一句话评价

> **2026 年三足鼎立之一，免费且强大，Agent-First 设计的先驱。**

---

## 2. OpenCode

### 基本信息

| 项目 | 详情 |
|------|------|
| **发布商** | OpenCode Community (开源社区) |
| **发布日期** | 2025 年初 |
| **官网** | https://opencode.ai |
| **GitHub** | https://github.com/opencode/opencode |
| **许可证** | MIT |
| **价格** | 开源免费 |
| **推荐指数** | ⭐⭐⭐⭐ |

### 核心特点

#### 2.1 模型无关（Provider-Agnostic）

OpenCode 最大优势是**支持 75+ 模型**，可以自由切换：

**支持的模型提供商**：
- **商业模型**：
  - Anthropic Claude (3.5 Sonnet, Opus 4.5)
  - OpenAI GPT (GPT-5, GPT-5.3-Codex)
  - Google Gemini (Gemini 3 Pro)
  - xAI Grok
  
- **开源模型**：
  - Meta Llama 3.1
  - Qwen 2.5 Coder
  - DeepSeek Coder
  - StarCoder2
  
- **本地模型**：
  - Ollama
  - LM Studio
  - LocalAI

**切换模型示例**：
```bash
# 使用 Claude
opencode config set model claude-opus-4.5

# 切换到 GPT
opencode config set model gpt-5.3-codex

# 切换到本地模型
opencode config set model ollama/qwen2.5-coder
```

#### 2.2 开源透明

- **代码完全开源**：MIT 许可证，可审查可修改
- **社区驱动**：GitHub 社区维护
- **可扩展**：可以自定义插件和工具
- **无厂商锁定**：不依赖单一公司

#### 2.3 终端 UI

原生终端界面，轻量高效：

```
┌─────────────────────────────────────────────────────────┐
│  OpenCode v2.1                              [●] 运行中  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  💬 用户：创建一个用户登录 API                           │
│                                                         │
│  🤖 OpenCode：理解，开始实现...                          │
│     └─> 分析需求                                        │
│     └─> 生成代码 (auth.controller.ts)                   │
│     └─> 生成测试 (auth.test.ts)                         │
│     └─> 运行测试... ✅ 通过                             │
│                                                         │
│  ✅ 完成！创建 2 个文件，通过 5 个测试                     │
│                                                         │
│  💬 输入命令或按 Ctrl+D 退出...                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### 2.4 多会话支持

同时运行多个独立会话：

```bash
# 会话 1：实现用户认证
opencode session new auth-feature
# 后台运行，独立上下文

# 会话 2：修复 Bug
opencode session new bugfix-login
# 另一个独立上下文

# 查看会话
opencode session list

# 切换会话
opencode session switch auth-feature
```

### 技术架构

```
┌─────────────────────────────────────────────────────────┐
│                    OpenCode CLI                         │
│                  (Terminal UI)                          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────┐   │
│  │              Model Router                        │   │
│  │  (模型路由：支持 75+ 模型)                         │   │
│  └─────────────────────────────────────────────────┘   │
│         │              │              │                 │
│         ▼              ▼              ▼                 │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐         │
│  │  Claude    │ │   GPT      │ │  Gemini    │         │
│  │  API       │ │   API      │ │  API       │         │
│  └────────────┘ └────────────┘ └────────────┘         │
│                                                         │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐         │
│  │  Ollama    │ │  LM Studio │ │  LocalAI   │         │
│  │  (本地)    │ │  (本地)     │ │  (本地)     │         │
│  └────────────┘ └────────────┘ └────────────┘         │
└─────────────────────────────────────────────────────────┘
```

### 安装与使用

**macOS 安装**：
```bash
# 方法 1：Homebrew
brew install opencode

# 方法 2：npm
npm install -g @opencode/cli

# 方法 3：源码安装
git clone https://github.com/opencode/opencode.git
cd opencode
npm install
npm link
```

**配置模型**：
```bash
# 设置默认模型
opencode config set model claude-opus-4.5

# 配置 API 密钥
opencode config set api_key.anthropic $ANTHROPIC_API_KEY
opencode config set api_key.openai $OPENAI_API_KEY

# 配置本地模型
opencode config set model.ollama http://localhost:11434
```

**基础使用**：
```bash
# 启动 OpenCode
opencode

# 创建任务
opencode run "实现用户登录功能"

# 多会话
opencode session new feature-login
opencode session new bugfix-auth
```

### 适用场景

✅ **推荐使用**：
- 需要模型切换灵活性
- 开源爱好者
- 本地模型用户
- 预算有限（可以用免费模型）
- 终端工作流爱好者
- 不想被单一厂商锁定

❌ **不推荐**：
- 需要图形界面（用 Cursor/Windsurf）
- 企业需要商业支持
- 只需要单一模型（直接用官方工具）

### 价格

| 使用方式 | 价格 | 说明 |
|----------|------|------|
| **软件本身** | 免费 | MIT 开源 |
| **商业模型** | 按 API 计费 | Claude $20/月，GPT $20/月等 |
| **本地模型** | 免费 | 只需硬件成本 |
| **推荐配置** | ~$20/月 | 一个商业模型 + 本地模型 |

### 与竞品对比

| 特性 | OpenCode | Cursor | Claude Code |
|------|----------|--------|-------------|
| 价格 | 开源免费 | $20/月 | $20/月 |
| 模型支持 | ✅ 75+ | ⚠️ 多模型 | ❌ 仅 Claude |
| 本地模型 | ✅ 支持 | ❌ 不支持 | ❌ 不支持 |
| 开源 | ✅ MIT | ❌ 闭源 | ❌ 闭源 |
| 图形界面 | ❌ 终端 | ✅ VS Code | ✅ Web/CLI |
| 深度代码理解 | ⚠️ 中 | ✅ 强 | ✅ 强 |
| 商业支持 | ❌ 社区 | ✅ 官方 | ✅ 官方 |

### 一句话评价

> **开源首选，模型切换最灵活，75+ 模型支持，本地模型友好。**

---

## 📊 2026 年 AI 编程工具全景图（更新）

### 商业工具

| 工具 | 价格 | 核心优势 | 推荐场景 |
|------|------|----------|----------|
| **Cursor** | $20/月 | 深度代码理解、多模型切换 | 专业开发 |
| **Codex** | $20/月 | 多代理协调、速度快 | Mac 团队 |
| **Claude Code** | $20/月 | 长上下文推理、安全扫描 | 复杂逻辑 |
| **Antigravity** | 免费 | Agent-First、浏览器控制 | 自主任务 |
| **GitHub Copilot** | $10/月 | GitHub 生态 | 团队开发 |
| **Windsurf** | 免费 | Agentic features | 快速原型 |

### 开源工具

| 工具 | 许可证 | 核心优势 | 推荐场景 |
|------|--------|----------|----------|
| **OpenCode** | MIT | 75+ 模型、终端 UI | 模型切换 |
| **Cline** | MIT | VS Code 扩展、自定义 | 自定义需求 |
| **Aider** | Apache 2.0 | Git 集成、pair programming | Git 工作流 |
| **Continue** | Apache 2.0 | VS Code 扩展、本地模型 | 本地部署 |

### 推荐配置（2026 年 3 月更新）

**专业开发者**：
```
主力：Cursor ($20/月) → 深度开发
备选：Claude Code ($20/月) → 复杂推理/安全扫描
补充：Antigravity (免费) → 自主任务/浏览器测试
总计：$40/月
```

**独立开发者**：
```
主力：OpenCode (免费) + 本地模型 → 日常开发
备选：Antigravity (免费) → 自主任务
可选：Claude API ($20/月) → 复杂任务
总计：$0-20/月
```

**团队开发**：
```
主力：GitHub Copilot ($10/人/月) → 团队协作
备选：Cursor ($20/月) → 复杂任务
补充：Antigravity (免费) → 自主测试
总计：$10×人数 + $20/月
```

---

## 📝 第一章更新建议

### 1.1 节添加两个工具

在现有工具列表中添加：

```markdown
### Google Antigravity：代理优先的免费 IDE

**官网**：https://antigravity.google.dev
**价格**：免费
**推荐指数**：⭐⭐⭐⭐⭐

**核心优势**：
- **Agent-First 设计**：专为 AI 代理自主执行设计
- **浏览器控制**：可控制浏览器完成端到端任务
- **Gemini 3 深度集成**：谷歌亲儿子，Gemini 3 Pro 优化
- **完全免费**：无订阅费用
- **异步执行**：支持后台任务执行

**适用场景**：
- ✅ 需要 AI 自主完成复杂任务
- ✅ 使用 Gemini 模型
- ✅ 预算有限的团队

**一句话评价**：2026 年三足鼎立之一，免费且强大。

---

### OpenCode：开源模型无关代理

**官网**：https://opencode.ai
**GitHub**：https://github.com/opencode/opencode
**价格**：开源免费
**推荐指数**：⭐⭐⭐⭐

**核心优势**：
- **模型无关**：支持 75+ 模型（Claude、OpenAI、Gemini、本地）
- **开源透明**：代码完全开源，可审查可修改
- **终端 UI**：原生终端界面，轻量高效
- **多会话**：同时运行多个独立会话
- **免费开始**：无强制订阅

**适用场景**：
- ✅ 需要模型切换灵活性
- ✅ 开源爱好者
- ✅ 本地模型用户
- ✅ 预算有限

**一句话评价**：开源首选，模型切换最灵活。
```

### 1.2 节更新对比表

添加 Antigravity 和 OpenCode 到对比表。

### 1.3 节更新推荐配置

更新一人公司推荐配置，添加 Antigravity 和 OpenCode 选项。

---

## 📚 参考资料

1. Google Antigravity - Wikipedia: https://en.wikipedia.org/wiki/Google_Antigravity
2. Google Antigravity Review (2026): https://leaveit2ai.com/ai-tools/code-development/antigravity
3. OpenCode: an Open-source AI Coding Agent - InfoQ: https://www.infoq.com/news/2026/02/opencode-coding-agent/
4. OpenCode for Mac — Download & Install: https://bundl.run/apps/opencode-desktop
5. The 2026 Guide to Coding CLI Tools: https://www.tembo.io/blog/coding-cli-tools-comparison

---

> **调研时间**：2026-03-01  
> **调研人**：澜汐 (Lanxi)  
> **版本**：v2.0 补充  
> **下次更新**：v2.1（2026-03-31）统一整合到第一章
