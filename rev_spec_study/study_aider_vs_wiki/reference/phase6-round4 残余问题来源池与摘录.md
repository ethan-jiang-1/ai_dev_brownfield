# phase6 round4 残余问题来源池与摘录

> 状态：执行中
> 关联轮次：`study_aider_vs_wiki/round4/`
> 关联 phase：`Phase 0`
> 用途：把 `round4` 一开始就确定会反复复用的本地 source cards 重组到一个来源池里，不让残余边界研究只活在计划文件里
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

## 一、这份底稿负责什么

这份文件不是最终判决稿。  
它负责：

- 把 `round4` 的四个残余问题映射到已经落盘的本地 cards
- 先提炼每张卡当前最有价值的实质内容
- 明确哪些地方已有技术吸引力证据，哪些地方仍缺团队级 ROI 或对照证据

## 二、残余问题 1：`S3` / shared intelligence layer 的 ROI 边界

### [`paper-logiclens-multi-repo-semantic-graph.md`](paper-logiclens-multi-repo-semantic-graph.md)

- 这张卡最值钱的地方，是把 multi-repo large systems 的难点写成：
  结构分散、domain logic 隐含、runtime behavior 难聚合。
- 它说明 semantic multi-repo graph 对：
  impact analysis、symptom-based debugging、cross-repo exploration
  确实有天然吸引力。
- 但它仍然停在“技术上为什么诱人”，还没有给长期 ROI、维护成本、团队 adoption 的硬证据。

### [`platform-sourcegraph-shared-intelligence-layer.md`](platform-sourcegraph-shared-intelligence-layer.md)

- 这张卡说明 shared intelligence layer 想解决的真实痛点是：
  cross-repository dependencies、historical context、architectural decisions。
- 它也给了一个很有用的反向信号：
  平台层自己也会 pruning，不是做出来就会自然稳定。
- 因此它适合支持：
  `S3` 为什么有吸引力。
  但它还不足以单独证明：
  `S3` 已经比高质量 `S2` 更值。

### [`paper-knowledge-activation-institutional-knowledge.md`](paper-knowledge-activation-institutional-knowledge.md)

- 这张卡把瓶颈压成了 `knowledge architecture`，不是单纯模型能力。
- 它提醒我们：
  如果 institutional knowledge 还停留在人类文档形态，平台化本身未必带来收益。
- 对 `S3` 判边很重要的一刀是：
  判断 shared service 时，要看它有没有把知识变成 agent-consumable primitive，而不是只看它是不是“统一平台”。

### [`paper-contextcov-executable-constraints.md`](paper-contextcov-executable-constraints.md)

- 这张卡说明 passive instruction files 很容易 drift。
- 真正更硬的收益，来自把约束变成 executable checks。
- 它对 `S3` 的启发是：
  如果更高层平台只是聚合更多文本，而没有更强的 executable governance，它的 ROI 可能会被高估。

### 当前未闭合点

- 还缺“高质量 `S2` 已经足够”的公开反例池
- 还缺长期维护 / pruning / ownership 成本的公开对照
- 还缺多团队共享知识服务相对 `S2` 的硬收益比较

## 三、残余问题 2：`T2` 在 `B4` 中何时 `N0 -> S1`

### [`paper-cognigent-bug-localization-dynamic-cognition.md`](paper-cognigent-bug-localization-dynamic-cognition.md)

- 这张卡最重要的价值，是说明 bug localization 不总是文件定位题。
- 一旦根因依赖跨组件关系，单靠静态可疑度或孤立分析就不稳。
- 这支持：
  `T2` 不能被粗暴地全部留在 `N0`。
  但它还没说明什么时候一定要补 durable artifact。

### [`paper-debug2fix-interactive-debugging.md`](paper-debug2fix-interactive-debugging.md)

- 这张卡强调 bug fix 经常真正缺的是 runtime context，而不是更多背景说明。
- 它迫使我们在 `round4` 区分两种升级：
  一种是调试工具升级。
  另一种是 task artifact 升级。
- 这意味着：
  不是所有复杂 bug 都该直接上 `S1`。

### [`tool-kiro-bug-fix-paradox.md`](tool-kiro-bug-fix-paradox.md)

- 这张卡把 `S1` 的核心价值写得最清楚：
  不是 overview，而是 bugfix document、bug condition、preservation tests、root-cause hypothesis。
- 它对 `round4` 很关键，因为它把：
  `什么时候需要 artifact`
  这个问题从感觉判断，推进成 fix boundary 判断。

### [`platform-salesforce-brownfield-agentic-ai.md`](platform-salesforce-brownfield-agentic-ai.md)

- 这张卡说明 `B4` 的难点不是“结构看不见”，而是：
  why、trade-off、constraint rationale 不在代码里。
- 它给的 trigger 例子也很重要：
  测试通过，仍然可能因为系统累计约束而错。
- 这支持：
  `B4` 中有一类 bug，即使 patch 很小，也可能需要把隐性规则显式外化。

### [`paper-failed-agentic-prs-github.md`](paper-failed-agentic-prs-github.md)

- 真实世界里 bug-fix 的 merge success 并不高。
- PR 一旦变大、跨文件、过不了 CI，失败概率显著上升。
- 这说明：
  `T2` 的难点不只是定位，还包含 validation、review 和任务对齐。

### [`paper-risky-maintainers-breaking-changes.md`](paper-risky-maintainers-breaking-changes.md)

- 这张卡补了一条很硬的现实校准：
  maintenance tasks 的 breaking-change 风险高于生成任务。
- 这说明：
  对 `T2/B4` 的升级判断，不能只看“能不能修掉 bug”，还要看 preservation 风险。

### 当前未闭合点

- 还缺“哪些复杂 bug 只需要 runtime tooling，不需要 `S1` artifact”的明确反例
- 还缺企业公开材料，把 `B4` hidden rules 与 `N0 -> S1` 升级条件直接说透

## 四、残余问题 3：团队级 `rollback / abandon` 证据缺口

### [`blog-armin-agentic-coding-things-didnt-work.md`](blog-armin-agentic-coding-things-didnt-work.md)

- 这是当前最清楚的公开“删掉没留下来的东西”的复盘之一。
- 它支持：
  slash commands、hooks、sub-agent continuity 这类结构，不会因为存在过就自动留下来。
- 但它目前仍主要是个人工作流证据，不足以直接升级成团队级规律。

### [`paper-failed-agentic-prs-github.md`](paper-failed-agentic-prs-github.md)

- 这张卡补的是团队协作侧失败结构：
  reviewer engagement、duplicate PR、misalignment、CI 未过。
- 它不能直接证明某个 helper 被删掉了，
  但能说明很多失败并不是“模型单点失误”，而是 socio-technical workflow 没闭合。

### [`paper-codedelegator-context-pollution.md`](paper-codedelegator-context-pollution.md)

- 这张卡说明长任务里把 planning、debugging 和 implementation 混在同一上下文，会制造 context pollution。
- 对 rollback / abandon 线很重要的一点是：
  有些结构之所以留不下来，不是因为它“不够高级”，而是因为它持续制造污染和维护税。

### 当前未闭合点

- 还缺团队级公开故事：
  哪些 shared memory / workflow helper 被真正删掉、收紧、换形态
- 还缺“为什么删”的组织层解释：
  是低频、低信任、低收益，还是 ownership 缺失

## 五、残余问题 4：何时 shared knowledge service 明显优于高质量 `S2`

### 目前已有的交叉判断

- `LogicLens` 和 `Sourcegraph 7.0` 提供了 `S3` 的技术吸引力和平台想象力。
- `Knowledge Activation` 和 `ContextCov` 提供了另一条更硬的判尺：
  真正值钱的是 agent-consumable knowledge architecture 与 executable governance。
- 这意味着：
  round4 要防止把“统一平台”直接等同于“明显优于高质量 `S2`”。

### 当前最值得继续验证的差分点

- 是否存在明显的跨团队复用频率阈值
- 是否存在明显的 onboarding / cross-repo dependency 阈值
- 是否必须先有强 `O1/O2/O3/O5`，shared service 才不会迅速失真
- 平台层的真正护城河，是否来自：
  pruning、governance、auditability
  而不是“更多知识”

## 六、Phase 0 后的推进建议

优先推进顺序：

1. 先补团队级 `rollback / abandon`
2. 再补 `T2/B4` 的升级触发器与反例
3. 最后压 `S3` 与 high-quality `S2` 的 ROI 边界

原因：

- 团队级 rollback 现在是最明显的证据缺口
- `T2/B4` 的触发边界一旦压清，会直接影响 `S1` 的适用面
- `S3` ROI 判边最容易被厂商叙事带偏，应该放在已有反面证据和交叉判尺之后再收
