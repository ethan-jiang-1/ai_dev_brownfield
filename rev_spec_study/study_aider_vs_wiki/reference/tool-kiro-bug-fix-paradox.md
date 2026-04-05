# Kiro — The Bug Fix Paradox

- **原始 URL**：https://kiro.dev/blog/bug-fix-paradox/
- **作者 / 机构**：Jatin Arora / Kiro
- **发布日期**：2026-02-19
- **与本研究的关联**：这是补 `24/T2` 最值钱的一张 workflow 卡之一。它非常具体地回答了：为什么 bug fix 经常被 agent 修成大改动，以及怎样把“修 bug 但别破坏别处”这件事外化成可验证边界。

## 文章抓住的核心问题

文章开场就点名了一个团队高频痛点：

- 你让 agent 修一个 bug
- 它顺手改了三堆 helper
- 加了大量 defensive logic
- 甚至改坏本来没问题的部分

作者的总结很硬：

- 你想要的是 scalpel
- agent 给的是 sledgehammer

这对 `24/T2` 很关键，因为它说明：

- 局部 bug 修复真正的难点，不只是定位
- 更是 fix boundary

## property-aware code evolution

Kiro 的做法是把 bug fix 先拆成显式边界：

- `C`：bug condition
- `P`：postcondition

然后定义两类属性：

- fix property：当 `C` 成立时，patched code 满足 `P`
- preservation property：当 `not C` 时，patched code 行为与原始代码保持一致

这套东西对我们非常有用，因为它把 `T2` 里最难说清的地方显式化了：

- 什么该改
- 什么不该动

## workflow 最值钱的部分

文章强调：

- agent 不该立刻跳到 patch
- 应先生成 Bugfix document
- 再 formalize `C` 和 root-cause hypothesis
- 再先写 bug-condition tests 和 preservation tests
- 然后才 apply fix

更重要的是：

- preservation tests 在 fix 前就要写好并先通过
- fix 后重跑同一套 tests

这对我们很重要，因为它表明：

- 对 bug 修复任务，最有价值的 durable context 不是 overview
- 而是明确 fix boundary 的 artifact

## RocketMQ 例子

文章还给了一个更接近真实仓库的例子：

- Apache RocketMQ HeartbeatSyncer 的 memory leak
- insertion key 和 removal key 不一致
- every unregister event leaks memory

作者强调：

- fix 只有一行
- 但 preservation 更难，因为外侧有多个 code paths 不能被破坏

这再次说明：

- bug fix 真正贵的不是补丁长度
- 而是 preservation boundary

## 对本研究的意义

- **强支持 `T2`**：局部 bug 修复的价值，不在“修得快”，而在“修得准且别误伤”。  
- **支持 `H6`**：这里收益的真正来源，是 property boundary、test discipline 和 hypothesis validation，不是厚文档。  
- **也约束 `N0`**：`N0` 可以是默认起点，但复杂 bug 很快就需要更明确的 task artifact，而不是只靠搜索。  

## 不能过度解读的边界

- 这是产品工作流文章，不是独立学术评测。
- 它更适合支撑 `T2` 的任务设计原则，而不是单独支撑整体 brownfield 结论。
