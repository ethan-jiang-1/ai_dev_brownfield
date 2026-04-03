# Augment Code — Spec-Driven Development for Brownfield Codebases

- **原始 URL**：https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases  
- **机构**：Augment Code（商业产品叙事；**非 OpenSpec 官方**）  
- **与 OpenSpec 协同**：文中 **「变更级规范、非全系统规范」** 与 OpenSpec 棕地增量哲学一致，可作为**行业背书**；具体工具链（Intent、Context Engine）与 OpenSpec 目录无直接绑定，引用时须区分 **思想对齐** vs **产品绑定**。

## 核心论断（原文摘录）

> [Spec-driven development] in brownfield enterprise codebases is most effective when teams write **change-level specifications rather than full-system specs**, because undocumented dependencies and scale make comprehensive upfront specifications impractical.

### TL;DR 段

> The practical approach is to write specs only for the change being made, **incrementally grow coverage**, and verify against existing tests and **production-observed behavior**.

## 棕地 SDD 五条失败模式（文中表格摘要）

文中将绿地假设在棕地失效归纳为五类（与 OpenSpec 深挖中「隐式耦合、机构记忆丧失」同构）：

- 大规模「全库规范」不现实（10 万级文件、审查与检索极限）。  
- 部落知识流失，无人能为全库写真规范。  
- 未文档化依赖 → 规范盲区。  
- 隐式行为契约难以形式化。  
- 代码健康度差时 AI 缺陷风险上升（文中引用 Fowler / Tornhill / Beck 相关讨论）。

## 工作流原则（摘录）

> Brownfield SDD … **specification follows understanding, not the reverse**.

> Instead of writing a comprehensive spec and generating code from it, brownfield SDD requires **building an architectural understanding of existing code first**, then writing **narrow specifications scoped to the intended change**.

文中提出 **RPI Loop** 等「先扫描、产出紧凑 markdown 摘要、**不急于写代码**」的阶段性拆分，与 OpenSpec 的 explore → propose 纪律可对照（**不等同**于 `opsx` 具体命令）。

## 交叉引用

- OpenSpec 基线实践：`deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md`  
- Fowler SDD 三工具评述（对照组）：`deepdive/reference/kol-fowler-sdd-3-tools.md`  
