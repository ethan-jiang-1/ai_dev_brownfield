# 编码智能体编排：Claude Code、Aider、Cursor

> **自包含摘要**：高自主终端 Agent vs **外科手术式**局部修改；棕地上 **何时用谁**；MCP 串联 spec-gen / 测试工具。  
> **来源**：`raw/代码逆向工程与文档恢复研究.md` §6。

---

## 1. Claude Code

- **终端自主**：大仓分析、多步计划、跨文件改、跑 shell、据日志迭代（长文 §6，注 68）。  
- **风险**：在 **无 OpenSpec/规范** 的纯遗留仓，高自主性可能 **破坏面过大**（长文引社区讨论，注 19）。  
- **适合**：规范已立后的 **大规模迁移** 或 **流水线编排**。

## 2. Aider

- **Repo Map** → 精准局部上下文；可 **切换模型**；**强制 diff 可视化** + Git 回滚（长文 §6，注 7、19）。  
- **适合**：核心业务模块、**脆弱路径** 的结对修改。

## 3. Cursor / Continue

- IDE 内联、视觉 diff；中等规模改造上手快（长文 §6）。

## 4. 编排示例（长文 §6 末）

- **MCP** 接 spec-gen、qodo-cover；**Claude Code** 探索 + **OpenSpec Propose**；关键 **Apply** 由高级工程师 + **Aider** 精修。

## 5. Deep research 补充：官方文档已经把“编排问题”说得更细

- **Cursor 官方最佳实践** 把 agent harness 拆成 instructions、tools、model 三部分，并反复强调：真正提升成功率的不是更长 prompt，而是 **先规划、控制上下文、给出可验证目标**。这和棕地系统的需求高度一致，因为遗留仓最怕上下文噪声与错误扩散。[`../reference/official-cursor-agent-best-practices.md`](../reference/official-cursor-agent-best-practices.md)
- Cursor 官方还明确提醒：长对话会让 agent 失焦；困难任务可以并行多个模型/agent，但前提是目标清楚、结果可比较。[`../reference/official-cursor-agent-best-practices.md`](../reference/official-cursor-agent-best-practices.md)
- **Claude Code** 官方则把并行分成 **subagents** 与 **agent teams** 两类，并明确指出：parallel exploration 有价值，但会增加协调开销和 token 成本；顺序任务、同文件修改或依赖重的任务，单会话往往更合适。[`../reference/official-claude-code-agent-teams.md`](../reference/official-claude-code-agent-teams.md)
- 结合 **Aider Repo Map** 的官方说明，可以把三者的分工再说细一点：
  - **Claude Code / Cursor 高自主模式**：更适合广搜、规划、跨模块探索、长链任务
  - **Aider**：更适合围绕 Repo Map 做局部精修、脆弱路径修改、diff 驱动结对
  - **OpenSpec / spec-gen / qodo-cover**：更适合作为外部治理与验证构件，被 agent 串进流程
- 因而 `08` 的关键不是“哪个 agent 更强”，而是：
  - 哪类任务适合并行探索
  - 哪类任务必须缩回到局部上下文
  - 哪些步骤需要用 spec / tests / lint / diff 形成外部约束
- 这也让长文中的“Claude 探索 + Aider 精修”判断更稳了：它不是经验口号，而是和官方机制说明相互吻合的编排逻辑。

---

## 参考文献

Cursor 官方 best practices、Claude Code agent teams 文档、Aider Repo Map 文档，以及若干对比文 —— 见 [09](./09-参考文献合并索引.md)；本轮新增本地证据见 `../reference/official-cursor-agent-best-practices.md`、`../reference/official-claude-code-agent-teams.md`、`../reference/official-aider-repo-map.md`。
