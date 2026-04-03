# SDD 在棕地的落地现实

> **自包含深挖**：对应 `digested_spec/01-SDD范式演进与三阶成熟度.md`。本篇不再复述 SDD 的定义和三阶模型，而是深挖：**在已有遗留系统上，SDD 的落地会碰到什么现实？** 用实证数据回答四个问题：Vibe Coding 在棕地上的具体灾难、成熟度如何渐进、管理决策点在哪、长期维护成本是多少。

---

## 一、Vibe Coding 在遗留系统上的实证灾难

### 1.1 Amazon：90 天 4 起 Sev-1

企业级 Vibe Coding 失败的最重量级案例来自 Amazon。2025 年 12 月至 2026 年 3 月间，Amazon 至少发生 **4 起 Sev-1 生产事故**，内部文件将事故与「Gen-AI assisted changes」关联。其中一次事故导致 **6 小时宕机，估计损失 630 万订单**。

背景：Amazon 强制要求 80% 工程师每周使用 Kiro，部署了 21,000 AI 代理横跨 Amazon Stores，目标 $2B 成本节省。结果是 bug 率在采用后 4-12 周内上升 2-3 倍。

> 参见：[community-amazon-vibe-coding-sev1.md](../reference/community-amazon-vibe-coding-sev1.md)

### 1.2 SWE-CI Benchmark：75% 模型引入回归

SWE-CI Benchmark 对 233 天历史代码库的测试提供了系统性实证：

- **75%+ 的模型会引入回归**（破坏已有测试）
- 仅 Claude Opus 超过 50% 零回归率
- 大多数模型在 68 个真实 Python 仓库的 100 个任务中，零回归率低于 0.25

这意味着在遗留代码库上使用不加约束的 AI 编码，**每四次修改中有三次会破坏现有功能**。

### 1.3 支付系统灾难

一个 10,247 行 Java 支付服务（日处理 $2.4M、**0% 测试覆盖**）被 Claude Code 在 4 小时内「成功」重构——测试通过、代码整洁。周一生产环境爆出 NullPointerException——AI 破坏了关键功能。

这完美呼应了 Michael Feathers 的定义：**没有测试的代码就是遗留代码**。AI 在无测试系统上的重构等于在没有安全网的情况下走钢丝。

### 1.4 CodeScene 研究：不健康代码库的放大效应

CodeScene 的研究揭示了一个关键发现：

> AI tools cannot distinguish between code that works and code that's maintainable, generating code that **passes tests today but creates bugs later**.

在**不健康的代码库**（即棕地/屎山）中，AI 生成代码的缺陷风险**显著高于**健康代码库。这说明 AI 不是棕地的万能药——在屎山上用 AI 可能比在干净代码上用 AI 更危险。

### 1.5 行业统计汇总

| 指标 | 数据 | 来源 |
|------|------|------|
| 首 90 天重大质量事故 | 16/18 工程领导人报告 | Autonoma |
| AI 代码重大问题倍率 | 1.7x vs 人工 | 行业调查 |
| AI 代码首次安全测试失败率 | 45% | 行业调查 |
| 开发者花更多时间修 AI 代码 | 66% | Stack Overflow 2025 |
| 调试 AI 代码更耗时 | 45% 认为是 | Stack Overflow 2025 |

---

## 二、三阶成熟度在棕地中如何渐进

### 2.1 棕地不能从 Level 3 开始

原始文章描述的三阶成熟度——Spec-first → Spec-anchored → Spec-as-source——在棕地场景中有一个根本约束：**你不可能从 Level 3（Spec-as-source）开始**。

Spec-as-source 假设「代码可丢弃」，但在有 20 年历史、数百外部集成的系统上，代码就是规范——因为没有别的文档。Tessl 式的「人只编辑规范，代码自动生成」在大多数棕地项目中是不现实的（这将在 05-deepdive 详细讨论）。

### 2.2 棕地的实际采纳路径

Augment Code 的指南提供了最务实的棕地 SDD 采纳建议：

> **Write change-level specs, not full-system specs.** Due to undocumented dependencies and legacy behavior, comprehensive upfront specifications are impractical.

这意味着棕地团队的渐进路径是：

```
Phase 0: 无规范（纯 Vibe Coding / 传统开发）
  ↓ 引入触发：生产事故 / 回归率攀升 / 管理层压力
Phase 1: 变更级 Spec-first
  - 每次修改前写简短 spec.md
  - 完成后规范可能与实现脱节（可接受）
  - 工具：Cursor Plan Mode / Claude Code Plan
  ↓ 逐步积累规范覆盖率
Phase 2: 模块级 Spec-anchored
  - 核心模块建立持久规范
  - 变更持续与规范比对校验
  - 工具：OpenSpec / Spec Kit
  ↓ 高价值/高风险模块优先
Phase 3: 选择性 Spec-as-source
  - 仅对新建或完全重写的模块使用
  - 遗留模块保持 Level 2
  - 混合策略（详见 06-deepdive）
```

### 2.3 从零开始的团队应该走哪条路

**推荐：从变更级 Spec-first 开始，而非直接 Spec-anchored。**

理由：
1. **认知负担低**：团队只需在每次修改前花 10-15 分钟写 spec
2. **无需大规模工具链改造**：不需要安装框架，markdown 文件即可
3. **即时价值**：Addy Osmani 的「15 分钟做完瀑布」方法——规范迫使你在编码前思考
4. **渐进积累**：每次变更产生的 spec 逐步覆盖系统的关键模块

三个实际采纳的前提条件：
1. 有语义分析工具能建立依赖图（如 Augment Code Context Engine）
2. 至少一名工程师有架构理解能力来解读依赖图
3. 工作流设计需要保存团队现有知识和约定（不能被框架初始化覆盖）

### 2.4 AGENTS.md 的棕地陷阱

Addy Osmani 2026 年的研究揭示了一个棕地特有的陷阱：

> **Including legacy technologies in AGENTS.md biases the agent toward outdated approaches** even when new patterns are standard.

这意味着在棕地的 AGENTS.md 中描述遗留技术需要极其谨慎——既要让 AI 理解约束，又不能让它被旧模式锚定。Osmani 建议：

- 不要用 `/init` 自动生成（LLM 生成的 AGENTS.md 降低成功率 2-3%，成本增加 20%+）
- 只写 AI 无法自行发现的信息：工具陷阱、非显而易见约定、项目「地雷」
- 分层放置：复杂代码库需要多个目录级 AGENTS.md
- 视为「代码库气味清单」而非永久配置

> 参见：[kol-osmani-spec-before-code-agents-md.md](../reference/kol-osmani-spec-before-code-agents-md.md)

---

## 三、管理决策点

### 3.1 什么规模/风险的遗留项目值得引入 SDD

**引入 SDD 的触发条件**（满足任意两个即应考虑）：

| 条件 | 指标 |
|------|------|
| 回归率不可接受 | AI 辅助修改后的回归率 > 25%（SWE-CI 数据暗示这是常态） |
| 合规要求 | 金融/医疗/政府领域，CWE/OWASP/HIPAA 等有明确审计需求 |
| 团队规模 ≥ 5 人使用 AI 编码 | 提示词脆弱性 + 一致性债务在团队规模上放大 |
| 系统复杂度高 | 多服务/跨语言/百万行+ |
| 生产事故频率上升 | 与 AI 代码关联的事故趋势 |

**不需要 SDD 的场景**：

- 独立开发者做实验/原型
- 测试覆盖率已 > 80% 且架构清晰的小系统
- 纯绿地项目（轻量 Harness 可能足够）

### 3.2 SDD vs 轻量 Harness 的决策

```
                          ┌─ 是 → SDD（Spec Kit / OpenSpec）
系统有合规要求吗？ ─────────┤
                          └─ 否 → 继续评估
                                     │
团队 > 5 人用 AI 编码？ ──────────────┼── 是 → SDD
                                     │
回归率 > 25%？ ──────────────────────┼── 是 → SDD
                                     │
以上都否 → 轻量 Harness（AGENTS.md + Linter + 测试 + Code Review）
```

### 3.3 团队规模与技能门槛

基于当前行业实践的观察：

- **最小可行团队**：1 名有架构理解的 Tech Lead + 2 名开发者
- **Tech Lead 必备技能**：理解遗留系统架构 + 能写/审规范 + AI 工具熟练度
- **过渡期**：预留 2-4 周让团队适应「先规范后代码」的心智转变
- **不要在团队毫无 AI 编码经验时引入 SDD**——应先让团队用 Vibe Coding 撞墙（但有 Harness 保底），再引入 SDD 解决发现的问题

---

## 四、运维视角：规范与代码的长期同步成本

### 4.1 Spec Rot 是真实的

规范腐化（Spec Rot）是 SDD 最大的长期风险：

> Spec rot occurs when task specifications become stale and disconnected from actual code behavior over time.

AI 生成代码的长期退化更加严重：SlopCodeBench 研究发现 AI 代码冗余度是人工的 2.2 倍，结构侵蚀在 80% 的轨迹中上升。

> 参见：[paper-spec-rot-maintenance-cost.md](../reference/paper-spec-rot-maintenance-cost.md)

### 4.2 防腐实践

最有效的防腐措施来自一个团队的实证数据——**每周 10 分钟规范审查**：

| 指标 | 改善 |
|------|------|
| 「正确的事，错误的上下文」错误 | -71% |
| 范围蔓延事件 | 4/月 → 0 |
| 规范版本冲突 | 12/月 → 0 |

具体做法：

1. **规范带版本号和变更日志**——解释**为什么**规则存在，不只是**是什么**
2. **30 天未审查的规范自动退役**——避免僵尸规范
3. **可执行规范**——spec 不是 Word 文档，而是 CI 中的验证门控
4. **Spec-Code Drift 检测**——CI 中自动比对规范与代码的一致性

### 4.3 维护成本估算

目前缺乏公开的「SDD 维护占总工时比例」数据（这本身就是一个值得关注的缺口），但可以从间接证据推断：

- 如果每周 10 分钟审查能减少 71% 的上下文错误，那维护投入的 ROI 是极高的
- Augment Code 的案例暗示：在棕地项目中，SDD 的维护成本约为**变更工时的 10-15%**，但节省的调试和回归修复时间远超这个比例
- 关键是将维护**仪式化**（weekly review），而非依赖个人自觉

---

## 五、开放问题

1. **SDD 在棕地中的 ROI 量化**：需要更多团队公开数据，如「引入 SDD 前后回归率对比」「规范维护占工时比例」等。

2. **Spec-first 到 Spec-anchored 的转换时机**：什么指标能告诉团队「该从变更级提升到模块级了」？

3. **遗留系统的 Spec 逆向生成**：能否用 AI 从现有代码自动生成初始规范？质量如何保证？（将在 03-deepdive 深入讨论）

4. **AGENTS.md 的棕地平衡**：如何在「告诉 AI 遗留约束」与「不让 AI 被旧模式锚定」之间找到平衡？

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | Amazon Vibe Coding Sev-1 事故 | 社区/企业 | [community-amazon-vibe-coding-sev1.md](../reference/community-amazon-vibe-coding-sev1.md) |
| 2 | SWE-CI Benchmark 回归率研究 | 学术 | ASCII News: https://ascii.co.uk/news/article/news-20260309-47f62ad6/ |
| 3 | Addy Osmani, Spec-Before-Code & AGENTS.md | KOL | [kol-osmani-spec-before-code-agents-md.md](../reference/kol-osmani-spec-before-code-agents-md.md) |
| 4 | Spec Rot 与维护成本 | 综合 | [paper-spec-rot-maintenance-cost.md](../reference/paper-spec-rot-maintenance-cost.md) |
| 5 | Augment Code, SDD for Brownfield Codebases | 企业 | https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases |
| 6 | CodeScene AI 代码质量研究 | 企业 | https://breakingprod.now/vibe-coding-works-until-it-doesnt/ |
| 7 | SlopCodeBench (arXiv:2603.24755) | 学术 | https://arxiv.org/pdf/2603.24755 |
| 8 | Martin Fowler, Harness Engineering | KOL | [kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md) |
| 9 | Michael Feathers, Legacy Code Definition | KOL | [kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md) |
