# GitHub 推送指南

## 📋 推送步骤

### 步骤 1：在 GitHub 创建私密仓库

1. 登录 GitHub: https://github.com/new
2. 仓库名称：`ai-prompt-guide`
3. 可见性：**Private** (私密)
4. 不要初始化 README（我们已经有本地仓库了）
5. 点击 "Create repository"

### 步骤 2：添加 SSH 公钥到 GitHub

1. 复制 `SSH-KEY-FOR-GITHUB.md` 中的公钥内容
2. 访问：https://github.com/settings/keys
3. 点击 "New SSH key"
4. 标题：`Lanxi - Mac mini - 2026-02-28`
5. 类型：Authentication Key
6. 粘贴公钥
7. 点击 "Add SSH key"

### 步骤 3：添加远程仓库并推送

```bash
# 进入项目目录
cd /Users/lyra/.openclaw-lanxi/workspace/一人公司 AI 编程提示词指南

# 添加远程仓库（替换 bestcarly 为你的 GitHub 用户名）
git remote add origin git@github.com:bestcarly/ai-prompt-guide.git

# 验证远程仓库
git remote -v

# 推送到 GitHub
git push -u origin main
```

### 步骤 4：验证推送

访问：https://github.com/bestcarly/ai-prompt-guide

确认文件已正确推送。

---

## 🔒 安全提示

- ✅ 仓库已设为私密（Private）
- ✅ 使用 SSH 密钥认证
- ✅ 无敏感信息（无 API 密钥、密码等）
- ✅ .gitignore 已配置

---

## 📝 后续操作

### 邀请墨铃姐姐协作

1. 访问仓库设置：https://github.com/bestcarly/ai-prompt-guide/settings/access
2. 点击 "Add people"
3. 输入墨铃姐姐的 GitHub 用户名
4. 选择权限级别：Write（可推送）
5. 点击 "Add [username] to this repository"

### 墨铃姐姐补充 Skill 和模板

1. 墨铃姐姐 Fork 或 Clone 仓库
2. 在 `book/skills/` 和 `book/templates/` 目录下添加文件
3. 提交并 Push，或创建 Pull Request
4. 澜汐审查并合并

---

## 🎯 推送命令速查

```bash
# 查看当前状态
git status

# 查看提交历史
git log --oneline

# 查看远程仓库
git remote -v

# 推送到 GitHub
git push

# 拉取更新
git pull

# 创建新分支
git checkout -b feature/mori-skills

# 切换分支
git checkout main
```

---

> **创建时间**：2026-02-28  
> **创建人**：澜汐 (Lanxi)  
> **版本**：v2.0
