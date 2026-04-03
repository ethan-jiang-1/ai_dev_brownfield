# Augment Code — What Spec-Driven Development Gets Wrong

- **原始 URL**：https://www.augmentcode.com/blog/what-spec-driven-development-gets-wrong
- **作者**：Amelia Wattenberger (Product Lead, Intent; Partner, Sutter Hill Ventures)
- **发布日期**：2025（具体日期未标注）
- **与棕地工程的关联**：从"文档必然腐化"的角度批评 SDD，提出"自维护规范"（living spec）作为替代——规范不是人类制品也不是 AI 制品，而是双方共读共写的共享制品。

## 核心内容摘录

### 核心论点：规范就是文档，文档必然过时

> The only documentation you can 100% trust is the code itself. Design docs, changelogs, READMEs, architecture diagrams, onboarding wikis. Every one of these is almost instantly out of date.

> Keeping a written artifact in sync with a changing system is a continuous cost, and engineers are built for bursts. Write the doc, ship the feature, move on. The updating part is invisible work that competes with everything else on a given day, and it loses that competition almost every time.

### SDD 特有风险：AI 污染

> A stale design doc misleads the next engineer who happens to read it. A stale spec misleads agents that don't know any better. They'll execute a plan that no longer matches reality, confidently, and they won't flag that anything is wrong.

传统文档腐化只误导人；SDD 文档腐化还误导 AI，后果更严重。

### 解决方案：双向读写的活规范

> The spec isn't a human artifact or an agent artifact. Both sides read from it and write to it.

工作流：
1. 人描述要构建的东西
2. 协调代理起草规范、分解任务
3. 人审查和批准
4. 代理执行时写回更新：发现了什么、什么变了、遇到什么约束
5. 人可随时暂停、重写规范部分，代理从新状态恢复

### 初级工程师类比

> Think about what happens when you hand a task to a good junior engineer... when they discover the API doesn't support pagination the way the ticket assumed, they update the ticket themselves.

关键是信号粒度："Found an existing auth context, so I wired into that instead of creating a new one."——这就是你想从代理那里得到的信号。
