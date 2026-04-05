# Gloaguen et al. — Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?

- **原始 URL**：https://arxiv.org/abs/2602.11988
- **作者 / 机构**：Thibaud Gloaguen, Niels Mündler, Mark Muller, Veselin Raychev, Martin Vechev / ETH Zurich
- **发布日期**：2026-02-12
- **与本研究的关联**：这是 `round3/23` 非常关键的一张 primary-source 卡。它直接研究 repository-level context file 到底有没有帮到 coding agents，并给出了一个对 `durable context` 非常不留情面的约束：context file 往往让任务更难、成本更高。

## 研究设置

论文把问题拆成两个互补场景：

1. `SWE-bench` 风格任务，使用按 agent-developer recommendations 生成的 LLM context files  
2. 一组新收集的问题，来自已经存在开发者提交 context files 的仓库

也就是说，它不只看“自动生成的 file”，也看“仓库里本来就有人维护的 file”。

## 摘要里最关键的结论

### 1. context file 倾向于拉低成功率，同时增加成本

摘要结论非常硬：

- 相比不给 repository context
- context files 往往会降低 task success rate
- 同时把 inference cost 拉高 `20%+`

这对我们 Phase 2 特别重要，因为它直接反对了一个偷懒逻辑：

- 只要加一层 repo-level context，agent 就会更懂仓库

论文的回答恰恰是：

- 不一定
- 而且经常更贵

### 2. agent 会服从这些 instructions，并因此更“忙”

论文还观察到行为层面的变化：

- 无论是 LLM 生成还是开发者提供的 context files
- 都会鼓励更广泛的探索
- 包括更多 testing 和 file traversal

这点很关键，因为它告诉我们：

- file 的问题不只是 token tax
- 还包括它会把行为推向一个更重、更慢、更可能过度探索的路径

### 3. 真正的问题是不必要的 requirements

摘要最终判断是：

- unnecessary requirements from context files make tasks harder
- human-written context files 应该只描述 minimal requirements

这几乎可以直接搬进我们的 `F1/F6`：

- 失败不只来自“文档太旧”
- 也来自“规则太多、要求太宽、与当前任务不匹配”

## 对本研究的意义

- **强支持 `F1`**：大而全、要求过多的 context file 会直接增加任务难度。  
- **强支持 `F6`**：context file 不是免费层，过量规则会把 agent 推向更重的执行轨迹。  
- **也约束 `H2/H3`**：如果 durable context 要成立，就必须是 minimal、scoped、non-redundant 的，而不是 repo overview 的堆砌。

## 不能过度解读的边界

- 当前这张卡主要基于 arXiv 摘要；更细颗粒度的数据和分组解释，仍应结合论文全文或二级解读卡一起读。
- 它不能证明所有 repo-level context 都有害。
- 它能证明的是：`AGENTS.md` 这类文件绝不是“越多越好”的无脑正资产。
