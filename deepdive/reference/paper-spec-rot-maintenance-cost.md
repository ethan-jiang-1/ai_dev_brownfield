# Spec Rot: 规范腐化与长期维护成本

- **原始 URL**：
  - https://dev.to/askpatrick/spec-rot-why-your-ai-agents-task-spec-becomes-a-liability-over-time-542p
  - https://www.augmentcode.com/guides/ai-technical-debt-compounds-spec-driven-development
  - arXiv:2603.24755 (SlopCodeBench)
- **作者**：多来源
- **发布日期**：2025-2026
- **与棕地工程的关联**：规范腐化是 SDD 棕地落地的核心挑战——规范不是写完就完，而是需要持续维护的活文档。

## 什么是 Spec Rot

> Spec rot occurs when task specifications become **stale and disconnected from actual code behavior** over time.

具体表现：
- 边缘情况被发现后硬编码到代码中，但规范未更新
- 约束条件变化，规范还是旧的
- 范围扩展，但规范停留在初始版本
- 新工具引入，规范中未体现

## AI 生成代码的长期退化数据

### SlopCodeBench 研究

- AI 生成代码比人类代码**冗余度高 2.2 倍**
- 结构侵蚀（structural erosion）在 **80%** 的迭代轨迹中上升
- 冗余度在 **89.8%** 的轨迹中增长

### 大规模生产数据

- 截至 2026 年 2 月，生产仓库中累积了超过 **110,000 个存活的 AI 引入问题**
- 2025 Stack Overflow 开发者调查：
  - **66%** 开发者花更多时间修复「几乎正确」的 AI 代码
  - **45%** 认为调试 AI 代码比人工代码更耗时

## 防腐实践

### 10 分钟周审

一个团队的实证数据——每周 10 分钟规范审查：
- 「代理做了正确的事但在错误的上下文中」错误减少 **71%**
- 范围蔓延事件从 **4 次/月降至 0**
- 规范版本冲突从 **12 次/月降至 0**

### 具体建议

1. 规范带版本号和变更日志，解释**为什么**规则存在
2. **30 天未审查的规范自动退役**
3. 将规范做成可执行的验证门控（而非静态文档）
4. 实现 spec-code drift 检测（CI 中自动比对）
