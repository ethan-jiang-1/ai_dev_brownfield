# reference

> 状态：已完成到 `round3`
> 作用：把 `study_aider_vs_wiki/` 研究过程中可跨阶段复用、且与当前研究直接相关的内容搬到本地，不让重要材料只埋在 `round*/` 主文稿里
> 当前术语口径：`repository-scoped durable context for coding agents`
> 说明：`reference/` 保留不同阶段的材料沉淀方式，但引用这些底稿时，应以当前统一口径解释 `wiki / repo-local / durable context stack` 的层级关系

## 用途

这里不负责写研究主叙事。  
这里负责沉淀：

- 可复用的案例相关内容
- 失败模式底稿
- 证据评分底稿
- 长期会反复引用的摘录与判断依据

## 与 round 文稿的分工

- `round1/ round2/ round3/`：负责研究判断、阶段推进、结论收束
- `reference/`：负责把重要材料沉成可复用 MD 底稿

不要把两者混成一份大文稿。

## 从 round3 开始的默认规则

1. 每个 phase 除了研究主文稿外，都至少同步一份 `reference/*.md`
2. 只有 `study` 文稿和对应 `reference` 底稿都落盘后，该 phase 才算真正完成
3. 所有要进入 `study` 主文稿的外部来源，先在本目录形成一份本地 MD 摘录或底稿
4. `reference` 默认采用“单来源一文件”的 source card 形式；汇总表是补充，不是替代
5. `reference` 优先保留原始证据结构、案例标签、评分依据和可复用摘录
6. `reference` 文件默认尽量面向复用，不重复写大段研究结论

这条规则在 `round3` 后半段继续沿用，而且更严格：

- 只要新增外部 URL 对残余边界问题有价值，就必须先本地化
- 不能只留链接或只摘极少量引用
- 要把和研究直接相关的实质内容搬到本地

## 本地化原则

- 不依赖“以后再上网翻原文”才能恢复上下文
- 重要来源先转成与本研究相关的本地摘录
- 以提炼本质、保留可复用判断为主，不做整篇照搬
- 目标不是整篇归档，而是把我们感兴趣、后续会反复用到的内容搬过来

## source card 默认结构

每张 source card 默认尽量写清：

- 原始 URL
- 作者 / 机构
- 日期
- 与本研究的关联
- 关键内容提炼
- 可复用结论
- 不能过度解读的边界

## 时间窗口

- `round3` 核心证据默认只保留 `2025-06-01` 之后的材料
- `2026` 年材料优先级最高
- 更早材料可以本地存档，但要明确标成“历史背景”，不参与当前核心判分

## 当前状态

- `round3` 已完成
- Phase 1 开始后，重要第三方 `brownfield` 案例会同步落到这里
- Phase 2 现在也已经同步沉淀 `2026` 的失败 / 漂移 / bloat / compaction source card
- Phase 3 已开始沉淀任务-系统类型矩阵底稿，供后续判决矩阵复用
- Phase 4 已开始沉淀判决矩阵底稿，供最终总稿收束复用
- Phase 3-5 已把 `2025-12` 到 `2026-03` 的 bug repair / summaries / governance / rollback / graph / context pollution source card 回写进 `23/24/25/26`，相关文稿已完成 round3 定稿
- 残余边界问题的来源池已单独落盘：
  `phase6-残余问题来源池与摘录.md`

## 本轮已补的 2025-12 到 2026 重点 source cards

- `paper-cognigent-bug-localization-dynamic-cognition.md`
- `paper-sgagent-repository-software-repair.md`
- `paper-debug2fix-interactive-debugging.md`
- `paper-reporepair-documentation-enhanced-repair.md`
- `paper-microservice-bug-localization-nl-summaries.md`
- `paper-dual-helix-webgis-governance.md`
- `blog-yduman-agentic-coding-brownfield.md`
- `platform-salesforce-brownfield-agentic-ai.md`
- `tool-claude-fix-software-bugs-faster.md`
- `tool-kiro-bug-fix-paradox.md`
- `tool-github-playwright-mcp-ui-debugging.md`
- `blog-armin-agentic-coding-things-didnt-work.md`
- `paper-contextcov-executable-constraints.md`
- `paper-knowledge-activation-institutional-knowledge.md`
- `paper-failed-agentic-prs-github.md`
- `paper-logiclens-multi-repo-semantic-graph.md`
- `platform-sourcegraph-shared-intelligence-layer.md`
- `paper-risky-maintainers-breaking-changes.md`
- `paper-agile-v-compliance-ready-engineering.md`
- `paper-codedelegator-context-pollution.md`

这些卡片已经回写到：

- `round3/24-brownfield 任务-系统类型 证据矩阵.md`
- `round3/25-brownfield 结论收拢与判决矩阵.md`
- `round3/26-brownfield 验证升级最终总稿.md`
