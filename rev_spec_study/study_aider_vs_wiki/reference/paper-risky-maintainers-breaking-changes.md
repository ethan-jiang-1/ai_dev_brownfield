# Safer Builders, Risky Maintainers — A Comparative Study of Breaking Changes in Human vs Agentic PRs

- **原始 URL**：https://arxiv.org/abs/2603.27524
- **作者 / 机构**：K M Ferdous, Dipayan Banik, Kowshik Chowdhury, Shazibul Islam Shamim
- **发布日期**：2026-03-29
- **与本研究的关联**：这张卡主要补 `round3/24` 的 `T2/T3`，也能补 `25` 的 `H6`。它的价值不在于再次证明 agent PR 会出错，而在于把“维护任务为什么比生成任务更危险”压到了一个比较具体的数据面上。

## 论文抓住的问题

论文把问题切得很准：

- 大家已经知道 agent PR 会带来 bugs 和 security issues
- 但 agentic PR 在 maintenance tasks 中引入 breaking changes 的风险还缺少系统研究

这和 `round3` 的重点非常同向：

- 真正难的不是一般性代码生成
- 而是 brownfield maintenance

## 数据与方法

作者比较了：

- `7,191` 个 agent-generated PRs
- `1,402` 个 human-authored PRs
- 来自 Python repositories 的 `AIDev` dataset

并用 AST-based analysis 检测 breaking changes。

## 最值钱的结果

### 1. agent 在生成任务上未必更危险，但在维护任务上明显更危险

论文发现：

- 在 code generation tasks 上，agent 引入 breaking changes 的比例反而低于 humans
- 但在 maintenance tasks 上，风险显著上升

尤其是：

- refactoring changes：`6.72%`
- chore changes：`9.35%`

这点对 `round3` 非常关键，因为它说明：

- 我们不该把“agent 生成能力不错”误外推到 brownfield 维护任务

### 2. 还存在 `Confidence Trap`

论文特别指出：

- agentic PR 就算显得很 confident
- 仍然可能引入 breaking changes

这很适合补 `H6` 与 failure 线：

- 自信表达、看起来顺的 narrative
- 和 maintenance correctness
- 不是一回事

## 对本研究的意义

- **强支持 `T2/T3`**：维护导向任务比生成导向任务更危险，这和 brownfield 的基本判断高度一致。  
- **支持 `B3` / validation 优先**：breaking changes 风险意味着 review 和 regression discipline 不能弱。  
- **支持 `H6`**：reported confidence 不可靠，review / verification 才是更硬的解释变量。  
- **给 `Failed Agentic PRs` 再补一刀**：不是只有 merge success 难看，而是 maintenance-specific correctness 本身就更脆弱。  

## 不能过度解读的边界

- 研究对象是 Python PRs，不覆盖所有语言和所有企业场景。
- 它不直接比较 durable context stack 形态。
- 但它非常适合支撑 `round3` 的一个核心判断：维护任务，尤其重构和 chore，不应被当成“和生成任务一样安全”的区间。
