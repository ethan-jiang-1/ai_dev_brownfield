# Agile V — A Compliance-Ready Framework for AI-Augmented Engineering

- **原始 URL**：https://arxiv.org/abs/2602.20684
- **作者 / 机构**：Christopher Koch, Joshua Andreas Wellbrock
- **发布日期**：2026-02-24
- **与本研究的关联**：这张卡主要补 `round3/24` 的 `B4/T3`，以及 `25` 里对 governance / verification 的判断。它的重点不是 brownfield 大仓本身，而是一个非常明确的结论：在合规敏感的工程流程里，verification 和 audit artifact generation 不能是事后补丁，而必须嵌入任务循环。

## 论文如何定义问题

Abstract 里最关键的判断是：

- 当前 AI-assisted engineering workflows
- 缺少 built-in mechanism
- 去维持：
  - task-level verification
  - regulatory traceability
  - machine-speed delivery

作者认为这正是 gap。

这对 `round3` 很有价值，因为它把我们反复说的 `B4` 问题写得更制度化了：

- 当系统约束来自 compliance / audit / regulation
- passive docs 和最后补 review 都不够

## 核心做法

Agile V 把：

- Agile iteration
- V-Model verification

合成一个 continuous infinity loop，并引入：

- requirements agent
- design agent
- build agent
- test agent
- compliance agent
- mandatory human approval gates

这非常适合支撑 `round3` 里对治理层的理解：

- 不是“多写点 context”
- 而是把 verification 和 audit artifact generation 编入 workflow

## 结果

作者在一个 Hardware-in-the-Loop case study 上报告：

- `100%` requirement-level verification
- 自动生成 audit-ready artifacts
- 每个 cycle 只需 `6` 次人类 prompts
- 估算成本较基线下降约 `10-50x`

这里最有价值的不是具体倍数，
而是：

- audit-ready artifacts 被当作 development by-product
- 而不是事后补文档

## 对本研究的意义

- **强支持 `B4/T3`**：当约束来自 regulation / audit / compliance 时，真正关键的是 verification loop 和 traceability loop。  
- **支持 `H3/H4`**：只有当 context、verification、approval 和 artifact generation 连成闭环时，durable context 才不容易 drift。  
- **支持 `H6`**：收益未必来自知识层本身，而更多来自 workflow design、independent verification 和 human approval gates。  
- **也给 executable governance 线补强**：合规敏感系统里，更像是 protocolized delivery，而不是知识文档堆积。  

## 不能过度解读的边界

- 这是小规模 feasibility case study，不是大企业 brownfield 复盘。
- 场景偏 compliance-heavy system，不代表一般软件团队。
- 但它对 `round3` 很重要，因为它把 `governance + verification + audit artifact` 写成了工程主流程，而不是旁路要求。
