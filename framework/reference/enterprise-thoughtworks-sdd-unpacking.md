# Thoughtworks — Spec-Driven Development: Unpacking 2025's Key New Engineering Practice

- **原始 URL**：https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices
- **作者**：Liu Shangqi (Technology Director, APAC Region, Thoughtworks)
- **发布日期**：2025-12-04
- **与棕地工程的关联**：Thoughtworks 对 SDD 的官方立场——承认 spec drift 不可避免，强调仍需 CI/CD 确定性实践保障质量，明确回应"回归瀑布"的质疑。

## 核心内容摘录

### SDD 的定义与分歧

> My understanding of spec-driven development (SDD) is that it's a development paradigm that uses well-crafted software requirement specifications as prompts, aided by AI coding agents, to generate executable code.

两种对立观点：
- **激进派**：代码可丢弃，规范是唯一需要维护的真相源
- **保守派**（作者立场）：规范驱动代码生成（类似 TDD），可执行代码仍是需要维护的真相源

### 回应"回归瀑布"的批评

> The problem with traditional waterfall development is its excessively long feedback cycles... The problems we currently encounter with AI coding are different — they stem from the fact that vibe coding is too fast, spontaneous and haphazard.

作者认为 SDD 不是瀑布——它提供的是比纯 vibe coding 更短、更有效的反馈循环，而非像瀑布那样制造巨大反馈循环。

### 关键风险承认

> Spec drift and hallucination are inherently difficult to avoid. We still need highly deterministic CI/CD practices to ensure software quality and safeguard our architectures.

- 目前缺乏「正确的」SDD 工作流共识
- 尚无系统化评估规范质量的方法（不像 evals）
- 经验丰富的程序员可能发现过度形式化的规范造成不必要麻烦，减慢变更和反馈周期

### 好的规范特征（来自 BDD 经验）

- 使用领域语言描述业务意图，而非特定技术实现
- 清晰结构（Given/When/Then）
- 追求完整又简洁——覆盖关键路径但不枚举所有案例
- 半结构化输入可显著改善推理表现、减少幻觉
