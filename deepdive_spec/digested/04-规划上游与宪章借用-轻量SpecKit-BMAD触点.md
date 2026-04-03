# 04 — 规划上游与「宪章」借用（轻触 Spec Kit / BMAD）

> **目的**：OpenSpec 擅长 **变更级隔离与归档**；不擅长一次性产出 **大迁移愿景** 时，**最小化** 引入上游规划与全局约束，避免整仓 Spec Kit 化。  
> **选型背景**：[07-deepdive-选型决策与路线图](../../deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md) 中 OpenSpec 与 BMAD/Spec Kit 的组合角色。  
> **Hub + 轻 OpenSpec**：不必等 OpenSpec 「长成全栈」。**宪章、读库、工单、重型 SDD** 可由 **GitHub Spec Kit、BMAD、Linear** 等外环承担；只要 **不与「变更级 SoT 在 `openspec/`」冲突**，即可 **强强联手**。

---

## § 1 分工原则（硬边界）

| 层 | 推荐归属 | 说明 |
|----|----------|------|
| **变更意图、delta、tasks、archive** | OpenSpec `openspec/` | SoT；与 PR/CI 绑定 |
| **全库考古、史诗叙事、多角色派对** | BMAD 等（按需） | 产出 **输入物** 进入 `changes/<id>/` 或 `project.md`，不替代 delta |
| **企业级四门宪法** | Spec Kit 思想 **抽取** | 仅借 **安全/目录/测试纪律** 片段，注入 `config.yaml` context 或 AGENTS.md |

Fowler 对 Kiro / spec-kit / Tessl 的评述用于 **光谱定位**（重门控 vs 轻增量）：[kol-fowler-sdd-3-tools.md](../../deepdive/reference/kol-fowler-sdd-3-tools.md)。

### § 1.1 三件套角色对照（执行表）

| 框架 | 官方定位（摘要） | 推荐与 OpenSpec 的接法 |
|------|------------------|-------------------------|
| **OpenSpec** | 变更级 delta、`specs/` SoT、归档链 | **枢纽**；所有行为变更最终须落 delta + PR |
| **GitHub Spec Kit** | `specify` CLI；**可执行 spec**；`/speckit.constitution` 等全流程 | **只借 constitution** 或 **偶发** 用它做「大功能」试点；**默认不**双跑 full pipeline |
| **BMAD** | `document-project`、Quick Flow；**已建立项目**文档化 | **explore 前**读库；产出进 `project.md` / `changes/<id>/` 附件 |

---

## § 2 BMAD：棕地最小触点（**官方 FAQ 背书**）

BMAD **Established Projects FAQ**（一手文档）结论：

- **无文档 / 文档过期 / AI 需要代码上下文** → **强烈推荐**先跑 `document-project`；若有完备 `docs/index.md` 或用 **其他发现工具** 亦可跳过。  
- **任何时候可补跑**，包括项目中途或结束后，用于 **刷新文档**。  
- **Quick Flow** 适合已建立项目：自动检测栈、分析代码模式、生成 **尊重现有代码** 的 context-rich spec，适合 **小功能与修 bug**。

详见 [tool-bmad-established-projects-faq.md](../reference/tool-bmad-established-projects-faq.md)。

**与 04-deepdive 关系**：战例与派对流程仍见 [04-deepdive-BMAD屎山编排实战](../../deepdive/digested_spec_deepdive/04-deepdive-BMAD屎山编排实战.md)；本篇补的是 **官方对产品边界的陈述**。

**推荐**：BMAD 输出与 OpenSpec 变更目录 **显式交叉引用**（例如在 `proposal.md` 顶部链到 BMAD 摘要路径）。

---

## § 3 GitHub Spec Kit：只「借宪章」时具体借什么？

**一手来源**：[enterprise-github-spec-kit-constitution-and-phases.md](../reference/enterprise-github-spec-kit-constitution-and-phases.md)。

**事实摘要**：

- Spec Kit README 将 SDD 定义为 **spec 可执行、直接生成实现**（与 OpenSpec **变更归档** 叙事 **同族不同重**）。  
- **`/speckit.constitution`** 用于生成 **项目治理原则**；README 指产物落在 **`.specify/memory/constitution.md`**（以当前仓库为准）。  
- README 的 **Development Phases** 表明确包含 **"Iterative Enhancement" (Brownfield)** 一行，并指向 **大型棕地 demo 仓库**（三十万行级 .NET/Java/Go 等，**以 README 列表为准**）。

**推荐映射到 OpenSpec**：

1. 用 `/speckit.constitution`（或人工抄写同类原则）产出 **短宪章**（质量、测试、UX、性能、安全）。  
2. **浓缩**为 10–20 条 bullet，注入：  
   - OpenSpec `config.yaml` 的 `context:`；和/或  
   - 团队自维护 `AGENTS.md`（OpenSpec v1 **不再自动生成** AGENTS，见 05 篇）。  
3. **不要**在同一变更上同时要求 **Spec Kit full implement** 与 **OpenSpec apply** 除非写清 **谁覆盖谁**（极易双 SoT）。

**避免**：把 Spec Kit **constitution → specify → plan → tasks → implement** **整体平行** 跑在 OpenSpec 之上——会导致 **双流程税** 与 #780 类「planning 重复」问题（见 [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md)）。

---

## § 4 bmalph / Ralph / OpenSpec Apply

社区叙事常见 **OpenSpec 管规划与校验、loop 管执行**（计划文档 · 信息源；Huntley / HN）。若试验 **Phase 4 从 Ralph 换 OpenSpec Apply**，须 **文件契约**：哪些工件由 loop 产出、哪些必须由 `changes/<id>/tasks.md` 追踪，避免 **任务状态双记**。

证据入口：[community-bmalph-bmad-ralph-hybrid.md](../../deepdive/reference/community-bmalph-bmad-ralph-hybrid.md)、[research-redreamality-sdd-framework-comparison.md](../../deepdive/reference/research-redreamality-sdd-framework-comparison.md)。

---

## § 5 第三方桥：`openspec-flow`（实验指针）

[scottwilkos/openspec-flow](https://github.com/scottwilkos/openspec-flow) 自称将 **OpenSpec proposal/tasks** 接到 **Claude-Flow** 多代理执行（work brief、并行 batch、YAML flow、MCP）。仓库 **极早期**，采纳前需 **代码审查 + 维护预期**。摘录与风险：[tool-openspec-flow-claude-flow-bridge.md](../reference/tool-openspec-flow-claude-flow-bridge.md)。

**若试点**：把该桥 **限定在 `apply` 阶段**；**propose/archive** 仍回 OpenSpec 官方 CLI/技能，并遵守 [community-github-openspec-issue-863-archive-cli-vs-skill.md](../reference/community-github-openspec-issue-863-archive-cli-vs-skill.md) 的 CLI 归档纪律。

---

## § 6 MVP → 增强 → 重型

- **MVP**：仅 OpenSpec + 手写 `project.md` 风险段。  
- **增强**：BMAD 单点考古；轻量宪章进 AGENTS.md。  
- **重型**：多框架并行 + 自定义 schema（注意 #666）；需专门治理委员会。

---

## § 7 参考索引

- [tool-bmad-established-projects-faq.md](../reference/tool-bmad-established-projects-faq.md)  
- [enterprise-github-spec-kit-constitution-and-phases.md](../reference/enterprise-github-spec-kit-constitution-and-phases.md)  
- [kol-intent-driven-linear-mcp-openspec-workflow.md](../reference/kol-intent-driven-linear-mcp-openspec-workflow.md)（工单侧「What」与仓内「How」分离）  
- [tool-openspec-flow-claude-flow-bridge.md](../reference/tool-openspec-flow-claude-flow-bridge.md)  
- [07-deepdive-选型决策与路线图](../../deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md)  
- [04-deepdive-BMAD屎山编排实战](../../deepdive/digested_spec_deepdive/04-deepdive-BMAD屎山编排实战.md)  
- [kol-fowler-sdd-3-tools.md](../../deepdive/reference/kol-fowler-sdd-3-tools.md)  
- [community-bmalph-bmad-ralph-hybrid.md](../../deepdive/reference/community-bmalph-bmad-ralph-hybrid.md)  
