# GitHub Issue #770 — propose 技能缺少 schema 选择（CLI 已有）

- **原始 URL**：https://github.com/Fission-AI/OpenSpec/issues/770  
- **状态**：Open（截至 2026-02-27）  
- **作者**：@pacaplan  
- **与 OpenSpec 协同**：多 schema 棕地团队（feature / hotfix / experiment）若 **只靠** `/opsx:propose` 技能，会 **始终用默认 schema**；**变通**是显式使用 CLI：`openspec new change <name> --schema <schema>`，或依赖 `opsx:new` 在用户 **主动提出** schema 时的行为。

## 摘要

- CLI：`openspec new change … --schema …` **已支持**。  
- `openspec schemas --json` **已存在**，可供代理列举 schema。  
- **缺口**：`propose` / `openspec-propose` 模板中 `openspec new change` **硬编码无 `--schema`**。  
- `new-change` 技能已有「Determine the workflow schema」步骤，但 **非主动询问** 多 schema。

## 落地做法（归纳）

- 多 schema 项目：**文档化**「哪些变更类型用哪条 CLI / 哪条技能」。  
- 在 `AGENTS.md` 或团队 runbook 写：**非默认 schema 时禁止只用 propose 技能**。  
- 关注 #666、#706 等与 custom schema 摩擦相关的 Issue。

## 交叉引用

- [01-上下文与切片层-MCP-Repomix-图谱.md](../digested/01-上下文与切片层-MCP-Repomix-图谱.md)  
- [04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md](../digested/04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md)  
