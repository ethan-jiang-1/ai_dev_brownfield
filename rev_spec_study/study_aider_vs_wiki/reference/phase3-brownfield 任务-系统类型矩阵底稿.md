# phase3-brownfield 任务-系统类型矩阵底稿

> 状态：已产出
> 用途：给 `round3/24-brownfield 任务-系统类型 证据矩阵.md` 提供可复用底稿，把每类任务背后的主要证据、失败提醒和推荐路径先压到本地

## 一、路径标签

- `N0`：导航优先
  - `repo map / search + 短 instructions + validation`
- `S1`：最小 stack
  - `N0 + 模块 docs / runbooks / specs + task plan`
- `S2`：增强 stack
  - `S1 + handoff / session summary / memory + freshness loop`
- `S3`：平台化 stack
  - `S2 + wiki / graph / visual layer`

当前默认：

- `S1/S2` 有较多公开支撑
- `S3` 目前仍是条件升级项，不是默认路线

## 二、`T1` 冷启动理解旧系统

### 主支撑

- [`../round3/22-brownfield 第三方公开案例证据表.md`](../round3/22-brownfield%20第三方公开案例证据表.md)
  - Thoughtworks：旧前端系统冷启动 + guardrails + tests + expert review
  - EPAM：`constitution/spec/plan/tasks` 在探索 `280K` 行 brownfield 门户中有效
  - LACY：expert-guided tour 明显强于 AI-only
- [`blog-madewithlove-onboard-ai-like-developer.md`](blog-madewithlove-onboard-ai-like-developer.md)
  - onboarding 时真正值钱的是口头怪规则的外化
- [`paper-knowledge-activation-institutional-knowledge.md`](paper-knowledge-activation-institutional-knowledge.md)
  - institutional knowledge 的真正难点不是“有没有文档”，而是能否把 architecture / compliance / incident playbooks 变成 action-ready knowledge units

### 主要失败提醒

- [`../round3/23-durable context 失败案例与失效条件.md`](../round3/23-durable%20context%20失败案例与失效条件.md)
  - `F1`：大总说明书会让冷启动更噪
  - `F2`：stale docs 会把初始理解直接带偏
  - `F4`：隐性约束没写下来时，代码导航并不够

### 当前初判

- `B1 -> S1`
- `B2 -> S2`
- `B3 -> S1（验证优先）`
- `B4 -> S2`

## 三、`T2` 接手已知局部 bug

### 主支撑

- [`../round2/19-brownfield 最小 durable context stack 与成立条件.md`](../round2/19-brownfield%20最小%20durable%20context%20stack%20与成立条件.md)
  - 已把“明确文件里的局部 bug”列成导航层通常足够的区间
- [`paper-cognigent-bug-localization-dynamic-cognition.md`](paper-cognigent-bug-localization-dynamic-cognition.md)
  - 复杂 bug 常常不是孤立文件题，而是跨组件因果链
- [`paper-sgagent-repository-software-repair.md`](paper-sgagent-repository-software-repair.md)
  - localization 和 fix 之间存在 reasoning gap，需要逐步补全上下文
- [`paper-debug2fix-interactive-debugging.md`](paper-debug2fix-interactive-debugging.md)
  - runtime debugging information 是 bug fixing 的关键上下文
- [`tool-github-playwright-mcp-ui-debugging.md`](tool-github-playwright-mcp-ui-debugging.md)
  - UI bug 调试依赖 runtime / browser inspection / requirement clarification
- [`tool-kiro-bug-fix-paradox.md`](tool-kiro-bug-fix-paradox.md)
  - preservation boundary 和 bugfix artifact 对复杂 bug 很关键
- [`paper-reporepair-documentation-enhanced-repair.md`](paper-reporepair-documentation-enhanced-repair.md)
  - 层级化 documentation 可作为 repository-level repair 的 localization scaffold
- [`paper-microservice-bug-localization-nl-summaries.md`](paper-microservice-bug-localization-nl-summaries.md)
  - 在多仓微服务里，NL summaries 可显著优于 raw-code-first 路径
- [`paper-failed-agentic-prs-github.md`](paper-failed-agentic-prs-github.md)
  - 真实 GitHub agent PR 里，bug-fix 任务更难 merge；没 merge 的 PR 更大、更跨文件，也更常卡在 CI / review
- [`paper-risky-maintainers-breaking-changes.md`](paper-risky-maintainers-breaking-changes.md)
  - 维护任务比生成任务更容易出现 breaking changes，尤其 refactoring / chore

### 主要失败提醒

- [`../round3/23-durable context 失败案例与失效条件.md`](../round3/23-durable%20context%20失败案例与失效条件.md)
  - `F6`：导航问题误做成知识层问题
  - `F3`：低测试环境里，局部修复也不能把文档当事实

### 当前初判

- `B1 -> N0`
- `B2 -> N0（跨仓 / 跨服务根因链时可临时升 S1）`
- `B3 -> N0（测试/回归优先）`
- `B4 -> N0 -> S1`

### 当前缺口

- 直接企业公开、任务级、可复核的“旧 bug 修复”证据仍偏少
- 但 `2025-12` 到 `2026-03` 的论文与 workflow 材料，已经明显补强：
  - complex root cause chain
  - runtime diagnosis
  - preservation boundary
  - repository / microservice summaries
  这些例外信号

## 四、`T3` 跨模块改动前风险识别

### 主支撑

- [`../round3/22-brownfield 第三方公开案例证据表.md`](../round3/22-brownfield%20第三方公开案例证据表.md)
  - EPAM：spec / plan / review 的 stack 更像“协作式工程”
  - LegacyTranslate：grounding + compiler feedback
  - Model-Driven：显式中间模型整合 structure / dependencies / semantic metadata
  - Guru：复杂 brownfield 的收益高度依赖 context + architecture decision
- [`platform-salesforce-brownfield-agentic-ai.md`](platform-salesforce-brownfield-agentic-ai.md)
  - 结构正确和系统正确不是一回事；hidden rules / cumulative constraints 必须外化
- [`paper-dual-helix-webgis-governance.md`](paper-dual-helix-webgis-governance.md)
  - 业务约束重时，knowledge / behavior / skills 三轨治理比纯结构分析更稳
- [`paper-agile-v-compliance-ready-engineering.md`](paper-agile-v-compliance-ready-engineering.md)
  - compliance-heavy 系统里，verification / approval / audit artifact generation 必须嵌入主流程
- [`paper-sgagent-repository-software-repair.md`](paper-sgagent-repository-software-repair.md)
  - repository-level maintenance 需要更强的 global contextual awareness
- [`paper-reporepair-documentation-enhanced-repair.md`](paper-reporepair-documentation-enhanced-repair.md)
  - 层级化文档可以帮助 fault localization 和跨文件 repair 路径
- [`paper-microservice-bug-localization-nl-summaries.md`](paper-microservice-bug-localization-nl-summaries.md)
  - 对 `B2` 系统，分层 summaries 和 top-down routing 很关键

### 主要失败提醒

- [`../round3/23-durable context 失败案例与失效条件.md`](../round3/23-durable%20context%20失败案例与失效条件.md)
  - `F2`：stale docs 会污染影响面判断
  - `F3`：没有 validation，风险识别无法自证
  - `F4`：跨模块任务最容易被隐藏业务约束反杀

### 当前初判

- `B1 -> S1`
- `B2 -> S2`
- `B3 -> S1（若 O3 弱则不要升 S2）`
- `B4 -> S2`

## 五、`T4` 中断后继续做第二阶段改动

### 主支撑

- [`blog-joe-toppe-growing-agentic-codebase.md`](blog-joe-toppe-growing-agentic-codebase.md)
  - ghost context、requirement drift、context hygiene
- [`blog-clawstack-memory-system-v2.md`](blog-clawstack-memory-system-v2.md)
  - `MEMORY.md` 回潮、`/new` 丢 working state、tool-result tax
- [`tool-anthropic-session-memory-compaction.md`](tool-anthropic-session-memory-compaction.md)
  - proactive compaction / background memory
- [`tool-github-copilot-agentic-memory.md`](tool-github-copilot-agentic-memory.md)
  - stale branch memory risk
- [`blog-yduman-agentic-coding-brownfield.md`](blog-yduman-agentic-coding-brownfield.md)
  - `plan file + session file + /clear` 已是实际 continuity workflow
- [`paper-codedelegator-context-pollution.md`](paper-codedelegator-context-pollution.md)
  - clean handoff / state separation 比无差别累积上下文更稳

### 主要失败提醒

- [`../round3/23-durable context 失败案例与失效条件.md`](../round3/23-durable%20context%20失败案例与失效条件.md)
  - `F5` 是这一任务最直接的 failure bucket

### 当前初判

- `B1 -> S1`
- `B2 -> S2（clean handoff）`
- `B3 -> S1（短 handoff + 强验证）`
- `B4 -> S2`

## 六、`T5` 新人 / 新 agent 接手历史上下文

### 主支撑

- [`../round3/22-brownfield 第三方公开案例证据表.md`](../round3/22-brownfield%20第三方公开案例证据表.md)
  - LACY：expert-guided tours vs AI-only tours
- [`blog-madewithlove-onboard-ai-like-developer.md`](blog-madewithlove-onboard-ai-like-developer.md)
  - 像 onboarding 新开发者一样给 AI 做 repo-specific guidance
- [`paper-knowledge-activation-institutional-knowledge.md`](paper-knowledge-activation-institutional-knowledge.md)
  - onboarding 和跨团队接手的瓶颈，常在 institutional knowledge delivery，而不是代码可见性本身

### 主要失败提醒

- [`../round3/23-durable context 失败案例与失效条件.md`](../round3/23-durable%20context%20失败案例与失效条件.md)
  - `F2`：新进入者最怕吃到 stale docs
  - `F4`：只看代码学不会系统怪规则

### 当前初判

- `B1 -> S1`
- `B2 -> S2`
- `B3 -> S1`
- `B4 -> S2`

## 七、当前总判断

这一批底稿压下来之后，最稳定的图景是：

1. `T2` 是当前最清晰的导航优先区间，但跨仓根因链、runtime diagnosis 和 preservation boundary 是明确例外。
2. `T4` 是当前最清晰的增强 stack 区间，而且真正值钱的是 clean handoff / state separation。
3. `B3` 低测试遗留仓，不是 durable context 最好用的系统类型，而是最危险的系统类型。
4. `B4` 业务知识重而代码表达弱，是真正值得投 context 外化和治理协议的高价值区间。
5. 当前公开证据更支持先从 `N0 -> S1 -> S2` 逐层升级，不支持一刀切直接跳 `S3`。
