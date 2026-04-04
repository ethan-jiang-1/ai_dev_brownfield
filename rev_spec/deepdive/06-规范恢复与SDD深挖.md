# 规范恢复与 SDD 深挖

> **自包含深挖**：对应 `digested/07-规范驱动-SDD框架对比与OpenSpec-spec-gen.md`。本篇聚焦：**在遗留系统理解之后，如何把这些理解持久化为规范，并防止规范与代码之间的漂移**——区分 Spec Kit、BMAD、OpenSpec、spec-gen 四者的本质角色和适用场景，分析从代码逆出规范（spec-from-code）路线的成熟度，以及 OpenSpec 当前的工作流和边界。注意与 `deepdive/digested_spec_deepdive/` 系列的区分：那个系列聚焦 SDD 的采纳方法论，本篇聚焦**规范恢复**这个具体工程任务。
>
> 配套阅读：如果你现在要回答“**0 规范仓先上 spec-gen、OpenSpec、Spec Kit 还是 BMAD**”，直接跳 [`09-选型对照表与决策矩阵.md` 的 3.3 小节](./09-选型对照表与决策矩阵.md#spec-governance)。如果你想先认清这些名字到底是什么，配合看 [`10-工具画像与输入输出速览.md`](./10-工具画像与输入输出速览.md#openspec)。

---

## 一、问题定义：规范缺失是遗留系统最大的认知债

### 1.1 代码即规范的困境

遗留系统通常没有独立的规范文档。spec-gen 的 README 直接点出了这个现实：
> "Most software has no specification. The code is the spec."

这句话既是现状描述，也是问题来源：当"代码就是规范"时：
- **新人理解成本高**：必须阅读代码才能理解系统应该做什么
- **AI 改动风险高**：LLM 不知道哪些行为是关键约束，哪些是可以改变的实现细节
- **变更影响评估难**：不知道哪个功能依赖哪个行为，改一个地方可能破坏另一个地方

### 1.2 规范恢复 vs SDD 采纳

这两者容易混淆，但是不同的问题：

| 问题 | 场景 | 答案 |
|------|------|------|
| **规范恢复（本篇）** | 已有系统，0 规范 | 从代码逆向提取规范，建立初始规范库 |
| **SDD 采纳** | 已有系统，希望今后用规范驱动开发 | 改变开发流程，在每次变更前先写规范 |

规范恢复是 SDD 采纳的前提——没有初始规范，就没有可以持续维护的规范基础。两者有顺序关系，不是同一回事。

`deepdive/digested_spec_deepdive/` 系列覆盖了 SDD 采纳方法论（Spec-first、Spec-anchored、Spec-as-source 三阶成熟度）。本篇专注于**规范恢复这个冷启动问题**。

---

## 二、四个工具的角色定位

这四个工具经常被混为一谈，但它们处于不同的层次，解决不同的问题。

### 2.1 Spec Kit：规范驱动开发工作流

**来源**：GitHub 官方（`github/spec-kit`）

**官方定位**：
> "Spec-Driven Development flips the script on traditional software development."
> "Specifications become executable, directly generating working implementations rather than just guiding them."

**命令链**：`/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`

**本质**：这是一个从规范到实现的工作流套件——假设你已经有（或愿意写）规范，Spec Kit 帮你把规范转化为任务和实现。

**在遗留系统中的角色**：不是规范恢复工具，而是**规范恢复之后**的开发治理框架。冷启动时不适用（因为前提是有规范）。

> 参见：[official-github-spec-kit-readme.md](../reference/official-github-spec-kit-readme.md)

### 2.2 BMAD Method：多 Agent 协作编排框架

**来源**：BMad Code（`bmadcode/BMAD-METHOD`）

**官方定位**：
> "the best and most comprehensive Agile AI Driven Development framework that has true scale-adaptive intelligence"
> "Specialized Agents — 12+ domain experts"
> "Test Architect (TEA) — Risk-based test strategy and automation"

**本质**：多 Agent 协作框架，涵盖从需求到测试的完整开发周期。它有 Test Architect（TEA）角色，适合有专职测试策略需求的场景。

**在遗留系统中的角色**：更偏向**编排和流程组织**，而不是代码理解或规范逆向。在 `07-智能体编排` 中更有用。在规范恢复上，BMAD 的价值在于提供一个执行多步骤分析的 Agent 框架，而不是提供规范的具体内容。

> 参见：[oss-bmad-method-readme.md](../reference/oss-bmad-method-readme.md)

### 2.3 OpenSpec：轻量变更治理层（brownfield 友好）

**来源**：Fission AI（`Fission-AI/OpenSpec`）

**官方定位**：
> "built for brownfield not just greenfield"
> "OpenSpec adds a lightweight spec layer so you agree on what to build before any code is written."
> "OpenSpec is lighter and lets you iterate freely."

**命令链**：`/opsx:propose` → `/opsx:apply` → `/opsx:archive`

**本质**：一个轻量的变更治理工具，强调**每次变更前对齐规范**。它不假设你有完整的系统规范，而是从每次变更开始积累规范——增量式，brownfield 友好。

**关键特征**：artifact-guided workflow（通过变更文件夹和规范文件引导 AI 行为），比 Spec Kit 更轻量，更适合在遗留系统上渐进式引入。

**在遗留系统中的角色**：规范恢复后的**持续治理层**。也可以作为规范恢复过程的输出格式——用 spec-gen 生成 OpenSpec 格式的规范，再用 OpenSpec 工作流持续维护。

> 参见：[official-openspec-readme.md](../reference/official-openspec-readme.md)

### 2.4 spec-gen：spec-from-code 的直接工具

**来源**：clay-good（`clay-good/spec-gen`）

**官方定位**：
> "Reverse-engineer OpenSpec specifications from existing codebases, then keep them in sync as code evolves."
> "Most software has no specification. The code is the spec."
> "It analyzes your codebase through static analysis, generates structured specifications using an LLM, and continuously detects when code and specs fall out of sync."

**命令链**：`spec-gen analyze` → `spec-gen generate` → `spec-gen drift`

**本质**：这是在本系列中最直接对准**规范恢复**问题的工具：
1. 静态分析现有代码库
2. LLM 生成 OpenSpec 格式的规范
3. 持续检测代码与规范的漂移

**在遗留系统中的角色**：**规范恢复的冷启动工具**——从 0 规范的仓库逆出初始规范，然后维持 drift 检测。

> 参见：[oss-spec-gen-readme.md](../reference/oss-spec-gen-readme.md)

---

## 三、四者角色矩阵

```
                  ┌────────────────────────────────────────────────┐
                  │              使用场景定位                        │
                  │                                                │
                  │  规范恢复（冷启动）──────────── 规范治理（持续）  │
                  │        │                           │           │
spec-gen ─────────────────→│                           │           │
（逆向恢复规范）             │                           │           │
                  │        ↓                           ↓           │
                  │  初始规范库                   持续治理            │
                  │        │                           │           │
                  │        ├──────→ OpenSpec ───────────           │
                  │        │       （变更驱动）                      │
                  │        │                                       │
                  │        └──────→ Spec Kit ─────────────────────→│
                  │                （规范到实现）      前提：有规范    │
                  │                                                │
                  │  BMAD ────────→ 编排框架，跨越以上所有层         │
                  │                                                │
                  └────────────────────────────────────────────────┘
```

---

## 四、spec-gen 路线的成熟度分析

spec-gen 是这四者中最直接解决"规范恢复冷启动"问题的工具，值得重点分析其成熟度。

### 4.1 已确认的能力（来自官方 README）

- **三步流水线**：analyze（静态分析）→ generate（LLM 生成规范）→ drift（漂移检测）
- **输出格式**：OpenSpec 格式，与 OpenSpec 工作流直接兼容
- **drift 检测**：代码演进后可检测规范是否过时

这些是 README 中直接说明的能力，属于工程级可信度。

### 4.2 待核实的关键问题

**生成质量**：LLM 生成的规范有多准确？遗留系统中，代码可能包含隐性约定和非标准模式，LLM 可能生成"看起来合理但实际不准确"的规范。目前没有公开的质量评估数据。

**多语言、多服务支持**：spec-gen README 对大型遗留系统的支持程度没有明确说明。跨服务的规范（如微服务之间的接口契约）是否支持？目前不清楚。

**drift 误报率**：代码变化但规范仍然有效时，drift 检测是否会误报？高误报率会导致团队忽略 drift 告警。

**结论**：spec-gen 的方向是正确的（static analysis + LLM + drift detection），核心命令链有官方说明，但在生产规模遗留系统上的实际效果和稳定性需要自行评估。不应将其作为"成熟工具"推荐，而是"有前景的可信线索"。

### 4.3 规范恢复的现实预期

无论使用哪种工具，规范恢复在遗留系统上的现实预期应该是：

```
第一轮规范（spec-gen 自动生成）：
  √ 覆盖主要公共接口
  √ 基本描述系统功能
  × 可能遗漏隐性约定
  × 可能把"错误的历史实现"描述为"正确的规范"
  
第二轮规范（人工审校后）：
  √ 纠正明显错误
  √ 补充关键隐性约定
  × 仍可能有遗漏
  
持续维护（drift 检测）：
  √ 代码变更后能发现规范过时
  × 对重大架构变化，自动 drift 可能漏检
```

---

## 五、OpenSpec 的工作流细节

OpenSpec 对遗留系统最友好的特性是它的**变更驱动 + 轻量**定位。具体工作流：

### 5.1 三步命令工作流

**`/opsx:propose`**：在变更开始前，用自然语言描述变更意图，OpenSpec 生成规范提案

**`/opsx:apply`**：规范提案审核通过后，开始实现，过程中 OpenSpec 引导 AI 对齐规范

**`/opsx:archive`**：变更完成后，把规范归档到持久规范库

### 5.2 与遗留系统的接合点

在没有任何规范的遗留系统上，OpenSpec 可以这样使用：
1. 先用 spec-gen 生成初始规范草稿
2. 人工审校，把草稿补充到 OpenSpec 格式的规范库
3. 未来每次变更使用 OpenSpec 工作流（propose → apply → archive）
4. 规范库随每次变更逐渐完善

这是渐进式规范恢复的实践路径：不要求一次性建立完整规范，而是每次变更都留下规范记录，积累成规范库。

---

## 六、工程接入：规范恢复的实际路径

### 6.1 前提条件

规范恢复不是第一步，而是在以下工作之后：
- 已完成广度摄取（01 篇）——知道仓库里有什么
- 已完成 AST 分析（02 篇）——了解代码结构
- 已建立 Characterization Tests（05 篇）——行为已固化

如果跳过这些步骤直接做规范恢复，生成的规范可能描述的是"AI 对代码的推断"，而不是"代码的实际行为"。

### 6.2 规范恢复流程

```
Step 1: 选择目标范围
  不要一次对整个系统做规范恢复
  优先对象：核心业务路径 + 高风险模块 + 频繁变更的接口
  跳过：测试工具、构建脚本、已废弃的代码

Step 2: 静态分析 + spec-gen 生成草稿
  运行 spec-gen analyze + generate
  输出：OpenSpec 格式的规范草稿

Step 3: 与 Characterization Tests 交叉验证
  规范描述的行为是否与测试固化的行为一致？
  不一致的地方：以测试为准（测试反映实际行为），更新规范

Step 4: 人工审校 + 补充隐性约定
  关注：约束（不能做什么）、前提条件（调用前需要满足什么）、副作用（调用后发生什么）
  这些在 LLM 生成的规范里最容易漏掉

Step 5: 接入 drift 检测
  运行 spec-gen drift，建立 CI 集成
  目标：代码演进时规范不会默默过时

Step 6: 接入 OpenSpec 工作流（持续治理）
  后续所有变更通过 OpenSpec propose → apply → archive
  规范库持续积累
```

### 6.3 人工校准点

- **隐性约定的识别**：LLM 无法从代码推断"这个方法不能被并发调用"或"这个结果有业务含义上的特殊边界"——这些需要人工加入规范
- **历史错误的甄别**：如果代码本身就是错误的（已知 bug 还没修），生成的规范可能把错误行为描述为规范——需要人工标注这类情况

---

## 七、遗留系统中的规范腐化（Spec Rot）

规范恢复之后，一个长期威胁是规范腐化（Spec Rot）——规范与代码逐渐脱节，成为不准确的参考。

**防腐实践**（来自 `deepdive/digested_spec_deepdive/01-deepdive-SDD棕地落地现实.md` 的实证数据）：
- 每周 10 分钟规范审查：减少"正确的事，错误上下文"错误 71%
- 规范带版本号和变更日志
- 30 天未审查的规范自动退役（避免僵尸规范）
- CI 中接入 drift 检测（spec-gen drift）

这些实践在 SDD 采纳系列中有详细讨论，本篇不重复，仅指出：drift 检测是 spec Rot 最有效的技术防线，spec-gen 提供了这个能力。

---

## 八、适用边界

**适合规范恢复路线的场景**：
- 遗留系统已相对稳定（不是每天都有大量改动），有时间投入建立规范基础
- 团队需要让新人快速上手，规范是有效的文档形式
- 使用 AI coding 工具，需要给 AI 提供正式的约束（规范比注释更结构化）
- 有合规需求，需要正式记录系统行为

**不适合或需要降低期望的场景**：
- 团队极小（1-2 人），口头沟通能替代规范文档——规范维护成本不划算
- 系统处于快速变化期——规范会很快过时，drift 检测会产生大量噪音
- 系统主要语言是 LLM 不擅长的语言（COBOL、汇编）——生成质量会很低

---

## 九、与整体流水线的关系

```
测试安全网（05篇）——固化了行为（Characterization Tests）
      ↓ 行为 = 隐式规范
规范恢复（本篇）——把行为显式化为规范文档
      ↓
智能体编排（07篇）——在有规范的情况下，更安全地让 AI 参与改动
      ↓
规范持续治理（OpenSpec）——防止规范腐化
```

测试（05 篇）和规范（本篇）是相互支撑的：测试固化了行为，规范描述了行为的意图。两者都对，才能在改动时既知道"改之前怎么运行"（测试），又知道"为什么这样运行"（规范）。

---

## 十、开放问题

1. **spec-gen 的生产质量**：在真实企业遗留系统（多语言、多服务、多年历史）上，spec-gen 生成的规范准确率有多高？目前没有公开评估数据。

2. **drift 检测的噪音问题**：高频改动的仓库上，drift 告警会有多少误报？如何在"及时发现真实 drift"和"告警疲劳"之间平衡？

3. **规范的可执行化路线**：Spec Kit 提到"Specifications become executable"，但对遗留系统的部分规范，执行化意味着什么？是生成测试？是 CI 验证？还是自动生成代码？这条路线的可行性尚不明朗。

4. **隐性约定的自动化提取**：目前规范恢复最大的人工成本在于识别和记录隐性约定（无法从代码文本直接看出的约束）。是否有工具或方法可以从运行时行为（如生产日志、监控数据）中提取这些约定？

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | GitHub Spec Kit README | 官方 | [official-github-spec-kit-readme.md](../reference/official-github-spec-kit-readme.md) |
| 2 | OpenSpec README | 官方 | [official-openspec-readme.md](../reference/official-openspec-readme.md) |
| 3 | spec-gen README | OSS | [oss-spec-gen-readme.md](../reference/oss-spec-gen-readme.md) |
| 4 | BMAD Method README | OSS | [oss-bmad-method-readme.md](../reference/oss-bmad-method-readme.md) |
| 5 | SDD 棕地落地现实（Spec Rot 防腐实证）| 本系列前序 | [`deepdive/digested_spec_deepdive/01-deepdive-SDD棕地落地现实.md`](../../deepdive/digested_spec_deepdive/01-deepdive-SDD棕地落地现实.md) |
