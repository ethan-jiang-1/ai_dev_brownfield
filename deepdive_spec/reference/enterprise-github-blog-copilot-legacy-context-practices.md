# GitHub Blog — Copilot 与遗留代码现代化（上下文实践）

- **原始 URL**：https://github.blog/ai-and-ml/github-copilot/modernizing-legacy-code-with-github-copilot-tips-and-examples/  
- **作者**：Ari LiVigni（GitHub）  
- **日期**：2025-01-22  
- **与 OpenSpec 协同**：**非 OpenSpec 专属**，但提供 **大厂背书** 的「在 IDE 内为 AI 收敛上下文」做法，与 01 篇 **Repomix/切片** 并列——适用于 **任何** 规范驱动流程前的 **explore/read** 阶段。

## 遗留系统常见痛点（摘录）

- 集成与现代栈错位、数据迁移难、成本与阻力、性能/扩展、**安全债**、**测试是最终 boss**、技术债累积。

## Copilot Chat 实践（摘录）

**Slash commands**（示例）：

- `/explain` — 解释当前编辑器中代码如何工作  
- `/tests` — 为选中代码生成单元测试  
- `/fixTestFailure`、`/fix` — 修测试 / 通用问题  

**Chat variables**（强调应使用）：

- `#file` — 包含特定文件（作者称 *my personal favorite*）  
- `#git`、`#editor`、`#selection`、`#terminalLastCommand`、`#terminalSelection`  

> Chat variables help you include **specific context** in your prompts … **incredibly useful** for focusing Copilot on a specific outcome.

## 与 OpenSpec 组合的落地读法

- **OpenSpec** 规定「变更从 `changes/` 出发、spec 为真相」；**Copilot 变量 + slash** 负责 **在实现/探索时收窄文件与终端上下文**，降低 **漏读邻域** 概率。  
- **不等价**于 Repomix 全包；三者可 **叠加**：工单（可选）→ OpenSpec 工件 → **#file/#selection** 精读 → Repomix 大范围打包。

## 交叉引用

- [01-上下文与切片层-MCP-Repomix-图谱.md](../digested/01-上下文与切片层-MCP-Repomix-图谱.md)  
