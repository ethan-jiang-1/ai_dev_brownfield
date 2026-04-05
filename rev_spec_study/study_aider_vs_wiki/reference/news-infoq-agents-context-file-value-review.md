# InfoQ — AGENTS.md 价值再评估

- **原始 URL**：https://www.infoq.com/news/2026/03/agents-context-file-value-review/
- **作者 / 机构**：Bruno Couriol / InfoQ，转述 ETH Zurich 相关研究
- **发布日期**：2026-03-06
- **与本研究的关联**：这是 `2026` 年最适合拿来约束我们自己论点的一类材料。它提醒我们不能把 context files 神化，尤其不能把大而全、自动生成的 context files 直接当成正资产。

## 研究框架

- 数据集：`AGENTbench`
- 任务：`138` 个真实世界 Python 任务，来自 niche repositories
- 对比场景：
  - 无 context file
  - LLM 生成的 context file
  - 人工写的 context file
- 指标：
  - 任务成功率
  - agent steps
  - inference cost

## 主要发现

### 1. LLM 生成的 context file 会拖后腿

- 平均任务成功率比无 context file 低约 `3%`
- steps 增加
- 成本增加 `20%+`

### 2. 人工写的 context file 只有边际正收益

- 平均成功率提升约 `4%`
- 但 steps 和成本也增加，成本最高增到约 `19%`

### 3. context file 不是有效 repository overview

- 包含架构概览或仓库结构说明，并没有显著减少模型找文件的时间
- agents 会更“勤奋”地读更多文件、跑更多测试、做更多 grep 和代码质量检查
- 但这不一定转成更好的 patch

## 社区回应里最值钱的两点

### 1. 对 closed-source / bigger projects，价值可能被低估

- 一位开发者认为，这个研究反而在支持“高质量人写 AGENTS.md”
- 理由是：真正值钱的是那些模型无法从公开 repo 立刻推断出的 domain knowledge 和 legacy constraints

### 2. context file 也可能主要是帮助人，而不只是帮助 agent

- 另一位开发者说，维护 `CLAUDE.md` 的最大价值，不在 token 级上下文，而在于逼团队把“原本只在脑子里”的约束写下来
- 一旦这些规则被写下来，不只 agent 受益，新人也受益

## 对本研究的意义

- **强支持 `H3/H4`**：context file 只有在短、小、人工写、非可推断细节为主时才更像资产；自动生成和大而全更像负担。
- **强支持 `H6`**：很多收益来自“迫使团队显化隐性约束”，不只是 agent 直接读到更多 token。
- **对 `H2` 的约束作用很强**：我们不能把 durable context 简化成“一份更大的 AGENTS.md”。

## 不能过度解读的边界

- 这是 niche Python repos 上的研究，不是企业私有大仓全貌。
- 它不能证明 context files 没价值，只能证明“context files 的形态和内容质量非常关键”。
