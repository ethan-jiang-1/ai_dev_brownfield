# Addy Osmani — Spec-Before-Code 工作流与 AGENTS.md 最佳实践

- **原始 URL**：
  - https://addyo.substack.com/p/how-to-write-a-good-spec-for-ai-agents
  - https://addyosmani.com/blog/agents-md/
  - https://addyosmani.com/blog/ai-coding-workflow/
- **作者**：Addy Osmani (Google Chrome 工程负责人)
- **发布日期**：2026-03
- **与棕地工程的关联**：为 AI 编码提供了实操性最强的「先规范后代码」工作流，AGENTS.md 研究直接影响棕地场景的上下文管理。

## Spec-Before-Code 工作流

### 核心流程

1. 从高层愿景开始：简洁的目标声明 + 核心需求
2. 让 AI 扩展为详细 spec.md
3. spec.md 成为 Source of Truth：目标、功能、约束、架构、数据模型、测试策略
4. 使用 Plan Mode（只读）让代理分析代码库并起草规范
5. 将工作拆分为小块，逐步迭代

> 被描述为「15 分钟做完瀑布」——确保在代码生成前人机对齐。

### 具体编写建议

- 每个 spec 包含：目标声明、功能需求、技术约束、边界情况、验收标准
- 将大规范拆成模块级子规范
- 规范随代码一起版本控制

## AGENTS.md 最佳实践（2026 研究）

### 关键发现

> **Auto-generated AGENTS.md files reduce task success by 2-3% while increasing costs by 20%+**, because they duplicate information agents can already discover.

### 推荐做法

1. **不要用 /init 自动生成**：会覆盖团队已有知识
2. **人工编写时只写 AI 无法自行发现的信息**：工具 gotchas、非显而易见的约定、项目「地雷」
3. **视为「代码库气味清单」**：记录需要修复的问题，而非永久配置
4. **分层放置**：复杂代码库需要多个目录级 AGENTS.md，而非单一根级文件
5. **避免锚定效应**：在 AGENTS.md 中包含旧技术名称会偏向过时方法

### 棕地特殊考虑

> Including legacy technologies in AGENTS.md biases the agent toward outdated approaches even when new patterns are standard.

这意味着在棕地场景中，AGENTS.md 需要极其谨慎地描述遗留技术——既要让 AI 理解约束，又不能让它被旧模式锚定。
