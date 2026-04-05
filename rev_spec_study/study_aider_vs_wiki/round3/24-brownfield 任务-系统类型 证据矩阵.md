# brownfield 任务-系统类型 证据矩阵

> 状态：已完成（定稿）
> 轮次：第三轮
> Phase：3
> 目的：把 `21/22/23` 已经得到的判断压回实际任务，而不是继续停留在“durable context 有时有效、有时失效”的抽象层
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

> 说明：当前版本已完成本阶段应有的任务级补证与矩阵化收束；`2025-12` 到 `2026-03` 的 bug repair / governance / graph / context pollution 证据已压回矩阵，作为 `Phase 3` 定稿保留。残余边界仍会在文末显式保留，但不再阻塞本阶段结论成立。

## 一、先给当前最稳的判断

到 Phase 3 当前为止，我认为最稳的判断不是：

- `brownfield` 里 durable context 总是比导航层强

而是：

- `brownfield` 里的推荐路线，主要由
  - 任务类型
  - 系统类型
  - 组织前提
  三者共同决定

更具体地说：

1. 已知文件里的局部 bug，通常仍是最清晰的“导航优先区间”；但跨组件根因链、runtime diagnosis 和 preservation boundary 是它的三类例外信号。
2. 冷启动理解、跨模块风险识别、中断后续做、接手历史上下文，是 durable context 更可能有硬价值的区间。
3. 但 durable context 真正成立时，形态更像：
   `navigation + scoped instructions + modular docs + task artifacts + validation`
   而不是“单独上一个 wiki”。
4. 在低测试遗留仓里，如果验证层弱，知识层越重越可能放大错误自信。
5. 当前公开证据最支持的是“最小 stack”和“增强 stack”，并不强支持“一上来就平台化”。

## 二、先定义 4 条可执行路径

为了避免后面的矩阵反复写长句，这里先固定 4 条路径标签。

### `N0`：导航优先

组成：

- `repo map / symbol map / search`
- 少量项目级 instructions
- tests / lint / review

适用直觉：

- 问题主要是“去哪里看”，不是“怎么跨会话复用理解”

### `S1`：最小 durable context stack

组成：

- `N0`
- 模块化 docs / runbooks / specs
- task plan
- 少量可复用任务摘要

适用直觉：

- 任务开始反复进入同一系统
- 但还没到必须上重 memory / graph / 平台层

### `S2`：增强 stack

组成：

- `S1`
- scoped context files
- session summary / handoff / memory
- freshness loop
- 更强的 validation / citations / review discipline

适用直觉：

- 任务跨模块、跨会话、跨人或跨 agent
- 没有 handoff 和 freshness 机制就会持续付理解税

### `S3`：平台化 stack

组成：

- `S2`
- 共享知识服务 / code wiki / graph / visual layer

适用直觉：

- 多团队长期共享同一套复杂遗留系统
- onboarding 高频
- 维护纪律足够强

当前边界：

- `S3` 在公开材料里有吸引力，但直接公开证据明显弱于 `S1/S2`
- 因此它当前只能作为“条件满足时可考虑升级”的路径，不能当默认建议

## 三、任务总表

| 任务 | 当前默认路径 | 最关键前提 | 最容易犯的错 | 证据强度 |
|---|---|---|---|---|
| `T1` 冷启动理解旧系统 | `S1 -> S2` | `O1/O2/O3` 至少中等 | 把冷启动做成大总说明书 | `中高` |
| `T2` 接手已知局部 bug | `N0（复杂根因链时临时升 S1）` | `O3` 至少中等 | 把 bug 当纯定位题，忽略 preservation boundary / runtime context | `中` |
| `T3` 跨模块改动前风险识别 | `S1 -> S2` | `O2/O3/O4` 不能太弱 | 只做结构导航，不外化 hidden rules / governance 约束 | `中高` |
| `T4` 中断后继续做第二阶段改动 | `S1 -> S2` | `O1/O2` 不能太弱 | 没有 clean handoff / summary / freshness / state separation | `高` |
| `T5` 新人 / 新 agent 接手历史上下文 | `S1 -> S2` | `O1/O4/O5` 不能太弱 | 只给静态文档，不给引导和作用域 | `中高` |

这里的箭头意思是：

- 左边是默认起点
- 右边是当系统规模、共享程度、知识挥发速度更高时，更可能升级到的路径

## 四、`T1` 冷启动理解旧系统

### 任务定义

- 第一次进入一个老系统
- 目标不是立刻改很多代码，而是先建立可行动的系统理解

### 任务矩阵

| 系统类型 | 推荐路径 | 需要的组织前提 | 最常见失败点 | 证据强度 |
|---|---|---|---|---|
| `B1` 单体老系统 | `S1` | `O1中 O2中 O3中` | 用单一根文件替代真正的模块知识；没有 guardrails | `中高` |
| `B2` 多服务/monorepo | `S2` | `O1中 O2强 O3中 O4中` | 用根级总说明书覆盖所有服务；缺少 cross-module plan | `中高` |
| `B3` 低测试遗留仓 | `S1（验证优先）` | `O3强` | 文档变成假的安全感；知识比代码更旧 | `中` |
| `B4` 业务知识重但代码表达弱 | `S2` | `O1中 O2中 O3中 O5中` | 只做代码导航，不把隐性规则写进 runbook / tour | `高` |

主要依据：

- [`22-brownfield 第三方公开案例证据表.md`](22-brownfield%20第三方公开案例证据表.md) 里的 Thoughtworks、EPAM、LACY、Guru 都支持：冷启动不是只找文件，而是要把系统私有事实和专家路径外化。
- [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md) 里的 `F1/F2/F4` 说明：如果冷启动靠大而全总说明书、或靠 stale docs，理解会更偏。

当前判断：

- `T1` 是 durable context 开始有硬价值的第一个强区间。
- 但默认仍应从 `S1` 起步，而不是直接上 `S3`。

## 五、`T2` 接手已知局部 bug

### 任务定义

- bug 已经比较明确
- 相关文件或模块大致可定位
- 目标是局部修复，而不是系统级理解重建

### 任务矩阵

| 系统类型 | 推荐路径 | 需要的组织前提 | 最常见失败点 | 证据强度 |
|---|---|---|---|---|
| `B1` 单体老系统 | `N0` | `O3中` | 明明是局部问题，却先做大文档建设 | `中` |
| `B2` 多服务/monorepo | `N0 -> S1（跨服务因果链时）` | `O3中 O4中` | 把 symptom 当 cause；全仓乱喂或完全不补 task artifact 都会扩大误判 | `中` |
| `B3` 低测试遗留仓 | `N0（测试/回归优先）` | `O3强` | 相信文档或局部 patch，而不是先建立 preservation / regression 边界 | `中` |
| `B4` 业务知识重但代码表达弱 | `N0 -> S1（incident context / hidden rule 明显时）` | `O1中 O3中` | 不补 incident history、业务例外和运行时条件，导致修了表面没修根因 | `中` |

主要依据：

- [`round2/19-brownfield 最小 durable context stack 与成立条件.md`](../round2/19-brownfield%20最小%20durable%20context%20stack%20与成立条件.md) 已明确把“明确文件里的局部 bug”列为导航层通常就够的区间。
- [`../reference/paper-cognigent-bug-localization-dynamic-cognition.md`](../reference/paper-cognigent-bug-localization-dynamic-cognition.md) 与 [`../reference/paper-sgagent-repository-software-repair.md`](../reference/paper-sgagent-repository-software-repair.md) 都说明：真实 bug 经常不是孤立文件题，而是跨组件因果链和“understand before fix”问题。
- [`../reference/paper-debug2fix-interactive-debugging.md`](../reference/paper-debug2fix-interactive-debugging.md) 与 [`../reference/tool-claude-fix-software-bugs-faster.md`](../reference/tool-claude-fix-software-bugs-faster.md) 支持：bug fixing 的关键上下文常来自 runtime / debugging / cross-file investigation，而不是更厚的背景概览。
- [`../reference/tool-github-playwright-mcp-ui-debugging.md`](../reference/tool-github-playwright-mcp-ui-debugging.md) 进一步说明：对 UI bug，runtime / browser inspection、requirements clarification 和 review 本身就是调试栈的一部分。
- [`../reference/tool-kiro-bug-fix-paradox.md`](../reference/tool-kiro-bug-fix-paradox.md) 与 [`../reference/blog-yduman-agentic-coding-brownfield.md`](../reference/blog-yduman-agentic-coding-brownfield.md) 说明：复杂 bug 修复经常要补 `Bugfix document`、`fix-attempt file`、preservation tests 和人工验证，而不是直接跳 patch。
- [`../reference/paper-reporepair-documentation-enhanced-repair.md`](../reference/paper-reporepair-documentation-enhanced-repair.md) 与 [`../reference/paper-microservice-bug-localization-nl-summaries.md`](../reference/paper-microservice-bug-localization-nl-summaries.md) 则补充：一旦进入 repository / multi-repo repair，真正有价值的不是原始全仓上下文，而是 hierarchical docs / summaries 这类中间表示。
- [`../reference/paper-failed-agentic-prs-github.md`](../reference/paper-failed-agentic-prs-github.md) 再给了一层现实校准：真实 GitHub agent PR 里，bug-fix 本身就是 merge success 偏低的一类；一旦改动变大、跨文件，CI/CD 和 review dynamics 会明显左右结果。
- [`../reference/paper-risky-maintainers-breaking-changes.md`](../reference/paper-risky-maintainers-breaking-changes.md) 进一步补强：维护任务，尤其 refactoring / chore，比生成任务更容易引入 breaking changes，所以 preservation boundary 和 regression discipline 不应被低估。
- [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md) 的 `F6` 说明：若瓶颈本来只是定位和回归，先堆 knowledge layer 往往是错误投资。

当前判断：

- `T2` 仍然是当前最清晰的 `N0` 默认起点。
- 但这里的 `N0` 不等于“只搜到文件就结束”，而是：先导航、先复现、先验证，再决定要不要临时补 task artifact。
- 真正更容易触发升档的，不是“仓库大”，而是三类信号：
  - bug 横跨多个组件或服务，`symptom` 与 `cause` 分离
  - 改动虽然小，但 preservation boundary 很难说清
  - 根因依赖 incident history、业务例外或运行时条件

证据缺口：

- 直接针对 `T2` 的企业公开对照样本，仍少于 `T1/T4/T5`。
- 但 `2025-12` 到 `2026-03` 的 bug localization / repair / debugging workflow 材料，以及真实大样本 failed PR 研究，已经明显补强了这一行的任务机制证据。
- 所以这一行矩阵现在比 `v0` 更稳，但仍不宜被夸大成“复杂 bug 默认就该上重知识层”。

## 六、`T3` 跨模块改动前风险识别

### 任务定义

- 要动的不是一个点，而是一串模块、服务或流程
- 核心问题是判断影响面、回归面和边界条件

### 任务矩阵

| 系统类型 | 推荐路径 | 需要的组织前提 | 最常见失败点 | 证据强度 |
|---|---|---|---|---|
| `B1` 单体老系统 | `S1` | `O2中 O3中` | 只抓引用链，不补 architectural notes / runbook / 变更边界 | `中` |
| `B2` 多服务/monorepo | `S2` | `O1中 O2强 O3强 O4中` | 缺少 cross-service plan、边界规则和 handoff 资产 | `高` |
| `B3` 低测试遗留仓 | `S1（若 O3 弱则不要升 S2）` | `O3强` | 用 context 增加自信，却没有验证压回现实 | `中` |
| `B4` 业务知识重但代码表达弱 | `S2（含 rule externalization）` | `O1中 O2中 O3中 O5中` | 只看代码依赖，不把隐性规则、执行协议和历史例外外化 | `高` |

主要依据：

- [`22-brownfield 第三方公开案例证据表.md`](22-brownfield%20第三方公开案例证据表.md) 里的 EPAM、LegacyTranslate、Model-Driven、Guru 都支持：一旦任务跨模块，单纯导航开始不够，planning + grounding + validation 更重要。
- [`../reference/platform-salesforce-brownfield-agentic-ai.md`](../reference/platform-salesforce-brownfield-agentic-ai.md) 明确说明：在 `brownfield` 系统里，编译通过和局部测试通过，不等于满足累计约束；真正贵的是 `why / trade-offs / hidden rules`。
- [`../reference/paper-dual-helix-webgis-governance.md`](../reference/paper-dual-helix-webgis-governance.md) 进一步补强：在 domain constraints 重的系统里，需要 externalized knowledge、behavior protocol 和治理层，而不是只补结构分析。
- [`../reference/paper-agile-v-compliance-ready-engineering.md`](../reference/paper-agile-v-compliance-ready-engineering.md) 再补一条更制度化的证据：对 compliance-heavy 系统，verification、approval 和 audit artifact generation 必须嵌入交付循环，而不能事后补。
- [`../reference/paper-sgagent-repository-software-repair.md`](../reference/paper-sgagent-repository-software-repair.md) 也支持：repository-level maintenance 的关键，不只是“找到地方改”，而是逐步补全 global contextual awareness。
- [`../reference/paper-reporepair-documentation-enhanced-repair.md`](../reference/paper-reporepair-documentation-enhanced-repair.md) 与 [`../reference/paper-microservice-bug-localization-nl-summaries.md`](../reference/paper-microservice-bug-localization-nl-summaries.md) 进一步说明：对跨文件 / 多仓任务，更有效的不是 raw-code-first，而是可路由、可分层、可解释的 semantic abstraction。
- [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md) 里的 `F2/F3/F4` 说明：跨模块任务最怕 stale docs、无验证闭环和隐藏约束未外化。

当前判断：

- `T3` 是 `S2` 最有说服力的区间之一，尤其是在 `B2/B4`。
- 对 `B4` 来说，真正要补的不是“更多背景说明”，而是把 hidden rules、behavior constraints、review checklist 或 executable protocol 外化。
- 但对 `B3`，如果验证层弱，升级知识层未必安全。

## 七、`T4` 中断后继续做第二阶段改动

### 任务定义

- 第一阶段工作已经做过
- 现在要在新 session、新人或新 agent 接手下继续推进
- 核心问题是 continuity，而不是一次性理解

### 任务矩阵

| 系统类型 | 推荐路径 | 需要的组织前提 | 最常见失败点 | 证据强度 |
|---|---|---|---|---|
| `B1` 单体老系统 | `S1` | `O1中 O2中` | 没有可复用 task plan / summary，二次进入还要重扫 | `中` |
| `B2` 多服务/monorepo | `S2（clean handoff）` | `O1中 O2强 O3中` | 把旧调试痕迹整包留在长上下文；没有 compaction / handoff | `高` |
| `B3` 低测试遗留仓 | `S1（短 handoff + 强验证）` | `O3强` | handoff note 比代码更旧，导致错误前提跨 session 传播 | `中` |
| `B4` 业务知识重但代码表达弱 | `S2` | `O1中 O2中 O5中` | 第二阶段接手者拿不到前一阶段的 rationale / exception / incident decision | `中高` |

主要依据：

- [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md) 里的 `F5` 已经很硬。
- [`../reference/blog-joe-toppe-growing-agentic-codebase.md`](../reference/blog-joe-toppe-growing-agentic-codebase.md)、[`../reference/blog-clawstack-memory-system-v2.md`](../reference/blog-clawstack-memory-system-v2.md)、[`../reference/tool-anthropic-session-memory-compaction.md`](../reference/tool-anthropic-session-memory-compaction.md) 都在不同层面支持：没有 session hygiene、handoff 和 compaction，长任务 continuity 会持续崩。
- [`../reference/blog-yduman-agentic-coding-brownfield.md`](../reference/blog-yduman-agentic-coding-brownfield.md) 把 `plan file + session file + /clear 后重进` 直接写成日常流程，说明 continuity 已经是工程动作，不是抽象偏好。
- [`../reference/paper-codedelegator-context-pollution.md`](../reference/paper-codedelegator-context-pollution.md) 进一步指出：planning 与 implementation 混在同一 agent 上，会把 debugging traces 和 intermediate failures 累积成 context pollution。

当前判断：

- `T4` 是 `S2` 最硬的区间。
- 但这里的 `S2` 不是“把旧上下文一直背下去”，而是：clean handoff、fresh session、summary、compaction 和 state separation 的组合。
- 如果一个团队经常做第二段、第三段、跨周续接，却还只靠搜索和临时口头交接，理解税几乎一定会反复支付；如果还把污染过的旧轨迹整包延续，错误会一起续下去。

## 八、`T5` 新人 / 新 agent 接手历史上下文

### 任务定义

- 不是单次改动，而是“让新进入者尽快接住旧系统”
- 重点是缩短 onboarding 和减少重复解释

### 任务矩阵

| 系统类型 | 推荐路径 | 需要的组织前提 | 最常见失败点 | 证据强度 |
|---|---|---|---|---|
| `B1` 单体老系统 | `S1` | `O1中 O4中` | 只给静态文档，不给 guided path / code tour | `高` |
| `B2` 多服务/monorepo | `S2` | `O1强 O2中 O4中 O5中` | 想用一份根文件完成跨服务 onboarding | `中高` |
| `B3` 低测试遗留仓 | `S1` | `O3中 O4中` | 文档与真实行为不一致，新人越读越偏 | `中` |
| `B4` 业务知识重但代码表达弱 | `S2` | `O1强 O5强` | AI-only tour / code-only onboarding 无法承接隐性知识 | `高` |

主要依据：

- [`22-brownfield 第三方公开案例证据表.md`](22-brownfield%20第三方公开案例证据表.md) 的 LACY 是当前最强信号之一：expert-guided tours 明显优于 AI-only tours。
- [`../reference/blog-madewithlove-onboard-ai-like-developer.md`](../reference/blog-madewithlove-onboard-ai-like-developer.md) 也支持：高价值上下文并不是概览，而是 onboarding 时那些平时靠口头传下来的怪规则。
- [`../reference/paper-knowledge-activation-institutional-knowledge.md`](../reference/paper-knowledge-activation-institutional-knowledge.md) 进一步补强：对企业 brownfield，真正难交付的是 architecture / compliance / incident playbooks 这类 institutional knowledge；如果它们不能变成 action-ready knowledge units，新进入者仍会反复依赖资深工程师口头接力。
- [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md) 的 `F2/F4` 说明：如果 onboarding 资产 stale 或不含隐性约束，会把新进入者带偏。

当前判断：

- `T5` 不是“多一份文档”就能解决。
- 真正值钱的是：
  - expert-curated tour
  - scoped runbook
  - path-specific rules
  - 可继续维护的 handoff artifacts

## 九、什么时候才值得考虑 `S3` 平台化 stack

当前矩阵并没有把 `S3` 设成任何任务的默认路径。  
原因不是它没价值，而是当前公开证据还不够让它成为默认建议。

像 [`../reference/paper-logiclens-multi-repo-semantic-graph.md`](../reference/paper-logiclens-multi-repo-semantic-graph.md) 这类 `2026` 研究，已经能说明：

- 在 multi-repo large systems 里
- semantic graph / shared exploration substrate 确实有吸引力
- 尤其对 impact analysis、symptom-based debugging 和 cross-repo exploration

但它同样提醒我们：

- 这类能力天然依赖 preprocessing、semantic enrichment 和共享图底座
- 所以更像高条件下的升级项，而不是默认起点

而 [`../reference/platform-sourcegraph-shared-intelligence-layer.md`](../reference/platform-sourcegraph-shared-intelligence-layer.md) 也从企业产品视角补了一刀：

- shared intelligence layer 的确是在瞄准 cross-repo、historical context 和 architectural reasoning
- 但平台层自己也会做 feature removals 和聚焦取舍
- 这进一步说明 `S3` 不是“堆出来就稳定”的路线

目前更稳的升级条件是：

1. 系统主要落在 `B2/B4`
2. onboarding 高频
3. 多团队长期共享同一知识面
4. `O1/O2/O3/O5` 至少大多为 `中-强`
5. 已经先把 `S1/S2` 做顺了

如果这些条件不满足，先上 `S3` 很容易变成：

- 成本先行
- 维护滞后
- 最后又退回搜索和人工讲解

## 十、从矩阵里当前能压出的 6 条 operational rules

1. 不存在“知识层单飞”的推荐行。  
   当前所有相对成立的路径，都是 stack，而不是单一 wiki / memory / doc 产品。

2. `T2` 是最清晰的导航优先区间。  
   但它不是“纯文件定位题”；复杂 bug 往往还要补 runtime context、preservation boundary 和 task artifact。

3. `T4` 是最清晰的增强 stack 区间。  
   只要任务会跨 session 续做，handoff / summary / freshness / state separation 就不再是可选项。

4. `B3` 低测试遗留仓是最危险的系统类型。  
   这里最容易出现“知识越多、错误越自信”的反效果。

5. `B4` 业务知识重但代码表达弱，是 durable context 最有价值的系统类型之一。  
   但这里最值钱的不是 overview，而是隐性约束、行为协议和例外边界的外化。

6. 当前公开证据更支持“从 `N0` 升到 `S1/S2`”，不强支持“直接跳到 `S3`”。  

## 十一、残余边界

这一版矩阵仍保留四类边界：

1. `2025-12` 到 `2026-03` 的 bug localization / debugging / repair workflow 已补强 `T2` 机制证据，但直接企业任务对照样本仍少于 `T1/T4/T5`。
2. 显式写出“我们后来回滚/弃用某种 context 结构”的案例仍然偏少，尤其缺团队级公开复盘。
3. `B4` 的治理型 brownfield 公开材料虽有补强，且已覆盖 Salesforce / WebGIS / compliance-ready framework / institutional knowledge 等不同形态；但跨行业、可复核样本仍有限。
4. `S3` 平台化 stack 的公开可复核证据，仍明显弱于 `S1/S2`。

所以这份矩阵应被视为：

- `Phase 3` 的最终判读底图

而不是整轮的最终裁决稿；最终收束见：

- `25-brownfield 结论收拢与判决矩阵.md`
- `26-brownfield 验证升级最终总稿.md`
