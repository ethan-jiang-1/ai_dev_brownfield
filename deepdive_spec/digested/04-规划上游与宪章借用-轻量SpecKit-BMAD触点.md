# 04 — 规划上游与「宪章」借用（轻触 Spec Kit / BMAD）

> **目的**：OpenSpec 擅长 **变更级隔离与归档**；不擅长一次性产出 **大迁移愿景** 时，**最小化** 引入上游规划与全局约束，避免整仓 Spec Kit 化。  
> **选型背景**：[07-deepdive-选型决策与路线图](../../deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md) 中 OpenSpec 与 BMAD/Spec Kit 的组合角色。

---

## 一、分工原则（硬边界）

| 层 | 推荐归属 | 说明 |
|----|----------|------|
| **变更意图、delta、tasks、archive** | OpenSpec `openspec/` | SoT；与 PR/CI 绑定 |
| **全库考古、史诗叙事、多角色派对** | BMAD 等（按需） | 产出 **输入物** 进入 `changes/<id>/` 或 `project.md`，不替代 delta |
| **企业级四门宪法** | Spec Kit 思想 **抽取** | 仅借 **安全/目录/测试纪律** 片段，注入 `config.yaml` context 或 AGENTS.md |

Fowler 对 Kiro / spec-kit / Tessl 的评述用于 **光谱定位**（重门控 vs 轻增量）：[kol-fowler-sdd-3-tools.md](../../deepdive/reference/kol-fowler-sdd-3-tools.md)。

---

## 二、BMAD：棕地最小触点

- **`document-project` / Quick Flow**：为 **explore 前** 提供结构化上下文；与 01 篇「逆向素材不进 SoT」规则兼容。  
- **详证**见 [04-deepdive-BMAD屎山编排实战](../../deepdive/digested_spec_deepdive/04-deepdive-BMAD屎山编排实战.md)（本卷不重复案例，只保留 **接口**）。

**推荐**：BMAD 输出文件名与 OpenSpec 变更目录 **显式交叉引用**（例如在 `proposal.md` 顶部链到 BMAD 摘要路径）。

---

## 三、Spec Kit `constitution.md` 的「轻量宪章」

可抽取的通常是：

- **安全**：密钥、PII、依赖扫描纪律。  
- **目录**：禁止代理改动的路径（与 Harness 前馈对齐）。  
- **测试**：变更邻域测试义务（与 03 篇对齐）。

**避免**：把 Spec Kit 四阶段工作流 **整体平行** 跑在 OpenSpec 之上——会导致 **双流程税** 与 #780 类「planning 重复」问题（见 [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md) 的哲学讨论）。

---

## 四、bmalph / Ralph / OpenSpec Apply

社区叙事常见 **OpenSpec 管规划与校验、loop 管执行**（计划 §信息源 Huntley / HN）。若试验 **Phase 4 从 Ralph 换 OpenSpec Apply**，须 **文件契约**：哪些工件由 loop 产出、哪些必须由 `changes/<id>/tasks.md` 追踪，避免 **任务状态双记**。

证据入口：[community-bmalph-bmad-ralph-hybrid.md](../../deepdive/reference/community-bmalph-bmad-ralph-hybrid.md)、[research-redreamality-sdd-framework-comparison.md](../../deepdive/reference/research-redreamality-sdd-framework-comparison.md)。

---

## 四点五、第三方桥：`openspec-flow`（实验指针）

[scottwilkos/openspec-flow](https://github.com/scottwilkos/openspec-flow) 自称将 **OpenSpec proposal/tasks** 接到 **Claude-Flow** 多代理执行（work brief、并行 batch、YAML flow、MCP）。仓库 **极早期**，采纳前需 **代码审查 + 维护预期**。摘录与风险：[tool-openspec-flow-claude-flow-bridge.md](../reference/tool-openspec-flow-claude-flow-bridge.md)。

**若试点**：把该桥 **限定在 `apply` 阶段**；**propose/archive** 仍回 OpenSpec 官方 CLI/技能，并遵守 [community-github-openspec-issue-863-archive-cli-vs-skill.md](../reference/community-github-openspec-issue-863-archive-cli-vs-skill.md) 的 CLI 归档纪律。

---

## 五、MVP → 增强 → 重型

- **MVP**：仅 OpenSpec + 手写 `project.md` 风险段。  
- **增强**：BMAD 单点考古；轻量宪章进 AGENTS.md。  
- **重型**：多框架并行 + 自定义 schema（注意 #666）；需专门治理委员会。

---

## 参考索引

- [tool-openspec-flow-claude-flow-bridge.md](../reference/tool-openspec-flow-claude-flow-bridge.md)  
- [07-deepdive-选型决策与路线图](../../deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md)  
- [04-deepdive-BMAD屎山编排实战](../../deepdive/digested_spec_deepdive/04-deepdive-BMAD屎山编排实战.md)  
- [kol-fowler-sdd-3-tools.md](../../deepdive/reference/kol-fowler-sdd-3-tools.md)  
- [community-bmalph-bmad-ralph-hybrid.md](../../deepdive/reference/community-bmalph-bmad-ralph-hybrid.md)  
