# EPAM — Spec Kit 在 28 万行棕地门户上的实战

- **原始 URL**：https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase
- **作者**：Stanislau Shandrokha (Director, Technology Solutions), Pavel Golub (Senior Solutions Architect), Kanstantsin Yatskevich (Solutions Architect) — EPAM Global Delivery
- **发布日期**：2025-11-13
- **与棕地工程的关联**：目前公开的最大规模 Spec Kit 棕地实战案例——28 万行、10 名开发者、生产 1.5 年的 AI 门户，详尽记录了宪章编写、四阶段流水线在遗留系统上的落地细节与典型陷阱。

## 项目规模

- **28 万行代码**
- **10 名活跃开发者**
- **生产运行 1.5 年以上**
- 定义为「中等复杂度企业软件」

## 宪章（Constitution）关键发现

### 1. 代码复用策略

> "An agent prefers writing over reading." Its default behavior is to produce new code instead of reusing existing components. During implementation, it even created a new "email-service" directory with duplicate implementation rather than referencing the existing code that was already doing it.

宪章条目示例：

```
Core Principles
• Code duplication is prohibited.
• You must search for existing functions before creating a new one.
• If no reusable functions exist, a new one may be introduced.
• This rule is especially critical for
  *-data-client (database access layer)
  *-api-client (external HTTP service access layer)
```

### 2. 架构阻断

> "Without explicit instructions, the agent naturally defaults to common conventions instead of your project's specific architecture."

宪章条目示例：

```
Standard API Implementation Structure:
  - Router function with request validation
  - Router calls data client and/or API client directly
  - NO business logic layer/service layer.
  - Simple logic can stay in router; complex logic in data clients
```

### 3. 禁止模式

> 宪章明确禁止 try-catch 但 agent 仍然生成 try-catch，需要在实现阶段人工纠正。

```
Backend (BFF) Rules
• Routers should not contain try/catch blocks with "log and rethrow" logic
• Exception handling is centralized and handled by express.js middleware.
```

### 4. 宪章的常见陷阱

- **避免引用外部标准全文**：如写 "follow RFC 9457"，LLM 会假定完全合规并提出冲突实现
- **使用精确术语**：不使用数据库事务时不要用 "transaction" 一词，否则 LLM 会按 ACID 属性实现

## 落地经验

- **宪章编写不是入门级任务**，需资深工程师；初稿需 2-3 天
- **80/20 法则**：Spec Kit 处理约 80% 的结构化工作，剩余 20% 需人类判断
- **累积质量衰减**：5 个阶段各 80% 准确率 → 0.8^5 ≈ 33%（无中间检查时）
- **实现阶段保留率**：60-80% 生成代码可直接使用；20-40% 需重构
- **特征适宜规模**：单人 1-5 天可完成的特征最适合；大特征需拆分为多个 spec
- **模型智力直接影响产出质量**：Claude Sonnet 4.0 → 4.5 使返工时间减半

## Spec 阶段

- 每个 spec 生成 3-4 个用户故事
- 每个用户故事约 10 条功能需求
- 总计每个 spec 约 40-50 条功能需求

## Plan 阶段

> "Designing the architecture for a mid-size feature typically requires one to two days of senior engineering effort. Do not expect the LLM to handle this level of architectural work."

- 解决方案架构师提前创建架构图（Lucid）
- 将架构图转为文本描述 + API 契约作为 plan 输入
- plan.md 视为架构师与开发者之间的契约

## 重启 vs 迭代规则

> "After three or four iterative attempts on the same artifact, stop fixing and restart the phase."

- 小偏差用 prompt 迭代修正（保持可重复性）
- 基础性架构错误需从上游阶段重启
- 手动编辑 tasks.md 会破坏再生链
