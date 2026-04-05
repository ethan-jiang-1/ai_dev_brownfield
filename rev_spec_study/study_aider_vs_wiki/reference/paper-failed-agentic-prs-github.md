# Failed Agentic PRs — Where Do AI Coding Agents Fail? An Empirical Study of Failed Agentic Pull Requests in GitHub

- **原始 URL**：https://arxiv.org/abs/2601.15195
- **作者 / 机构**：Ramtin Ehsani, Sakshi Pathak, Shriya Rawal, Abdullah Al Mujahid, Mia Mohammad Imran, Preetha Chatterjee
- **发布日期**：2026-01-21
- **与本研究的关联**：这张卡适合补 `round3/23`、`24` 和 `25`。它不是 brownfield 专题，但它是少见的大样本真实世界研究：直接分析 GitHub 上 `33k` 个 agent-authored PR，回答哪些任务更容易失败、失败时有哪些结构特征，以及 reviewer / CI / task type 在现实里怎么影响结果。

## 论文抓住的问题

论文的出发点很直接：

- AI coding agents 已经在真实仓库里作为“自治贡献者”提交 PR
- 但大家并不清楚它们在现实里为什么经常没被 merge

作者不是只看 benchmark，而是看：

- `33k` 个 agent-authored PR
- 来自 `5` 个 coding agents
- 再对 `600` 个 PR 做 qualitative analysis

这对 `round3` 很有价值，因为它给的是：

- 真实 repo
- 真实 review dynamics
- 真实 CI 结果

## 结果里最值钱的两刀

### 1. bug-fix 和 performance 任务表现最差

论文摘要直接写到：

- documentation、CI、build update 的 merge success 最高
- performance 和 bug-fix 任务表现最差

这对 `T2` 很重要，因为它说明：

- 真实世界里，bug-fix 并不是 agent 最轻松的一类任务
- 至少从 merge outcome 看，它比文档和流水线类任务难得多

### 2. 没 merge 的 PR 往往更大、改更多文件、也更容易过不了 CI

作者还观察到：

- not-merged PR 往往涉及更大的代码改动
- touch 更多文件
- 更常不能通过 CI/CD pipeline validation

这和我们在 `round3` 里压出来的边界高度同向：

- 一旦 bug 修复或改动跨文件、跨模块
- 成功率就不再只由“定位到没定位到”决定
- validation 和 review dynamics 开始变得非常关键

## qualitative taxonomy 的价值

论文对 `600` 个 PR 做 qualitative analysis，提炼出的 rejection patterns 里，摘要点出了几类很值钱的信号：

- lack of meaningful reviewer engagement
- duplicate PRs
- unwanted feature implementations
- agent misalignment

这很适合补 `H6`，因为它说明：

- 失败不只来自模型写错
- 还来自：
  - task framing
  - review dynamics
  - human-AI alignment
  - socio-technical workflow

## 对本研究的意义

- **支持 `T2`**：真实世界里，bug-fix 明显不是 agent 最稳的任务类型。  
- **支持 `T3`**：一旦 PR 变大、跨文件，失败概率更高，说明 cross-module change 的风险不能只用“多看点代码”解决。  
- **支持 `F3/H6`**：CI/CD、review dynamics 和任务对齐，在实际 merge 成败里非常重要。  
- **也给 `round3` 一个现实校准**：很多 workflow 争论如果不看 merge / CI / review，容易高估知识层或低估验证层。  

## 不能过度解读的边界

- 论文摘要没有直接按 brownfield / greenfield 分类 PR。
- 它支持的是“真实世界 agent PR 的失败结构”，不直接证明某个 durable context stack 形态的优劣。
- 但它对 `round3` 很有用，因为它把 bug-fix 难度、跨文件风险和 validation / review 重要性压到了真实大样本上。
