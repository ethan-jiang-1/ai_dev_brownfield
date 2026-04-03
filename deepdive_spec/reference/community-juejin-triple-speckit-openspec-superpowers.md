# 掘金 — AI 编程三剑客：Spec-Kit、OpenSpec、Superpowers 深度对比与实战指南

- **原始 URL**：https://juejin.cn/post/7605494530017165352  
- **作者**：小碗细面  
- **发布日期**：2026-02-12  
- **与 OpenSpec 协同**：长文含 **三工具对比、棕地/绿地决策树、`~/.claude/rules/` 下 OpenSpec+Superpowers 整合示例**；执行深挖时可作**社区级 playbook**（需与官方 Issue 结论交叉验证，非 Fission/obra 官方文档）。

## 三工具类比（原文表格摘要）

| 工具 | 核心问题 | 类比 |
|------|----------|------|
| Spec-Kit | 「按什么规矩干」 | 建筑规范手册 |
| OpenSpec | 「改了什么」 | 施工变更单 |
| Superpowers | 「怎么干」 | 施工队工作手册 |

## 工作流重叠警告（原文）

> ⚠️ 重要提示：**Spec-Kit 和 OpenSpec 的工作流功能高度重叠**，都是从「意图捕获」到「任务分解」再到「实现」的完整链路。**选择其一即可，不建议同时使用**。

文末决策树再次强调：

> ❌ 不推荐的选择 ├─ **Spec-Kit + OpenSpec**（功能重叠，两套规范会混乱）

## 棕地推荐（原文决策树摘要）

> 🔧 **存量项目（Brownfield）** └─ ✅ **OpenSpec + Superpowers** · 无需重建规范体系 · 灵活迭代适应现有架构 · 适合：功能迭代、重构、bug 修复

## 正交性归纳（原文）

- **Spec-Kit / OpenSpec**：解决「**实现什么**（WHAT）」——防 Vibe Coding、可追溯决策；**二者竞争、二选一**。  
- **Superpowers**：解决「**怎么高质量实现**（HOW）」——TDD、审查、子代理；**与 Spec-Kit/OpenSpec 正交、可互补**。

## 方案 B：`~/.claude/rules/openspec-integration.md`（原文结构摘录）

文中给出的 **OpenSpec + Superpowers** 规则模板要点：

**Before Any Implementation Work**

1. Check if active `spec.md` exists  
2. If not, create one with `/opsx:new`  
3. Review `archived/` for similar past implementations  

**During Implementation**

1. Follow Superpowers TDD workflow: brainstorm → write-tests → implement → run-tests → code-review  
2. Update `spec.md` with implementation decisions using `/opsx:continue`  
3. Keep spec in sync with actual implementation  

**After Implementation**

1. Run Superpowers code review  
2. Archive completed spec with `/opsx:archive`  

**⚠️ Do NOT**

- Implement without a spec.md  
- Let spec.md drift from actual implementation  
- Skip the archive step after completion  

> **治理备注**：OpenSpec 现行目录多为 `openspec/specs/` + `openspec/changes/<change>/` 下的多文件工件；此文部分用词为泛化的 `spec.md` / `archived/`。团队采纳时应**映射到真实 OPSX 路径**（proposal、design、delta、archive），避免规则与仓库结构脱节。

## 文中同时提供的方案 A

- **Spec-Kit + Superpowers**：规则文件示例 `spec-kit-integration.md`（路径指向 `.specify/<feature>/` 等），与本文 OpenSpec 主线并列存档供对照。

## 其他链接（文内）

- OpenSpec OPSX 文档（GitHub）：`github.com/Fission-AI/OpenSpec/blob/main/docs/opsx.md`  
- Superpowers 入门（外链经掘金跳转）：rexai.top 等  
