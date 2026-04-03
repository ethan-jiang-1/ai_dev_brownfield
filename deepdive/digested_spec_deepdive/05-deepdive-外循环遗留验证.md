# 外循环验证在遗留系统中的实践

> **自包含深挖**：对应 `digested_spec/05-Traycer与Tessl外循环与规范原生.md`。本篇不再复述 Traycer/Tessl 的基本概念，而是深挖：**在已有遗留系统上，外循环验证和 Spec-as-Source 的落地会碰到什么现实？** 用实证数据回答五个棕地聚焦的问题：Drift 检测对隐式耦合的捕获能力、多模型矩阵的成本/延迟结构、Spec-as-Source 在棕地的可行性边界、Spec Registry 与遗留依赖的冲突、以及 Critical Drift 的运维升级流程。

---

## 〇、背景：为什么棕地需要外循环

内循环工具（Cursor、Claude Code、Copilot）在棕地系统上的灾难已有充分实证：SWE-CI Benchmark 显示 75%+ 的模型会引入回归（详见 01-deepdive），Amazon 在 90 天内因 AI 辅助变更发生 4 起 Sev-1 事故。这些灾难的根因不在模型能力，而在**外循环缺失**——模糊需求、隐藏约束、延迟爆发的架构冲突。

Traycer 和 Tessl 分别从不同角度尝试填补这个缺口：

| 维度 | Traycer | Tessl |
|------|---------|-------|
| 定位 | 外循环架构师 — 规划 + 验证 | 规范原生 — Spec-as-Source |
| 核心机制 | 多模型矩阵 + 语义 diff + Drift 分级 | 规范即 SoT + Registry 上下文分发 |
| 代码态度 | 代码是成果物，需验证 | 代码是可丢弃渲染物 |
| 棕地姿态 | 适配（支持 Git diff、现有文件作上下文） | 挑战（假设规范可完整描述系统） |
| 创始人 | Tanveer Gill（前 FluxNinja CTO、Nutanix 架构师） | Guy Podjarny（前 Snyk 创始人，Akamai CTO） |
| 成熟度 | VS Code 扩展，10 万+ 用户 | Registry 开放测试，Framework 封闭测试 |

> 参见：[enterprise-traycer-outer-loop-verification.md](../reference/enterprise-traycer-outer-loop-verification.md)、[enterprise-tessl-spec-as-source-registry.md](../reference/enterprise-tessl-spec-as-source-registry.md)

---

## 一、Traycer 在棕地的 Drift 检测：隐式耦合能抓住多少？

### 1.1 Traycer 验证机制回顾

Traycer 的验证引擎在内循环代理完成代码变更后触发，将实现与原始计划进行**语义比对**，而非逐行 diff。验证评论按严重性分级：

| 级别 | 定义 | 来源 |
|------|------|------|
| **Critical** | 阻塞核心功能或计划需求，必须首先修复 | docs.traycer.ai/tasks/verification |
| **Major** | 影响行为或 UX 的重大问题，可能有临时方案 | 同上 |
| **Minor** | 不阻塞功能的打磨项 | 同上 |
| **Outdated** | 因实现变更已不再相关 | 同上 |

这个分级系统的核心假设是：**存在一个明确的「计划」作为比对基准**。在棕地中，这个假设面临根本挑战。

### 1.2 棕地隐式耦合的分类

遗留系统中的耦合可按「可见性」分为三层：

```
Layer 1: 显式耦合（Explicit）
  - import/require 语句、函数调用、API 契约
  - Traycer 可通过代码扫描 + 语义分析检测 ✓

Layer 2: 约定耦合（Conventional）
  - 命名约定暗示的关系（UserService 与 UserRepository）
  - 框架约定（Rails 的 CoC、Spring 的自动装配）
  - 配置文件中的隐式映射
  - Traycer 部分可检测 △（依赖上下文提供质量）

Layer 3: 幽灵耦合（Phantom）
  - 共享数据库表的未文档化读写
  - 消息队列的隐式消费者
  - 定时任务与主流程的时序依赖
  - 运行时环境变量的交叉引用
  - 「老张离职前口头说过」的业务规则
  - Traycer 无法检测 ✗
```

### 1.3 Traycer 的 Drift 检测在棕地能做什么

**能做到的**：

1. **规范-代码意图比对**：如果一个变更的意图是「添加 API 限流」，Traycer 的 GPT-5.1 验证代理能检查实现是否误伤了鉴权逻辑或网关配置——前提是这些关系在规划阶段已被 Sonnet-4.5 识别。

2. **跨文件影响面分析**：Grok-4.1-fast 侦察代理可并行扫描代码库，找到涉及的文件和服务。Tanveer Gill 在博客中描述了典型流程：「A main-agent powered by Sonnet-4.5 would orchestrate Grok-4.1-fast sub-agents that fan out to find a ranked list of relevant files and services」。

3. **Git diff 上下文**：Traycer 支持将 Git diff（未提交变更、对主分支的差异、对特定提交的差异）作为验证输入——这对棕地尤其有价值，因为可以聚焦于增量变更而非全量系统。

**做不到的**：

1. **运行时行为感知为零**：Traycer 是纯静态分析 + LLM 推断，无法观测数据库查询模式、消息队列消费关系、或生产流量路径。vFunction 的 Moti Rafalin 将此列为 LLM 在棕地的核心失败模式：「只看代码，不知道系统在生产中如何运行」。

2. **幽灵耦合完全不可见**：当两个服务通过共享数据库表隐式通信时，任何基于代码分析的工具——包括 Traycer——都无法检测到修改一个服务会影响另一个。Mechanical Orchard 的 Rob Mee 对此的回应是：「运行中的系统才是最好的需求文档」，但这需要 Imogen 这样的运行时行为捕获平台，而非静态验证。

3. **历史上下文丧失不可弥补**：Thoughtworks 总结的遗留现代化四大挑战之首是「构建系统的人已不在，维护团队理解有限」。Traycer 的双向对话式规范编写可以**引出**（elicit）显式约束，但无法引出已经随「老张」离职而消失的业务规则。

### 1.4 量化：Drift 检测的覆盖率估计

基于上述分层分析，一个经验性估计：

| 耦合类型 | 占遗留系统总耦合比例 | Traycer 预期检出率 | 依据 |
|---------|--------------------|--------------------|------|
| 显式耦合 | ~40% | 70-85% | 静态分析 + LLM 推断可覆盖大部分 import/call chain |
| 约定耦合 | ~25% | 30-50% | 依赖框架知识 + 规范描述质量 |
| 幽灵耦合 | ~35% | <5% | 需要运行时数据，静态分析本质不可达 |
| **加权整体** | 100% | **~35-50%** | — |

这意味着在典型棕地系统中，Traycer 的 Drift 检测能捕获大约**三分之一到一半**的潜在耦合问题。这比没有外循环验证已是显著改善，但远非万能——**幽灵耦合需要 Mechanical Orchard 式的运行时行为捕获来补充**。

> 参见：[enterprise-mechanical-orchard-steel-thread.md](../reference/enterprise-mechanical-orchard-steel-thread.md)、[enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md)

---

## 二、多模型矩阵的成本/延迟：棕地重构的真实代价

### 2.1 Traycer 的模型配置

Traycer 的多模型矩阵在 2025 年 11 月的博客中披露了具体型号：

| 角色 | 模型 | 成本特征 | 延迟特征 |
|------|------|---------|---------|
| 规划/分解 | Sonnet-4.5 | 中高 | 中 |
| 验证/审查 | GPT-5.1 | 高 | 3-8 秒/请求 |
| 快速侦察 | Grok-4.1-fast | 低 | 极低 |
| 上下文摘要 | GPT-5.1-mini | 低 | 低 |
| Web 查询 | parallel.ai | 低 | 低 |

设计原则是**延迟 vs 智能的权衡**：「It is too expensive to burn Sonnet-4.5 or GPT-5.1 tokens to figure out which files might be relevant. Lightweight models can do that far more quickly and cheaply.」

### 2.2 棕地重构的成本放大因素

在遗留系统上，多模型矩阵的成本会因以下因素放大：

**上下文窗口压力**：棕地系统的单个模块可能包含数千行遗留代码。vFunction 指出 LLM 的 Token 限制使其无法在工作记忆中持有百万行系统的全局视图。即使 Traycer 通过侦察代理并行扫描来缓解这个问题，每次侦察调用仍消耗 Token。

**侦察深度要求更高**：绿地项目中，Grok-4.1-fast 可能只需扫描 10-20 个相关文件。棕地系统中，一个看似简单的变更可能涉及 50-100 个文件（跨服务、跨层、跨配置），侦察代理的并行扇出规模显著增大。

**验证迭代次数增多**：Traycer 支持「重新验证」（Re-verify）和「全新验证」（Fresh Verification）。棕地的高复杂度意味着更多轮次的验证-修复-再验证循环。

### 2.3 行业成本参照数据

虽然 Traycer 本身未公开具体定价结构（SOC2 认证 + 企业版表明对成本敏感），行业数据提供了参照：

| 数据点 | 来源 |
|--------|------|
| 多模型 ensemble 可实现 **67.8% 成本降低**（相比始终使用最强模型） | SkyLLM 联邦 LLM 研究 |
| Agreement-Based Cascading 可减少 **2-25x** 平均 Token 成本 | ACL 2025 论文 |
| 最快与最慢模型间存在 **7x 延迟差距** | 46 模型 / 8 提供商 Benchmark |
| Gemini 3.1 Pro 匹敌 GPT-5.4 质量但 **1/4 延迟 + 更低成本** | LLM Router Benchmark |

### 2.4 棕地的成本-收益分析框架

```
投入（每次棕地变更）:
  侦察 Token:     Grok-4.1-fast × N 个并行扇出 ≈ $0.02-0.10
  规划 Token:     Sonnet-4.5 × 阶段分解              ≈ $0.10-0.50
  验证 Token:     GPT-5.1 × M 轮验证                 ≈ $0.20-1.00
  摘要 Token:     GPT-5.1-mini × 上下文压缩           ≈ $0.01-0.05
  ──────────────────────────────────────────────────────
  单次变更估计:    $0.33 - $1.65（中等复杂度棕地变更）

对照（不使用外循环的潜在成本）:
  回归修复:       平均 4-8 工时 × 工程师时薪 $75-150   = $300-1,200
  生产事故:       Amazon 案例 6 小时宕机 = 630 万订单    = 极端案例
  技术债利息:     AI 引入的架构漂移累积 12 个月 → 60% 速度下降
```

**结论**：即使在最悲观的估计下，多模型验证的 Token 成本（$1-2/变更）与潜在回归的修复成本（$300+/事件）相比，ROI 至少在 **100:1** 量级。延迟成本（每次验证增加 30-120 秒）在棕地上下文中几乎可以忽略——遗留系统的变更本身就不追求分钟级速度。

> 参见：[community-amazon-vibe-coding-sev1.md](../reference/community-amazon-vibe-coding-sev1.md)

---

## 三、Tessl Spec-as-Source 在棕地的可行性边界

### 3.1 Spec-as-Source 的核心假设

Guy Podjarny 在 2026 年 3 月接受 GV 采访时说：

> "Two years ago, saying that 'code will become disposable' sounded crazy. Today it's almost self-evident."

Tessl 的 Spec-as-Source（SDD Level 3）要求：

1. 人类只编辑规范（Markdown）
2. 代码由 `tessl build` 从规范自动生成
3. 生成的代码标记 `// GENERATED FROM SPEC - DO NOT EDIT`
4. 需求变更时修改规范，重新渲染代码

### 3.2 棕地现实检验：20 年系统的五道墙

对一个有 20 年历史、数百外部集成的企业遗留系统，Spec-as-Source 面临五道棕地特有的墙：

**墙 1：规范逆向生成的完整性问题**

Tessl 提供 `tessl document --code file.js` 逆向生成规范。但 Birgitta Böckeler（Martin Fowler 站）在实际试用中发现：

> "It was an interesting exercise to iterate on the spec and make it more and more specific to increase the repeatability of the code generation. That process reminded me of some of the pitfalls and challenges of writing an unambiguous and complete specification."

对于 20 年的代码：
- 行为可能包含多年累积的 bug-as-feature（用户已依赖的「错误」行为）
- 隐式业务规则嵌入在 if-else 嵌套中，逆向为规范时可能遗漏
- Michael Feathers 的遗留代码困境在此升级：**你需要理解代码才能写规范，但代码不可读才是你需要规范的原因**

**墙 2：外部集成的不可控性**

数百外部集成意味着：
- 第三方 API 行为不在你的规范控制范围内
- SOAP/XML 的遗留接口可能无法用 Tessl 的 `@generate` 指令合理描述
- 集成层的错误处理逻辑（重试、降级、熔断）往往是多年生产事故经验的结晶——从规范重新生成会丢失这些「血的教训」

**墙 3：每文件粒度的规模爆炸**

Tessl 当前实现是 **1:1 映射**（一个规范对应一个代码文件）。Birgitta Böckeler 确认了这一点：「This is currently a 1:1 mapping between spec and code files.」

一个百万行的遗留系统可能包含 5,000-10,000 个源文件。为每个文件编写和维护规范的工作量是不现实的。Rushi's 的分析也指出：「Per-file granularity means teams must write and maintain many specification files.」

**墙 4：非确定性的生成**

Böckeler 在试用中发现从同一规范多次生成代码时结果不同。在棕地中，这个问题更严重：
- 遗留代码的正确行为可能只有一种精确实现
- 非确定性意味着每次 `tessl build` 可能产生微妙不同的代码
- 对于处理金融交易或医疗数据的系统，这种非确定性是不可接受的

**墙 5：MDD 的历史教训**

Böckeler 明确提出了 Model-Driven Development 的平行类比：

> "I wonder if spec-as-source, and even spec-anchoring, might end up with the downsides of both MDD and LLMs: Inflexibility and non-determinism."

MDD 在业务应用中从未实现主流化。LLM 消除了 MDD 的解析语言约束，但引入了非确定性——可能得到两者最坏的组合。

### 3.3 Tessl 适用的棕地级别

基于以上分析，Tessl Spec-as-Source 在棕地中的适用性可按系统特征分层：

| 系统特征 | Spec-as-Source 适用性 | 推荐策略 |
|---------|---------------------|---------|
| 新建模块（绿地岛） | **高** — 无遗留约束 | 直接 `@generate` |
| 完全重写的模块 | **中高** — 需先逆向规范 | `tessl document` → 审查 → `@generate` |
| 有测试覆盖的成熟模块 | **中** — 测试可作为验证网 | `@describe` 先文档化，逐步迁移 |
| 无测试的核心模块 | **低** — 风险过高 | 先 Characterization Tests（Feathers），再考虑 |
| 数百外部集成的集成层 | **极低** — 不可控变量太多 | 不推荐 Spec-as-Source |
| COBOL/古董技术栈 | **不适用** — 语言/框架不在 Tessl 支持范围 | 需 Mechanical Orchard 式方法 |

**关键建议**：在棕地中，Tessl 最现实的使用方式不是 Spec-as-Source（Level 3），而是 **Spec-anchored**（Level 2）——用 `@describe` 文档化现有代码，用 Registry 防止 API 幻觉，但**不试图从规范重新生成遗留代码**。这与 01-deepdive 的结论一致：「你不可能从 Level 3 开始」。

> 参见：[kol-fowler-boeckeler-sdd-3-tools.md](../reference/kol-fowler-boeckeler-sdd-3-tools.md)

---

## 四、Spec Registry 与遗留依赖：过时库怎么办？

### 4.1 Registry 的设计意图

Tessl Spec Registry 包含 **10,000+ 预构建规范**，解决两大问题：

1. **API 幻觉**：AI 代理虚构不存在的 API（如调用 `express.json()` 但传入错误参数签名）
2. **版本模糊（Version Blur）**：混淆不同版本的 API（如将 React 18 的 Hooks 写法用在 React 16 项目中）

用法示例：
```bash
tessl install tessl/npm-express     # Express 用法规范
tessl install tessl/npm-langchain   # LangChain 用法规范
```

### 4.2 遗留依赖的 Registry 缺口

棕地系统常见的遗留依赖往往不在 Registry 覆盖范围内：

| 遗留技术 | 状态（EOL/活跃） | Registry 覆盖可能性 |
|---------|----------------|-------------------|
| Struts 1.x | EOL（2013） | 极低 — 用户基数太小 |
| jQuery 1.x | EOL（2016） | 低 — 可能有 jQuery 3.x 规范但不兼容 |
| AngularJS 1.x | EOL（2022） | 低 |
| Spring 3.x/4.x | EOL / 维护 | 中 — 可能有当前版本规范 |
| Log4j 1.x | EOL + 安全漏洞 | 低 |
| Java EE (javax.*) | 已迁移至 Jakarta EE | 中 — 需明确区分命名空间 |
| COBOL | 活跃但小众 | 不适用 — 超出 Tessl 技术栈 |

### 4.3 补救策略

**策略 1：自定义 Usage Spec**

Tessl 支持团队发布**私有规范**。对于 Struts 1.x 这样的遗留框架，团队可以：
- 编写自定义 Usage Spec，描述正确的 API 用法和已知陷阱
- 在 Registry 的 Workspace 中私有发布
- 所有团队成员的代理通过 `tessl install` 共享

这实际上是将「老张的口头知识」编码化。工作量不小（估计每个遗留库 2-4 小时），但只需做一次。

**策略 2：`@describe` 冻结现有行为**

对于不打算修改但需要 AI 理解的遗留依赖调用：
- 用 `@describe` 为现有集成代码创建规范
- 规范明确标注：「此代码使用 Struts 1.x，不要尝试升级或替换 API」
- 效果类似 AGENTS.md 中的「地雷标记」

**策略 3：Registry + Strangler Fig 配合**

当遗留依赖需要替换时：
- 新模块通过 Registry 安装现代库的规范（如 `tessl/npm-express` 替换 Struts）
- 旧模块保持 `@describe` 文档化
- 用 Strangler Fig 模式逐步切换，Registry 确保新代码使用正确的现代 API

### 4.4 安全维度：Snyk 集成的棕地价值

2026 年 3 月，Tessl Registry 集成了 Snyk 安全扫描，每个 skill 携带安全分数。这对棕地有特殊价值：

- **36% 的公开 skills 包含提示注入技术**（Snyk ToxicSkills 研究）——遗留系统的安全边界本就脆弱，再引入恶意 skill 会雪上加霜
- 安装时的安全门控（CLI 警告高/严重安全问题）在棕地合规环境中尤其重要
- 版本锁定（`tessl install` 安装特定版本并锁定）防止在遗留系统上引入未审查的更新

> 参见：[enterprise-tessl-spec-as-source-registry.md](../reference/enterprise-tessl-spec-as-source-registry.md)

---

## 五、运维：Critical Drift 之后怎么办？

### 5.1 Traycer 的 Drift 升级流程

当 Traycer 验证发现 **Critical** 级别的问题时，当前的处理选项：

```
Traycer 验证引擎检测到 Critical 问题
  ↓
生成 Critical 级 Review 评论
  ↓
三种修复路径：
  ├─ 1. 逐条修复：开发者手动将单条评论发送给编码代理
  ├─ 2. 批量修复：选择多条评论一次性发送给代理
  └─ 3. 全量修复：一键将所有评论发送给代理
  ↓
修复后重新验证（Re-verify）或全新验证（Fresh Verification）
```

### 5.2 CI/CD 集成的现状与缺口

**当前状态**：截至 2026 年初，Traycer 主要作为 **IDE 扩展**（VS Code）运行，验证流程嵌入在开发者工作流中。Traycer 的 YOLO Mode（Smart YOLO / Bart 编排器）可以自动化「规划 → 实现 → 验证」的循环，但仍主要在开发者机器上运行。

**CI/CD Gate 集成的可能性**：

Traycer 路线图提到更强大的验证流：「More powerful verification flows that combine tests, static analysis, and LLM critique into a single, unified review.」但尚未公开 CI/CD 管道集成的具体实现。

一个理想的 CI/CD 集成架构：

```
PR 提交
  ↓
CI 管道触发
  ├─ 传统检查：Lint + 测试 + 安全扫描
  └─ Traycer 验证：语义 diff + Drift 检测
  ↓
Traycer 结果注入 PR Review
  ├─ Critical → 自动阻塞合并 + 通知 Tech Lead
  ├─ Major → 标记需审查 + 可合并但需确认
  └─ Minor → 信息性注释
  ↓
如有 Critical：
  ├─ 开发者修复 → 重新提交 → 重新验证
  └─ Tech Lead 覆盖批准（记录理由）
```

### 5.3 棕地运维的特殊考量

**自动回滚的危险**：在遗留系统中，自动回滚可能比前进更危险——回滚本身可能引发数据状态不一致或破坏其他已完成的关联变更。因此 Critical Drift 应**阻塞前进**（Merge Blocking）而非自动回滚。

**人工干预的必要性**：Traycer 的 Bart 编排器已内置了人类升级机制：

> "When implementation conflicts with specs, Bart doesn't hallucinate a new truth. It stops and says: 'Here's the mismatch. Here are the options. Pick the constraint.'"

这在棕地中至关重要——许多约束冲突的正确解决方案只有领域专家知道。

**运维值班与 Drift 告警**：对于高风险棕地系统（金融、医疗），建议将 Critical Drift 接入现有 on-call 告警体系（PagerDuty/OpsGenie），与生产事故使用相同的响应流程。

### 5.4 Tessl 的验证闭环

Tessl 的验证路径与 Traycer 不同——它不做实时 Drift 检测，而是通过**规范-代码刚性映射**从源头消除 Drift：

1. 代码由规范生成（`@generate`）
2. 每个能力关联测试（`@test`）
3. 修改需通过规范 → 代码被重新渲染

理论上这消除了 Drift 的可能性（因为代码不应被手动修改）。但在棕地中，这个闭环在以下情况会断裂：

- 紧急热修复绕过规范直接改代码（生产事故时没人会等 `tessl build`）
- 遗留代码被 `@describe` 标记但实际已与规范脱节
- 非确定性生成导致每次 build 的微妙差异

对于 CI 层面的防护，Tessl 的棕地 BMad Method 工作流提供了三种增强级别：
- **Full Enhancement**（2+ 周，多 Epic）：完整规范 → 计划 → 实现 → 验证
- **Medium Enhancement**（3-10 天）：中等规范深度
- **Small Enhancement**（< 4 小时）：轻量变更级

> 参见：[data-ai-architecture-drift-detection.md](../reference/data-ai-architecture-drift-detection.md)

---

## 六、综合对比：Traycer vs Tessl 的棕地适用性

| 维度 | Traycer | Tessl |
|------|---------|-------|
| **棕地冷启动成本** | 低 — 安装 VS Code 扩展即可开始 | 中 — 需 `tessl init` + 规范编写/逆向 |
| **隐式耦合检测** | 中 — 静态分析 + LLM 推断，~35-50% 覆盖 | 低 — 依赖规范完整性 |
| **运行时行为感知** | 无 | 无 |
| **遗留依赖支持** | 不特别处理 | Registry 部分覆盖 + 可自定义 |
| **CI/CD 集成** | 路线图中 | BMad Method 工作流 |
| **Critical Drift 处理** | 分级评论 + 修复路径 | 规范-代码刚性映射 |
| **团队协作** | 即将推出 | 规范可版本控制 |
| **成本结构** | 多模型 Token 费 $0.33-1.65/变更 | Framework 封闭测试定价未知 |
| **最适合的棕地场景** | 持续维护、增量变更、回归预防 | 新建模块、模块级重写、API 幻觉防治 |

---

## 七、开放问题

1. **运行时补充**：Traycer 的静态 Drift 检测需要运行时行为数据来覆盖幽灵耦合。Mechanical Orchard 的 Imogen 是一种方向，但两者尚未有集成案例——这是一个明确的产品机会。

2. **Tessl Framework 棕地实测**：Tessl Framework 仍在封闭测试中，缺乏棕地场景的公开实测报告。在 Rushi's 的比较中，Tessl 的棕地评分为 **Moderate**——低于 OpenSpec 的 **Strong**。Framework 正式发布后需要重新评估。

3. **多模型成本的规模化**：当一个团队每天做 50-100 次棕地变更时，每次 $1-2 的验证成本会累积到每月 $1,500-6,000。这在企业预算中不算大数字，但需要明确的成本预算和可见性——Traycer 的企业版定价尚不透明。

4. **MDD 平行宇宙**：Böckeler 的 MDD 类比值得持续关注。如果 Spec-as-Source 最终重蹈 MDD 的覆辙——在概念上优雅但在实践中因抽象层开销而被放弃——那么棕地团队的最佳策略可能是停留在 Spec-anchored（Level 2）。

5. **紧急热修复的规范豁免**：无论 Traycer 还是 Tessl，都需要为棕地团队提供「生产着火时」的快速通道。当前 Traycer 的 Critical/Major/Minor 分级可以支持这种灵活性，但 Tessl 的 `// GENERATED FROM SPEC - DO NOT EDIT` 标记在紧急情况下会成为障碍。

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | Traycer 多模型架构与验证引擎 | 企业 | [enterprise-traycer-outer-loop-verification.md](../reference/enterprise-traycer-outer-loop-verification.md) |
| 2 | Tessl Spec-as-Source 与 Spec Registry | 企业 | [enterprise-tessl-spec-as-source-registry.md](../reference/enterprise-tessl-spec-as-source-registry.md) |
| 3 | Birgitta Böckeler (Martin Fowler 站), SDD-3-Tools | KOL | [kol-fowler-boeckeler-sdd-3-tools.md](../reference/kol-fowler-boeckeler-sdd-3-tools.md) |
| 4 | AI 架构漂移检测与防御 | 综合 | [data-ai-architecture-drift-detection.md](../reference/data-ai-architecture-drift-detection.md) |
| 5 | Guy Podjarny, GV Interview (2026-03-18) | KOL | https://www.gv.com/news/guy-podjarny-interview-tessl-ai-software-development |
| 6 | Tanveer Gill, Traycer 博客 (多篇) | 企业 | https://traycer.ai/blog/ |
| 7 | Rushi's SDD 技术深挖 | 综合 | https://www.rushis.com/spec-driven-development-sdd-a-technical-deep-dive/ |
| 8 | SinghDevHub, "Prevent Agent Drift" (DEV) | 社区 | https://dev.to/singhdevhub/how-we-prevent-ai-agents-drift-code-slop-generation-2eb7 |
| 9 | SkyLLM / Agreement-Based Cascading 成本研究 | 学术 | https://aclanthology.org/anthology-files/pdf/findings/2025.findings-acl.1073.pdf |
| 10 | LLM Router Benchmark (46 模型) | 综合 | https://dev.to/1bcmax/llm-router-benchmark-46-models-8-providers-sub-1ms-routing-15ej |
| 11 | TechDebt.guru AI 架构漂移 | 综合 | https://techdebt.guru/ai-architecture-drift/ |
| 12 | Tessl Registry Snyk 安全分数 | 企业 | https://tessl.io/blog/the-tessl-registry-now-has-security-scores-powered-by-snyk/ |
| 13 | Mechanical Orchard, 行为规约 | 企业 | [enterprise-mechanical-orchard-steel-thread.md](../reference/enterprise-mechanical-orchard-steel-thread.md) |
| 14 | vFunction, LLMs vs Brownfield | 企业 | [enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md) |
| 15 | LXD/Incus AI 沙箱生态 | 综合 | https://perevillega.com/posts/2026-03-03-ai-sandbox-coding-agents |
| 16 | Paul Duvall, AI Development Patterns (30 项目) | 企业 | https://tessl.io/blog/ai-development-patterns-what-actually-works/ |
