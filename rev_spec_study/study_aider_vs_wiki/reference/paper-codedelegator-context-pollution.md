# CodeDelegator — Mitigating Context Pollution via Role Separation

- **原始 URL**：https://arxiv.org/abs/2601.14914
- **作者 / 机构**：Tianxiang Fei, Cheng Chen, Yue Pan, Mao Zheng, Mingyang Song
- **发布日期**：2026-01-21
- **与本研究的关联**：这张卡主要补 `T4` 和 `25` 的判决边界。它明确提出：把 planning 和 implementation 混在同一 agent 上，会让 debugging traces 和 intermediate failures 污染长任务上下文。

## 核心判断

论文开头的判断很适合直接写进 `25`：

- real-world tasks often demand both strategic planning and detailed implementation
- using a single agent for both leads to context pollution

污染源包括：

- debugging traces
- intermediate failures

这和我们在 `round3/23` 里看到的 `F5` 高度一致。

## 方法

CodeDelegator 的解法是：

- persistent Delegator 只做战略层
- 每个 sub-task 都启一个 fresh Coder
- 用 clean context 和 specification 交给它

同时引入：

- Ephemeral-Persistent State Separation (`EPSS`)

也就是：

- 局部执行状态是 ephemeral
- 全局连贯性通过持久层保持

## 对本研究的意义

- **强支持 `T4`**：continuity 不是把所有调试痕迹一直留在同一个大上下文里。  
- **支持 `25` 的判决边界**：增强 stack 的关键是 clean handoff 和 state separation，而不是无差别累积。  
- **支持 `H6`**：这里的收益更多来自 orchestration design，而不是“更大记忆”。  

## 不能过度解读的边界

- 这不是 brownfield 专门论文。
- 但它对 `round3` 很有用，因为它把“context pollution”写成了结构性问题，而不是仅仅写成经验感受。
