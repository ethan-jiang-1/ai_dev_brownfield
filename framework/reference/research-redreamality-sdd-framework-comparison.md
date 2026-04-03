# Redreamality — SDD 框架深度对比：BMAD vs spec-kit vs OpenSpec vs PromptX

- **原始 URL**：https://redreamality.com/blog/-sddbmad-vs-spec-kit-vs-openspec-vs-promptx
- **作者**：Redreamality
- **发布日期**：2026
- **与棕地工程的关联**：最详细的 SDD 框架哲学与适用场景对比，明确推荐棕地从 OpenSpec 起步。

## 核心对比表

| 维度 | BMAD | spec-kit | OpenSpec | PromptX |
|------|------|----------|---------|---------|
| 核心哲学 | Agentic Agile：AI 团队模拟人类角色 | 可执行规范：门控、可验证、可重复 | 轻量变更管理：棕地审计 | 对话式角色上下文 |
| 棕地适用 | 复杂合规场景 | 高成熟企业 | **棕地首选**，最小摩擦 | 增强现有工作流 |
| 上下文策略 | 角色模拟 | 门控制品 | Diff-based 变更隔离 | MCP Persona 注入 |

## 战略建议

> "Start Brownfield: Introduce SDD via OpenSpec on existing projects for low-risk, high-value proof."

> "Establish a 'Project Constitution': Create constitution.md today to codify best practices in an AI-readable format."

## SDD 采纳成熟度模型

- Level 1 (Spec-First)：Spec 为一次性任务指导
- Level 2 (Spec-Anchored)：Spec 为活文档，大多数工具的目标水平
- Level 3 (Spec-as-Source)：Spec 为唯一人类编辑制品（Tessl 的愿景）

## Spec 层统一论

> SDD 创建功能/技术规范 → AI-BDD 消费规范生成行为规范（Gherkin）→ AI-contract 工具消费规范生成 API 契约 → AI 在各层之间充当编译器。
