# vFunction — LLMs vs. Brownfield Reality: Why Refactoring Enterprise Systems is Hard

- **原始 URL**：https://vfunction.com/blog/llms-vs-brownfield-reality-why-refactoring-enterprise-systems-is-hard/
- **作者**：Moti Rafalin, CEO of vFunction
- **发布日期**：2025/2026（未标注精确日期）
- **与棕地工程的关联**：系统总结了 LLM 在企业级遗留系统现代化中的 6 大失败模式，是「AI 棕地风险」的权威行业分析。

## LLM 在应用现代化中的 6 大失败模式

### 1. 缺乏领域上下文

> LLMs can identify syntax and patterns, but they don't understand the business domains inside the application, nor can they infer "bounded contexts" the way an organization needs them defined.

> Modernization isn't just code motion. It's **organizational design made executable**. Two companies can take the same monolith and decompose it differently because their teams, ownership boundaries, risk tolerance, and customer requirements differ.

### 2. 无运行时感知

> Most code assistants operate on what they can "see" in code. But modernization requires understanding how the system **behaves at runtime**, how real flows traverse it, and where coupling occurs in production.

### 3. 绿地偏差

> LLMs are optimized for writing new code. Large-scale modernization is the opposite: **surgical, behavior-preserving refactoring** across tangled dependencies, obscure edge cases, and long-lived invariants.

> In a brownfield system that runs a business, "slightly wrong" can mean: Login failure, Subtle data inconsistency, Broken reconciliation paths, Security regressions, Incidents that only appear at scale.

### 4. Token 限制导致碎片化全局视图

> Even if an assistant is strong at local refactoring, it still can't hold the whole system in working memory of large systems... This is not a small limitation—it's structural.

> Large systems behave like ecosystems: a change in one region can alter stability elsewhere.

### 5. 分布式系统的运维盲区

> Assistants frequently underweight the hard operational realities: eventual consistency, inter-service latency, failure modes, and backpressure.

### 6. 提示词脆弱性与不一致性

> In large programs, output variability becomes a management problem... Enterprise software depends on **consistent architectural decisions**. When AI outputs vary across workstreams, that variability compounds. And compounding inconsistency becomes architectural debt.

## 解决方案：架构上下文 + 确定性引导

> Don't ask an LLM to modernize your architecture. Ask it to **execute well-specified refactoring steps** that are derived from real, pre-calculated, and defined architectural context.

核心要素：
- 运行时数据 + 静态/二进制分析 → 系统真相
- 数据科学/ML → 推断逻辑域和耦合模式
- 交互式目标定义（human-in-the-loop）
- 反馈循环验证结果

## 思维转变

> When teams apply LLMs to brownfield modernization successfully, developers stop being **prompt authors** and become **orchestrators**: selecting the right transformation step, applying it in the right sequence, validating behavior at each stage, measuring progress against architectural goals.
