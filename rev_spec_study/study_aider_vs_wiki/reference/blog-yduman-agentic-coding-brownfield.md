# yduman.dev — Six Months of Agentic Coding in the Trenches

- **原始 URL**：https://www.yduman.dev/posts/six-months-of-agentic-coding/
- **作者 / 机构**：Yasin Duman
- **发布日期**：2026-01
- **与本研究的关联**：这是很值钱的 brownfield field note。它同时触到 `T2`、`T4` 和 `B4`：既有实际 bug-fix 工作流，也有 legacy knowledge extraction，还明确把 plan / session file / external memory 写进了日常流程。

## 这篇文章最值钱的两段

### 1. bug fix 不是只靠灵感，而是把尝试过程写进文件

作者描述了一个复杂 frontend bug：

- 常规 fix workflow 推不动
- 于是和 Claude 一起建了一个文件，专门跟踪每次 fix attempt
- Claude 写一版 fix
- 人工测试并回报结果
- 每次失败后，Claude 更新这个文件并继续缩小问题空间

最终：

- 几轮之后找到并修好 bug
- 整个流程加上补测试，约一小时内完成

这对 `24/T2` 特别有用，因为它说明：

- 就算是 bug 修复，很多时候也不是“找到文件改一行”那么简单
- task artifact 本身就能成为问题收敛工具

### 2. legacy knowledge extraction 的时间可以从 `1.5` 周压到不到一天

作者对比了同一项目里的两次 legacy module 迁移：

- 第一次：手工读 spaghetti code，理解与文档化花了约 `1.5` 周
- 之后一次：让多个 agents 并行做 research，半天内拿到全面理解，再和产品负责人复核

这条很适合支撑 `T1/T5`：

- durable context 真正值钱的时候，不是更大的 overview
- 而是把 research outputs 变成 agent 可复用的 structured context

## RPI workflow

作者把工作流压成：

- Research
- Plan
- Implement

其中关键动作是：

- 把 plan 写进文件，当 external memory
- context 快满时，把当前 session capture 到文件
- 开新 session 后重新喂 plan + session file

这说明：

- 不是所有记忆都该留在会话里
- 文件化 handoff 已经变成真实工程动作

## 对本研究的意义

- **支持 `T2`**：复杂 bug 修复可以通过“fix-attempt file + manual verification”形成比纯对话更稳的任务上下文。  
- **强支持 `T4`**：plan file / session file / `/clear` 后重进，说明跨 session continuity 已经是日常需要。  
- **支持 `T1/T5`**：legacy knowledge extraction 通过结构化 research outputs 显著加速。  

## 不能过度解读的边界

- 这是单团队个人复盘，不是正式实验。
- 但它的价值很高，因为它把“文件化计划和任务上下文”落到了具体 bug fix 和 legacy migration 操作层。
