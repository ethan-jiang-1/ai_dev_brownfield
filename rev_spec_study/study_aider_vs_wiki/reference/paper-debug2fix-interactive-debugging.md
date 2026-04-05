# Debug2Fix — Supercharging Coding Agents with Interactive Debugging Capabilities

- **原始 URL**：https://arxiv.org/abs/2602.18571
- **作者 / 机构**：Spandan Garg, Yufan Huang
- **发布日期**：2026-02-20
- **与本研究的关联**：这张卡非常适合补 `24` 的 `T2`。它的重点不是 durable context 文件，而是强调 bug fixing 不能只靠静态分析和 trial-and-error test-fix，运行时调试信息本身就是高价值上下文。

## 论文抓住的问题

论文直接批评了当前 coding agents 的常见 bug fix 方式：

- 静态分析
- 或者反复 test-fix

作者认为这更像：

- trial and error debugging

但真实开发者在 debug 时会用到：

- breakpoints
- runtime state
- interactive debugging

而 agents 往往拿不到这部分 rich runtime information。

## 方法与结果

Debug2Fix：

- 把 interactive debugging 作为 agent 的核心组成
- 用 subagent architecture 集成 debugger

结果上：

- 在 `GitBug-Java` 和 `SWE-Bench-Live` 上
- 相比 baseline 某些模型提升超过 `20%`

更有意思的是：

- 更弱模型配上更好的调试工具设计
- 可以追平甚至超过更强模型

## 对本研究的意义

- **强支持 `T2`**：对 bug fixing，真正关键的经常不是更多背景文档，而是更贴近 root cause 的 runtime context。  
- **支持 `H6`**：工具设计和验证/调试能力，可能比“知识层更厚”更能解释收益。  
- **约束 `S1/S2` 的外延**：在 bug 修复这类任务里，debugging capability 本身就是 stack 的一部分。  

## 不能过度解读的边界

- 这不是 brownfield 专用论文。
- 它主要告诉我们：`T2` 这类任务，别把所有增益都错误归因到 docs / memory 上。
