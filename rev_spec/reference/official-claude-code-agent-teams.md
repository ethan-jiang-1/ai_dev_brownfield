# Claude Code Agent Teams 文档

- 原始链接：https://code.claude.com/docs/en/agent-teams
- 来源类型：official
- 作者或机构：Anthropic / Claude Code Docs
- 发布时间：页面未单列发布日期
- 适用主轴：08-智能体编排与工具分工

## 核心摘录

> "Agent teams are most effective for tasks where parallel exploration adds real value."

> "Agent teams add coordination overhead and use significantly more tokens than a single session."

> "Use subagents when you need quick, focused workers that report back. Use agent teams when teammates need to share findings, challenge each other, and coordinate on their own."

## 这份材料说明了什么

- Claude Code 官方已经把“并行代理”细分成 subagents 和 agent teams 两种模式。
- 官方明确承认：并行探索有价值，但会增加协调成本和 token 消耗。
- 这对遗留系统特别重要，因为“多 agent 就更强”并不成立，任务是否可并行才是关键。

## 为什么可信

- Anthropic 官方文档，直接描述产品机制、使用场景和限制。

## 对 `rev_spec` 的帮助

- 可用于 `08` 中更细地讨论“什么任务适合多代理，什么任务适合单会话外科手术式精修”。
- 也能避免把“并行 agent”写成无条件正面答案。

## 需要继续核实的点

- 在真实工程团队里的采用情况和最佳实践细化。
- 对同仓同文件修改、长链依赖任务的失败模式。
