# GitHub Blog — Debugging UI with AI: GitHub Copilot agent mode meets MCP servers

- **原始 URL**：https://github.blog/ai-and-ml/github-copilot/debugging-ui-with-ai-github-copilot-agent-mode-meets-mcp-servers/
- **作者 / 机构**：Chris Reddington / GitHub Blog
- **发布日期**：2025-07-22
- **与本研究的关联**：这张卡主要补 `round3/24` 的 `T2`。它不是严格的 brownfield 实验，但它给了一个很工程化的 bug/debug workflow：旧项目 UI 问题不是靠静态读代码解决，而是靠 custom instructions + runtime browser tools + iterative requirement clarification 来收敛。

## 文章里的问题场景

作者回到一个搁置过的 Next.js 项目，重新碰到一组 UI 问题：

- 导航栏遮住多个游戏页面的主内容
- 游戏画布和 footer 之间还有额外布局问题

这里最有价值的不是 bug 本身，而是任务结构：

- 这是“回到旧项目继续修 bug”
- 不是从零开发
- 也不是单次改一行 CSS 就结束

## workflow 上最值钱的地方

文章里的调试栈很明确：

- 先确认 repo 级 custom instructions 是最新的
- 再把 Playwright MCP 接进 agent mode
- 让 agent 通过 browser tools 做页面加载、交互、截图、视口调整和布局检查
- 用多轮 prompt 把问题范围和要求说清
- 让 agent 提 fix，但人仍需 review 改动和测试结果

这里最关键的几个动作是：

1. **先更新 instructions，而不是裸跑 agent**  
   作者把 `.github/copilot-instructions.md` 等文件当成 repo context 基座。

2. **调试上下文来自运行时和浏览器，而不是只来自代码**  
   Playwright MCP 提供的是页面加载、交互和布局检查能力。

3. **要求必须反复澄清**  
   作者第一次 prompt 还不够精确，agent 漏掉了“真正加载游戏后再看”的上下文，后面补 prompt 才收敛。

4. **工作流强调小步迭代和频繁提交**  
   文末明确建议 review changes、test results、clarify requirements、commit frequently。

## 文章给出的关键观察

文章最后压出来的经验非常适合 `round3/T2`：

- agentic tools 确实能加速 troubleshooting
- 但前提是你给对上下文
- 真正难的常常不是修代码
- 而是把 requirements 和 expected behavior 说清楚

这和我们已经压出来的 `T2` 判断相当一致：

- bug fix 的价值，不只在 patch generation
- 更在 runtime diagnosis、requirements clarification 和 validation

## 对本研究的意义

- **支持 `T2`**：bug 修复里很贵的一层上下文，来自 runtime / browser / UI inspection，而不是静态仓库概览。  
- **支持 `H6`**：这里的收益明显混合了 instructions、工具能力、requirements clarification 和 review discipline，而不是单一知识层。  
- **约束 `N0` 的理解**：`N0` 可以是默认起点，但它不应被误读成“只搜索代码”；在 UI bug 这类任务里，runtime tools 也是导航栈的一部分。  
- **也支持 `T4` 的一小条旁证**：作者是回到旧项目继续处理先前没彻底解决的问题，这本身就是 continuity 任务。  

## 不能过度解读的边界

- 这是 GitHub 官方博客，不是第三方独立评估。
- 场景是 UI debugging，不一定能代表所有 bug fix。
- 它更适合支撑 `T2` 的 workflow 结构，而不是单独支撑更大的 brownfield 结论。
