# round4 残余问题冻结-假设与排除项

> 状态：执行中
> 轮次：第四轮
> Phase：0
> 目的：把 `round3/26` 文末保留的四个残余边界问题冻结成 `round4` 的唯一主问题，并写清本轮假设、排除项、证据口径与起始来源池
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

## 一、本轮继承什么，不再重开什么

本轮默认直接继承下列判断：

- `brownfield` 里最优路线不是只靠导航，也不是直接堆大知识层，而是按任务、系统和组织前提选刚好够用的 stack 深度
- `N0 / S1 / S2 / S3` 四级路径已经成立
- `S1/S2` 是大多数真实团队更稳的默认升级区间
- `S3` 目前仍是条件升级项，不是默认起点
- `T2` 默认仍从导航起步，但复杂 bug 不是纯文件定位题
- `B3` 先补验证，`B4` 才是 durable context 更可能出硬价值的高区间

因此本轮不再重开：

- durable context stack 是否在增长
- `repo map` 是否还有价值
- `brownfield` 是否真的不同于 greenfield
- `B3 / B4` 的基础判型是否成立

## 二、本轮只保留四个残余问题

### 边界 1

- `S3` 的真实 ROI 边界，到底在哪里

### 边界 2

- `T2` 局部 bug 修复在 `B4` 中，何时会从 `N0` 升到 `S1`

### 边界 3

- 团队级 `rollback / abandon` 公开故事，到底能不能补到足够判断“哪些结构留不下来”

### 边界 4

- shared knowledge service 何时才会明显优于高质量 `S2`

## 三、本轮核心假设

### 假设 R1

- `S3` 的成立前提，不只是系统复杂，而是：
  多团队共享、高频 onboarding、跨仓依赖复杂、维护纪律稳定、且 `S1/S2` 已经跑顺

### 假设 R2

- `T2` 在 `B4` 中升级到 `S1` 的关键触发器，不是补丁大小，而是：
  hidden rules、preservation boundary、runtime diagnosis 成本、incident history 和业务约束外化需求

### 假设 R3

- 团队会回滚或放弃 context 结构，通常不是因为“AI 一点用也没有”，而是因为：
  结构没有进入高频流程、维护成本过高、信任阈值不足、或 context pollution 明显

### 假设 R4

- shared knowledge service 只有在跨团队复用价值明显超过本地维护成本时，才会比高质量 `S2` 更好

### 假设 R5

- 对合规 / 审计 / incident 约束重的 `brownfield`，真正值钱的是 executable governance，而不是更长的 passive text

## 四、排除项

本轮默认排除：

- 与四个残余问题无关的 agent 工具趋势
- 只讲“模型更强了”的一般材料
- 只给 capability list、不给任务机制或组织边界的产品文章
- `2025-06-01` 之前的旧材料主导判分
- 只保留 URL、没有本地化内容的引用

## 五、证据判读规则

### 规则 1

- `S3` 必须和“高质量 `S2`”比较，不能只和 `N0` 比

### 规则 2

- `T2/B4` 必须同时看升级样本和不升级样本，否则很容易把所有复杂 bug 都过度升级

### 规则 3

- 团队级 rollback / abandon 和个人经验复盘必须分开标注，不能混用

### 规则 4

- 任何看起来像“知识层生效”的收益，都要优先检查是不是其实来自：
  validation、debugging capability、review dynamics、ownership 或 executable governance

### 规则 5

- 所有新增外部来源，先写进 `reference/` 的 source card 或 phase 底稿，再回写主文稿

## 六、起始来源池

下面这些不是“未来可能会看”，而是本轮 Phase 0 已经确认要复用的本地来源。

### `S3 / shared knowledge service` 起始来源

- [`../reference/paper-logiclens-multi-repo-semantic-graph.md`](../reference/paper-logiclens-multi-repo-semantic-graph.md)
  说明 multi-repo semantic graph 为什么对 impact analysis 和 symptom-based debugging 有吸引力，但不提供长期 ROI 证据。
- [`../reference/platform-sourcegraph-shared-intelligence-layer.md`](../reference/platform-sourcegraph-shared-intelligence-layer.md)
  说明 shared intelligence layer 想解决什么，也提醒平台层自己同样需要 pruning。
- [`../reference/paper-knowledge-activation-institutional-knowledge.md`](../reference/paper-knowledge-activation-institutional-knowledge.md)
  提醒判断 `S3` 时不能只看知识量，还要看 knowledge architecture 是否 agent-consumable。
- [`../reference/paper-contextcov-executable-constraints.md`](../reference/paper-contextcov-executable-constraints.md)
  说明更高层 stack 的价值，很可能来自 executable governance，而不是更多文本。

### `T2 / B4 / N0 -> S1` 起始来源

- [`../reference/paper-cognigent-bug-localization-dynamic-cognition.md`](../reference/paper-cognigent-bug-localization-dynamic-cognition.md)
  说明 bug localization 往往卡在跨组件因果链，而不是单文件定位。
- [`../reference/paper-debug2fix-interactive-debugging.md`](../reference/paper-debug2fix-interactive-debugging.md)
  说明对复杂 bug，runtime debugging context 可能比厚文档更关键。
- [`../reference/tool-kiro-bug-fix-paradox.md`](../reference/tool-kiro-bug-fix-paradox.md)
  把 preservation boundary 和 bugfix document 这类 `S1` artifact 明确化。
- [`../reference/platform-salesforce-brownfield-agentic-ai.md`](../reference/platform-salesforce-brownfield-agentic-ai.md)
  说明 `B4` 的系统现实是“系统本身像 specification，why 却不在代码里”。
- [`../reference/paper-failed-agentic-prs-github.md`](../reference/paper-failed-agentic-prs-github.md)
  把 bug-fix 和大改动任务的现实失败率压到真实 PR 大样本上。
- [`../reference/paper-risky-maintainers-breaking-changes.md`](../reference/paper-risky-maintainers-breaking-changes.md)
  说明 maintenance tasks 的 breaking change 风险，比生成任务更值得警惕。

### `rollback / abandon` 起始来源

- [`../reference/blog-armin-agentic-coding-things-didnt-work.md`](../reference/blog-armin-agentic-coding-things-didnt-work.md)
  这是当前最清楚的“试过但没留下”的公开复盘之一。
- [`../reference/paper-failed-agentic-prs-github.md`](../reference/paper-failed-agentic-prs-github.md)
  可补现实工作流里 failure 的社会技术原因，不只看模型对错。
- [`../reference/paper-codedelegator-context-pollution.md`](../reference/paper-codedelegator-context-pollution.md)
  说明 context pollution 会把“更多上下文”变成反收益。

### `governance / audit / shared service` 交叉来源

- [`../reference/paper-contextcov-executable-constraints.md`](../reference/paper-contextcov-executable-constraints.md)
- [`../reference/paper-knowledge-activation-institutional-knowledge.md`](../reference/paper-knowledge-activation-institutional-knowledge.md)
- [`../reference/platform-sourcegraph-shared-intelligence-layer.md`](../reference/platform-sourcegraph-shared-intelligence-layer.md)

## 七、Phase 0 的完成标准

- 四个残余问题都已改写成可验证问题
- 每个问题都写清了支持证据和削弱证据
- 本地起始来源池已经从 `round3` cards 中重组完成
- `reference` 必须先落盘的规则已经固定

## 八、下一步文稿

- `28-team rollback-abandon 证据表.md`
- `29-T2-B4 升级边界证据表.md`
- `30-S3 与 shared knowledge service ROI 边界证据表.md`
- `31-round4 残余边界判决矩阵.md`
- `32-round4 残余边界最终结论.md`
