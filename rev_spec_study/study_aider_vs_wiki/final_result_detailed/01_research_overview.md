# 研究概览：从"Aider vs Wiki"到"老系统里什么方案对"

> 版本：完整报告版
> 用途：理解整个研究的目标、演进过程、术语和阅读指南

---

## 这个研究在做什么

这组研究最早在问一个很直接的问题：

> 为什么 `wiki / knowledge layer` 在老系统理解上可能更有价值，但公开世界里，它的关注度远不如 `Aider / repo map`？

三轮研究后，问题被改写成了一个更有用的形态：

> **在老系统（brownfield）里用 AI 编码，光靠代码搜索（repo map / search）够不够？如果要沉淀知识，什么条件下有效，什么条件下帮倒忙？**

---

## 三轮演进

### Round 1：基础框架

**核心任务**：把问题搭正，不要把不同层级、不同生命周期、不同产品形态的东西硬比。

**完成了什么**：
- 拆开了"关注度 / 活跃度 / 使用价值"三套口径
- 建立了 entry / navigation / knowledge / validation 的工作流分层
- 给出了第一版 brownfield 决策建议
- 明确了七种公开热度与实际采用价值错位的机制

**没有完全解决**：论点不够锋利、最强反方没摆上桌、任务级证据不够、外部碎片证据没整合。

**关键产物**：01 统一指标对照表、03 工作流分层图、04 采用摩擦矩阵、06 社区信号摘要、09 最终分析稿。

---

### Round 2：强化论证

**核心任务**：把 round1 的"结构性判断"压成更强的中心句，证明问题已经不该再只写成"Aider vs Wiki"。

**三个升级**：
1. 从"谁更火"升级到"为什么会先火这个层"——看能力边界如何决定最优方法
2. 从"独立 wiki 产品"升级到"durable context stack"——真实增长的是 AGENTS.md / CLAUDE.md / plans / docs 这一整套仓库内上下文
3. 从研究判断升级到工程建议——对 brownfield 给出最小 durable context stack 的建议

**完成了什么**：
- 锋利的中心句（repo map 是上一代约束的最优解，durable context stack 是下一代的基础设施）
- 反方最强论点逐条处理
- 跨厂商/开源/社区三层证据整合
- brownfield 最小可行 durable context 方案

**没有完全解决**：没有同仓同题的严格任务级实验、enterprise 私有案例有限。

**关键产物**：11 强论点版总稿、12 反方最强论点与回应、16 互联网碎片证据整合、19 最小 durable context stack。

---

### Round 3：brownfield 验证升级

**核心任务**：round2 确认了"趋势在增长"，但增长不等于"在老系统里有效"。这轮专门盯住 brownfield，用真实案例验证。

**完成了什么**：
- 11 个真实老系统案例的证据评分
- 6 类知识沉淀失败模式
- 5 类任务 × 4 类系统的方案选择矩阵
- 7 种判决条目的决策框架
- 知识文件组织和内容优先级指南
- 4 个悬而未决的边界问题的保守判断

**关键产物**：22 案例证据表、23 失败模式、24 任务-系统矩阵、25 判决矩阵、26 最终总稿、27 知识文件组织、28 边界问题。

---

## 术语表

这些术语在研究中反复出现，含义如下：

| 术语 | 具体指什么 | 来龙去脉 |
|---|---|---|
| **repo map** | 以 Aider `repomap` 为代表的仓库骨架/符号地图/相关文件定位层 | 2023-2024 主约束是上下文稀缺，"先压骨架、再局部展开"特别值钱 |
| **precision navigation** | 用 repo map + search + symbol jump + diff 把人和 agent 带到正确改动位置 | 研究用语，指"低成本定位、少走弯路、少误改"这层能力 |
| **knowledge layer** | 仓库内可复用的知识层：docs、runbooks、specs、architecture notes、decision notes | 最早题目叫"wiki"，后来发现重要的不是"有没有一个 wiki 页面"，而是"哪些知识能被持续写回并复用" |
| **repo-local** | 文件直接放在仓库里，跟代码一起版本化 | 区别于"只活在聊天窗口里"或"只活在外部 SaaS 里" |
| **agentic execution** | Agent 不只回答问题，而是拆任务、读写文件、跑命令、反复修正 | 2025-2026 公开热度先爆在这层 |
| **durable context stack** | instructions + repo docs + plans + memory + validation + harness 的组合 | 研究总称。`durable` 因为跨会话留存；`stack` 因为单一文件不够，靠多层协同 |
| **brownfield** | 已运行多年、历史复杂、没人完全搞清楚的老系统 | 大多数团队真正在维护的东西 |
| **N0 / S1 / S2 / S3** | 四种方案深度：代码搜索优先 / 最小知识组合 / 增强组合 / 平台化方案 | round3 建立的决策分档 |
| **B1-B4** | 四种系统类型：老单体 / 多服务仓 / 低测试 / 业务知识重 | round3 建立的系统分类 |
| **T1-T5** | 五种任务类型：冷启动 / 局部Bug / 跨模块 / 中断续做 / 新人接手 | round3 建立的任务分类 |
| **D1-D7** | 七种判决条目：从"搜索就够"到"考虑平台化" | round3 的决策输出 |
| **O1-O5** | 五个组织前提条件：维护者/计划纪律/验证纪律/模块责任/可写回 | 决定方案能否生效的组织因素 |

**一句话关系**：repo map 管"先去哪里看"，knowledge layer 管"为什么这里要这样做"，durable context stack 管"怎样把这些理解长期留下来，并让 agent 下次还能继续用"。

---

## 阅读指南

### 如果你只想看结论

直接读本套文件的 [02_core_findings.md](02_core_findings.md)。

### 如果你想直接做决策

读 [04_decision_matrices.md](04_decision_matrices.md) 的判决表和矩阵。

### 如果你想知道证据从哪来

读 [03_evidence_base.md](03_evidence_base.md)。

### 按问题导读

| 你的问题 | 先读 | 再读 |
|---|---|---|
| 核心结论是什么 | [02_core_findings.md](02_core_findings.md) | [04_decision_matrices.md](04_decision_matrices.md) |
| 什么时候知识沉淀会帮倒忙 | [05_failure_analysis.md](05_failure_analysis.md) | [04_decision_matrices.md](04_decision_matrices.md) |
| 知识文件怎么写、怎么组织 | [06_knowledge_organization.md](06_knowledge_organization.md) | - |
| 为什么 wiki 比 Aider 冷门 | [07_evolution_and_context.md](07_evolution_and_context.md) | [03_evidence_base.md](03_evidence_base.md) |
| 还有哪些没搞清楚 | [08_boundaries_and_future.md](08_boundaries_and_future.md) | - |
| 具体案例和证据细节 | [03_evidence_base.md](03_evidence_base.md) | - |

---

## 文件清单

| 文件 | 内容 |
|---|---|
| **01** 研究概览（本文件） | 目标、三轮演进、术语、阅读指南 |
| **02** 核心发现 | 七条主判断 + 旧直觉矫正 + 决策路径 |
| **03** 证据基础 | 11 案例 + 评分 + 社区/开源/厂商三层证据 |
| **04** 决策矩阵 | D1-D7 判决 + T×B 矩阵 + 组织条件 + 决策流程 |
| **05** 失败分析 | 6 类失败模式 + 根因 + 自测 + 危险信号 |
| **06** 知识组织 | 文件结构 + 内容优先级 + 格式规范 + wiki 概念溯源 |
| **07** 演进与背景 | 三代能力演进 + 热度迁移 + 关注度错位 |
| **08** 边界与未来 | 4 个边界问题 + 实验设计 + 研究置信度 |

---

## 研究方法说明

- **证据来源**：公开案例（企业博客、技术报告、研究论文）、厂商产品实践（GitHub/OpenAI/Anthropic/Google）、开源项目活跃度、社区讨论（HN/Reddit/GitHub Issues）
- **评分体系**：五维度（来源可信度、第三方独立性、任务收益具体性、混淆因素控制、研究相关性），满分 10，8-10=A 级证据，5-7=B 级，0-4=C 级
- **证据窗口**：核心证据主要来自 2025-06-01 之后，优先 2026 年材料
- **局限性**：无同仓同题受控实验；企业私有案例有限；团队级放弃知识沉淀的公开复盘极少
- **反确认偏差**：round3 建立了六条反确认偏差检查（C1-C6），确保成功案例不被错误归因到知识层
