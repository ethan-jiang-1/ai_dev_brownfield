# 01 — 上下文与切片层（MCP / Repomix / 图谱）

> **目的**：让 `/opsx:explore`、proposal、tasks 在大型棕地库上 **少幻觉、少漏依赖**，且 **不把未验证的探索产出抬进 `specs/` SoT**。  
> **基线**：OpenSpec 流程细节以 [03-deepdive-OpenSpec混沌库实战](../../deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md) 为准；本篇只写 **协同层**。  
> **Hub 立场**：OpenSpec 保持 **轻、变更级**；**「让 AI 看懂旧系统」** 往往要靠 **工单系统、IDE 上下文技巧、打包 MCP、BMAD 读库** 等外环——下文所引均为 **非 OpenSpec 替代**，而是 **进入 `changes/` 之前的输入层**。

---

## § 1 问题陈述

棕地里「AI 没看见的代码」常等价于 **不存在**：隐式耦合、事件、DB 触发器、反射调用不在 import 图里。切片策略的目标不是 **最小 token**，而是 **在预算内最大化行为相关闭包**，并显式记录 **已知未知**（`project.md`、design 风险）。

---

## § 2 Repomix / 打包类 MCP：三层切片

03 篇已给出可操作的 **依赖引导、关键路径、分层打包** 策略，此处归纳为 **协同门禁**：

| 层 | 用途 | 风险若省略 |
|----|------|------------|
| **压缩全库概览** | 结构、模块边界、初筛耦合 | 直接深读单模块易漏跨切关注点 |
| **变更邻域完整源码** | proposal/design 的「真实行为」依据 | Spec 与实现脱节 |
| **共享依赖带** | models、proto、migration、config | 静默破坏契约 |

**Token 预算**：用 `repomix --token-count-tree`（见 [tool-repomix-mcp-legacy-slicing.md](../../deepdive/reference/tool-repomix-mcp-legacy-slicing.md)）在 **扣除 MCP 元数据开销** 后再分配；多 MCP 并存时的 **Context Rot** 见 03 篇 § 4.5。

---

## § 2.1 OpenSpec 官方 MCP：`openspec-mcp`（与 Repomix 组合）

**定位**：**Repomix** 负责「把源码按目录/压缩策略送进上下文」；**openspec-mcp** 负责「在 IDE/桌面代理里 **结构化操作 openspec 目录**」——两者叠加时，代理可以在 **同一会话** 内：列 change、读 `read_spec`、更新 `tasks` 勾选、跑 `validate_change`，再对照 Repomix 打出来的实现文件。

**一手配置与工具表**见 [tool-openspec-mcp-pypi.md](../reference/tool-openspec-mcp-pypi.md)。要点：

| 实践 | 做法 |
|------|------|
| **安装** | `uvx openspec-mcp`（零安装）或 `pip install openspec-mcp` |
| **工作目录** | 设 `OPENSPEC_WORKING_DIR` 指向 **仓库根**（含 `openspec/`） |
| **严格校验** | 默认 `OPENSPEC_STRICT=true`；棕地草稿期若频繁撞校验，团队需约定 **何时关 strict**（仅本地，CI 仍建议 strict） |
| **autoApprove** | README 示例对只读工具开 autoApprove；**写操作**（`create_proposal`、`update_task_status`、`archive_change`）建议人工或策略审批 |
| **调试** | `npx @modelcontextprotocol/inspector uvx openspec-mcp` |

**与棕地切片的工作流（可复制）**：

1. `list_changes` + `list_specs` → 确认当前 SoT 与进行中的 change。  
2. Repomix **压缩全库** 或 **变更邻域** 打包 → `/opsx:explore` 或等价探索。  
3. `read_spec` / `read_tasks` → 对齐 delta 与任务勾选。  
4. `validate_change` → PR 前自检；与 02 篇 CI 门禁衔接。

**多 schema 注意**：MCP/技能与 CLI 的 **parity 不全**——`propose` 路径可能 **带不上 `--schema`**，见 [community-github-openspec-issue-770-schema-in-skills.md](../reference/community-github-openspec-issue-770-schema-in-skills.md)；多 schema 团队 **runbook 写死**「何时必须用 CLI」。

---

## § 3 语义图谱 / 商业 Context 引擎（可选增强）

行业叙事强调：**棕地 SDD 应先建立理解再写窄规范**（[enterprise-augment-sdd-brownfield-change-level.md](../reference/enterprise-augment-sdd-brownfield-change-level.md)）。若团队使用语义依赖图、跨仓映射类产品，建议约定：

- **只读探索** 产出进入 `changes/<id>/` 或 `docs/legacy/`，**不自动** merge 为 `specs/` 下的 Requirement。  
- **写回 SoT** 仅在经过 **与人对齐的 Scenario 级** 审查之后（与 intent-driven 对 AI 全库 spec 的不信任一致，见 03 § 1.1 引用链：[blog-intentdriven-openspec-brownfield-incremental.md](../../deepdive/reference/blog-intentdriven-openspec-brownfield-incremental.md)）。

---

## § 4 工单系统 + OpenSpec：Linear MCP 工作流（KOL 背书）

intent-driven.dev 长文论证：SDD 采纳的常见阻力是 **「起点在不在 Git」** 与 **「产品要不要会 Git」**。其方案是 **backlog 仍在 Linear（或 Jira/ADO）**，技术工件在仓内 OpenSpec，通过 **MCP** 同步状态（文中以 Propose/Apply/Archive 阶段对应 Backlog→In Progress→Done 为例——**命令名请按当前 OPSX 校准**）。

**可操作的结论**（见 [kol-intent-driven-linear-mcp-openspec-workflow.md](../reference/kol-intent-driven-linear-mcp-openspec-workflow.md)）：

- **What**：业务用例与验收 —— 留在 **PM 工具**。  
- **How**：设计、tasks、delta —— 留在 **`openspec/changes/<id>/`**。  
- **好处**：降低「全员进 monorepo 看 spec」的摩擦；**多仓 How** 可后置讨论。

**与 01 的关系**：Linear MCP **不解决**「代码打包进上下文」，它解决 **需求侧与状态侧** 的衔接；代码侧仍要 **Repomix / openspec-mcp / BMAD document-project** 等。

---

## § 5 IDE 内收窄上下文：GitHub 官方 Copilot 实践（大厂背书）

在 **未上** 或 **并行使用** Copilot 的团队，GitHub 官方博文建议使用 **Chat variables**（`#file`、`#selection`、`#git`、`#editor`、`#terminalLastCommand` 等）与 **`/explain`、`/tests`** 等 slash，把模型注意力 **钉在文件与终端事实上**，减轻「瞎猜遗留行为」。

摘录与要点：[enterprise-github-blog-copilot-legacy-context-practices.md](../reference/enterprise-github-blog-copilot-legacy-context-practices.md)。  

**与 OpenSpec 的组合顺序建议**：先 **OpenSpec** 锁定本变更要动的 capability → 再用 `#file`/`#selection` **只带邻域源码** 做深读或生成测试 —— **避免**无 change 边界的全库闲聊。

---

## § 6 冷启动与「逆向 spec」落位（决策树）

在 03 篇三条路径（增量、`opsx-discovery` 系、spec-gen）之外，本阶段证据库补充：

| 手段 | 证据文件 | 与 OpenSpec 关系 |
|------|----------|------------------|
| spec-gen | [tool-spec-gen-openspec-legacy-rebuild.md](../reference/tool-spec-gen-openspec-legacy-rebuild.md) | 生成 OpenSpec 格式 + drift/MCP；**派生物**默认非 SoT |
| SpecFact | [tool-specfact-code2spec-brownfield.md](../reference/tool-specfact-code2spec-brownfield.md) | code2spec 谱系；**对接目录需核对** |
| unwind skills | [tool-unwind-legacy-skills-cliftonc.md](../reference/tool-unwind-legacy-skills-cliftonc.md) | explore **前**素材；目录勿与 `openspec/` 抢名分 |

**Issue #666**（验证器与 Markdown 结构硬编码）仍是 **自定义 discovery schema** 进主 specs 的主障碍；细节见 [community-openspec-brownfield-cold-start-issues.md](../../deepdive/reference/community-openspec-brownfield-cold-start-issues.md)。

**推荐决策规则（执行用）**：

1. **默认**：仅 **变更邻域** 增量进 `specs/`（Feathers「覆盖变更区域」与 intent-driven 论证，见 03 § 1）。  
2. **自动生成物**：一律先落在 `changes/<x>/` 或团队约定的 **`docs/legacy/`**，经 **validate + 人审** 后再考虑 promote。  
3. **禁止**：把「看起来像真规范」的全库逆向 spec **直接**当作 CI 与 PR 的唯一真相。

---

## § 7 与 Superpowers / 多计划文本并存

若同时使用 Superpowers 类 **plan/design** 产出，须 **显式 SoT**：OpenSpec 的 `openspec/changes/<id>/` 为 **对审与归档链** 权威；其他 plan 仅当 **附件或 pre-read**，避免两套「主计划」。治理讨论见 [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md) 与 [community-juejin-triple-speckit-openspec-superpowers.md](../reference/community-juejin-triple-speckit-openspec-superpowers.md)。

---

## § 8 MVP → 增强 → 重型

- **MVP**：Repomix（或等价）按变更目录打包 + `project.md` 记录隐式依赖；严格增量 spec。  
- **增强**：Token 树审计；discovery 进 context 而非进 specs；spec-gen/unwind 作 **草稿管道**。  
- **重型**：全库语义图 + 多仓映射 + 自动化 drift；需专门运维与 **误信防护** 流程。

---

## § 9 参考索引

- [kol-intent-driven-linear-mcp-openspec-workflow.md](../reference/kol-intent-driven-linear-mcp-openspec-workflow.md)  
- [enterprise-github-blog-copilot-legacy-context-practices.md](../reference/enterprise-github-blog-copilot-legacy-context-practices.md)  
- [tool-openspec-mcp-pypi.md](../reference/tool-openspec-mcp-pypi.md)  
- [community-github-openspec-issue-770-schema-in-skills.md](../reference/community-github-openspec-issue-770-schema-in-skills.md)  
- [03-deepdive-OpenSpec混沌库实战](../../deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md)（§ 1 冷启动、§ 4 Repomix）  
- [enterprise-augment-sdd-brownfield-change-level.md](../reference/enterprise-augment-sdd-brownfield-change-level.md)  
- [tool-spec-gen-openspec-legacy-rebuild.md](../reference/tool-spec-gen-openspec-legacy-rebuild.md)  
- [tool-unwind-legacy-skills-cliftonc.md](../reference/tool-unwind-legacy-skills-cliftonc.md)  
- [community-openspec-brownfield-cold-start-issues.md](../../deepdive/reference/community-openspec-brownfield-cold-start-issues.md)  
