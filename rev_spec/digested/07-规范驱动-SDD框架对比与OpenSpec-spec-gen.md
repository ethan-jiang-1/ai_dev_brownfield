# 规范驱动：SDD 框架对比与 OpenSpec / spec-gen

> **自包含摘要**：SDD **规范即活工件**；Spec-First vs Spec-Anchored；**Spec-Kit / BMAD / OpenSpec** 对照；**spec-gen** 冷启动；**OPSX** 三步闭环（命令以当前 OpenSpec 版本为准）。  
> **来源**：`raw/代码逆向工程与文档恢复研究.md` §5。

---

## 1. SDD 核心哲学

- 规范是 **一等公民**，人类与 AI 的 **通用语**；代码是实现规范的「最后一公里」（长文 §5.1，引 GitHub blog spec-driven AI toolkit 等，注 3）。

## 2. 两档成熟度（长文 §5.1）

1. **Spec-First**：先写规范再编码；风险是实施偏离后 **失步**。  
2. **Spec-Anchored**：规范持续维护，**每次变更同步**，SoT 不腐化（注 52 / Fowler SDD 三文）。

## 3. 三框架对照表（长文 §5.2）

| 维度 | Spec-Kit (GitHub) | BMAD | OpenSpec |
|------|-------------------|------|----------|
| 哲学 | 阶段关卡、全面 | 多角色仿真、共识 | **轻量、变更驱动** |
| 场景倾向 | 绿地、强审计 | 高复杂企业 | **棕地优先** |
| 规范体量 | 高（长文称 ~800+ 行/功能级） | 高（分片 PRD 等） | **低（长文称 delta ~250 行量级）** |
| 工作流 | /specify→plan→tasks | 环状 plan-analysis-design… | **Propose→Apply→Archive（OPSX 命名见当前文档）** |

（数字为长文叙述量级，**以实际仓库为准**。）

## 4. spec-gen（冷启动）

- **静态分析 + LLM** 扫库 → **OpenSpec 形态**规范；**MCP**；**drift 检测**（长文 §5.3，GitHub clay-good/spec-gen 注 63）。

## 5. OpenSpec 闭环（长文 §5.4）

1. **变更提案**：`changes/` 下 delta + tasks（长文写 `/opsx:new` 等 —— **请与 Fission-AI/OpenSpec 当前 CLI 对齐**）。  
2. **实现**：在批准规范内完成 tasks。  
3. **归档**：delta 合并回 `specs/`，变更入 archive。

## 6. 与 deepdive_spec 的关系

本仓库 `deepdive_spec/` 已对 OpenSpec 棕地协同做深挖；本文 **rev_spec** 侧重 **逆向→规范** 工具链，可互链。

---

## 参考文献

intent-driven 棕地 SDD、redreamality 对比文、GitHub spec-kit blog、Fission OpenSpec、spec-gen、Fowler SDD 三文 —— 见 [09](./09-参考文献合并索引.md)。
