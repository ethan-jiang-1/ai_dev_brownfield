# 棕地 SDD 的真实代价与务实策略

> **自包含深挖**：对应 `digested_spec/06-SDD批评维护税与敏捷之辩.md`。本篇不再复述 SDD 的优劣泛论，而是**聚焦棕地/遗留系统**，用实证回答五个问题：维护税到底多重？规范腐化如何自动检测？并行试错与严格门控哪个在棕地中有效？同一项目能否分层使用不同 SDD 强度？如何向非技术高管构建 ROI 叙事？

---

## 一、SDD 批评的全景图谱——棕地放大镜

### 1.1 六大批评及其棕地特有的放大效应

SDD 面临的批评来自 Reddit、Hacker News、独立开发者博客和企业技术团队，可归纳为六个层面。**关键在于：每一条批评在棕地中都比在绿地中更严重。**

| # | 批评 | 绿地影响 | 棕地放大效应 |
|---|------|---------|------------|
| 1 | 瀑布/BDUF 倒退 | 增加前期投入但可控 | 棕地无法"从零写规范"——逆向生成规范质量堪忧，正向写规范需要对遗留系统的深度理解 |
| 2 | 维护税 | 规范与代码需同步更新 | 棕地的未文档化隐式耦合使"发现该更新哪些规范"本身就是高成本活动 |
| 3 | 规范腐化 → AI 污染 | 过时规范误导代理 | 棕地已有大量过时文档，SDD 的规范再加一层 → 多源矛盾使代理困惑加倍 |
| 4 | 心流破坏 + 全库扫描 | 中间阶段切换有摩擦 | 百万行+遗留库的上下文索引可能耗时数十分钟，阶段间切换成倍放大 |
| 5 | Token 成本 | 完整流程可达百万级 Token | 棕地需要更多上下文（依赖图、遗留约束）→ Token 成本 2-3 倍于绿地 |
| 6 | Markdown 规范的有损压缩 | 50K tokens → 15K Markdown → 70-90% 执行率 | 棕地的隐式约束更难用 Markdown 表达，执行率可能更低 |

### 1.2 瀑布/BDUF 指控的精确回应

**批评原文（代表性声音）**：

Marmelab 的 François Zaninotto（react-admin 作者）是最尖锐的批评者：

> SDD seems born from the minds of CS graduates who know their project management textbooks by heart and dream of removing developers from the loop.

Reddit r/ChatGPTCoding 上甚至有帖子直呼 SDD 是"技术自慰"（technical masturbation）。

> 参见：[critique-marmelab-sdd-waterfall.md](../reference/critique-marmelab-sdd-waterfall.md)、[community-reddit-hn-sdd-criticism.md](../reference/community-reddit-hn-sdd-criticism.md)

**Thoughtworks 的回应**（Liu Shangqi，Thoughtworks APAC 技术总监）：

> The problem with traditional waterfall development is its excessively long feedback cycles... The problems we currently encounter with AI coding are different — they stem from the fact that vibe coding is too fast, spontaneous and haphazard.

Liu 的核心论点：SDD 提供的是比纯 vibe coding **更短、更有效**的反馈循环，而非像瀑布那样制造巨大反馈循环。问题不在于"先想后做"，而在于想多少、怎么想。

> 参见：[enterprise-thoughtworks-sdd-unpacking.md](../reference/enterprise-thoughtworks-sdd-unpacking.md)

**棕地特定回应**：棕地中 BDUF 指控其实更弱——因为棕地团队**不是**要从零设计系统，而是要在修改前理解**已有系统的行为**。Augment Code 的指南明确建议棕地团队写**变更级规范**而非全系统规范：

> Write change-level specs, not full-system specs. Due to undocumented dependencies and legacy behavior, comprehensive upfront specifications are impractical.

这不是 Big Design Up Front——这是 **Targeted Understanding Before Change**。

### 1.3 Markdown 规范的"有损压缩"问题

Sibylline Software 的分析提供了最精确的技术批评：

> They'll burn 50,000 tokens eliciting precise requirements from you, which they'll turn around and lossily summarize in 15,000 tokens worth of markdown. Even if you spend the time thoroughly reviewing and correcting the spec, when they actually implement it, agents will typically only do 80-90% of what they were instructed to do, and you can't tell what's missing until you actually QA the software.

Marmelab 给出了具体案例：一个开发者想在时间追踪应用中**显示当前日期**，Spec Kit 生成了 **8 个文件、1,300 行**规范文本。

> 参见：[critique-sibylline-sdd-problems.md](../reference/critique-sibylline-sdd-problems.md)

**棕地中的加剧**：棕地系统的隐式耦合、未文档化的业务规则、历史上下文丧失——这些是 Markdown 最难表达的信息类型。Isoform.ai 的批评直指要害：

> Specs are used to describe what a system should do, but they can't explain why it works that way. And the "why" carries the real context.

> 参见：[critique-isoform-sdd-limits.md](../reference/critique-isoform-sdd-limits.md)

---

## 二、维护税的量化——数据、推断与诚实的缺口

### 2.1 现状：无团队公开发布"SDD 维护占总工时百分比"数据

**这是本篇研究中最重要的发现之一：截至 2026 年 4 月，没有任何团队公开发布过"引入 SDD 后规范维护占总工时百分之几"的量化数据。**

这一缺口本身就值得深思：
- SDD 框架（Spec Kit 72K+ stars、OpenSpec、Kiro、BMAD 37K+ stars）已有数万用户
- 但没有人发布过维护成本的时间追踪数据
- 连 Thoughtworks 这种以数据驱动著称的机构，也只在文章中做定性讨论

可能的原因：
1. SDD 还太新（大规模采纳从 2025 年中开始），维护数据需要 6-12 个月积累
2. 团队不愿公开可能被解读为"SDD 失败"的数据
3. 维护成本难以从日常开发工作中精确分离

### 2.2 间接证据链

虽然没有直接数据，但可以从多个间接来源构建推断：

**来源 1：01-deepdive 中的"每周 10 分钟审查"数据**

一个团队的实证数据表明，每周 10 分钟规范审查能实现：
- "正确的事、错误的上下文"错误 **-71%**
- 范围蔓延事件 4/月 → 0
- 规范版本冲突 12/月 → 0

如果以 40 小时/周的工作时间计算，10 分钟/周 = 总工时的 **0.4%**。即使加上审查前的准备和后续更新，估计在 **1-3%** 的范围。

> 参见：[paper-spec-rot-maintenance-cost.md](../reference/paper-spec-rot-maintenance-cost.md)

**来源 2：Augment Code 的棕地指南暗示**

Augment Code 的棕地 SDD 指南暗示：在棕地项目中，SDD 的维护成本约为**变更工时的 10-15%**。但这不是直接测量，而是基于"写变更级规范 + 实现后回更新"的工作流估算。

**来源 3：Fabián Silva Ortiz 的四路对照实验**

Silva 的实验虽然是绿地场景，但提供了最具体的"SDD 额外开销"数据：

| 方法 | 总耗时 | 倍率 vs Vibecoding |
|------|--------|------------------|
| Vibecoding | ~3 分钟 | 1x |
| OpenSpec | 数分钟 | ~2x |
| Spec Kit | ~18 分钟 | ~6x |
| Kiro | ~75 分钟 | ~25x |

但 Silva 发现：**Spec Kit 虽然耗时 6 倍，但交付了 38 个测试、OpenAPI 契约、关联 ID 过滤器、Dockerfile、数据库迁移——没有高级开发者会反对的代码**。Vibecoding 的 3 分钟产出没有测试、没有 service 层、没有标准错误格式。

> 参见：[experiment-silva-api-four-ways.md](../reference/experiment-silva-api-four-ways.md)

**来源 4：AI 技术债复合循环的间接成本**

Augment Code 综合 He et al.（MSR 2026）等研究构建了一个关键论点：

> The first month feels electric: features ship in hours instead of days. By month three, every change breaks something unexpected. By month six, the team is slower than before adopting AI tooling.

量化数据：
- AI 采纳后代码复杂度增加 **41%**（He et al., 806 仓库准实验）
- 静态分析警告增加 **30%**
- **66%** 开发者花更多时间修复 AI 代码（Stack Overflow 2025, n=49,000+）
- 代码审查者 1 小时审 500 行 vs 代理 10 分钟产 1,500 行 → **18x 生成-审查失配**

如果 SDD 的维护税是 10-15%，但避免的调试/回归修复成本是 41% 的复杂度增长和 66% 的额外修复时间——**ROI 算术是清楚的**。

> 参见：[enterprise-augmentcode-ai-debt-compounds.md](../reference/enterprise-augmentcode-ai-debt-compounds.md)

### 2.3 棕地维护税估算模型（基于间接证据的推断）

```
棕地 SDD 维护税（总工时占比估算）
├─ 变更级规范编写：5-10%（每次修改前 10-15 分钟）
├─ 实现后规范回更新：3-5%（发现偏离后修正规范）
├─ 每周规范审查：0.4-1%（10 分钟/周）
├─ 规范-代码漂移 CI 响应：1-3%（修复 CI 标记的漂移）
└─ 总计估算：~10-20% 的变更工时

对比：无 SDD 的隐性成本
├─ AI 代码调试额外时间：+45%（Stack Overflow 2025）
├─ 回归修复：回归率 25-75%（SWE-CI Benchmark）
├─ 上下文重建（无规范时新人理解遗留系统）：无数据但公认高
└─ 总计：远 > 20%
```

**⚠️ 重要声明**：以上是基于间接证据的推断，不是实测数据。这是一个值得学术或行业研究填补的重要缺口。

---

## 三、规范腐化的检测与自愈——CI 中的实操方案

### 3.1 规范腐化为何在棕地中更致命

Augment Code 的 Amelia Wattenberger 精确表达了核心风险：

> A stale design doc misleads the next engineer who happens to read it. A stale spec misleads agents that don't know any better. They'll execute a plan that no longer matches reality, confidently, and they won't flag that anything is wrong.

传统文档腐化只误导人；SDD 的规范腐化还**误导 AI 代理**。在棕地中，这个风险被三重放大：

1. **多源矛盾**：遗留系统已有过时的 README、Wiki、注释。SDD 规范再加一层 → 代理面对多个矛盾的"真相源"
2. **未文档化行为**：棕地有大量"代码就是规范"的行为——任何文字规范都可能与实际运行行为不符
3. **变更频率**：生产系统的紧急修复（hotfix）经常绕过规范更新流程

### 3.2 开源漂移检测工具全景

2025-2026 年出现了一批专门检测代码-规范漂移的开源工具，可直接集成到 CI 中：

#### Drift（Fiberplane）— AST 指纹绑定

**原理**：使用 tree-sitter 解析代码的 AST（抽象语法树），生成 XxHash3 哈希指纹，将规范锚定到特定代码符号（函数、类、类型）。

**工作流**：
```bash
# 1. 锚定：将规范绑定到代码符号
drift link docs/auth-spec.md --to src/auth/login.ts#authenticateUser

# 2. CI 检测：当绑定的代码 AST 变化时标记规范过时
drift check  # 返回 STALE 或 OK
# 退出码 1 = 有过时规范 → 可配置为阻断合并
```

**棕地优势**：
- **渐进式锚定**：不需要全库覆盖，只锚定你关心的核心符号
- **AST 感知**：代码格式化不触发误报，只有语义变化才标记
- **支持 6 种语言**：TypeScript, Python, Rust, Go, Zig, Java
- **代理集成**：可与 Claude Code / Codex 配合，代理改代码时自动更新规范锚点

> 参见：Fiberplane 博客 https://fiberplane.com/blog/drift-documentation-linter/

#### DriftLint — API 规范专用

**原理**：静态分析比对代码实现与 OpenAPI 3.0+ 规范定义。

**检测内容**：
- 缺失路由（代码中有但规范无）
- 僵尸路由（规范中有但代码已删）
- 查询参数/请求体/HTTP 方法不匹配

**棕地适用场景**：已有 OpenAPI 契约的微服务遗留系统。

#### SpecSync — 双向验证

**原理**：Rust 实现的 CLI，支持 9 种语言的双向规范-代码验证。

**关键能力**：不仅检测"代码变了但规范没更新"，还检测"规范存在但代码已删"的**僵尸规范**——这在棕地中非常常见。

> 参见：[tool-drift-detection-ci-landscape.md](../reference/tool-drift-detection-ci-landscape.md)

### 3.3 棕地中的渐进式漂移检测策略

**不要试图一次性全库锚定**。推荐的渐进路径：

```
Phase 0: 无漂移检测
  ↓ 引入触发：首次因规范过时导致 AI 生成错误代码
Phase 1: 核心模块警告模式
  - 选择 3-5 个最关键的模块
  - drift link 锚定关键函数/类
  - CI 中 drift check 输出为 WARNING（不阻断）
  - 目的：让团队看到漂移数据，建立感知
  ↓ 2-4 周后评估漂移频率和影响
Phase 2: 核心模块阻断模式
  - 同 Phase 1 的模块，drift check 改为阻断合并
  - 团队必须在 PR 中修复过时规范
  - 引入 drift link --auto 与编码代理配合
  ↓ 逐步扩展到更多模块
Phase 3: 全库覆盖 + 自动修复
  - 关键模块：阻断模式 + 代理自动更新规范
  - 边缘模块：警告模式
  - 定期（月度）清理僵尸规范
```

### 3.4 自愈模式：代理驱动的规范更新

Augment Code 提出了"自维护规范"（living spec）的具体机制：

> The spec isn't a human artifact or an agent artifact. Both sides read from it and write to it.

工作流中代理的职责：
1. 执行任务时，将发现写回规范："Found an existing auth context, so I wired into that instead of creating a new one."
2. 发现约束偏离时更新规范："API doesn't support pagination the way the ticket assumed"
3. 人可随时暂停、重写规范部分，代理从新状态恢复

**棕地中的具体实现**：
```yaml
# CI 工作流示例（概念性）
on: pull_request
jobs:
  spec-drift-check:
    steps:
      - run: drift check
        continue-on-error: true
      - if: failure()
        run: |
          # 调用编码代理更新过时规范
          claude-code "Update specs marked STALE by drift check.
          Read the changed code, understand the new behavior,
          update the spec to reflect reality.
          Do NOT change the code."
      - run: drift check  # 再次检查
```

> 参见：[critique-augmentcode-sdd-gets-wrong.md](../reference/critique-augmentcode-sdd-gets-wrong.md)

---

## 四、并行试错 vs 严格门控——棕地中的路径选择

### 4.1 两种哲学的本质分歧

**严格门控（SDD 路线）**：先规范、后生成，每一步都有人类检查点。

**并行试错（Brute-force 路线）**：算力便宜则并行大量代理、弱提示快速试错，人只做评审合并最优分支。

这两种路线在棕地中的表现有一个关键的不对称性：

### 4.2 Augment Code 的核心论点：上下文理解 > 协调策略

Augment Code 在"Agentic Swarm vs Spec-Driven Coding"一文中提出了一个关键发现：

> The fundamental debate between multi-agent and spec-driven approaches misses the crucial issue: **codebase comprehension matters more than either coordination method.** Perfect agent coordination accelerates failure when agents lack architectural understanding of existing systems.

棕地示例：在用户注册中添加邮件验证——听起来简单，但当服务分散在多个数据库、微服务和埋藏的业务逻辑中时，无论是完美的规范还是完美的并行协调，如果 AI 不理解"改 Service A 会破坏 Service B"，都会导致灾难。

### 4.3 对照实验：缺乏严格 A/B 但有强烈信号

**截至 2026 年 4 月，没有公开发表的棕地环境中"并行试错 vs 严格门控"的对照实验。** 但有强烈的间接信号：

**信号 1：SWE-bench 多代理 vs 单代理**

多代理团队在 SWE-bench Verified 上得分 72.2%，单代理约 65%——提升来自专业化、交叉验证和并行执行。但多代理增加了通信开销、协调复杂度和调试难度。

**信号 2：Fabián Silva 的绿地实验**

四种方法中，Vibecoding（3 分钟）速度最快但**遗漏最多且不透明**；Spec Kit（18 分钟）速度最慢但交付质量最高且所有决策透明可审计。

**信号 3：Amazon 的大规模并行代理灾难**

Amazon 部署 21,000 AI 代理横跨 Amazon Stores，目标 $2B 成本节省——这是"并行试错"策略在企业规模上的最大实验。结果：90 天内 4 起 Sev-1 生产事故，bug 率在采用后 4-12 周上升 2-3 倍。

> 参见：[community-amazon-vibe-coding-sev1.md](../reference/community-amazon-vibe-coding-sev1.md)

### 4.4 棕地条件下的路径决策矩阵

```
                             ┌── 并行试错更适合
变更是否独立、无交叉依赖？ ──┤
                             └── 否 → 严格门控

                             ┌── 并行试错可行（有安全网）
测试覆盖率 > 60%？ ─────────┤
                             └── 否 → 严格门控（无安全网的试错 = 生产事故）

                             ┌── 严格门控（不可回滚 = 必须首次正确）
系统可回滚吗？ ──────────────┤
                             └── 是 → 并行试错可考虑

                             ┌── 严格门控（合规要求审计轨迹）
有合规要求？ ────────────────┤
                             └── 否 → 继续评估
```

**棕地中的实际答案通常是：混合策略**——对核心/高风险模块用严格门控，对边缘/低风险区域用更快速的试错。

### 4.5 新兴混合路线：SRDD（Spec-Roundtrip Driven Development）

2025 年中出现的 SRDD 试图融合两者优势：
- 从 SDD 继承：架构意图性
- 从代理编码继承：目标驱动自主性
- 核心创新：规范被视为**快照**而非契约，通过规划的再生循环持续更新

SRDD 特别适合多服务系统和需要长期可维护性的棕地项目。

---

## 五、混合策略——同一项目中的分层 SDD 强度

### 5.1 为什么需要分层

棕地系统不是铁板一块。一个典型的 10-30 年遗留系统通常包含：

| 区域 | 特征 | 风险 | 变更频率 |
|------|------|------|---------|
| 核心业务逻辑 | 支付/结算/合规/安全 | 极高 | 低-中 |
| 集成层 | 外部 API 对接、消息队列 | 高 | 中 |
| 数据访问层 | ORM、SQL、缓存 | 中-高 | 低 |
| UI/前端 | 用户界面、报表 | 中 | 高 |
| 工具/脚本 | 运维脚本、数据迁移 | 低 | 高 |
| 新建微服务 | 新拆出的独立服务 | 中 | 极高 |

对所有区域使用相同的 SDD 强度既不经济也不现实。

### 5.2 Spec Kit 棕地扩展提案——来自社区的分层实践

GitHub Spec Kit 的 Issue #1436 提出了 `brownfield-bootstrap` 扩展，其核心设计原则直接体现了分层思想：

- **尊重现有架构**：不强制改进，锁定技术栈为既定事实
- **渐进式工作流集成**：逐步将 SDD 融入已有开发流程
- **多模块支持**：自动识别 Maven/Gradle 多模块项目、Node.js Monorepo、Go Workspace 等

`wcpaxx/spec-kit-brownfield-extensions` 仓库已实现该提案的初始版本，包含：
- **brownfield-skills**：开发者专长生成器
- **brownfield-ears**：EARS 需求转换器（将自然语言需求转为结构化 EARS 格式）

### 5.3 推荐的三层 SDD 强度模型

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 3: 重型 Spec Kit                                      │
│  适用：核心业务逻辑、合规模块、支付/安全                         │
│  内容：宪章 + 完整规范 + 计划 + 任务 + TDD + CI 漂移阻断       │
│  维护：每次变更前写规范、实现后更新、周审查                       │
│  工具：Spec Kit / Kiro + drift check（阻断模式）               │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: 轻型 OpenSpec                                      │
│  适用：集成层、数据访问层、中风险模块                             │
│  内容：变更级 Spec Delta + 设计文档 + 验收场景                  │
│  维护：变更时写 Delta、Archive 后不强制回更新                    │
│  工具：OpenSpec + drift check（警告模式）                       │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Harness Only                                       │
│  适用：UI 变更、工具脚本、低风险边缘模块                         │
│  内容：AGENTS.md + Linter + 测试 + Code Review                │
│  维护：无显式规范维护，依赖测试和代码审查                         │
│  工具：Claude Code Plan Mode / Cursor Plan Mode               │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 分层的判定标准

```
模块评估 → 分配 SDD 层级

                          ┌─ 是 → Layer 3（重型 Spec Kit）
模块涉及合规/支付/安全？ ──┤
                          └─ 否 → 继续评估

                                    ┌─ 是 → Layer 3
模块变更的回归影响范围 > 5 个服务？ ──┤
                                    └─ 否 → 继续评估

                          ┌─ 是 → Layer 2（轻型 OpenSpec）
模块有外部 API 消费者？ ──┤
                          └─ 否 → 继续评估

                          ┌─ 是 → Layer 1 可接受
模块有 > 60% 测试覆盖？ ──┤
                          └─ 否 → 至少 Layer 2（无测试 = 需要规范作安全网）
```

### 5.5 实践中的观察

**截至 2026 年 4 月，没有公开报告的团队声称在同一项目中成功实施了显式分层 SDD 策略。** 但多个迹象表明这是事实上的趋势：

1. **Augment Code 的棕地指南**隐式支持分层——核心模块写详细规范，边缘模块写变更级规范
2. **01-deepdive 中的采纳路径**本身就是一种时间维度的分层——Phase 1 变更级、Phase 2 模块级、Phase 3 选择性 Spec-as-source
3. **Spec Kit brownfield-bootstrap** 扩展的多模块支持暗示了空间维度的分层

**开放问题**：需要有团队公开分享"我们在同一个遗留项目中对支付模块用 Spec Kit、对 UI 用 Harness、效果如何"的实战报告。

---

## 六、SDD 阵营的核心辩护——"治理重于生成"

### 6.1 辩护的逻辑结构

SDD 阵营对所有批评的根本回应可概括为一句话：

**在大型遗留代码库中，修复 AI 自由黑客造成的损害，比维护规范的成本高得多。**

这不是理论论证——有实证支撑：

| 指标 | 数据 | 来源 |
|------|------|------|
| AI 采纳后代码复杂度增长 | +41% | He et al. (MSR 2026) |
| 静态分析警告增长 | +30% | He et al. |
| AI 代码每功能嵌入的未声明假设 | 10-30 个 | Augment Code 综合分析 |
| LLM 在歧义场景下不求澄清直接生成 | 63%+ | 歧义研究 |
| AI PR 需人工修订以符合项目标准 | 45.1% | 567 PR 研究 |
| 开发者花更多时间修 AI 代码 | 66% | Stack Overflow 2025 |
| AI 代码重大问题倍率 vs 人工 | 1.7x | 行业调查 |

### 6.2 "治理"在棕地中的具体含义

**治理不是官僚主义——是控制 AI 熵增的必要摩擦。**

棕地中 AI 熵增的具体表现：
- **假设污染**：AI 在遗留系统中做出 10-30 个未声明假设/功能，每个都可能与遗留行为冲突
- **耦合破坏**：AI 不理解隐式耦合 → 改一处破坏全局
- **风格入侵**：AI 引入与遗留代码库不一致的模式/命名/架构风格
- **依赖膨胀**：声称 3 个依赖，运行时加载 52 个

SDD 的治理层对应：
- **规范层**：显式声明意图，防止假设污染
- **宪章层**：锁定架构约束，防止风格入侵
- **漂移检测层**：CI 自动发现偏离
- **审查层**：人类确认关键决策

### 6.3 Sibylline 的反批评：验证 > 编排

值得注意的是，即使是 SDD 批评者也认同治理的必要性。Sibylline Software 在批评 Markdown 规范的同时提出：

> The agent community has been hyped about orchestration lately, but **the bottleneck in software delivery is currently validation.** Without automated validation, the total quality of the software you're delivering remains constant; you're shipping more, but the quality is proportionately lower given constant effort.

这实际上支持了 SDD 的核心主张——只是认为当前的 Markdown 规范不是正确的验证工具，应该用结构化规范（Gherkin、C4、OpenAPI、CUE）替代。

---

## 七、管理维度——向非技术高管构建 ROI 叙事

### 7.1 高管听得懂的叙事框架

**不要用技术语言。用业务风险和财务影响。**

#### 叙事模板 1：速度陷阱

> "我们的 AI 编码工具让开发速度快了 3-5 倍。但行业数据显示，如果不加治理，第三个月开始每次修改都会破坏其他功能，第六个月团队速度会降到比不用 AI 还慢。SDD 是让速度**持续**的保险机制，不是减速器。"

数据支撑：He et al. MSR 2026 研究、Stack Overflow 2025 调查

#### 叙事模板 2：Amazon 案例

> "Amazon 在 90 天内发生了 4 起严重生产事故，与 AI 编码相关，其中一次导致 6 小时宕机和 630 万订单损失。他们的问题不是 AI 不好用，而是缺乏治理。SDD 的规范体系是防止我们成为下一个案例的护栏。"

数据支撑：Amazon Sev-1 事故报告

#### 叙事模板 3：维修成本 vs 预防成本

> "一台机器的预防性维护花 1 块钱，故障修理花 10 块，故障造成的停产损失花 100 块。软件一样：规范维护花 10-15% 的变更工时，但省下的是 66% 的额外调试时间和 45% 的安全测试首次失败率。"

#### 叙事模板 4：合规驱动

> "监管要求我们证明每个变更都是可审计的——谁决定的、为什么、影响范围是什么。SDD 的规范天然就是审计证据。不用 SDD，合规团队需要额外花时间从代码中逆向提取这些信息。"

### 7.2 ROI 计算框架

```
SDD 投资：
├─ 规范编写：变更工时的 10-15%
├─ 工具/平台：$0（开源工具）至 $20K+/年（企业工具）
├─ 团队培训：2-4 周过渡期
└─ 总额外投入估算：年度开发预算的 ~10-15%

SDD 回报：
├─ 回归率降低：71% 的"正确的事、错误的上下文"错误（实测数据）
├─ 调试时间节省：66% 开发者当前花更多时间修 AI 代码（可缩减）
├─ 事故预防：每起 Sev-1 事故成本 $10K-$6M+
├─ 合规成本减少：规范即审计证据
├─ 知识保全：团队成员流动时规范保留机构记忆
└─ 估算 ROI：2-5x（高度依赖系统关键性和团队规模）
```

### 7.3 三种高管人格的应对策略

| 高管类型 | 关注点 | 推荐叙事 |
|---------|--------|---------|
| CFO（成本敏感） | "这又要多花多少钱？" | 模板 3（预防 vs 修理）+ ROI 框架 |
| CTO/VP Engineering | "会不会拖慢交付？" | 模板 1（速度陷阱）+ Silva 实验数据 |
| CEO/COO（风险敏感） | "最坏情况是什么？" | 模板 2（Amazon 案例）+ 合规叙事 |

---

## 八、开放问题与研究缺口

### 8.1 亟需填补的数据缺口

1. **维护税精确量化**：需要 3-5 个团队发布 6-12 个月的时间追踪数据——"SDD 规范维护占总工时 X%，对应回归率从 Y 降到 Z"
2. **棕地对照实验**：Fabián Silva 已在计划中——将同一变更在棕地系统上用四种方法实施并对比
3. **分层 SDD 实战报告**：需要团队公开"同一项目中不同模块使用不同 SDD 强度"的经验

### 8.2 技术探索方向

4. **结构化规范替代 Markdown**：Sibylline 的 CUE 语言方案是否能在棕地中减少"有损压缩"问题？
5. **漂移检测 + 自动修复闭环**：drift check → AI 自动更新规范 → 再次检查 → 人类审批 的完整流水线是否可靠？
6. **SRDD 在棕地中的验证**：规范作为"快照"而非"契约"的范式是否更适合高变更频率的棕地？

### 8.3 管理探索方向

7. **SDD 成熟度模型**：类似 CMMI 的分级模型——团队可以自评"我们在 SDD 的哪个阶段"
8. **ROI 标准化计算器**：输入团队规模、系统关键性、当前回归率 → 输出 SDD 投资建议

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | Thoughtworks — SDD Unpacking 2025 | 企业 | [enterprise-thoughtworks-sdd-unpacking.md](../reference/enterprise-thoughtworks-sdd-unpacking.md) |
| 2 | Isoform.ai — Limits of SDD | 批评 | [critique-isoform-sdd-limits.md](../reference/critique-isoform-sdd-limits.md) |
| 3 | Augment Code — What SDD Gets Wrong | 批评/方案 | [critique-augmentcode-sdd-gets-wrong.md](../reference/critique-augmentcode-sdd-gets-wrong.md) |
| 4 | Marmelab — SDD: The Waterfall Strikes Back | 批评 | [critique-marmelab-sdd-waterfall.md](../reference/critique-marmelab-sdd-waterfall.md) |
| 5 | Sibylline Software — Problems with SDD | 批评/技术 | [critique-sibylline-sdd-problems.md](../reference/critique-sibylline-sdd-problems.md) |
| 6 | Fabián Silva Ortiz — API Four Ways Experiment | 实验 | [experiment-silva-api-four-ways.md](../reference/experiment-silva-api-four-ways.md) |
| 7 | 漂移检测工具全景 | 工具 | [tool-drift-detection-ci-landscape.md](../reference/tool-drift-detection-ci-landscape.md) |
| 8 | Augment Code — AI Technical Debt Compounds | 企业/数据 | [enterprise-augmentcode-ai-debt-compounds.md](../reference/enterprise-augmentcode-ai-debt-compounds.md) |
| 9 | Reddit & HN 社区 SDD 批评汇编 | 社区 | [community-reddit-hn-sdd-criticism.md](../reference/community-reddit-hn-sdd-criticism.md) |
| 10 | Amazon Vibe Coding Sev-1 事故 | 社区/企业 | [community-amazon-vibe-coding-sev1.md](../reference/community-amazon-vibe-coding-sev1.md) |
| 11 | Spec Rot 与维护成本 | 综合 | [paper-spec-rot-maintenance-cost.md](../reference/paper-spec-rot-maintenance-cost.md) |
| 12 | Augment Code — SDD for Brownfield Codebases | 企业指南 | https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases |
| 13 | He et al. — AI Code Quality (MSR 2026) | 学术 | https://arxiv.org/html/2511.04427v3 |
| 14 | Stack Overflow 2025 Developer Survey | 行业 | https://stackoverflow.blog/2025/12/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/ |
| 15 | Augment Code — Agentic Swarm vs SDD | 企业 | https://www.augmentcode.com/learn/agentic-swarm-vs-spec-driven-coding |
| 16 | Spec Kit Brownfield Bootstrap (Issue #1436) | 开源 | https://github.com/github/spec-kit/issues/1436 |
| 17 | Fiberplane Drift 文档 Linter | 开源 | https://fiberplane.com/blog/drift-documentation-linter/ |
| 18 | SRDD (Spec-Roundtrip Driven Development) | 方法论 | https://dev.to/bbos/srdd-part-2-of-4-the-ai-coding-landscape-16p4 |
