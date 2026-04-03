# 02 — Harness 与 CI 门控（与 `openspec/` 同仓）

> **目的**：OpenSpec 承载 **意图与增量规范**；**Harness** 承载 **前馈（guides）与反馈（sensors）**，避免代理在棕地重复犯同类错。  
> **理论锚点**：[kol-fowler-harness-engineering.md](../../deepdive/reference/kol-fowler-harness-engineering.md)（Agent = Model + Harness；遗留场景 **最需要 harness 也最难建**）。

---

## 一、为什么棕地必须谈 Harness

Fowler 指出：编码代理没有 **组织记忆** 与 **社会性约束**，「哪种约定是承重的」它不知道。棕地里技术债越深，**纯规划越不够**——需要 **计算型** 快速反馈与 **推理型** 审查互补（同上 reference）。

OpenSpec 的 proposal/design/tasks **不是** Harness 替代品：它们是 **意图工件**；Harness 回答的是 **生成物是否越界、是否可维护、行为是否仍近似真**。

---

## 二、与 OpenSpec 阶段对齐的闸门（建议表）

以下为 **团队可裁剪** 的默认骨架；命令名以当前 CLI 为准。

| 阶段 | 计算型（Computational） | 推理型（Inferential，可选） |
|------|-------------------------|-----------------------------|
| **Propose 前 / explore 后** | 目录约定检查、`openspec` 结构存在性；可选：静态「禁止改文件」列表 | 对 explore 摘要做 **一致性抽查**（抽样对读源码） |
| **PR：changes/** | `openspec validate <change>`（若项目采用）；Markdown/Schema 校验 | LLM 审查 **delta 语言是否为「变更导向」**（见 03 §2.4 #678） |
| **PR：代码** | lint、type、unit；**变更邻域**最小测试集 | 安全/架构类二次审查 |
| **Merge 后 / Archive 后** | 全量或分层测试；可选 **spec↔code drift** 工具（见 [tool-drift-detection-ci-landscape.md](../../deepdive/reference/tool-drift-detection-ci-landscape.md)） | 周期性 **归档规格「去变更语气」」**人工走查 |

**要点**：存在 **两条 archive/sync 路径**（Agent 驱动 vs CLI 程序化）时，CLI 路径 **不会**自动做「delta → 主 spec」的语气重写——团队须在 CI 或 checklist 中 **显式覆盖**（03 §2.4）。

---

## 三、同仓 PR 策略

- **同一 PR**：`openspec/changes/<id>/` 与对应代码改动一起审——符合「先意图后实现」的审查顺序（03 §3.3）。  
- **分 PR**：仅当规范先行合并有强流程需求；需防止 **代码已合但 delta 未跟进** 的漂移。  
- **门禁最低线**：PR 模板要求 reviewer **先** `proposal.md` + `changes/.../specs/` **再** 读 code diff。

---

## 四、MVP → 增强 → 重型

- **MVP**：`validate` + lint/type/test + PR 模板。  
- **增强**：分层测试、变更邻域 characterization 测试挂钩（见 [03 验证篇](./03-验证与行为锚定-特征测试-影子-外循环.md)）。  
- **重型**：架构 fitness 函数、定制 linter、inferential 多评审 + **Token/延迟预算表**。

---

## 五、与 Superpowers 的补位关系（不重复造轮子）

社区常把 **OpenSpec** 对标 **可追溯/审计**，**Superpowers** 对标 **TDD、worktree、子代理质量**（[kol-bswen-openspec-vs-superpowers.md](../reference/kol-bswen-openspec-vs-superpowers.md)）。Harness 视角下：Superpowers 可视为 **预打包的执行纪律技能集**，但与 OpenSpec **无官方联用**（[#780](https://github.com/Fission-AI/OpenSpec/issues/780) / [#831](https://github.com/obra/superpowers/issues/831) 摘要见 [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md)）。若并用，须 **自划 SoT 与阶段**，避免双规划。

---

## 参考索引

- [kol-fowler-harness-engineering.md](../../deepdive/reference/kol-fowler-harness-engineering.md)  
- [03-deepdive-OpenSpec混沌库实战](../../deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md)（§2.4 archive 语言、§3.3 PR）  
- [tool-drift-detection-ci-landscape.md](../../deepdive/reference/tool-drift-detection-ci-landscape.md)  
- [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md)  
