# Cursor《Best practices for coding with agents》

- 原始链接：https://cursor.com/blog/agent-best-practices
- 来源类型：official
- 作者或机构：Cursor
- 发布时间：页面未在顶部显示单一作者日期；为官方博客文章
- 适用主轴：08-智能体编排与工具分工

## 核心摘录

> "The most impactful change you can make is planning before coding."

> "Long conversations can cause the agent to lose focus."

> "Agents perform best when they have a clear target to iterate against."

> "Running the same prompt across multiple models simultaneously ... significantly improves the final output, especially for harder tasks."

## 这份材料说明了什么

- Cursor 官方非常强调规划、上下文管理、清晰可验证目标和并行 agent 策略。
- 这说明现代 IDE agent 的核心难点并不只是模型能力，而是 harness、context、workflow 和 verification。
- 对棕地系统来说，这些建议尤其关键，因为遗留仓的上下文噪声比绿地更大。

## 为什么可信

- 官方博客，直接反映产品团队对 agent 使用模式的推荐与观察。

## 对 `rev_spec` 的帮助

- 可增强 `08`：把“何时用高自主 agent，何时切回精修”写得更方法化。
- 也能支撑一个重要判断：agent 成败很大程度取决于计划、验证和上下文卫生。

## 需要继续核实的点

- 这些实践在超大仓、超长任务上的边界。
- 与 Claude Code、Aider 等工具在实际成本与回报上的差异。
