# 05 — Agent 契约与 Skills（AGENTS.md / 规则 / OWASP）

> **目的**：把「人知道的承重约定」变成 **机器可读、可组合** 的契约层，降低代理误读栈与目录；同时 **约束平台 Skills 泛滥**，避免与 OpenSpec **抢规划 SoT**。  
> **一手 Skills 机制**：[tool-anthropic-claude-code-skills-overview.md](../reference/tool-anthropic-claude-code-skills-overview.md)（Claude Code；**enterprise > personal > project** 优先级、monorepo 嵌套发现、`/batch` 与 worktree）。  
> **Hub + 轻 OpenSpec**：OpenSpec v1 把 **OPSX 技能** 收敛进各工具 skills 目录；**通用技能**（语言栈、安全扫描剧本）可来自 **Agent Skills 开放标准**、厂商 bundled skills、团队自建——**规划与 delta SoT 仍只属于 `openspec/`**。

---

## § 1 Agent Skills 开放标准（生态背书）

**agentskills.io** 将 Skill 定义为 **可移植、可版本化** 的指令/脚本/资源包；标准 **源于 Anthropic** 并作为 **开放格式** 推广（站点自述）。与 Claude Code **同一套 SKILL.md 思路**，且强调 **可重复工作流** 与 **跨产品互操作**。

摘录与引用：[standard-agentskills-io-open-format.md](../reference/standard-agentskills-io-open-format.md)。

**落地**：在 `AGENTS.md` 或内部规范中写一张表——**哪些 skills 允许进 repo**（建议 **仅 project 插件或 `.claude/skills/` 已审查子集**），并标明 **与 `changes/<id>/tasks.md` 的绑定方式**（防止孤儿 skill）。

---

## § 2 OpenSpec v1.0：OPSX 与「官方生成的 Skills」

**事实源**：[tool-openspec-github-release-v1-opsx.md](../reference/tool-openspec-github-release-v1-opsx.md)。

**对落地工程的直接含义**：

1. **命令面**：以 `/opsx:*` 为主（explore / new / continue / ff / apply / **verify** / sync / archive / bulk-archive / onboard）。旧 `/openspec:proposal` 等 **已删除**——文档与内部培训材料需对齐 v1。  
2. **技能安装位置**：OpenSpec 趋向 **各工具目录下统一 skills**（如 `.claude/skills/`），与 Anthropic 的 **项目级** `.claude/skills/` **叠加**；团队要写清 **优先级**：通常 **OpenSpec 生成的 OPSX 技能** 管变更生命周期，**通用编码技能** 管语言栈细节。  
3. **Breaking**：v1.0 **不再自动生成** `AGENTS.md`、`project.md`、`.cursorrules` 等——若你仍要 AGENTS.md，需 **团队自建** 并与 Osmani 分层建议对齐（见下节）。  
4. **多 schema**：`opsx:propose` 技能可能与 CLI **不等价**（缺 `--schema`），见 [community-github-openspec-issue-770-schema-in-skills.md](../reference/community-github-openspec-issue-770-schema-in-skills.md)——**runbook 写死**非默认 schema 时走 `openspec new change … --schema …`。

---

## § 3 AGENTS.md / 项目规则：与 OpenSpec 分工

Addy Osmani 一线结论（分层、气味、自动生成反效果）见 [kol-osmani-spec-before-code-agents-md.md](../../deepdive/reference/kol-osmani-spec-before-code-agents-md.md)。

**建议分工**：

- **`openspec/`**：**做什么、验收是什么**（proposal → delta → tasks → archive）。  
- **AGENTS.md / `.cursor/rules` 等**：**栈与仓库习惯**——何处可改、命名、测试命令、禁止路径。  
- **不要**把大块 **变更意图** 只写在 AGENTS.md 而绕过 `changes/`——会 **失去归档链与 delta 审查面**。

**v1.0 后补充**：既然 OpenSpec **不再自动生成** AGENTS.md，推荐 **显式维护** 一份短的 `AGENTS.md`（或等价规则），内容只覆盖：**栈、测试命令、禁止目录、与 `openspec/changes/<id>` 的交叉引用约定**。

---

## § 4 OWASP Secure Agent Playbook

**仓库**：https://github.com/OWASP/secure-agent-playbook（OWASP Foundation，**持续更新**）。定位摘录：*not a framework or library—a collection of documented security procedures that any AI agent can execute*。

映射原则：(playbook 中偏 **组织与供应链** 的条目) → **宪章/CI**；(偏 **单次任务工具使用** 的) → **Skills 或 PR 模板**。详摘见 [community-owasp-secure-agent-playbook.md](../../deepdive/reference/community-owasp-secure-agent-playbook.md)。

**与 04 联动**：可将具体技能（CWE 映射、依赖扫描等）**转写**为 Spec Kit constitution 式条目或 `AGENTS.md` 安全段，再 **由 OpenSpec tasks** 引用「须通过的安全检查」——**避免**只在聊天里口头要求安全。

---

## § 5 OpenSpec 阶段 × Skill 类型（白名单框架）

下表为 **团队可裁剪** 的默认；**目标**是防止「孤儿 skill」（与当前 `changes/<id>/` 无绑定）与 **find-everything** 类技能在 **proposal 未定** 时放大幻觉。

| OpenSpec 阶段（概念） | 鼓励的 skill / 规则类型 | 审慎 / 默认关闭 | 反例（易抢 SoT 或重复规划） |
|------------------------|-------------------------|-----------------|------------------------------|
| **explore / 读库** | 文档化、依赖图、安全只读扫描、Repomix 辅助 | 自动生成「全库 spec」类 | 与 explore 同时 **长文规划** 且无 `change id` |
| **propose / 对齐意图** | 模板填充辅助、**不写代码** 的检查清单 | 大规模 `/batch` 并行改码 | 另一套「主 plan」写入 `docs/` 与 delta 并行 |
| **apply / 实现** | 测试脚手架、重构小步、语言惯用法 | 子代理 **无任务锚点** 自由发挥 | 不引用 `tasks.md` 的「万能 coding skill」 |
| **verify / PR** | 静态分析、单测、LLM 审查 **限域** | 全仓 inferential 评审（贵且飘） | 「再 discovery 全库」类 skill |
| **archive / 合并后** | 变更语气清理辅助、drift 扫描、发布说明草稿 | 无 | 归档时 **偷偷改** 未在 delta 出现的需求 |

**与 Claude Code 特别相关**：`/batch` 会 **分解并行 worktree**（官方文档），与 OpenSpec **按变更隔离** 的哲学部分重叠；若并用，须 **每个 worktree 对应明确 `changes/<id>`** 或由人裁减 batch 计划，否则 **实现先于意图冻结**。

---

## § 6 Superpowers × OpenSpec（治理摘要）

- **互补叙事**：可追溯 vs 执行质量（[kol-bswen-openspec-vs-superpowers.md](../reference/kol-bswen-openspec-vs-superpowers.md)）。  
- **官方态度**：无联用承诺；#780 / #831 见 [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md)。  
- **中文路线讨论**（个体效率 vs 团队一致性、「双语者」）：[community-csdn-superpowers-openspec-dual-track.md](../reference/community-csdn-superpowers-openspec-dual-track.md)。  
- **自定义 schema 实验指针**：[community-jiangway-openspec-custom-schema-superpowers.md](../reference/community-jiangway-openspec-custom-schema-superpowers.md)。

---

## § 7 Skills 目录优先级与 monorepo（执行时要真配）

Anthropic 文档：**同名 skill 企业 > 个人 > 项目**；**子目录 `.claude/skills/` 自动发现**。团队应写成表格：**哪类 skill 只允许 project 级**（避免个人技能污染合规仓）。

---

## § 8 MVP → 增强 → 重型

- **MVP**：AGENTS.md 短约束 + 上表 **禁止行** 遵守 + OpenSpec 官方 slash/skills 仅启用变更链相关。  
- **增强**：OWASP 映射到 CI；project 级 `SKILL.md` 绑定 `change id` 模板。  
- **重型**：企业托管 skills + 审计日志；与多代理框架统一身份与命名空间。

---

## § 9 Onboarding 提示词模板（可与 OPSX 并存）

社区长文给出了可与 Claude Code 联用的 **英文提示语**（读 `project.md`、按 `changes/[id]/` 脚手架、强调三阶段），见 [community-vibesparking-openspec-claude-code-workflow.md](../reference/community-vibesparking-openspec-claude-code-workflow.md)。**落地时**：把其中 **旧 slash / `openspec apply`** 替换为贵团队当前采用的 **`/opsx:*` + CLI** 组合（见 § 2）。

---

## § 10 参考索引

- [standard-agentskills-io-open-format.md](../reference/standard-agentskills-io-open-format.md)  
- [tool-openspec-github-release-v1-opsx.md](../reference/tool-openspec-github-release-v1-opsx.md)  
- [community-github-openspec-issue-770-schema-in-skills.md](../reference/community-github-openspec-issue-770-schema-in-skills.md)  
- [tool-anthropic-claude-code-skills-overview.md](../reference/tool-anthropic-claude-code-skills-overview.md)  
- [kol-osmani-spec-before-code-agents-md.md](../../deepdive/reference/kol-osmani-spec-before-code-agents-md.md)  
- [community-owasp-secure-agent-playbook.md](../../deepdive/reference/community-owasp-secure-agent-playbook.md)  
- [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md)  
- [community-vocus-openspec-superpowers-five-phase-cli.md](../reference/community-vocus-openspec-superpowers-five-phase-cli.md)（社区五阶段 CLI 叙事，命令以官方为准）  
- [community-vibesparking-openspec-claude-code-workflow.md](../reference/community-vibesparking-openspec-claude-code-workflow.md)（Claude Code 提示语与 CLI cheat sheet，**需按 v1 OPSX 校准**）  
