# OpenSpec × Superpowers：官方与社区的集成现状

- **与 OpenSpec 协同**：记录**真实 Issue 状态**，避免「已官方打通」的误传；供治理设计（文档 SoT、目录冲突、重叠阶段）引用。

## Fission-AI/OpenSpec #780 — Feature Request: Superpowers skill pack

- **URL**：https://github.com/Fission-AI/OpenSpec/issues/780  
- **状态**：open（截至抓取时）  
- **要点**：作者同时使用 OpenSpec 与 obra/superpowers，认为二者互补——Superpowers 提供 TDD/调试/规划等**生产力技能**，OpenSpec 提供 **proposal→spec→design→tasks→…→archive** 的结构化治理与**团队可提交的持久规范**。请求将 `/opsx:*` 等工作流打包为 **Superpowers 可发现的 skill pack**，降低安装与发现成本。

**讨论中的关键张力（摘录意译）**：

- **mzonghao**：Superpowers v5 强化了 spec/plan 输出到项目 `docs/`，与 OpenSpec **重叠增加**；二者哲学 **人驱 vs 代理驱** 不同，并存可能是「简单问题复杂化」。  
- **dujiecn**：核心需求是**真团队协作**——规范需持久、标准化，作为产品/技术沟通物；开发可按 spec 实现；希望 **文档协作用 OpenSpec、强开发执行用 Superpowers**。  
- **iceking2001**：社区有用 `claude.md` / 提示词整合二者的文章（Issue 内链接）。  
- **JiangWay**：建议通过 **OpenSpec custom schema** 组合二者，并指向示例分支（`schemas/sdd-plus-superpowers`）。

## obra/superpowers #831 — How to use openspec and superpowers together?

- **URL**：https://github.com/obra/superpowers/issues/831  
- **状态**：closed（completed，2026-03-19）  
- **维护者 obra 回应（原文摘录）**：

> So sorry, **we don't really know much about openspec**. You might chat about this with folks on the discord.

**治理含义**：**Superpowers 侧未承诺官方 OpenSpec 集成**；联合方案当前依赖 **社区规则、自定义 schema、或团队自管文档边界**。
