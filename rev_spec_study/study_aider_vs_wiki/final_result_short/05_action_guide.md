# 行动指南：知识文件怎么组织、先写什么

> 版本：精简决策版
> 用途：决定了要做知识沉淀之后，具体怎么落地

---

## 先把术语边界定清

本文件讨论的对象，统一写作：`repository-scoped durable context for coding agents`

它指的是一整套面向 coding agent 的仓库范围持久上下文机制，包括：
- `AGENTS.md / CLAUDE.md / custom instructions`
- repo 内文档、runbook、plans
- repository-scoped memory
- validation / harness / freshness loop

其中，**直接放在代码仓库里的 markdown 文件**只是这个总称里最常见的一个子集，也就是 `repo-local` 文件性工件。

术语边界如下：
- `wiki`：历史题目词，或早期独立 code wiki 产品层用语
- `repo-local`：仓库内、跟代码一起版本化的文件性子集
- `repository-scoped durable context for coding agents`：当前正式总称

---

## 文件怎么组织

### 推荐：按模块分散放，根级只做路由

```
repo/
├── CLAUDE.md               ← 根级：只做路由，不写内容
├── src/
│   ├── payments/
│   │   └── CLAUDE.md        ← 支付模块的规则
│   ├── auth/
│   │   └── CLAUDE.md        ← 认证模块的规则
├── docs/
│   ├── runbooks/            ← 部署、故障处理
│   ├── decisions/           ← 架构决策记录（ADR）
│   └── onboarding/          ← 新人引导路径
└── tasks/
    └── current-xxx.md       ← 当前任务计划和交接摘要
```

**为什么**：
- LLM 工具支持按路径加载，代码在哪规则就在哪，自然命中
- 和代码版本一起走，不会脱节
- 每个文件范围小，LLM 能精准映射规则到任务

**根级入口只做一件事**：告诉 LLM 去哪找什么。

```markdown
# 项目入口
- 支付规则：见 src/payments/CLAUDE.md
- 认证规则：见 src/auth/CLAUDE.md
- 部署流程：见 docs/runbooks/deploy.md
- 当前任务：见 tasks/current-*.md
```

### 次选：集中在 docs/，但仍分文件

如果不想每个模块目录放文件，集中在 `docs/` 下按主题分文件。比分散放略差（需 LLM 主动查找），但远好于大文件。

### 不要做：一个大文件写所有

超过 200-300 行，或覆盖超过 2-3 个模块 → 太大了。

### 不要做：外部 wiki（Notion/Confluence）

和代码不在同一个版本控制里 → 更新激励弱 → 必然脱节。代码知识应该和代码同生共死。

### 容易遗漏：任务级临时文件

不是永久资产，用完可删，但进行中时往往比长期文档更有价值：
- 当前任务计划
- 会话交接摘要
- Bugfix 记录

放 `tasks/` 目录，用日期或任务名命名。

---

## 从老系统恢复知识，先写什么

### 优先级总表

| 优先级 | 内容 | 为什么 |
|---|---|---|
| **最高** | 隐性约束和禁忌 | LLM 从代码永远读不出"为什么不能这样改" |
| **高** | 历史故障记录和决策背景 | 代码里是结果，"为什么这样修"只在人脑里 |
| **高** | 模块级心智模型 | 关键流程、分支点、隐性耦合 |
| **中** | onboarding 引导路径 | "从哪里开始读"比"读什么"更重要 |
| **中** | 部署和运维 runbook | 稳定内容，整理成 LLM 格式即可 |
| **最后做** | 系统架构总说明 | 工作量大，边际价值低，LLM 搜索已能理解结构 |
| **最常遗漏** | 每条规则的验证方法 | 没有验证方法的规则会退化成污染 |

---

### 1. 隐性约束和禁忌（最高价值）

写法：直接、具体、带原因和验证方法。

```markdown
## 不能动的地方

### 支付回调接口的幂等逻辑
**不要修改** PaymentCallbackHandler.process() 里的去重逻辑。
原因：2023年Q2重复扣款事故，当前是修复后版本。
验证：tests/payment/test_idempotency.py
```

### 2. 历史故障记录和决策背景（高价值）

写法：ADR 风格，简短。

```markdown
## 决策：乐观锁而非悲观锁（2023-11）
背景：并发订单更新死锁，每天 3-5 次
决策：乐观锁 + 重试
代价：高并发时重试增加，需监控 retry_count
现在还有效：是
```

### 3. 模块级心智模型（高价值）

写法：关键流程和高风险转换，不是 API 文档。

```markdown
## 订单状态机（关键）
7 个状态，3 个高风险转换：
- PENDING → CANCELLED：必须同时触发库存释放
- PAID → REFUNDING：先检查 refund_window
- 任何 → FAILED：必须写 audit log（合规要求）
```

### 4. onboarding 引导路径（中等但常被忽略）

```markdown
## 第一次进入本系统
1. 先读 docs/architecture-overview.md（10分钟）
2. 看 src/core/（核心业务逻辑）
3. 注意：src/legacy/ 不要轻易动，见该目录 CLAUDE.md
4. 常见问题见 docs/runbooks/faq.md
```

### 5. 验证方法（最常遗漏）

**每条重要规则都应附上**：
- 对应测试文件在哪
- 没测试时手动验证步骤
- 上次验证时间

没有验证方法的规则 = 知识层退化成污染层的起点。

---

## 总结：四个规则

1. **按模块分散 > 集中 docs/ > 一个大文件**
2. **先写隐性约束和历史故障，最后做架构总览**
3. **每条规则附验证方法**
4. **代码知识在仓库里，不在外部 wiki 里**
