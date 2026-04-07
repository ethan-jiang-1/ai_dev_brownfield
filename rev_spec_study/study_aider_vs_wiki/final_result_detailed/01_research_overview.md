# 研究概览：在老系统里，什么时候需要 `repository-scoped durable context for coding agents`

> 版本：完整报告版
> 用途：先给最终定义、阅读路径和判断框架，再补最小必要背景

---

## 先给最终结论

如果你只想知道最后应该怎么理解这组判断，可以直接记住四句：

- `repo map` 解决的是“先去哪里看”
- `knowledge layer` 解决的是“为什么这里要这样做”
- `repo-local` 只是文件性子集，不是整个讨论对象
- 当前更准确的总称是 `repository-scoped durable context for coding agents`

对 brownfield 真正有用的问题不是“wiki 和 Aider 谁更好”，而是：

> **什么时候只靠 `repo map / search` 就够，什么时候必须进入更完整的仓库范围持久上下文系统？**

这套系统在本文中的正式写法是：

- `repository-scoped durable context for coding agents`

中文可理解为：

- 面向 coding agents 的仓库范围持久上下文

它覆盖：

- `AGENTS.md / CLAUDE.md / custom instructions`
- repo 内 docs / runbooks / plans / task files
- repository-scoped memory
- validation / harness / freshness loop

---

## 术语表

这些术语在正文中反复出现，含义如下：

| 术语 | 具体指什么 | 使用边界 |
|---|---|---|
| **repo map** | 以 Aider `repomap` 为代表的仓库骨架/符号地图/相关文件定位层 | 稳定外部术语，保留不改 |
| **precision navigation** | 用 repo map + search + symbol jump + diff 把人和 agent 带到正确改动位置 | 文内归纳用语，表示低成本定位能力 |
| **knowledge layer** | 仓库内可复用的知识层：docs、runbooks、specs、architecture notes、decision notes | 是整体系统里的一层，不是最终总称 |
| **repository-scoped durable context for coding agents** | instructions + repo docs + plans + repository-scoped memory + validation + harness | 当前统一总称 |
| **repo-local** | 文件直接放在仓库里，跟代码一起版本化 | 只是上面这个总称里的重要子集 |
| **agentic execution** | Agent 不只回答问题，而是拆任务、读写文件、跑命令、反复修正 | 2025-2026 公开热度先爆在这层 |
| **durable context stack** | 多层持久上下文的组合 | round2 常用的研究归纳词；当前不再单独拿它当最终总称 |
| **brownfield** | 已运行多年、历史复杂、没人完全搞清楚的老系统 | 核心适用场景 |
| **N0 / S1 / S2 / S3** | 四种方案深度：代码搜索优先 / 最小知识组合 / 增强组合 / 平台化方案 | round3 建立的决策分档 |
| **B1-B4** | 四种系统类型：老单体 / 多服务仓 / 低测试 / 业务知识重 | round3 建立的系统分类 |
| **T1-T5** | 五种任务类型：冷启动 / 局部Bug / 跨模块 / 中断续做 / 新人接手 | round3 建立的任务分类 |
| **D1-D7** | 七种判决条目：从"搜索就够"到"考虑平台化" | round3 的决策输出 |
| **O1-O5** | 五个组织前提条件：维护者/计划纪律/验证纪律/模块责任/可写回 | 决定方案能否生效的组织因素 |

**一句话关系**：repo map 管“先去哪里看”，knowledge layer 管“为什么这里要这样做”，`repository-scoped durable context for coding agents` 管“怎样把 instructions / docs / plans / memory / validation 组织成可持续复用的工作系统”；`repo-local` 是其中最常见的文件性子集。

---

## 最短阅读路径

按目标直接读，不需要先理解研究过程：

| 你的目标 | 先读 | 再读 |
|---|---|---|
| 直接看结论 | [02_core_findings.md](02_core_findings.md) | [04_decision_matrices.md](04_decision_matrices.md) |
| 直接做决策 | [04_decision_matrices.md](04_decision_matrices.md) | [05_failure_analysis.md](05_failure_analysis.md) |
| 写知识文件 | [06_knowledge_organization.md](06_knowledge_organization.md) | [05_failure_analysis.md](05_failure_analysis.md) |
| 看证据从哪来 | [03_evidence_base.md](03_evidence_base.md) | [07_evolution_and_context.md](07_evolution_and_context.md) |
| 看边界和未知项 | [08_boundaries_and_future.md](08_boundaries_and_future.md) | - |

---

## 文件清单

| 文件 | 内容 |
|---|---|
| **01** 研究概览（本文件） | 当前定义、术语、阅读路径 |
| **02** 核心发现 | 七条主判断 + 旧直觉矫正 + 决策路径 |
| **03** 证据基础 | 11 案例 + 评分 + 社区/开源/厂商三层证据 |
| **04** 决策矩阵 | D1-D7 判决 + T×B 矩阵 + 组织条件 + 决策流程 |
| **05** 失败分析 | 6 类失败模式 + 根因 + 自测 + 危险信号 |
| **06** 知识组织 | 文件结构 + 内容优先级 + 格式规范 + 必要术语说明 |
| **07** 演进与背景 | 为什么 repo map 先火，为什么知识层价值和热度错位 |
| **08** 边界与未来 | 4 个边界问题 + 实验设计 + 判断置信度 |

---

## 最小必要背景

如果你关心“为什么这个目录名还叫 `study_aider_vs_wiki`”，最短说明是：

- 这个目录最初确实是从 “Aider vs Wiki” 这个题目切入
- 但最终真正需要讨论的，不是某个 wiki 产品
- 而是更宽的 `repository-scoped durable context for coding agents`

所以：

- 历史目录名保留
- 当前正文口径升级

---

## 证据方法说明

- **证据来源**：公开案例（企业博客、技术报告、研究论文）、厂商产品实践（GitHub/OpenAI/Anthropic/Google）、开源项目活跃度、社区讨论（HN/Reddit/GitHub Issues）
- **评分体系**：五维度（来源可信度、第三方独立性、任务收益具体性、混淆因素控制、判断相关性），满分 10，8-10=A 级证据，5-7=B 级，0-4=C 级
- **证据窗口**：核心证据主要来自 2025-06-01 之后，优先 2026 年材料
- **局限性**：无同仓同题受控实验；企业私有案例有限；团队级放弃知识沉淀的公开复盘极少
- **反确认偏差**：round3 建立了六条反确认偏差检查（C1-C6），确保成功案例不被错误归因到知识层
