# brownfield 决策结论

> 状态：已产出
> 阶段：Phase 5
> 目的：把前面所有研究回收到“我们自己的工作流该怎么设计”
> 历史口径注记：这篇保留 `round1` 时期的 `wiki` 写法。按当前统一口径，文中的 `wiki / knowledge layer` 更接近后续收口到的 `repository-scoped durable context for coding agents` 中的知识层子集，而不是最终总称。

## 一句话结论

对 `brownfield`，不要把 `Aider` 路线和 `wiki` 路线当替代关系。  
更合理的做法是：

- 用 `entry / navigation` 解决“先能进去、先能定位”
- 用 `knowledge layer` 解决“别每次都重新理解”
- 用 `validation layer` 解决“别在错误理解上持续改”

## 不该怎么决策

不要这么问：

- `Aider` 和 `wiki` 哪个更好

应该这么问：

- 我们现在最缺的是入口、导航、知识沉淀，还是验证约束

## 对 brownfield 的推荐顺序

### 阶段 A：先把入口和导航立住

目标：

- 先让人和模型能稳定进入代码回路
- 先降低“完全不知道去哪看”的成本

更适合的能力：

- `Aider`
- `repomix`
- `gitingest`
- 各类 repo map / symbol navigation

原因：

- 这是即时收益最高的一层
- 也是后续知识层建设的前提

### 阶段 B：再把知识层做成资产

目标：

- 避免重复冷启动
- 让多人和多会话消费同一套结构化知识
- 把探索结果从个人脑子里搬出来

更适合的能力：

- `OpenDeepWiki`：适合团队共享、自托管、持续知识层
- `CodeWiki`：适合大型系统、深度结构化文档恢复、研究框架路线
- `open-repo-wiki`：适合快速速览和一次性外部仓理解

原因：

- 这层对 brownfield 很重要
- 但它更像“中层资产”，不是 first-touch 工具

### 阶段 C：再把验证约束补齐

目标：

- 避免把错误知识写进长期工作流
- 避免 AI 在脆弱系统上无约束改动

更适合的能力：

- characterization tests
- spec / drift detection
- blast radius / impact analysis

原因：

- 没有这层，知识层和入口层都可能把错误放大

## 什么时候值得上 wiki

下面几种情况，`wiki / knowledge layer` 值得尽快做：

- 同一 brownfield 仓库会被反复进入
- 已经出现明显的知识孤岛和 onboarding 困难
- 多个 agent 或多人会长期复用仓库理解
- 你不满足于“会话内知道”，而要“跨会话记住”

## 什么时候先不要把 wiki 放主位

下面几种情况，应先把入口层做好，而不是先做大型知识层：

- 当前主要是一次性摸底
- 当前主要任务是局部改动，不是长期协作
- 没有明确 owner 维护知识层
- 没有预算承担持续更新和溯源治理

## 对当前问题的最终决策句式

更准确的决策句式应该是：

- `wiki` 对 brownfield 很重要
- 但它通常不该作为第一层唯一入口
- 它应该在入口和导航稳定之后，成为长期知识资产层

这比“wiki 为什么没有 aider 那么火”更接近我们真正关心的决策问题。
