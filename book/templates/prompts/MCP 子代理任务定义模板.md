# MCP 子代理任务定义模板（2026 年版）

> 补充人：墨铃 (Mori)  
> 补充日期：2026-02-28  
> 参考章节：第十二章 12.4 节  
> 字数：约 1500 字

---

## 使用说明

本模板用于定义 MCP Agentic 服务器中的子代理任务。适用于：
- 任务分解和分配
- 子代理工作规范
- 结果验收标准定义

---

## 任务定义结构

### 完整任务定义

```yaml
# task-definition.yaml
task:
  # 基本标识
  id: "IMPL-001"
  name: "实现用户认证 API"
  type: "implementation"  # architecture|implementation|testing|review|security|documentation
  
  # 层级关系
  parentTask: "PROJ-001"
  subTasks: ["IMPL-001-1", "IMPL-001-2"]
  
  # 优先级和状态
  priority: "high"  # critical|high|medium|low
  status: "pending"  # pending|running|completed|failed|blocked
  
  # 时间配置
  estimatedDuration: "2h"
  timeout: 7200  # 秒
  deadline: "2026-03-01T12:00:00Z"
  
  # 代理配置
  assignedAgent:
    id: "implementer"
    model: "gpt-5.3-codex"
    role: "实现者"
    
  # 依赖关系
  dependencies:
    - taskId: "ARCH-001"
      type: "blocks"  # blocks|depends-on|relates-to
      status: "completed"
```

---

## 输入输出规范

### 输入规范

```yaml
input:
  # 文件输入
  files:
    - path: "./src/types/user.ts"
      required: true
      description: "用户类型定义"
    - path: "./docs/api-spec.md"
      required: true
      description: "API 规范文档"
      
  # 上下文输入
  context:
    - key: "architecture_decision"
      source: "./memory-bank/decisions.md"
      section: "认证方案"
    - key: "coding_standards"
      source: "./docs/coding-standards.md"
      
  # 参数输入
  parameters:
    - name: "authMethod"
      type: "string"
      required: true
      default: "jwt"
      enum: ["jwt", "session", "oauth"]
    - name: "tokenExpiry"
      type: "number"
      required: false
      default: 900  # 15 分钟
      
  # 约束条件
  constraints:
    - "使用 TypeScript strict 模式"
    - "所有异步操作必须有错误处理"
    - "密码必须使用 bcrypt 哈希"
```

### 输出规范

```yaml
output:
  # 文件输出
  files:
    - path: "./src/auth/controller.ts"
      required: true
      description: "认证控制器"
    - path: "./src/auth/service.ts"
      required: true
      description: "认证服务"
    - path: "./src/auth/middleware.ts"
      required: true
      description: "认证中间件"
      
  # 格式要求
  format:
    codeStyle: "prettier"
    lintRules: "eslint-recommended"
    testCoverage: 80
    
  # 质量标准
  quality:
    - "无 TypeScript 编译错误"
    - "无 ESLint 警告"
    - "测试覆盖率 ≥ 80%"
    - "安全扫描通过"
    
  # 元数据
  metadata:
    - key: "commitHash"
      description: "提交哈希"
    - key: "testResults"
      description: "测试结果摘要"
```

---

## 验收标准模板

### 功能验收

```yaml
acceptanceCriteria:
  functional:
    - id: "AC-001"
      description: "用户可以使用邮箱和密码登录"
      testSteps:
        - "POST /api/auth/login with valid credentials"
        - "返回 200 和 access token"
        - "token 包含正确的用户信息"
      expectedResult: "登录成功，返回有效 token"
      
    - id: "AC-002"
      description: "登录失败时返回明确的错误信息"
      testSteps:
        - "POST /api/auth/login with invalid credentials"
        - "返回 401"
        - "错误信息不泄露敏感信息"
      expectedResult: "返回 401，错误信息通用"
      
    - id: "AC-003"
      description: "连续 5 次登录失败后锁定账户"
      testSteps:
        - "连续 5 次使用错误密码"
        - "第 6 次尝试返回 429"
      expectedResult: "账户被临时锁定"
```

### 质量验收

```yaml
acceptanceCriteria:
  quality:
    - id: "QC-001"
      category: "testCoverage"
      threshold: 80
      measurement: "jest --coverage"
      
    - id: "QC-002"
      category: "lint"
      threshold: 0
      measurement: "eslint ./src/auth --max-warnings 0"
      
    - id: "QC-003"
      category: "typeCheck"
      threshold: 0
      measurement: "tsc --noEmit"
      
    - id: "QC-004"
      category: "security"
      threshold: "pass"
      measurement: "claude-code security scan ./src/auth"
```

---

## 超时和重试配置

```yaml
execution:
  timeout:
    total: 7200  # 总超时 2 小时
    perStep: 1800  # 每步超时 30 分钟
    idle: 300  # 空闲超时 5 分钟
    
  retry:
    maxAttempts: 3
    backoff:
      type: "exponential"
      initialDelay: 1000
      maxDelay: 30000
      
    retryOn:
      - "timeout"
      - "rate_limit"
      - "temporary_error"
      
    noRetryOn:
      - "validation_error"
      - "authentication_error"
      
  fallback:
    onTimeout: "notify_coordinator"
    onMaxRetries: "escalate"
    model: "claude-sonnet-4-5"  # 备用模型
```

---

## 依赖关系说明

```yaml
dependencies:
  # 硬依赖（必须完成）
  required:
    - taskId: "ARCH-001"
      reason: "需要架构设计文档"
      deliverables:
        - "./docs/architecture.md"
        
  # 软依赖（最好有）
  optional:
    - taskId: "DOC-001"
      reason: "API 文档有助于实现"
      deliverables:
        - "./docs/api-spec.md"
        
  # 互斥（不能同时执行）
  exclusive:
    - taskId: "IMPL-002"
      reason: "修改相同文件"
```

---

## 任务定义示例

### 实现任务示例

```yaml
task:
  id: "IMPL-001"
  name: "实现用户登录 API"
  type: "implementation"
  
  description: |
    实现用户登录 API，支持邮箱密码登录和 OAuth 登录。
    
    要求：
    1. 使用 JWT 认证
    2. 密码使用 bcrypt 哈希
    3. 支持登录限流
    4. 完整的错误处理
    
  input:
    files:
      - path: "./src/types/user.ts"
        required: true
    context:
      - key: "api_spec"
        source: "./docs/api/auth.yaml"
    parameters:
      - name: "authMethod"
        type: "string"
        default: "jwt"
        
  output:
    files:
      - path: "./src/auth/controller.ts"
        required: true
      - path: "./src/auth/service.ts"
        required: true
    quality:
      - "测试覆盖率 ≥ 80%"
      - "安全扫描通过"
      
  acceptanceCriteria:
    - "用户可以使用邮箱密码登录"
    - "登录失败返回 401"
    - "连续 5 次失败后锁定"
    
  dependencies:
    - taskId: "ARCH-001"
      type: "blocks"
      
  timeout: 7200
  assignedAgent:
    id: "implementer"
    model: "gpt-5.3-codex"
```

### 测试任务示例

```yaml
task:
  id: "TEST-001"
  name: "用户登录 API 测试"
  type: "testing"
  
  description: |
    为用户登录 API 生成单元测试和集成测试。
    
    测试场景：
    1. 正常登录
    2. 错误密码
    3. 用户不存在
    4. 账户锁定
    5. Token 验证
    
  input:
    files:
      - path: "./src/auth/controller.ts"
        required: true
      - path: "./src/auth/service.ts"
        required: true
        
  output:
    files:
      - path: "./tests/auth/controller.test.ts"
        required: true
      - path: "./tests/auth/service.test.ts"
        required: true
    quality:
      - "覆盖率 ≥ 90%"
      
  acceptanceCriteria:
    - "所有测试场景覆盖"
    - "边界条件测试完整"
    - "测试可重复执行"
    
  dependencies:
    - taskId: "IMPL-001"
      type: "blocks"
      
  timeout: 3600
  assignedAgent:
    id: "tester"
    model: "gpt-5.3-codex"
```

---

## 快速参考

### 任务类型

| 类型 | 描述 | 典型代理 |
|------|------|----------|
| architecture | 架构设计 | architect |
| implementation | 代码实现 | implementer |
| testing | 测试生成 | tester |
| review | 代码审查 | reviewer |
| security | 安全扫描 | security |
| documentation | 文档编写 | documenter |

### 优先级

| 优先级 | 说明 | 处理时限 |
|--------|------|----------|
| critical | 阻塞其他任务 | 立即 |
| high | 重要任务 | 24h 内 |
| medium | 常规任务 | 本周内 |
| low | 可延后 | 下次迭代 |

### 状态流转

```
pending → running → completed
    ↓         ↓
  blocked   failed → retry → running
```
