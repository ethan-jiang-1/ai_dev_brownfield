# 棕地选型决策框架与综合路线图

> **自包含深挖**：本篇为系列**收束篇**，将前 7 篇（00–06）的框架分析、实证数据、KOL 洞察综合为**可操作的决策框架**。回答五个核心问题：**用什么维度选框架？能否混用？路线图怎么排？Harness Engineering 怎么融合？全生命周期长什么样？** 每一个关键论断均可追溯至 `framework/reference/` 中的原始素材。

---

## 一、决策矩阵：超越「成熟度 × 合规 × 纪律」的多维评估

### 1.1 为什么需要更细的矩阵

`digested_spec/07` 原文给出的选型逻辑是：

- 严安全 + 遗留 → Spec Kit
- 混沌 + 迭代 → OpenSpec
- 全链路架构 → BMAD
- 系统设计 + 零漂移 → Traycer + Tessl

这四条规则在方向上正确，但实际棕地项目的决策远比这复杂。Martin Fowler 在评测 SDD 工具时直言：

> "For two of the three tools I tried it also seems to be even more work to introduce them into an existing codebase, therefore making it even harder to evaluate their usefulness for brownfield codebases."

> 参见：[kol-fowler-sdd-3-tools.md](../reference/kol-fowler-sdd-3-tools.md)

Augment Code 则系统梳理了棕地 SDD 的五大失效模式（规模不切实际、部落知识丧失、隐式依赖盲区、行为契约抗形式化、不健康代码中 AI 性能退化），证明选型不能只看「框架功能表」，必须匹配**项目自身条件**。

> 参见：[enterprise-augmentcode-brownfield-sdd.md](../reference/enterprise-augmentcode-brownfield-sdd.md)

### 1.2 八维决策矩阵

基于前 6 篇深挖的实证和行业实践，提出以下 **8 维评估模型**。每个维度 1–5 分，由团队自评。

| 维度 | 评估问题 | 低分（1-2）情景 | 高分（4-5）情景 | 权重建议 |
|------|----------|----------------|----------------|---------|
| **D1: 代码库健康度** | 测试覆盖率？模块边界清晰？文档存在？ | 0% 覆盖、Big Ball of Mud、零文档 | >60% 覆盖、明确模块边界、有 ADR | 高 |
| **D2: 合规要求** | 是否受金融/医疗/政府监管？ | 内部工具、无审计需求 | CWE/OWASP/HIPAA/SOX 强制 | 高 |
| **D3: 团队 AI 成熟度** | 团队使用 AI 编码工具的经验？ | 从未用过或仅个人尝试 | 已有 3+ 月团队级 AI 编码经验 | 中 |
| **D4: 代码库规模** | LOC、文件数、服务/仓库数？ | <10K LOC 单体 | >500K LOC、多仓、多语言 | 中 |
| **D5: 部署频率** | 当前部署到生产的频率？ | 月度/季度手动部署 | 日级/持续部署，有 CI/CD | 中 |
| **D6: 架构师可用性** | 有无理解系统全局的人？ | 所有原始作者已离开 | 有 1+ 资深架构师全职 | 高 |
| **D7: 变更规模与模式** | 典型变更是小修还是大重构？ | 日常 bug fix、单点功能调整 | 模块迁移、技术栈升级、架构重组 | 中 |
| **D8: 现有工具链** | 已有 CI/CD、Linter、测试框架？ | 无 CI、手动测试 | Jenkins/GitLab CI + Lint + 自动化测试 | 低 |

### 1.3 维度到框架的映射

根据 8 维评分，推荐路径如下：

```
                 D1 代码库健康度
                 低 (1-2)          高 (4-5)
               ┌──────────────┬──────────────┐
  D2 合规要求  │              │              │
  高 (4-5)     │ ① Spec Kit   │ ④ Spec Kit   │
               │   +宪章安全   │   或 Traycer  │
               │   +逆向提取   │              │
               ├──────────────┼──────────────┤
  D2 合规要求  │              │              │
  低 (1-2)     │ ② OpenSpec   │ ③ BMAD 或    │
               │   变更级渐进  │   Traycer    │
               └──────────────┴──────────────┘

交叉条件：
- D3 (AI 成熟度) < 2 → 任何框架前先做 Harness-only 试运行（01-deepdive 推荐）
- D4 (规模) > 500K LOC → 必须有语义分析工具（GraphRAG / Augment Context Engine）
- D6 (架构师) = 1 → 不上 BMAD（多智能体编排需要人类架构师校准）
- D7 (变更模式) 以小修为主 → OpenSpec > Spec Kit（Fowler 批评：小问题用重流程是杀鸡用牛刀）
```

### 1.4 快速判定流程

```
START
  │
  ├─ 团队从未用过 AI 编码？
  │    └─ 是 → Phase 0: 轻量 Harness（AGENTS.md + Linter + 测试）
  │              先让团队「撞墙」2-4 周，再引入 SDD
  │
  ├─ 有合规要求（金融/医疗/政府）？
  │    ├─ 是 + 代码库健康 → Spec Kit（宪章 + 阶段门控）
  │    └─ 是 + 代码库不健康 → Spec Kit + 强制逆向提取前置
  │
  ├─ 变更模式以「日常迭代修改」为主？
  │    └─ 是 → OpenSpec（变更隔离 + Delta 格式）
  │
  ├─ 变更模式以「大规模架构重组/迁移」为主？
  │    ├─ 有架构师 → BMAD（多智能体规划 + 分流）
  │    └─ 无架构师 → OpenSpec + Traycer（渐进 + 外循环验证）
  │
  └─ 以上都不明确？
       └─ 从 OpenSpec 开始（最低摩擦）→ 积累数据 → 6 月后重新评估
```

> 参见选型逻辑背景：[research-redreamality-sdd-framework-comparison.md](../reference/research-redreamality-sdd-framework-comparison.md)

---

## 二、组合打法：框架混用的实证与模式

### 2.1 组合的必要性

截至 2026 年 4 月，没有单一 SDD 框架覆盖棕地改造的全部需求。Cameron Sjo 的 12 框架对比研究揭示了一个关键缺口——**修改问题（Modification Problem）**：

> 大多数 SDD 工具在明确的前期需求下表现优异，但在迭代修改时表现挣扎。OpenSpec 是唯一专门为修改场景设计的工具。

> 参见：[research-spec-compare-cameronsjo.md](../reference/research-spec-compare-cameronsjo.md)

Vishal Mysore 的 30+ 框架地图将生态划分为四层（规范层、规划层、执行层、IDE 层），暗示不同层的工具天然可以组合。

> 参见：[kol-mysore-30-framework-map.md](../reference/kol-mysore-30-framework-map.md)

### 2.2 已验证的组合案例：bmalph

**bmalph** 是截至目前**唯一公开的 SDD 框架组合项目**，由 Lars Cowe 创建，2026 年 1 月发布，至 3 月已有 325+ GitHub stars 和 18+ 版本。

核心组合：

| 阶段 | 框架 | 职责 |
|------|------|------|
| Phase 1-3 | BMAD-METHOD | 规划：Analyst → PM → Architect 协作产出 PRD、架构、用户故事 |
| Phase 4 | Ralph Loop | 执行：自主 TDD 循环（取故事→写测试→实现→提交→下一个） |
| 粘合层 | `_bmad-output/` | 持久化文档传递上下文，防止跨 session 架构漂移 |

bmalph 的作者明确指出其解决的核心问题：

> "AI coding assistants are great at writing code, but terrible at remembering why you made a decision three features ago."

支持 Claude Code 和 OpenAI Codex 的完整 Phase 1-4 流程，Cursor/Windsurf/Copilot/Aider 支持 Phase 1-3（规划部分）。

> 参见：[community-bmalph-bmad-ralph-hybrid.md](../reference/community-bmalph-bmad-ralph-hybrid.md)

### 2.3 棕地推荐组合模式

基于 bmalph 的验证和前 6 篇深挖的分析，提出以下**棕地组合模式**：

#### 模式 A：渐进改造型（推荐大多数团队）

```
┌─────────────────────────────────────────────────────┐
│  日常变更：OpenSpec                                  │
│  ├─ specs/ = 当前行为基线（逐步积累）                │
│  ├─ changes/ = 每次修改的 Delta                     │
│  └─ 防止上下文污染、变更可追溯                       │
├─────────────────────────────────────────────────────┤
│  重大重构：BMAD                                      │
│  ├─ document-project 扫描生成架构文档                │
│  ├─ 多智能体派对模式做架构辩论                       │
│  └─ 分流：Quick Flow / Standard / Enterprise        │
├─────────────────────────────────────────────────────┤
│  持续验证：Traycer                                   │
│  ├─ 外循环 drift 检测（每次 PR / 定期全局扫描）      │
│  └─ Critical/Major/Minor 分级 + 强制纠偏             │
└─────────────────────────────────────────────────────┘
```

#### 模式 B：高合规型

```
┌─────────────────────────────────────────────────────┐
│  宪章层：Spec Kit Constitution                       │
│  ├─ CWE/OWASP/行业法规 → constitution.md            │
│  ├─ 代码复用策略 + 架构阻断规则                      │
│  └─ 变更审批与 DocGuard 门控                         │
├─────────────────────────────────────────────────────┤
│  变更执行：OpenSpec                                  │
│  ├─ 每次变更走 Delta 流程                            │
│  └─ 受 Constitution 约束                             │
├─────────────────────────────────────────────────────┤
│  验证 + 审计：Traycer                                │
│  ├─ 变更后自动 drift 检测                            │
│  └─ 审计日志 → 合规报告                              │
└─────────────────────────────────────────────────────┘
```

#### 模式 C：大规模迁移型（如技术栈整体升级）

```
┌─────────────────────────────────────────────────────┐
│  规划：BMAD (Phase 1-3)                              │
│  ├─ document-project 全量扫描                        │
│  ├─ 架构师+PM+分析师多角色协作                       │
│  └─ 产出迁移 PRD + Epic 拆分                         │
├─────────────────────────────────────────────────────┤
│  执行：Ralph Loop / bmalph (Phase 4)                 │
│  ├─ 自主 TDD 循环按 story 执行                       │
│  └─ 背压机制：测试/类型/安全扫描                     │
├─────────────────────────────────────────────────────┤
│  增量验证：影子测试 + 金丝雀                          │
│  ├─ 流量镜像双轨比对                                 │
│  └─ 5% → 25% → 50% → 100% 渐进切流                 │
└─────────────────────────────────────────────────────┘
```

> 影子测试与金丝雀的详细实践见 `framework/digested_all/05-业务逻辑保全：对抗式测试与影子双轨.md`

### 2.4 组合的开放问题

1. **接缝（Seam）在哪**：框架间的衔接目前靠文件约定（如 `_bmad-output/` → Ralph），缺乏标准化的框架间协议
2. **配置冲突**：多框架可能各自生成 AGENTS.md / rules / memory bank，需手工协调
3. **度量归因**：组合使用后，回归率下降应归功于哪个框架的贡献？缺乏隔离实验数据

---

## 三、阶段路线图：从屎山到稳态的 3/6/12 月计划

### 3.1 路线图的前提假设

基于 SoftwareSeni 的 90 天手册、Altimi 的现代化剧本、以及前文 01-deepdive 的棕地采纳路径，构建以下路线图。

> 参见：[enterprise-softwareseni-90day-playbook.md](../reference/enterprise-softwareseni-90day-playbook.md)

**前提假设**：
- 团队规模 5-15 人，至少 1 名有架构理解的 Tech Lead
- 代码库 50K-500K LOC，有基本 CI/CD
- 不处于紧急合规整改期（否则应先走合规快速通道）

### 3.2 Phase 1: 摸底与 Harness 建设（月 1-3）

**目标**：建立安全网，积累基线数据，让团队在 AI 编码中「撞墙」并形成对 SDD 的内在需求。

```
Month 1: 评估与准备
├─ Week 1-2: 系统评估
│   ├─ 八维评估打分（§1.2）
│   ├─ 热点模块识别（高变更频率 + 高 bug 率）
│   ├─ 依赖图初步扫描（AST / Augment Context / 手动）
│   └─ 产出：《系统现状评估报告》
│
├─ Week 3-4: Harness 基础建设
│   ├─ AGENTS.md 编写（遵循 Osmani 原则：只写 AI 无法自行发现的信息）
│   ├─ AI 专用 Linter 规则（带修复指令的违规提示）
│   ├─ 为热点模块补 Characterization Tests（Feathers 方法）
│   └─ 产出：《Harness 配置文档》

Month 2: AI 编码试运行
├─ Week 5-6: 团队级 AI 编码上线
│   ├─ 选择 2-3 个热点模块做 AI 辅助日常修改
│   ├─ 无 SDD、仅有 Harness 保护
│   ├─ 度量：回归率、Code Churn、审查时间
│   └─ 目的：让团队体验「无规范的 AI 编码」的痛点
│
├─ Week 7-8: 痛点收集与 SDD 选型
│   ├─ 回顾会：AI 编码中遇到了什么问题？
│   ├─ 八维矩阵重新评估（有了实战数据）
│   ├─ 选定 SDD 框架（参见 §1.4 快速判定流程）
│   └─ 产出：《SDD 选型决策文档》

Month 3: SDD 冷启动
├─ Week 9-10: 框架安装与试点
│   ├─ 选 1 个热点模块做 SDD 试点
│   ├─ 如选 OpenSpec：初始化 specs/ 目录，用 AI 逆向生成初始规范
│   ├─ 如选 Spec Kit：编写 constitution.md，跑完一次完整 /specify→/plan→/tasks 流程
│   ├─ 如选 BMAD：运行 document-project 扫描，校准架构文档
│   └─ 关键：Tech Lead 全程参与校准
│
├─ Week 11-12: 试点评估
│   ├─ 对比有 SDD vs 无 SDD 的模块：回归率、交付速度、开发者满意度
│   ├─ 规范维护成本初步估算
│   └─ 产出：《SDD 试点评估报告》+ 是否扩大范围的决策
```

**Phase 1 里程碑**：

| 里程碑 | 成功标准 | 度量指标 |
|--------|---------|---------|
| M1: 评估完成 | 八维打分 + 热点识别 | 评估报告产出 |
| M2: Harness 就位 | AGENTS.md + Linter + 热点模块有测试 | Harness 覆盖热点模块 ≥80% |
| M3: AI 编码基线 | 团队连续 4 周使用 AI 编码 | 回归率基线数据 |
| M4: SDD 试点 | 1 个模块跑通完整 SDD 流程 | 试点 vs 对照模块的回归率对比 |

### 3.3 Phase 2: 扩展与深化（月 4-6）

**目标**：将 SDD 扩展到核心模块，建立组合打法，开始度量 ROI。

```
Month 4: 核心模块扩展
├─ 将 SDD 覆盖扩展到 3-5 个核心模块
├─ 建立变更级规范的团队约定（模板、审查流程）
├─ 引入第二框架（如试点用 OpenSpec，此时加入 Traycer 做 drift 检测）
└─ 每周 10 分钟规范审查仪式化（01-deepdive 实证：减少 71% 上下文错误）

Month 5: 度量体系建设
├─ 仪表板：Drift Rate / Regression Rate / Time-to-Merge / Spec Coverage
├─ 与 DORA 指标对齐（Lead Time + Change Failure Rate 基线对比）
├─ 成本追踪：Token 消耗 / 人工规范维护时间 / AI 生成代码的审查时间
└─ 产出：《SDD 度量仪表板 v1》

Month 6: 评估与路线调整
├─ 半年回顾：SDD ROI 评估
│   ├─ 回归率变化趋势
│   ├─ 规范覆盖增长曲线
│   ├─ 开发者体验调查
│   └─ 成本/收益对比
├─ 决策点：是否引入更重的框架（BMAD/Spec Kit）？
├─ 决策点：是否开始重大重构/迁移项目？
└─ 产出：《6 月 SDD 成熟度评估》+ 12 月路线图
```

**Phase 2 里程碑**：

| 里程碑 | 成功标准 | 度量指标 |
|--------|---------|---------|
| M5: 多模块覆盖 | 3-5 个核心模块有活跃 SDD 流程 | Spec Coverage Growth |
| M6: 度量体系 | 4 维度量仪表板上线 | 仪表板可实时查看 |
| M7: ROI 可论证 | 有数据支撑的 SDD 价值叙事 | 回归率下降趋势 + 成本数据 |

### 3.4 Phase 3: 规模化与稳态（月 7-12）

**目标**：SDD 成为团队标准工作流，规范覆盖持续增长，可支撑重大架构决策。

```
Month 7-9: 规模化
├─ SDD 覆盖所有活跃开发模块（非遗留不动的模块可跳过）
├─ 组合打法固化（日常用 OpenSpec，重构用 BMAD，验证用 Traycer）
├─ CI/CD 集成：规范校验成为合并门控
├─ 培训：新成员入职包含 SDD 流程培训
└─ 如有重大迁移需求，启动 Migration Spec（Augment Code 模式 3）

Month 10-12: 稳态运营
├─ 规范维护仪式化（周审查 + 30 天自动退役 + 版本化）
├─ 季度成熟度评估（八维矩阵重评）
├─ 持续优化：根据度量数据调整框架组合
├─ 知识沉淀：内部最佳实践 wiki + 案例库
└─ 探索 Spec-anchored → Spec-as-source 的可行性（仅对新建模块）
```

**Phase 3 里程碑**：

| 里程碑 | 成功标准 | 度量指标 |
|--------|---------|---------|
| M8: 团队标准 | 所有活跃模块纳入 SDD | Spec Coverage ≥60% 活跃模块 |
| M9: CI 集成 | 规范校验为合并前门控 | Drift 检测自动化 |
| M10: 稳态运营 | 规范维护成为团队习惯 | 每周审查完成率 >90% |

### 3.5 路线图视觉总览

```
  月 1         月 3         月 6         月 9         月 12
  │            │            │            │            │
  ▼            ▼            ▼            ▼            ▼
 ┌────────────┬────────────┬────────────┬────────────┐
 │ Phase 1    │ Phase 2    │      Phase 3             │
 │ 摸底+Harness│ 扩展+度量  │ 规模化 → 稳态            │
 ├────────────┼────────────┼────────────┼────────────┤
 │Harness-only│ SDD 3-5模块│ SDD 全面   │ 持续优化   │
 │评估→试点   │ 度量体系   │ CI 集成    │ 成熟度评估 │
 ├────────────┼────────────┼────────────┼────────────┤
 │ 投入：低   │ 投入：中   │ 投入：中高 │ 投入：中   │
 │ 风险：低   │ 风险：中   │ 风险：中   │ 风险：低   │
 └────────────┴────────────┴────────────┴────────────┘

成熟度演进：
  Phase 0          Phase 1           Phase 2            Phase 3
  无规范 ──────→ 变更级 Spec-first ──→ 模块级 Spec-anchored ──→ 选择性 Spec-as-source
  (Vibe Coding)   (每次改前写spec)    (核心模块持久规范)     (仅新建/重写模块)
```

---

## 四、与 Harness Engineering 的整合

### 4.1 SDD 不替代 Harness，而是叠加

Martin Fowler 定义的 **Agent = Model + Harness** 是比 SDD 更基础的框架。Harness 包含：

- **Guides**（前馈控制）：AGENTS.md、rules files、宪章、规范
- **Sensors**（反馈控制）：测试、Linter、drift 检测、安全扫描

SDD 框架（Spec Kit / OpenSpec / BMAD / Traycer）本质上是 **Harness 的结构化实现**。关系如下：

```
┌─────────────────────────────────────────────────────────────┐
│                    Harness Engineering                        │
│                                                               │
│  ┌─── Guides（前馈）─────────────────────────────────────┐   │
│  │  AGENTS.md ← 棕地配置（Osmani 原则）                  │   │
│  │  Constitution.md ← Spec Kit 宪章                      │   │
│  │  specs/ ← OpenSpec 行为基线                           │   │
│  │  PRD + Architecture ← BMAD 规划产出                   │   │
│  │  GraphRAG ← 代码知识图谱（依赖/爆炸半径）            │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                               │
│  ┌─── Sensors（反馈）────────────────────────────────────┐   │
│  │  单元/集成/E2E 测试 ← 传统 CI                         │   │
│  │  AI 专用 Linter ← 带修复指令的违规检测                │   │
│  │  Characterization Tests ← Feathers 方法               │   │
│  │  Traycer Drift 检测 ← 外循环语义比对                  │   │
│  │  影子测试 + 金丝雀 ← 生产流量验证                     │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                               │
│  ┌─── 执行层 ────────────────────────────────────────────┐   │
│  │  内循环：Cursor / Claude Code / Codex（写代码）        │   │
│  │  Ralph Loop / bmalph（自主 TDD 循环）                 │   │
│  └───────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

> Harness Engineering 详见 `intro/digested_technology/02-Harness治理与自动化背压.md`
> 参见：[kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md)

### 4.2 AGENTS.md 的棕地配置

Addy Osmani 的棕地 AGENTS.md 最佳实践（01-deepdive §2.4）：

1. **不要 `/init` 自动生成**——LLM 生成的 AGENTS.md 降低成功率 2-3%，成本增加 20%+
2. **只写 AI 无法自行发现的信息**——工具陷阱、非显而易见约定、项目「地雷」
3. **分层放置**——复杂代码库需要多个目录级 AGENTS.md
4. **视为代码库气味清单**——不是永久配置，随代码库健康度改善而精简
5. **棕地特有陷阱**——包含遗留技术描述会偏向旧模式，需谨慎平衡

> 参见：[kol-osmani-spec-before-code-agents-md.md](../reference/kol-osmani-spec-before-code-agents-md.md)

### 4.3 GraphRAG 的角色

在 SDD 工作流中，GraphRAG 解决的是**超大遗留库的上下文获取问题**：

- 纯向量 RAG 在超大库中产生 Lost in the Middle 问题
- AST → 图数据库（Neo4j）构建代码拓扑
- 多跳查询评估「改这一处」的全局影响面（Blast-radius）
- Thoughtworks 案例：梳理/逆向工程时间从 6 周 → 2 周

GraphRAG 是 SDD 的**前置基础设施**而非替代品：先用 GraphRAG 理解系统，再用 SDD 框架约束变更。

> 详见 `intro/digested_technology/05-代码知识图谱与GraphRAG.md`

---

## 五、全生命周期流程图

### 5.1 文本流程图

从「发现遗留系统需要改」到「稳态运营」的完整流程：

```
┌─────────────────────────────────────────────────────────────────────┐
│                    棕地 AI 改造全生命周期                              │
└─────────────────────────────────────────────────────────────────────┘

1. 触发                    2. 评估                    3. 选型
┌──────────────┐          ┌──────────────┐          ┌──────────────┐
│ 触发信号：    │          │ 八维矩阵评估  │          │ 快速判定流程  │
│ • 生产事故    │───────→  │ D1-D8 打分    │───────→  │ (§1.4)       │
│ • 回归率攀升  │          │              │          │              │
│ • AI 代码质量 │          │ 热点模块识别  │          │ 输出：        │
│   投诉        │          │              │          │ • 框架选定    │
│ • 合规压力    │          │ 依赖图扫描    │          │ • 组合方案    │
│ • 管理层推动  │          │              │          │ • 预期投入    │
└──────────────┘          └──────────────┘          └──────────────┘
                                                         │
                          ┌──────────────────────────────┘
                          ▼
4. 冷启动                  5. 日常运营                 6. 度量与调整
┌──────────────┐          ┌──────────────┐          ┌──────────────┐
│ Harness 建设  │          │ 变更工作流：   │          │ 四维度量：    │
│ • AGENTS.md   │          │ 发现需求      │          │ • Drift Rate │
│ • Linter 规则 │          │   ↓           │          │ • Regression │
│ • 特征表述测试│───────→  │ 写 Change Spec│───────→  │ • Time-Merge │
│              │          │   ↓           │          │ • Spec Cover │
│ SDD 试点      │          │ AI 生成代码   │          │              │
│ • 初始规范    │          │   ↓           │          │ 季度评估：    │
│ • 首轮 Delta  │          │ 双重验证      │          │ 八维矩阵重评 │
│ • 度量基线    │          │ (spec + test) │          │ 框架组合调整  │
│              │          │   ↓           │          │ ROI 报告     │
│              │          │ Drift 检测    │          │              │
│              │          │   ↓           │          │ 决策点：      │
│              │          │ 合并/部署     │          │ • 扩展范围？  │
│              │          │   ↓           │          │ • 换框架？    │
│              │          │ 规范归档更新   │          │ • 加重验证？  │
└──────────────┘          └──────────────┘          └──────────────┘
                                                         │
                          ┌──────────────────────────────┘
                          ▼
7. 成熟与演进
┌──────────────────────────────────────────────────────────────┐
│ 稳态标志：                                                    │
│ • Spec Coverage ≥60% 活跃模块                                │
│ • Drift 检测自动化（CI 门控）                                 │
│ • 规范维护仪式化（周审查 + 30 天退役）                         │
│ • 团队自发维护规范（非外部强制）                               │
│                                                               │
│ 演进方向：                                                    │
│ • 新建模块尝试 Spec-as-source                                │
│ • GraphRAG 持续扩展覆盖                                      │
│ • AI Agent 自主度逐步提升（在验证充分的前提下）                │
│ • 组织级 SDD 标准化（跨团队统一框架与度量）                    │
└──────────────────────────────────────────────────────────────┘
```

### 5.2 日常变更的微循环

放大「日常运营」中的单次变更工作流：

```
    ┌──────────────────────────────────────────────────┐
    │              单次变更微循环                        │
    └──────────────────────────────────────────────────┘

    需求/Bug ──→ 理解上下文 ──→ 写 Change Spec ──→ 审查 Spec
                  │                │                    │
                  │ GraphRAG       │ 四要素：            │ Tech Lead
                  │ 爆炸半径分析    │ • 当前行为          │ 或团队审查
                  │                │ • 目标行为          │
                  │                │ • 不变量            │
                  │                │ • 范围边界          │
                  │                │                    │
                  ▼                ▼                    ▼
              AI 生成代码 ←── Spec 指导 ←── 审查通过
                  │
                  ├──→ 自动验证
                  │      ├─ 单元/集成测试通过？
                  │      ├─ Linter 通过？
                  │      ├─ Characterization Tests 通过？
                  │      └─ Traycer Drift 检测通过？
                  │
                  ├── 失败 → 回到 AI 生成（Harness 背压）
                  │
                  └── 全部通过 → 人工审查 → 合并 → 更新 specs/
```

> Augment Code 的变更级规范四要素来源：[enterprise-augmentcode-brownfield-sdd.md](../reference/enterprise-augmentcode-brownfield-sdd.md)

---

## 六、框架总表（终版）

综合全系列分析，更新框架对比表如下：

| 维度 | Spec Kit | OpenSpec | BMAD-METHOD | Traycer | Tessl |
|------|----------|---------|-------------|---------|-------|
| **核心范式** | 宪章 + 阶段门控 | 轻量增量，变更隔离 | 多智能体流水线 | 内外循环分离 | 规范原生 |
| **棕地适用度** | ★★★★ 高合规场景 | ★★★★★ 最低摩擦入门 | ★★★ 重大重构/迁移 | ★★★★ 持续验证 | ★★ 仅新模块可行 |
| **冷启动成本** | 高（宪章+流程设计） | 低（目录初始化即可） | 中（扫描+校准） | 中（配置 drift 规则） | 高（逆向规范生成） |
| **日常维护税** | 中-高（多文件审查） | 低（Delta 粒度小） | 低-中（按需启动） | 低（自动化为主） | 高（规范即源码） |
| **修改问题** | 弱（重流程不适合小修） | 强（专为修改设计） | 中（分流机制缓解） | N/A（验证层） | 弱（重新生成全部） |
| **组合角色** | 宪章/合规层 | 日常变更层 | 规划/架构层 | 验证/守护层 | 新模块实验层 |
| **Fowler 批评** | Markdown 过载 | 未评测 | 未评测 | 未评测 | MDD 前车之鉴 |
| **GitHub Stars** | ~72K (spec-kit) | ~4.1K | ~19.1K | N/A (商业) | N/A (私测) |
| **成熟度目标** | Spec-first/Anchored | Spec-anchored | Spec-anchored | 验证层 | Spec-as-source |

> 框架详细分析见各深挖篇：02（Spec Kit）、03（OpenSpec）、04（BMAD）、05（Traycer/Tessl）

---

## 七、管理层叙事：如何向上汇报

### 7.1 一页纸汇报模板

```
┌────────────────────────────────────────────────────┐
│              棕地 AI 改造 — 执行摘要                  │
├────────────────────────────────────────────────────┤
│ 背景：                                              │
│ • 系统年龄 XX 年，XX 万行代码，测试覆盖 XX%         │
│ • 当前 AI 辅助编码回归率 XX%（行业基线 25%+）        │
│ • 每月 XX 起与 AI 代码关联的生产事故                  │
├────────────────────────────────────────────────────┤
│ 方案：                                              │
│ • 引入规范驱动开发（SDD）框架约束 AI 行为            │
│ • 12 个月分三阶段推进（评估→扩展→规模化）            │
│ • 不是「重写一切」而是「渐进有序」                    │
├────────────────────────────────────────────────────┤
│ 预期收益（基于行业实证数据）：                        │
│ • 回归率下降（01-deepdive：每周10分钟审查→-71%错误） │
│ • 安全缺陷下降（宪章式SDD：-73% 新安全缺陷叙事）     │
│ • 交付速度提升（Altimi 案例：15→8 Sprint，+47%）    │
│ • 审计可追溯性（每次变更有规范记录）                  │
├────────────────────────────────────────────────────┤
│ 投入：                                              │
│ • Phase 1（3月）：1 Tech Lead 50% + 团队学习曲线     │
│ • Phase 2（3月）：规范维护约占变更工时 10-15%         │
│ • Phase 3（6月）：CI 集成 + 度量体系建设             │
├────────────────────────────────────────────────────┤
│ 风险：                                              │
│ • 规范腐化（对策：仪式化审查 + 自动退役）             │
│ • 团队抵触（对策：先撞墙再引 SDD，非强制推行）        │
│ • 框架不成熟（对策：从最轻量的 OpenSpec 起步）        │
└────────────────────────────────────────────────────┘
```

### 7.2 ROI 证据链

| 来源 | 场景 | 关键数据 |
|------|------|---------|
| Microsoft dotnet/runtime | CCA 七库现代化 | 2963 PR，68.6% 合并率，净增 27.1 万行审查后代码 |
| Altimi | .NET 升级 | 15 → 8 Sprint，生产力 +47% |
| Thoughtworks | Angular→React 迁移 | 原估 6 月→实际 6 周（工作量 20%） |
| METR | 开源库维护 | 246 任务双盲：+55% 速度 |
| 宪章式 SDD 实验 | 银行微服务 | 安全缺陷相对自由生成 −73%（叙事） |
| 每周规范审查 | 实证团队 | 「错误上下文」错误 −71%，范围蔓延 4/月→0 |

> 详细数据见 `framework/digested_all/06-实证ROI总结与角色展望.md`
> 管理层视角见 `intro/digested_managment/01-导读与棕地改造的经济学心智.md`

---

## 八、开放问题与研究边界

1. **框架间互操作标准**：bmalph 验证了 BMAD+Ralph 的组合，但框架间缺乏标准化接口。未来是否会出现「SDD 框架协议」类似于 MCP（Model Context Protocol）？

2. **棕地 SDD 的量化 ROI**：目前最可靠的数据来自非 SDD 的 AI 辅助现代化（Microsoft CCA、Thoughtworks 迁移等）。**专门针对 SDD 在棕地中的 ROI 对照实验**尚不存在。

3. **Spec-as-source 的棕地极限**：Fowler 的 MDD 类比警示值得重视。Tessl 的 Spec-as-source 在棕地中的可行边界仍未被实证划定——20 年历史、数百外部集成的系统能否走这条路？

4. **规范生成的质量保证**：用 AI 从现有代码逆向生成初始规范时，如何验证规范的完整性和正确性？特别是隐式行为契约和未文档化的业务规则。

5. **组织阻力的系统性解法**：本文聚焦技术选型，但 `intro/digested_managment/03` 揭示的文化摩擦（资深人员失控感、虚荣指标惯性）可能是更大的障碍。技术框架再完美，组织不配合则一切空转。

6. **度量归因问题**：当团队同时改善了测试覆盖、引入了 SDD、升级了 CI 流程时，如何将回归率下降归因到具体因素？缺乏隔离实验设计。

7. **路线图的团队规模适配**：本文路线图假设 5-15 人团队。对于 50+ 人的大型团队或 2-3 人的小团队，阶段划分和时间线需要怎样调整？

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | Martin Fowler, "Understanding SDD: Kiro, spec-kit, and Tessl" | KOL | [kol-fowler-sdd-3-tools.md](../reference/kol-fowler-sdd-3-tools.md) |
| 2 | Vishal Mysore, "SDD: A Map of 30+ Agentic Coding Frameworks" | KOL | [kol-mysore-30-framework-map.md](../reference/kol-mysore-30-framework-map.md) |
| 3 | Augment Code, "SDD for Brownfield Codebases" | 企业 | [enterprise-augmentcode-brownfield-sdd.md](../reference/enterprise-augmentcode-brownfield-sdd.md) |
| 4 | bmalph (BMAD + Ralph hybrid) | 社区 | [community-bmalph-bmad-ralph-hybrid.md](../reference/community-bmalph-bmad-ralph-hybrid.md) |
| 5 | Cameron Sjo, "spec-compare" 12 框架对比 | 研究 | [research-spec-compare-cameronsjo.md](../reference/research-spec-compare-cameronsjo.md) |
| 6 | Redreamality, "BMAD vs spec-kit vs OpenSpec vs PromptX" | 研究 | [research-redreamality-sdd-framework-comparison.md](../reference/research-redreamality-sdd-framework-comparison.md) |
| 7 | SoftwareSeni, "90-Day AI Modernisation Playbook" | 企业 | [enterprise-softwareseni-90day-playbook.md](../reference/enterprise-softwareseni-90day-playbook.md) |
| 8 | Martin Fowler, "Harness Engineering" | KOL | [kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md) |
| 9 | Addy Osmani, "Spec-Before-Code & AGENTS.md" | KOL | [kol-osmani-spec-before-code-agents-md.md](../reference/kol-osmani-spec-before-code-agents-md.md) |
| 10 | Spec Rot 与维护成本 | 综合 | [paper-spec-rot-maintenance-cost.md](../reference/paper-spec-rot-maintenance-cost.md) |
| 11 | Thoughtworks Legacy Modernization | 企业 | [enterprise-thoughtworks-legacy-modernization-ai.md](../reference/enterprise-thoughtworks-legacy-modernization-ai.md) |
| 12 | Altimi, "AI-Powered Legacy Modernization Playbook" | 企业 | https://altimi.com/insights/the-ai-powered-legacy-modernization-playbook |
| 13 | Microsoft dotnet/runtime CCA | 企业 | https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/ |
| 14 | METR AI Productivity Study | 学术 | https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ |
| 15 | Geoffrey Huntley, Ralph Wiggum Loop | KOL | [kol-huntley-ralph-wiggum-loop.md](../reference/kol-huntley-ralph-wiggum-loop.md) |
| 16 | Michael Feathers, Legacy Code Definition | KOL | [kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md) |

### 交叉参考（本项目内）

| 文件 | 互补内容 |
|------|---------|
| `intro/digested_technology/02-Harness治理与自动化背压.md` | Harness 工程详解 |
| `intro/digested_technology/05-代码知识图谱与GraphRAG.md` | GraphRAG 与爆炸半径分析 |
| `intro/digested_managment/01-导读与棕地改造的经济学心智.md` | 管理层 ROI 心智模型 |
| `intro/digested_managment/03-文化摩擦：失控感、策略护栏与虚荣指标.md` | 组织阻力与度量陷阱 |
| `framework/digested_all/04-业务逻辑保全：逆向提取与防御性上下文.md` | 冷启动前的逆向提取 |
| `framework/digested_all/05-业务逻辑保全：对抗式测试与影子双轨.md` | 影子测试与金丝雀部署 |
| `framework/digested_all/06-实证ROI总结与角色展望.md` | ROI 量化案例汇总 |
