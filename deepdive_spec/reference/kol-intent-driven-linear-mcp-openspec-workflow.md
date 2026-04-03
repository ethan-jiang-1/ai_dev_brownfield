# intent-driven.dev — Linear MCP + OpenSpec 工作流

- **原始 URL**：https://intent-driven.dev/blog/2026/01/11/linear-mcp-openspec-sdd-workflow/  
- **作者 / 站点**：intent-driven.dev（OpenSpec 生态一线长文作者）  
- **日期**：2026-01-11  
- **与 OpenSpec 协同**：给出 **「 backlog 在 Jira/ADO/Linear，规范在仓」** 的 onboarding 路径：**What**（业务用例、验收）留在 **Linear**；**How**（技术设计、tasks）在 **Git/OpenSpec**。与 **轻 OpenSpec + 外环 PM** 的 hub-and-spoke 一致；注意文中「Propose / Apply / Archive」措辞属 **pre-OPSX 叙事**，实操命令需按当前 OpenSpec 版本校准。

## SDD 采纳三类摩擦（原文结构）

1. **起点**：能否从现有 backlog 里拣 story？  
2. **角色**：产品是否必须会 Git 才能看 spec？  
3. **单仓拥挤**：业务用例与技术工件是否都堆进 monorepo？

## 核心论断（摘录）

> Wherever your backlog lives. If that is where your requirements start, that is where your SDD workflow can begin.

> As the agent moves through the Propose, Apply, and Archive stages, the corresponding Linear issue automatically shifts from Backlog to In Progress and finally to Done.

## 关注点分离（摘录）

- **The What**：业务用例与验收标准（Linear / 其他 backlog）。  
- **The How**：技术设计与任务列表（Git 仓库）。

> Maintaining this separation is a necessary first step … whether the "How" is handled in a monorepo or several repos … can be tackled later.

## 工程指针

- 工作流示意图：`https://intent-driven.dev/assets/blog/linear-mcp-openspec-sdd-workflow/workflow.jpg`  
- 文内提及 fork：`https://github.com/intent-driven-dev/OpenSpec/tree/intent-driven-dev`（**以贵司是否采用为准**，非 Fission 官方唯一源）

## 交叉引用

- [01-上下文与切片层-MCP-Repomix-图谱.md](../digested/01-上下文与切片层-MCP-Repomix-图谱.md)（PM 工具链与 explore 前衔接）  
- [04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md](../digested/04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md)（「上游」不一定是 Spec Kit，也可以是工单系统）  
