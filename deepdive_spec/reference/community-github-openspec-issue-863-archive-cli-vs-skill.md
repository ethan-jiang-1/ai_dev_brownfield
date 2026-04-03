# GitHub Issue #863 — `/opsx:archive` 技能未调用 `openspec archive` CLI

- **原始 URL**：https://github.com/Fission-AI/OpenSpec/issues/863  
- **状态**：Open（截至 2026-03-20）  
- **作者**：@ngbruce  
- **与 OpenSpec 协同**：**落地关键**：团队若混用「人读文档跑 CLI」与「代理走 OPSX 技能」，会出现 **两条归档语义路径**——CLI 的 `openspec archive` vs 技能驱动的 **手工 mv/读写**。CI 与审查规则必须 **显式选边** 或 **强制代理 shell out 到 CLI**（待官方模板修复）。

## 摘要（Issue 原文级）

**官方 CLI**：`openspec archive <change-name> --yes` 被文档描述为 **标准**归档方式（校验、合并 delta、移动到 `archive/…`）。

**自动生成技能**：`openspec-archive-change` 等模板让 LLM：

1. `openspec list --json` / `openspec status --json`  
2. 手工检查 `tasks.md`  
3. 手工比对 delta 与主 spec  
4. `mkdir` + `mv` 到 `openspec/changes/archive/…`  

**且 Issue 指出：技能路径不调用 `openspec archive`。**

## 团队可执行对策（深挖归纳，非 Issue 原文）

1. **归档合并 PR**：要求执行者（人或 CI job）**显式运行** `openspec archive …`，代理仅准备前置工件。  
2. **PR 检查**：若 diff 出现「仅 mv 目录而无 CLI 合并痕迹」，触发人工复核（直至 #863 关闭）。  
3. **跟踪上游**：与 #656 等相关 Issue 一并订阅。

## 交叉引用

- [02-Harness与CI门控-与openspec同仓.md](../digested/02-Harness与CI门控-与openspec同仓.md)  
- [06-Git团队工作流与多变更并行.md](../digested/06-Git团队工作流与多变更并行.md)  
