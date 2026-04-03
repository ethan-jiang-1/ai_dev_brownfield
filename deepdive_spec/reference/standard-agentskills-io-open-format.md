# agentskills.io — Agent Skills 开放格式（概览）

- **原始 URL**：https://agentskills.io/  
- **标准**：开放格式；**最初由 Anthropic 开发**并发布为开放标准，生态持续扩展（站点自述）。  
- **与 OpenSpec 协同**：定义 **SKILL.md** 等「可移植、可版本化」的技能包；与 OpenSpec v1 **统一 `.claude/skills/`** 方向 **同向**。分工建议：**OpenSpec OPSX 技能** = 变更生命周期；**通用 Agent Skills** = 语言/领域程序性知识——团队须在 runbook 写清 **调用优先级**（参见 Anthropic 文档 [tool-anthropic-claude-code-skills-overview.md](./tool-anthropic-claude-code-skills-overview.md)）。

## 为什么需要 Skills？（摘录）

> Agents are increasingly capable, but often don't have the context they need to do real work reliably. Skills solve this by giving agents access to **procedural knowledge** and company-, team-, and user-specific context they can **load on demand**.

## Skills 能做什么？（摘录）

- Domain expertise  
- New capabilities  
- **Repeatable workflows** — *consistent and auditable*  
- **Interoperability** — reuse across skills-compatible agent products

## 生态（摘录）

> Agent Skills are supported by **leading AI development tools**.

讨论与规范：`https://github.com/agentskills/agentskills`

## 交叉引用

- [05-Agent契约与Skills-AGENTS-规则-OWASP.md](../digested/05-Agent契约与Skills-AGENTS-规则-OWASP.md)  
