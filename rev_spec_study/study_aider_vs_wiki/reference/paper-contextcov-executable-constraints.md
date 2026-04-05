# ContextCov — Deriving and Enforcing Executable Constraints from Agent Instruction Files

- **原始 URL**：https://arxiv.org/abs/2603.00822
- **作者 / 机构**：Reshabh K Sharma
- **发布日期**：2026-02-28
- **与本研究的关联**：这张卡非常适合补 `round3/24` 的 `B4/T3`，以及 `25` 里对治理边界的表述。它直接点出了一个我们在 round3 里反复碰到的问题：`AGENTS.md` / `CLAUDE.md` 这类 instruction files 本身只是被动文本，agent 会因为 context limitations 或 legacy code 冲突而偏离它们。

## 论文抓住的问题

Abstract 里有两个关键点：

1. 团队越来越依赖 agent instructions 去表达：
   - coding conventions
   - tooling rules
   - architectural boundaries

2. 但这些 instructions 只是 passive text。  
   agent 会因为：
   - context limitations
   - conflicting legacy code
   而偏离这些规则

论文把这种现象命名为：

- `Context Drift`

这和我们 `round3` 的若干判断高度同向：

- 有 instructions，不代表它真的被执行
- 在 brownfield 里，legacy reality 很容易压过静态说明

## 方法上最值钱的地方

ContextCov 的核心思想是：

- 把 passive instructions 变成 active guardrails

具体做法分三类 enforcement checks：

- 静态 AST 分析
- runtime shell shims
- architectural validators

这点特别适合支撑我们对 `B4/T3` 的判断：

- 对业务/架构约束重的系统
- 真正值钱的不是“再写一页说明”
- 而是把约束变成可执行检查

## 结果

论文报告：

- 在 `723` 个开源仓库上评估
- 成功抽取超过 `46,000` 个 executable checks
- syntax validity 达到 `99.997%`

作者把它定位成：

- safe, agent-driven development 的必要 compliance layer

## 对本研究的意义

- **强支持 `B4` / `T3`**：在高约束 brownfield 里，instructions 只有变成 executable guardrails 才更可靠。  
- **支持 `H4`**：如果没有更新回路和执行回路，passive context 很容易漂成污染层。  
- **支持 `H6`**：很多看起来像“知识层生效”的收益，实际可能来自 enforcement / compliance design。  
- **也为 `S2/S3` 边界补了一刀**：更高层 stack 的价值，不应理解成“更多文本”，而应理解成“更多可执行治理能力”。  

## 不能过度解读的边界

- 这是开源仓上的研究，不是企业 brownfield 现场对照。
- 它支撑的是 executable governance 的必要性，不直接证明 wiki / graph 平台层的 ROI。
- 但它对 `round3` 很重要，因为它把“instructions 会 drift”从经验感受推进到了结构性问题。
