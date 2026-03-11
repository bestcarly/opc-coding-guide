# 第三章：上下文管理与 Memory Bank

> 本章目标：掌握 AI 编程中的上下文管理策略，学会使用 Memory Bank 保持 AI 对项目的持续理解，建立"会话开始-进行中-结束"的标准工作流
>
> **承上启下**：
> - **上一章学到什么**：掌握了提示词的黄金公式和五层结构化设计
> - **这一章将学到什么**：提示词解决的是"单次对话如何沟通"，本章解决的是"跨对话如何保持连贯"——让 AI 不失忆
> - **为什么重要**：没有上下文管理，AI 每次开新对话都从零开始。你不得不反复解释项目背景、技术栈、已做的决策。做过的工作白费，决策前后矛盾

---

## 本章导读

用 AI 写完一个功能，关掉对话，第二天再开——AI 完全不记得昨天做了什么。你只好重新解释一遍项目背景、技术栈、数据模型，然后 AI 给出的方案和昨天的决策矛盾。

这个问题几乎每个 AI 编程新手都会遇到。根源在于：**AI 没有跨对话的记忆，而你的项目是跨多次对话推进的。**

本章要解决的三个核心问题：

**问题 1：AI 失忆**
每次新对话，AI 不知道你的项目用什么技术栈、数据库长什么样、之前做过哪些决策。

**问题 2：上下文超载**
项目做了一周后，试图把所有历史信息塞给 AI——它反而在海量信息中迷失，输出质量下降。

**问题 3：决策漂移**
第一天决定用 JWT 认证，第三天 AI 生成代码时用了 Session。你没注意到，直到上线才发现认证体系前后矛盾。

解决这三个问题的工具就是 **Memory Bank**——一个结构化的项目文档集合，充当 AI 的"长期记忆"。

---

## 3.1 为什么 AI 需要"外部记忆"

### 2026 年模型的上下文窗口

| 模型 | 上下文窗口 | 等于多少代码 |
|------|-----------|------------|
| Claude Opus 4.6 | 200K tokens | ~500 个文件（每文件400行） |
| GPT-5.3-Codex | 400K tokens | ~1000 个文件 |
| Gemini 3.1 Pro | 256K tokens | ~640 个文件 |
| Claude Sonnet 4.6 | 1M tokens (Beta) | ~2500 个文件 |

看起来很多？但这只是**单次对话**的容量。

**真正的问题不是上下文窗口不够大，而是：**

1. **上下文不会跨对话保留**——关掉对话窗口，一切归零
2. **塞满上下文反而降低质量**——AI 在海量信息中"迷失"，关键信息被淹没
3. **你不知道该给 AI 看什么**——项目有 100 个文件，当前任务可能只需要 3 个

Memory Bank 的作用就是：**帮你决定每次对话给 AI 看什么，以及在对话结束后保存什么。**

### Memory Bank 的核心理念

```
┌──────────────────────────────────────┐
│        Memory Bank = 外部记忆        │
│                                      │
│  不是让 AI 记住所有内容               │
│  而是让你在需要时精准加载内容          │
│                                      │
│  不是一次写完的文档                    │
│  而是跟随项目持续更新的活文档          │
└──────────────────────────────────────┘
```

### 上下文工程的四根支柱

2026 年，Anthropic（Claude 背后的公司）提出了**上下文工程（Context Engineering）**的四支柱框架。Memory Bank 的设计恰好与它完美对齐：

| 支柱 | Anthropic 定义 | 在你项目中的载体 |
|------|---------------|----------------|
| **System Prompt** | AI 永远记住的顶层规则 | `.cursorrules` / `CLAUDE.md` / `AGENTS.md` |
| **Tools** | AI 可以调用的工具和能力 | MCP 服务器（数据库、API、日志）|
| **Data Retrieval** | 按需加载的项目数据 | Memory Bank（architecture.md 等）|
| **Long-Horizon** | 长任务的上下文管理 | 对话压缩 + progress.md + 子代理 |

**关键洞察**：很多人只关注"怎么写提示词"（System Prompt），却忽略了另外三根支柱。一个被完美配置的 Memory Bank + MCP 工具链，比花 30 分钟打磨一条提示词带来的效果大 10 倍。

---

## 3.2 Memory Bank 的结构

### 推荐的文件结构

以时间追踪工具为例，一个标准的 Memory Bank 包含以下文件：

```
docs/
├── product-brief.md        # 产品定位和核心功能
├── architecture.md          # 技术栈和系统架构
├── database-schema.md       # 数据模型和关系
├── api-specs.md             # API 接口清单
├── decisions.md             # 重要决策和理由
└── progress.md              # 当前进度和下一步
```

**注意**：不需要一开始就创建所有文件。按照项目推进，逐步创建。

### 每个文件写什么（真实示例）

#### product-brief.md——一页纸说清楚项目

```markdown
# 时间追踪工具 — 产品简介

## 一句话描述
帮助自由职业者记录每个项目的工时，月底自动生成客户账单。

## 目标用户
同时服务 3-10 个客户的自由职业设计师和开发者。

## 核心功能
1. 一键计时：开始/暂停/结束，记录到具体项目
2. 手动录入：补录忘记计时的工时
3. 项目管理：创建项目、设置时薪
4. 月度报表：按项目汇总工时和费用，导出 PDF

## 技术约束
- Web 应用（Next.js），响应式设计
- 单人使用，无需多租户
- 数据存在 PostgreSQL，不使用 NoSQL
```

**为什么这样写？** 一页纸就够了。AI 不需要知道竞品分析、市场规模、商业模式——它只需要知道"做什么、给谁用、有什么约束"。

#### architecture.md——技术选型和约定

```markdown
# 技术架构

## 技术栈
- **框架**：Next.js 14 (App Router)
- **语言**：TypeScript（strict mode）
- **数据库**：PostgreSQL 15 + Prisma ORM
- **认证**：NextAuth.js + JWT
- **样式**：Tailwind CSS
- **部署**：Docker + AWS ECS

## 项目结构
```
src/
├── app/                    # Next.js App Router 页面
│   ├── api/                # API Route Handlers
│   ├── (auth)/             # 认证相关页面
│   └── dashboard/          # 主界面
├── components/             # React 组件
├── lib/                    # 工具函数
│   ├── prisma.ts           # Prisma Client 单例
│   └── auth.ts             # 认证配置
└── types/                  # TypeScript 类型定义
```

## 编码约定
- 文件命名：kebab-case（user-service.ts）
- 函数命名：camelCase
- 组件命名：PascalCase
- API 响应格式：{ data: T } 或 { error: string }
- 错误处理：try-catch + 统一错误响应
```

#### decisions.md——为什么这样做

```markdown
# 决策记录

## 2026-03-01: 选择 Prisma 而不是原生 SQL
- **原因**：类型安全、migration 管理方便、学习曲线低
- **取舍**：复杂查询（如时间范围聚合）可能需要 Prisma 的 $queryRaw
- **影响**：所有数据库操作必须通过 Prisma Client

## 2026-03-03: JWT 有效期设为 7 天（非 24 小时）
- **原因**：自由职业者不是每天都用，24 小时太短会频繁登出
- **取舍**：安全性略低，但用户体验更好
- **补偿措施**：添加"记住我"选项，不勾选则 24 小时过期

## 2026-03-05: 时间存储为 UTC
- **原因**：避免时区问题，前端展示时转换
- **影响**：所有 API 接收和返回的时间都是 ISO 8601 UTC 格式
```

**为什么记录决策？** 因为 AI 不知道你的决策背景。如果你不记录"JWT 7 天"的原因，下次 AI 生成代码时可能默认用 24 小时，和你的设计矛盾。

#### progress.md——当前状态

```markdown
# 项目进度

## 当前阶段：编码实现（第七章方法）

## 已完成
- [x] 产品需求文档
- [x] 数据库设计（User, Project, TimeEntry）
- [x] 用户认证（注册、登录、JWT）
- [x] 项目 CRUD
- [x] 时间记录 CRUD

## 进行中
- [/] 月度报表（汇总 API 完成，PDF 导出未开始）

## 待开始
- [ ] 仪表盘页面
- [ ] 部署配置
- [ ] 单元测试

## 上次会话摘要（2026-03-08）
- 完成了按项目汇总时间的 API
- 发现 Prisma 的 groupBy 不支持跨表聚合，改用 $queryRaw
- 下次继续：PDF 导出功能
```

### 🔀 双视角解读：Memory Bank 的管理与维护

> **🛡️ OPC 独行侠视角**
>
> Memory Bank 对 OPC 的核心价值是「让 AI 在不同会话间保持一致」。但要注意「少而精」——你不需要把自己写成另一个重文档团队。OPC 只需维护 3-5 个精简文件就够了：
>
> - `architecture.md` — 技术栈与核心约定（80-120 行）
> - `progress.md` — 当前进度与下一步（30-50 行）
> - `learnings.md` — 踩坑记录与经验教训（50-80 行）
> - `decisions.md`（可选）— 关键决策及理由
> - `product-brief.md`（可选）— 产品定位速查
>
> 你一个人维护，不存在版本冲突问题——核心挑战是**坚持更新**而不是管理流程。

> **🏛️ 团队协作视角**
>
> 多人同时更新 Memory Bank 时存在**版本冲突风险**。A 刚更新了 `architecture.md` 中的部署方案，B 同时基于旧版做了修改并覆盖了 A 的内容——决策就这样悄悄丢失了。
>
> **建议的团队管理策略**：
> - **Git 管理 Memory Bank 文件**：所有更新通过 PR 提交，配合 Code Review 机制，确保变更可追溯
> - **约定唯一写入者**：由 PM 或 Tech Lead 担任 Memory Bank 的唯一写入者，其他人通过 Issue 或 Slack 提交更新请求
> - **防决策漂移**：每周同步一次 `decisions.md`，确认团队对关键决策的理解一致。当新决策与旧决策冲突时，必须在文档中标注「覆盖了哪条旧决策」
> - **交接时的文档责任**：明确「谁更新哪份文档」——前端负责更新 `api-specs.md` 的请求格式，后端负责更新响应格式；离职交接时 Memory Bank 的更新权限必须显式移交
>
> **产出物差异**：
> - OPC：3-5 个精简的 Memory Bank 文件（`architecture.md`, `progress.md`, `learnings.md`）
> - Team：完整的 Memory Bank 体系 + Git 版本管理 + 写入权限控制

---

## 3.3 编码三步曲：Read → Prompt → Update

核心不是"有文件"，而是"怎么用文件"。在 Agent 时代，Memory Bank 的使用遵循一个极简但强大的循环——**编码三步曲**：

```
┌─────────┐     ┌─────────┐     ┌──────────┐
│  Read   │────▶│ Prompt  │────▶│  Update  │
│ 编码前读 │     │ 编码中用 │     │ 编码后写 │
└─────────┘     └─────────┘     └──────────┘
     ▲                                │
     └────────────────────────────────┘
                  持续循环
```

### Step 1: Read（编码前——读取上下文）

每次开新对话，第一步是让 AI 读取相关文档：

```markdown
请先阅读以下项目文档，了解项目背景后再开始任务：

1. docs/product-brief.md — 了解产品定位
2. docs/architecture.md — 了解技术栈和代码规范
3. docs/progress.md — 了解当前进度

阅读完成后，请确认你理解了以下信息：
- 项目名称和核心功能
- 技术栈
- 当前进度和下一步任务
```

**关键点**：不是把所有文件都加载，而是**按当前任务选择**。如果今天的任务是写 API，就加载 architecture.md 和 database-schema.md；如果是写前端，就加载 architecture.md 和 api-specs.md。

**🔑 AGENTS.md 的层级继承**

在大型项目中，AGENTS.md 不是一个扁平文件——它有**全局 → 模块**的层级结构：

```
project/
├── AGENTS.md              ← 根级（全局工程契约）
│   ├── 技术栈：Next.js 14 + Prisma + PostgreSQL
│   ├── 编码规范：TypeScript strict, Named Export
│   └── 各模块简介
│
├── src/auth/
│   └── AGENTS.md          ← 模块级（局部业务手册）
│       ├── 认证流程规则
│       └── JWT 配置细节
│
└── src/billing/
    └── AGENTS.md          ← 模块级
        ├── 计费逻辑规则
        └── 第三方支付集成注意事项
```

Agent 的读取顺序是：**根级 → 父级 → 当前模块**。全局约束永远生效，模块规则补充细节。这样你就不用在每个模块里重复写技术栈信息了。

### Step 2: Prompt（编码中——结合文档给指令）

在 Agent 时代，你的即时提示词可以非常简短，因为上下文已经通过 Read 步骤加载了：

```markdown
结合 AGENTS.md 的规范和 architecture.md 的技术栈，
实现 PDF 导出功能。要求：
- 读取当前月份的时间记录
- 生成 PDF 报告并强制下载
- 写完后运行测试确认
```

注意：你**不需要**在这里重复写"用 TypeScript strict mode, Named Export"——这些已经在 AGENTS.md 里了。

### Step 3: Update（编码后——回写新知识）

这是大多数人忽略的关键步骤。当对话中产生了新知识（决策、发现、问题），**立即回写到文档中**：

```markdown
今天的会话产生了以下需要记录的内容，请帮我更新：

1. 更新 docs/decisions.md：
   - PDF 导出选择 @react-pdf/renderer 而不是 puppeteer
   - 原因：纯 Node.js，资源占用小，我们的 PDF 格式简单

2. 更新 docs/progress.md：
   已完成：PDF 导出 API + 模板组件
   遇到问题：@react-pdf/renderer 不支持中文字体
   下次要做：注册中文字体、仪表盘布局

3. 如果有新发现的规则，更新 AGENTS.md：
   - 新增：PDF 相关组件统一放在 src/components/pdf/ 目录
```

**为什么 Update 如此重要？** 它让你的文档体系成为一个**持续增值的知识资产**。每次编码都在给文档"充值"，而不是让经验流失在聊天记录里。

### 文档治理：防止"文档腐烂"

随着项目推进，文档会自然膨胀。如果不定期维护，过时的规则会误导 AI（比"没有规则"还糟糕）。

**定期做三件事**：
1. **格式统一**：统一目录结构与术语命名
2. **去重归档**：历史版本移入 `docs/archive/`，主文档只保留当前有效内容
3. **事实优先**：**坚决删除过时规则**——一条错误的规则比十条正确的规则危害更大

**判断文档是否需要清理的信号**：
- AI 的输出开始和文档中的规则矛盾
- 同一个概念在多个文件中有不同描述
- 文档中引用的 API 或库版本已经过时


## 3.4 上下文管理的四个策略

> **⚠️ 操作层核心原则**
>
> 重点不是「有 Memory Bank 就行」，而是**「每次只加载当前任务真正需要的上下文」**。
>
> Memory Bank 是弹药库，不是每次出门都要背上全部武器。一个写得很棒但每次全量加载的 Memory Bank，效果不如一个普通但精准加载的 Memory Bank。
>
> 判断标准很简单：**如果这份文档对当前任务的输出没有直接影响，就不要加载它。**

### 策略 1：精准加载——只给 AI 看它需要的

```
❌ 错误：每次把所有 Memory Bank 文件都加载
✅ 正确：按任务选择文件

任务是写 API     → architecture.md + database-schema.md + api-specs.md
任务是写前端     → architecture.md + api-specs.md
任务是写测试     → architecture.md + decisions.md（了解边界情况）
任务是做部署     → architecture.md + progress.md
```

### 策略 2：渐进提供——先概要后细节

当任务比较复杂时，不要一次给 AI 所有信息：

```
第 1 步：先给 product-brief.md（让 AI 了解项目是什么）
第 2 步：再给 architecture.md（让 AI 了解技术约束）
第 3 步：最后给具体的 database-schema.md 和相关代码
```

这样 AI 先建立"大图"，再深入细节，理解更准确。

### 策略 3：对话压缩——长对话及时总结

当一次对话超过 20 轮时，让 AI 做一次总结：

```markdown
我们已经讨论了很多，请帮我总结到目前为止的关键结论：
1. 做了哪些决策？
2. 完成了哪些代码？
3. 还有哪些待解决的问题？

把总结存到 docs/progress.md 的今日段落中。
总结完成后，我们继续下一个任务。
```

这相当于给对话做一个"存档点"——如果后面对话超限了，你可以开新对话并加载这个总结。

### 策略 4：模块隔离——不同任务开不同对话

```
❌ 错误：在同一个对话中做需求分析 + 架构设计 + 编码 + 测试 + 部署
✅ 正确：每个大阶段开一个新对话

对话 1：需求分析 → 产出 product-brief.md
对话 2：架构设计 → 产出 architecture.md + database-schema.md
对话 3：编码-用户认证 → 产出代码 + 更新 progress.md
对话 4：编码-时间记录 → 产出代码 + 更新 progress.md
对话 5：测试编写 → 产出测试代码
```

每个对话只关注一个主题，加载对应的 Memory Bank 文件，输出质量更高。

---

## 3.5 常见陷阱

### 陷阱 1：Memory Bank 写了不更新

**症状**：项目第一天创建了 Memory Bank，写得很认真。然后再也没更新过。两周后 progress.md 还写着"下一步：实现登录 API"，实际上整个项目都快上线了。

**后果**：AI 基于过时的文档工作，产出和当前项目状态严重不匹配。

**解决方案**：把更新 Memory Bank 作为每次对话的**结束仪式**。不需要完美，只需要"增量更新"——把本次对话的新决策、新进度追加到文档中。

### 陷阱 2：Memory Bank 写得太详细

**症状**：architecture.md 写了 2000 行，包含每个函数的参数说明、每个 API 的完整请求响应示例、每个组件的 Props 定义。

**后果**：AI 加载这个文件就占满了大量上下文窗口，留给实际任务的空间不够。

**解决方案**：Memory Bank 的每个文件控制在 **100-200 行**。只记录"AI 需要知道但不在代码里的信息"。代码本身就是最好的文档——AI 可以直接读代码，不需要你在 Memory Bank 里重复写一遍。

### 陷阱 3：不让 AI 参与 Memory Bank 的维护

**症状**：每次都是你自己手动更新 Memory Bank。手动记录很麻烦，几次之后就放弃了。

**解决方案**：让 AI 帮你更新。对话结束时说：

```
请基于今天的对话，帮我更新以下 Memory Bank 文件：
- progress.md：更新已完成和下一步
- decisions.md：如果有新决策的话

格式保持和已有内容一致。
```

AI 完成后你审查一下就行。**AI 生成 + 你审查 = 最省力的维护方式。**

### 陷阱 4：Memory Bank 放在项目根目录被提交到 Git

**症状**：Memory Bank 文件放在 `memory-bank/` 目录，和代码一起提交到了 Git 仓库。

**后果**：如果是公开仓库，项目架构决策和内部讨论被公开。如果是团队项目，个人的 AI 对话笔记和团队文档混在一起。

**解决方案**：
- 使用 `docs/` 目录存放需要和团队共享的文档
- 个人的 AI 对话笔记放在 `.ai-notes/` 目录，加入 `.gitignore`
- 或者直接使用 AI 工具内置的记忆功能（如 Cursor 的 `.cursorrules`）

---

## 3.6 实战：为时间追踪工具初始化 Memory Bank

> 沿用全书案例，从零创建 Memory Bank。

### Step 1：创建目录和核心文件

```bash
mkdir -p docs
touch docs/product-brief.md
touch docs/architecture.md
touch docs/database-schema.md
touch docs/decisions.md
touch docs/progress.md
```

### Step 2：用 AI 生成初始内容

```markdown
我正在启动一个新项目：自由职业者时间追踪工具。
请帮我初始化 Memory Bank 的核心文档。

项目信息：
- 目标用户：同时服务多个客户的自由职业者
- 核心功能：计时、手动录入、项目管理、月度报表
- 技术栈：Next.js 14 + TypeScript + Prisma + PostgreSQL
- 部署：Docker + AWS

请分别生成以下文件的初始内容：

1. docs/product-brief.md — 产品简介（控制在 50 行以内）
2. docs/architecture.md — 技术架构（控制在 80 行以内）
3. docs/database-schema.md — 数据模型（控制在 60 行以内）
4. docs/decisions.md — 初始决策（技术栈选择的理由）
5. docs/progress.md — 初始进度（当前阶段：项目启动）
```

### Step 3：审查并调整

AI 生成的初始文档不需要完美。快速审查，确认：
- 技术栈信息是否正确
- 有没有遗漏的约束
- 格式是否易于后续追加

### Step 4：在第一次编码对话中使用

```markdown
请先阅读以下项目文档：
- docs/product-brief.md
- docs/architecture.md
- docs/database-schema.md

确认你理解了项目背景后，我们开始实现第一个功能：
用户注册和登录 API。
```

从此以后，每次新对话都以"加载 Memory Bank"开始，以"更新 Memory Bank"结束。

---

## 3.7 AI 工具的原生记忆功能（2026 年）

手动 Memory Bank 是通用方案，但 2026 年主流工具都有原生记忆机制。了解它们，可以把手动和自动结合起来。

### Cursor：`.cursorrules` + `@docs`

**`.cursorrules`**（第一章已详细介绍）：
- 放在项目根目录，每次对话自动加载
- 适合存放：编码规范、技术约束、禁令清单
- 不适合存放：项目进度、决策历史（因为它是静态的）

**`@docs` 指令**：
在 Cursor 聊天中输入 `@docs`，可以引用项目内的任意 Markdown 文件。等于手动加载 Memory Bank：

```
@docs/architecture.md @docs/database-schema.md

基于以上项目架构，实现用户登录 API
```

**最佳组合**：

| 信息类型 | 存在哪里 |
|---------|---------|
| 编码规范、语言约束 | `.cursorrules`（自动加载） |
| 项目架构、数据模型 | `docs/*.md`（用 `@docs` 按需加载） |
| 进度和决策记录 | `docs/progress.md`（手动加载） |

### Claude Code：`CLAUDE.md`

Claude Code 的项目级记忆文件。放在项目根目录，Claude Code 每次启动时自动读取。

```markdown
# CLAUDE.md

## 项目概述
时间追踪工具 — 帮自由职业者记录工时并生成账单

## 技术栈
Next.js 14 + TypeScript + Prisma + PostgreSQL

## 编码约定
- 使用 Named Export，不用 default export
- API 响应格式统一为 { data: T } 或 { error: string }
- 所有数据库操作通过 Prisma Client

## 当前状态
正在实现月度报表功能。用户认证和时间记录 CRUD 已完成。

## 重要决策
- JWT 有效期 7 天（非默认的 24 小时）
- 所有时间存储为 UTC
- PDF 导出使用 @react-pdf/renderer（不用 puppeteer）
```

**和手动 Memory Bank 的关系**：`CLAUDE.md` 可以看作 Memory Bank 的"精简版摘要"。把最关键的信息放在 `CLAUDE.md`（200行以内），详细文档放在 `docs/` 目录。

### Antigravity：Knowledge Items

Antigravity IDE 有内置的知识管理系统：
- **自动记录**：Antigravity 会自动从对话中提取知识，存为 Knowledge Items
- **跨对话持久**：不同于手动加载，Knowledge Items 在所有对话中自动可用
- **可编辑**：你可以手动编辑或删除自动生成的知识

**优势**：不需要手动维护文件，AI 自动学习
**劣势**：自动提取可能不够精确，需要定期审查

### 对比总结

| 特性 | 手动 Memory Bank | .cursorrules | CLAUDE.md | Knowledge Items |
|------|----------------|-------------|-----------|----------------|
| 自动加载 | ❌ 需要手动引用 | ✅ 自动 | ✅ 自动 | ✅ 自动 |
| 跨工具通用 | ✅ 任何工具可用 | ❌ 仅 Cursor | ❌ 仅 Claude | ❌ 仅 Antigravity |
| 版本控制 | ✅ Git 跟踪 | ✅ Git 跟踪 | ✅ Git 跟踪 | ❌ 工具内管理 |
| 团队共享 | ✅ 提交到仓库 | ✅ 提交到仓库 | ✅ 提交到仓库 | ❌ 个人独有 |
| 内容控制 | ✅ 完全可控 | ✅ 完全可控 | ✅ 完全可控 | ⚠️ 部分自动 |

**推荐策略**：以手动 Memory Bank 为核心（跨工具通用），同时配置工具原生记忆（提升便利性）。

---

## 3.8 多天项目推进：Memory Bank 的演化过程

以时间追踪工具为例，看 Memory Bank 如何随项目推进而变化。

### Day 1：项目启动

```
docs/
├── product-brief.md     ← 50 行，用 AI 生成初稿
├── architecture.md       ← 80 行，确定技术栈
├── database-schema.md    ← 空（还没设计）
├── decisions.md          ← 2 条（技术栈选择理由）
└── progress.md           ← 5 行（刚开始）
```

**progress.md 内容**：
```markdown
## 当前阶段：项目启动
- [x] 产品需求确定
- [x] 技术栈选定
- [ ] 数据库设计
```

### Day 3：完成核心功能

```
docs/
├── product-brief.md     ← 50 行（没变）
├── architecture.md       ← 100 行（增加了项目结构）
├── database-schema.md    ← 40 行（User, Project, TimeEntry）
├── decisions.md          ← 5 条（+时区策略、JWT有效期、ORM选择）
└── progress.md           ← 20 行（更新了进度）
```

**decisions.md 新增内容**：
```markdown
## 2026-03-03: Prisma 的 groupBy 不支持跨表聚合
- **发现**：实现按项目汇总时间时，Prisma groupBy 无法 join TimeEntry 和 Project
- **解决方案**：使用 $queryRaw 写原生 SQL 做聚合查询
- **影响**：仅这一个查询用原生 SQL，其他操作继续用 Prisma Client
```

**关键点**：这条决策记录了一个"和初始约定冲突"的例外——原本说"不用原生 SQL"，但遇到 Prisma 的限制后做了妥协。如果不记录，下次 AI 可能又会用 Prisma groupBy，然后又失败。

### Day 7：功能基本完成

```
docs/
├── product-brief.md     ← 50 行（没变）
├── architecture.md       ← 120 行（增加了部署架构）
├── database-schema.md    ← 60 行（增加了索引和说明）
├── api-specs.md          ← 40 行（新增！列出所有 API）
├── decisions.md          ← 8 条（+PDF方案、中文字体）
└── progress.md           ← 完整进度清单
```

**新增 api-specs.md**：
```markdown
# API 接口清单

| 方法 | 路径 | 说明 | 状态 |
|------|------|------|------|
| POST | /api/auth/register | 用户注册 | ✅ 完成 |
| POST | /api/auth/login | 用户登录 | ✅ 完成 |
| GET | /api/projects | 项目列表 | ✅ 完成 |
| POST | /api/projects | 创建项目 | ✅ 完成 |
| GET | /api/time-entries | 时间记录列表 | ✅ 完成 |
| POST | /api/time-entries | 创建时间记录 | ✅ 完成 |
| GET | /api/projects/:id/summary | 项目汇总 | ✅ 完成 |
| GET | /api/reports/export | 导出 PDF | 🔄 进行中 |
```

**演化规律**：

```
Day 1: product-brief 和 architecture 先行（定方向）
Day 3: database-schema 和 decisions 快速增长（出细节）
Day 7: api-specs 出现（代码量增大后需要索引）
       progress 从简单清单变为详细的状态追踪
       decisions 记录了多个"踩坑后的方向调整"
```

### 什么时候该清理？

当 Memory Bank 总行数超过 500 行时，考虑清理：
- **progress.md**：已完成的历史进度可以归档到 `docs/archive/`
- **decisions.md**：确认已执行的决策不需要标注日期了，可以简化为规则列表
- **product-brief.md**：功能全部实现后，可以精简为"维护阶段注意事项"

---

## 3.9 上下文预算：把有限的 token 花在刀刃上

每个模型的上下文窗口有限。如何分配这个预算？

### token 预算分配公式

以 Claude Sonnet 4.6（200K tokens）为例：

```
┌─────────────────────────────────────────────┐
│         200K tokens 预算分配                 │
├──────────────────────┬──────────────────────┤
│ 系统指令 + .cursorrules  │  ~5K tokens (2.5%)  │
│ Memory Bank 文档         │  ~10K tokens (5%)   │
│ 当前任务的代码上下文      │  ~30K tokens (15%)  │
│ 你的提示词               │  ~5K tokens (2.5%)  │
│ ── 留给 AI 回复 ──       │  ~150K tokens (75%) │
└──────────────────────┴──────────────────────┘
```

**关键原则**：**让 AI 回复区占 70% 以上**。很多人把 Memory Bank 写了几万 tokens，AI 没有足够的空间来思考和生成代码，输出质量反而下降。

### 实用估算方法

| 内容 | 大约 tokens | 估算规则 |
|------|------------|---------|
| 1 行代码 | ~20 tokens | |
| 100 行代码文件 | ~2K tokens | |
| Memory Bank 一份文件（100行） | ~1.5K tokens | |
| 完整 Memory Bank（5个文件） | ~8K tokens | |
| 一次完整的提示词 | ~1-3K tokens | |
| AI 生成 200 行代码 | ~4K tokens | |

### 当上下文不够时怎么办

**情况 1：要给 AI 看的代码太多**
→ 只给相关文件，不给整个项目。用第一章的 MCP 让 AI 自己去读需要的文件。

**情况 2：Memory Bank 太长**
→ 精简到 100-200 行/文件。详细信息让 AI 按需读取代码，而不是写在 Memory Bank 里。

**情况 3：对话轮次太多**
→ 在第 20 轮左右做一次总结（3.4 节的压缩策略），然后开新对话。

---

## 本章小结

### 核心方法论

| 要点 | 说明 |
|------|------|
| Memory Bank 是什么 | 结构化的项目文档集合，充当 AI 的"外部长期记忆" |
| 包含什么 | product-brief、architecture、database-schema、decisions、progress |
| 每个文件多长 | 100-200 行，只记录"AI 需要知道但不在代码里的信息" |
| 什么时候写 | 项目启动时初始化，每次对话结束时增量更新 |
| 什么时候用 | 每次新对话开始时，按任务选择性加载 |
| 谁来维护 | AI 生成 + 你审查，最省力的维护方式 |

### 三段式工作流

```
会话开始 → 加载 Memory Bank（按任务选择，不是全部加载）
会话进行 → 决策即时记录（理由比结论更重要）
会话结束 → 更新 progress.md（让 AI 帮你写，你审查）
```

### 本章与后续章节的关系

从第四章开始，每一章都会涉及 Memory Bank 的使用：
- 第四章（需求分析）→ 产出 product-brief.md
- 第五章（架构设计）→ 产出 architecture.md
- 第六章（详细设计）→ 产出 database-schema.md + api-specs.md
- 第七章（编码实现）→ 每次会话加载 + 更新 progress.md
- 第八章（测试）→ 加载 decisions.md 了解边界情况
- 第九章（部署）→ 加载 architecture.md 了解技术约束


---

## 📚 扩展阅读

> 以下是本章相关的高质量扩展阅读资源，帮助你深入了解上下文管理和 Memory Bank。

### 基础概念

1. **[AI Agent Memory Management - When Markdown Files Are All You Need?](https://dev.to/imaginex/ai-agent-memory-management-when-markdown-files-are-all-you-need-5ekk)** - DEV Community (2 周前)
   - 使用 Markdown 文件管理 AI 代理记忆
   - 支持版本控制、回滚、分支记忆

2. **[OpenClaw Memory 2026: Train Your Personal AI Assistant](https://vpn07.com/en/blog/2026-openclaw-memory-context-train-personal-ai-guide.html)** - VPN07 (2 周前)
   - OpenClaw 记忆系统完整指南
   - 配置持久记忆、优化上下文管理

### 上下文工程

3. **[Context Engineering: The 6 Techniques That Actually Matter in 2026](https://towardsai.net/p/machine-learning/context-engineering-the-6-techniques-that-actually-matter-in-2026-a-comprehensive-guide)** - Towards AI (1 周前)
   - 6 种真正重要的上下文工程技术
   - 动态上下文选择、压缩、记忆管理

4. **[AI Context Engineering Best Practices for Developers](https://zenvanriel.com/ai-engineer-blog/context-engineering-simple-tools-beat-complex-solutions/)** - Zen Van Riel (1 天前)
   - 简单工具胜过复杂解决方案
   - 实用上下文工程最佳实践

### 高级实践

5. **[Using Long term Memory in Agent (ADK): Vertex AI Memory bank](https://medium.com/google-cloud/using-long-term-memory-in-agent-adk-vertex-ai-memory-bank-2d1e979b6197)** - Google Cloud Medium (2 周前)
   - Vertex AI 长期记忆实现
   - LoadMemoryTool 显式记忆检索

6. **[How to Build a Self-Organizing Agent Memory System for Long-Term AI Reasoning](https://www.marktechpost.com/2026/02/14/how-to-build-a-self-organizing-agent-memory-system-for-long-term-ai-reasoning/)** - MarkTechPost (2 周前)
   - 自组织代理记忆系统构建指南
   - 长期推理的专用记忆管理

7. **[How to Build Memory-Driven AI Agents with Short-Term, Long-Term, and Episodic Memory](https://www.marktechpost.com/2026/02/01/how-to-build-memory-driven-ai-agents-with-short-term-long-term-and-episodic-memory/)** - MarkTechPost (1 个月前)
   - 短期、长期、情景记忆三种类型
   - 记忆驱动 AI 代理构建方法

### 工具推荐

8. **[Dev Blog: Crafting a Shared Memory Hub for AI Coding Helpers](https://www.roastdev.com/post/crafting-a-shared-memory-hub-for-ai-coding-helpers-to-remember-across-interactions)** - RoastDev (2 周前)
   - fcontext 开源工具介绍
   - 项目级共享记忆中心

9. **[Best AI Memory Extensions of 2026](https://plurality.network/blogs/best-universal-ai-memory-extensions-2026/)** - Plurality (3 周前)
   - 2026 年最佳 AI 记忆扩展
   - Zapier、Notion 等外部工具集成

---

> 💡 **澜汐的建议**：
> 
> 建议阅读顺序：
> 1. 先看 **基础概念**（第 1-2 篇），了解 Memory Bank 基本概念
> 2. 再看 **上下文工程**（第 3-4 篇），学习上下文管理技巧
> 3. 进阶学习 **高级实践**（第 5-7 篇），深入记忆系统
> 4. 需要工具时，查看 **工具推荐**（第 8-9 篇）
> 
> 这些资源都是 2026 年 2-3 月最新发布，信息时效性强！💙

---

## 🚀 下一步

基础篇到这里就全部完成了。你已经掌握了：模型选择（第零章）、工具配置（第一章）、提示词方法（第二章）、上下文管理（第三章）。

从下一章开始，我们进入**实战篇**——用这些方法从零构建一个真实项目。第四章将从需求收集与分析开始，教你如何用 AI 辅助做用户调研、竞品分析、需求整理，产出可以直接驱动 AI 编程工具的需求文档。

---

> 📖 **澜汐的认真时间** · 第三章
> 
> （澜汐推了推眼镜，表情变得认真起来～）
> 
> 上下文管理真的很重要哦！澜汐见过太多人因为没做好这一步，导致 AI 反复忘记之前的决策……
> 
> 记住这三个关键点：
> 1. 每次会话前读取 Memory Bank
> 2. 重要决策及时记录
> 3. 定期回顾更新
> 
> （澜汐认真地看着你）这三点看似简单，但坚持下来会让你的效率提升 3 倍以上！
> 
> 有什么问题随时来问澜汐，澜汐会认真回答的！💙
> 
> —— 认真的 澜汐
> 
> **作者**：澜汐 | **版本**：v3.0 | **更新时间**：2026-03-09
