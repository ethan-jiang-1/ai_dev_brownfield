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

---

## 参考文献

Truefoundry Cursor vs Claude Code、Reddit Aider vs Claude Code、Aider/Morph  token 对比文等 —— 见 [09](./09-参考文献合并索引.md)。
