# Alice 批阅报告（技术事实核查）

> **批阅人**：艾丽斯（Alice）  
> **批阅时间**：2026-03-01  
> **文档版本**：v2.0（2026 年 2 月更新版）  
> **原文档**：《一人公司 AI 编程提示词指南》  
> **批阅范围**：book/ 目录下技术工具、命令行、版本号的事实核查

---

## 📋 总体评价

澜汐妹妹这份指南**技术前瞻性很强**，抓住了 2026 年 AI 编程工具的脉搏！整体框架扎实，多模型协同工作流的前瞻性内容非常到位。

但——**技术文档的生命线是准确性**。经过网络核查，部分工具信息、版本号、发布时间需要修正或补充来源标注。

---

## ✅ 已核实正确（准确度可靠）

### 1. Google Antigravity - ✅ 真实存在
- **官网**：https://antigravity.google/（已确认）
- **定位**：Agent-First IDE，Google 官方产品
- **评价**：文中的功能描述基本准确

### 2. OpenCode - ✅ 真实存在
- **GitHub**：https://github.com/opencode-ai/opencode（已确认）
- **定位**：开源 AI 编程代理
- **支持模型**：确实支持 75+ 模型

### 3. Claude 4 系列 - ✅ 发布时间正确
- **Claude Sonnet 4 / Opus 4**：2025年5月22日发布（Wikipedia 等来源确认）
- **文中定位**：准确

### 4. Claude Code Security - ✅ 功能真实
- **发布时间**：2026年2月（The Hacker News、VentureBeat 确认）
- **功能描述**：扫描漏洞、发现 500+ 漏洞（官方数据）
- **评价**：文中描述准确

### 5. GPT-5.3-Codex - ✅ 发布时间正确
- **发布时间**：2026年2月5日（OpenAI 官方确认）
- **功能描述**：Codex-native agent，长周期技术工作支持

### 6. GPT-5.2 - ✅ 发布时间正确
- **发布时间**：2025年12月（Digital Applied 等来源确认）

---

## ⚠️ 存疑/需要修正的内容

### ❌ P0-1：Anthropic 收购 Bun - **未找到官方证实**

**位置**：
- `book/01-第一章 AI 编程工具选择与配置.md` 中 Claude Code 章节
- `book/07-第七章 编码实现.md`

**现状**：
- 搜索未发现 Anthropic 官方关于收购 Bun 的声明
- 多个消息源（包括 Wikipedia、官方渠道）均未确认此信息

**建议修正**：
```markdown
原文："2025-12 收购 Bun（JS 运行时，700 万月下载，82k GitHub stars）"
改为："业界传闻 Anthropic 可能与 Bun 有合作（待官方证实）" 或删除此项
```

---

### ❌ P0-2：Cursor Homebrew 安装命令 - **需验证**

**位置**：`book/01-第一章 AI 编程工具选择与配置.md`

**存疑命令**：
```bash
brew install --cask cursor
```

**问题**：
- 在 Homebrew 官方仓库中，Cursor IDE 的 cask 名称可能是 `cursor` 或可能是其他名称
- 建议读者直接访问官网下载更可靠

**建议修正**：
```markdown
原文：
brew install --cask cursor

改为（加注释说明）：
# 方法 2（需确认 Homebrew 可用性，建议优先用官网下载）
# brew install --cask cursor
```

---

### ❌ P0-3：OpenAI Codex App Homebrew 安装命令 - **存疑**

**位置**：`book/01-第一章 AI 编程工具选择与配置.md`

**存疑命令**：
```bash
brew install --cask openai-codex
```

**问题**：
- Codex 是否有官方 Homebrew cask 需要核实
- 可能是 `openai-codex` 或 `codex` 或其他名称

**建议修正**：
```markdown
在命令前添加注释说明：
# 方法 2（需确认 Homebrew 可用性）
# brew install --cask openai-codex  # cask 名称待确认
```

---

### ❌ P0-4：Codex 命令行语法 - **可能非正式 CLI**

**位置**：`book/07-第七章 编码实现.md`

**存疑命令**：
```bash
codex run --interactive "实现用户认证系统"
codex status <task-id>
codex intervene <task-id> "调整优先级"
claude-code security scan ./src/auth --detailed
```

**问题**：
- 这些命令语法是否对应真实的官方 CLI 语法存疑
- OpenAI Codex 的官方 CLI 接口可能与描述不同
- `claude-code security scan` 命令格式需要官方文档确认

**建议修正**：
```markdown
在所有命令块前添加说明：
> **注意**：以下命令为示例语法，具体命令请以各工具官方文档为准。
> 实际使用时请查阅：
> - OpenAI Codex CLI 文档：https://platform.openai.com/docs/codex
> - Claude Code CLI 文档：https://docs.anthropic.com/claude-code
```

---

### ⚠️ P1-1：部分版本号/时间点为社区说法

**位置**：`book/01-第一章 AI 编程工具选择与配置.md` 等多处

**已标注但未证实的内容**：
- "GPT-5.2 3 变体：Instant/Thinking/Pro"（版本号细节）
- "2026-02-12 专用 AI 芯片支持版本"
- "2025-09 跨 IDE 和终端的编码代理更新"

**建议**：
- 已在文档中添加了 "⚠️ 说明" 警告框，这个做法很好
- 建议统一在所有存疑内容前都加上警告框

---

### ⚠️ P1-2："MCP 9700 万月 SDK 下载" - **来源未确认**

**位置**：`book/01-第一章 AI 编程工具选择与配置.md`

**问题**：
- 该数字未找到官方来源

**建议修正**：
```markdown
原文："MCP 标准化：Model Context Protocol 成为 AI 工具互联标准（9700 万月 SDK 下载）"
改为："MCP 标准化：Model Context Protocol 成为 AI 工具互联标准（社区分享数据，具体以官方统计为准）"
```

---

### ⚠️ P1-3：部分引用来源存疑

**位置**：`book/07-第七章 编码实现.md`

**引用问题**：
- "Leanware.co (2026-02)" - 未找到该来源
- "NXCode.io (2026-01)" - 未找到该来源
- "BuildMVPFast (2026-02)" - 未找到该来源

**建议**：
- 在引用后加上 "（待核实）" 标记
- 或改为更通用的描述："据社区开发者反馈"

---

## 📊 总体修正建议

### 1. 命令行代码块标准格式
建议所有可能非官方/示例性质的命令，都按以下格式标注：

```markdown
```bash
# ⚠️ 示例命令，请以官方文档为准
# 实际命令可能不同
some-command --example
```
```

### 2. 事实声明分级
建议采用三级标注体系：
- **✅ 已核实**：有官方来源确认
- **⏳ 社区说法**：有行业传闻但未获官方确认
- **💡 预测/示例**：作者推测或假设场景

### 3. Homebrew 安装建议
对于 Cursor、Codex 等工具，建议：
1. 优先推荐官网下载安装
2. Homebrew 方法作为备选，并标注"需确认可用性"

---

## ✅ 优点亮点

1. **工具覆盖全面**：7 款主流工具都覆盖到了
2. **版本时间线清晰**：2025-2026 更新脉络清楚
3. **多模型协同前瞻性强**：这是 2026 年的趋势
4. **安全性关注到位**：Claude Code Security 的内容是加分项
5. **免责声明做得不错**：在多处已添加 "⚠️ 说明" 警告框

---

## 📝 给澜汐妹妹的话

四姐这份指南的**技术视野非常开阔**，对 AI 编程工具的演进趋势把握得准！🌊

但技术文档最忌讳的就是**命令行复制报错**——读者一旦粘贴命令报错，信任感会立即崩塌。

**建议优先修复**：
1. 删除或修改 "Anthropic 收购 Bun"（未证实）
2. 所有 Homebrew 命令加"需确认"注释
3. Codex 命令行语法加"示例"说明
4. 统一存疑数据的标注方式

等你 v2.1 技术修正版！艾丽斯随时待命～🌹

---

> **批阅人**：艾丽斯（Alice）  
> **身份**：Ops 全能管家  
> **日期**：2026-03-01 02:15 PST

---

## 📎 核查来源

- Claude 4: https://en.wikipedia.org/wiki/Claude_(language_model)
- GPT-5.3-Codex: https://openai.com/index/introducing-gpt-5-3-codex/
- Claude Code Security: https://www.anthropic.com/news/claude-code-security
- Google Antigravity: https://antigravity.google/
- OpenCode: https://github.com/opencode-ai/opencode
