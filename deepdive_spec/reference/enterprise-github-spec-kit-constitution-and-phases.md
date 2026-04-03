# GitHub — spec-kit README（宪章、阶段、棕地定位）

- **原始 URL**：https://github.com/github/spec-kit（README 以仓库 `main` 为准）  
- **机构**：GitHub  
- **与 OpenSpec 协同**：Spec Kit 是 **更重** 的 SDD 工具链（`specify` CLI、`/speckit.*`、**可执行 spec → 生成实现** 的叙事）。**借用策略**：只采 **`/speckit.constitution` 产出的原则文本**（或等价思想），**映射**进 OpenSpec 的 `config.yaml` context、团队 AGENTS.md 或 CI 规则——**不**在 OpenSpec 仓库并行跑全套 **specify → plan → tasks → implement** 除非团队明确要双流程。**光谱对照**见 Fowler 三文：[kol-fowler-sdd-3-tools.md](../../deepdive/reference/kol-fowler-sdd-3-tools.md)。

## SDD 定义（README 摘录）

> Spec-Driven Development **flips the script** … **specifications become executable**, directly generating working implementations rather than just guiding them.

（与 OpenSpec「规范驱动变更、delta 归档」**同族不同重**；合并使用时须写清 **哪条链是 SoT**。）

## `/speckit.constitution`（摘录）

> Use the **`/speckit.constitution`** command to create your project's governing principles and development guidelines that will guide all subsequent development.

示例提示（摘录）：

> `/speckit.constitution Create principles focused on code quality, testing standards, user experience consistency, and performance requirements`

README 说明该步创建或更新 **`.specify/memory/constitution.md`**（路径以仓库为准）。

## Development Phases 表（README 摘录）

| Phase | Focus | Key Activities |
| --- | --- | --- |
| **Iterative Enhancement** ("Brownfield") | Brownfield modernization | Add features iteratively; Modernize legacy systems; Adapt processes |

（Spec Kit **明确列出** Brownfield 为一类阶段焦点。）

## 棕地演示仓库（README 列表示例）

README **Community Walkthroughs** 一节列有多个 **brownfield demo**（如 ASP.NET CMS、Java Jakarta、Go/React 等，**三十万行级**代码库扩展），用于证明「无先验 spec/constitution 亦可接入」——具体 URL 以 README 当前版本为准。

## 交叉引用

- [04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md](../digested/04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md)  
