# study_aider_vs_wiki 研究索引

> 状态：执行中
> 对应计划：`rev_spec_study/plan/PLAN-aider-vs-wiki-关注度差异研究.md`
> 对应执行计划：`rev_spec_study/plan/PLAN-aider-vs-wiki-关注度差异研究-执行.md`
> 研究目标：解释为什么 `wiki / knowledge base` 在 brownfield 理解上可能更有价值，却没有获得 `aider / repo map / ingest` 同等级别的公开关注度；并据此决定它在 brownfield AI coding 工作流中的位置

## 目录约定

后续所有中间状态和最终结果统一放在本目录。  
现在按轮次组织：

- `round1/`：第一轮基础研究
- `round2/`：第二轮强化论证
- `round3/`：第三轮 brownfield 验证升级
- `round4/`：第四轮残余边界专项验证
- `reference/`：跨 phase 可复用资料底稿

- `round1/00-README.md`
- `round1/01-统一指标对照表.md`
- `round1/02-时间线表.md`
- `round1/03-工作流分层图.md`
- `round1/04-采用摩擦矩阵.md`
- `round1/05-信任与陈旧化风险清单.md`
- `round1/06-社区信号摘要.md`
- `round1/07-公开热度与实际采用错位笔记.md`
- `round1/08-brownfield 决策结论.md`
- `round1/09-最终分析稿.md`
- `round1/10-研究反思与升级计划.md`
- `round2/00-README.md`
- `round2/11-强论点版总稿.md`
- `round2/12-反方最强论点与逐条回应.md`
- `round2/13-同仓同题实验设计.md`
- `round2/14-能力跃迁-方法跃迁-热度跃迁机制图.md`
- `round2/15-实验落地准备清单.md`
- `round2/16-互联网碎片证据整合.md`
- `round2/17-时间轴迁移证据链.md`
- `round2/18-外部实验与团队实践证据表.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`
- `round3/00-README.md`
- `round3/21-round3 验证假设-样本分层与证据评分.md`
- `round3/22-brownfield 第三方公开案例证据表.md`
- `round3/23-durable context 失败案例与失效条件.md`
- `round3/24-brownfield 任务-系统类型 证据矩阵.md`
- `round3/25-brownfield 结论收拢与判决矩阵.md`
- `round3/26-brownfield 验证升级最终总稿.md`
- `round4/00-README.md`
- `round4/27-round4 残余问题冻结-假设与排除项.md`
- `reference/00-README.md`
- `reference/phase6-round4 残余问题来源池与摘录.md`
- `reference/phase1-brownfield 第三方案例底稿.md`
- `reference/phase1-brownfield 候选来源池与待复审清单.md`
- `reference/phase1-brownfield 来源内容摘要集.md`
- `reference/phase3-brownfield 任务-系统类型矩阵底稿.md`
- `reference/phase4-brownfield 判决矩阵底稿.md`
- `reference/phase5-brownfield 最终结论底稿.md`
- `reference/enterprise-thoughtworks-legacy-modernization-ai.md`
- `reference/enterprise-epam-spec-kit-brownfield-portal.md`
- `reference/enterprise-rei-regulated-legacy-ai-adoption.md`
- `reference/blog-guru-ai-effectiveness-matrix-brownfield.md`
- `reference/enterprise-salesrabbit-acquisition-legacy-review.md`
- `reference/blog-hackafterdark-monolith-modernization-agents.md`
- `reference/blog-andrea-brownfield-multi-repo-ai-agents.md`
- `reference/news-infoq-stale-code-intelligence.md`
- `reference/news-infoq-agents-context-file-value-review.md`
- `reference/enterprise-c3-legacy-code-translation-modernization.md`
- `reference/tool-github-copilot-agentic-memory.md`
- `reference/tool-github-copilot-validation-tools.md`
- `reference/blog-buildmvpfast-repository-intelligence-2026.md`
- `reference/tool-github-agents-md-lessons-2500-repos.md`
- `reference/enterprise-ibm-brownfield-modernization-deterministic-agentic.md`
- `reference/tool-understand-anything-knowledge-graph.md`
- `reference/enterprise-firstline-behavior-first-legacy-modernization.md`
- `reference/enterprise-oteemo-energy-utility-modernization.md`
- `reference/paper-legacytranslate-api-aware-modernization.md`
- `reference/paper-model-driven-legacy-modernization-scale.md`
- `reference/blog-heavythought-legacy-modernization-control-plane.md`
- `reference/paper-lacy-expert-mentoring-code-tours.md`
- `reference/paper-archagent-architecture-recovery-cross-repo.md`
- `reference/blog-madewithlove-onboard-ai-like-developer.md`
- `reference/blog-joe-toppe-growing-agentic-codebase.md`
- `reference/blog-alex-context-infrastructure-bottleneck.md`
- `reference/paper-wink-coding-agent-misbehaviors.md`
- `reference/paper-codified-context-complex-codebase.md`
- `reference/community-reddit-legacy-ai-nearly-broke-everything.md`
- `reference/blog-aliou-coding-agents-team-scale.md`
- `reference/blog-addy-stop-using-init-agents-md.md`
- `reference/blog-clawstack-memory-system-v2.md`
- `reference/tool-anthropic-session-memory-compaction.md`
- `reference/paper-evaluating-agents-md-context-files.md`
- `reference/paper-impact-agents-md-efficiency.md`
- `reference/paper-cognigent-bug-localization-dynamic-cognition.md`
- `reference/paper-sgagent-repository-software-repair.md`
- `reference/paper-debug2fix-interactive-debugging.md`
- `reference/paper-reporepair-documentation-enhanced-repair.md`
- `reference/paper-microservice-bug-localization-nl-summaries.md`
- `reference/paper-dual-helix-webgis-governance.md`
- `reference/blog-yduman-agentic-coding-brownfield.md`
- `reference/platform-salesforce-brownfield-agentic-ai.md`
- `reference/tool-claude-fix-software-bugs-faster.md`
- `reference/tool-kiro-bug-fix-paradox.md`
- `reference/tool-github-playwright-mcp-ui-debugging.md`
- `reference/blog-armin-agentic-coding-things-didnt-work.md`
- `reference/paper-contextcov-executable-constraints.md`
- `reference/paper-knowledge-activation-institutional-knowledge.md`
- `reference/paper-failed-agentic-prs-github.md`
- `reference/paper-logiclens-multi-repo-semantic-graph.md`
- `reference/platform-sourcegraph-shared-intelligence-layer.md`
- `reference/paper-risky-maintainers-breaking-changes.md`
- `reference/paper-agile-v-compliance-ready-engineering.md`
- `reference/paper-codedelegator-context-pollution.md`

## 当前阶段

`第三轮：已完成，24/25/26 已定稿；第四轮：已启动，当前在 Phase 0 冻结残余问题、假设与来源池`

## 当前判断

- 第一轮已经把结构搭正，第二轮已经把论点压硬，并补上了动态时间轴、外部例子、community/open-source 证据和成立条件。
- `round3` 已完成 Phase 0-5；`24/25/26` 已从首版 `v0` 综合稿收束为定稿。
- `round4` 已单开，定位成“残余边界专项验证”，不再重开 `brownfield` 总论。
- `round4` 当前只处理 `26` 文末四个残余问题：`S3` ROI、`T2/B4` 的 `N0 -> S1`、团队级 rollback/abandon、以及 shared knowledge service 相对高质量 `S2` 的边界。
- 从这一轮开始，重要材料不只落在 `round*/` 文稿里，也同步落到 `reference/*.md`。
- `round4` 继续沿用这条规则：所有新增外部来源先本地化到 `reference/`，不能只留 URL。
- 当前已补到一批 `2026` 的漂移、memory 膨胀、compaction / handoff source card。
- 当前已补到 `2025-12` 到 `2026-03` 的 bug localization / debugging / summaries / governance / rollback / graph / context pollution source card，并已回写 `23/24/25/26`。
- 当前 `round3` 已闭合；残余未决问题已正式转入 `round4`。

## 当前已落盘产物

- `round1/00-README.md`
- `round1/01-统一指标对照表.md`
- `round1/02-时间线表.md`
- `round1/03-工作流分层图.md`
- `round1/04-采用摩擦矩阵.md`
- `round1/05-信任与陈旧化风险清单.md`
- `round1/06-社区信号摘要.md`
- `round1/07-公开热度与实际采用错位笔记.md`
- `round1/08-brownfield 决策结论.md`
- `round1/09-最终分析稿.md`
- `round1/10-研究反思与升级计划.md`
- `round2/11-强论点版总稿.md`
- `round2/12-反方最强论点与逐条回应.md`
- `round2/13-同仓同题实验设计.md`
- `round2/14-能力跃迁-方法跃迁-热度跃迁机制图.md`
- `round2/15-实验落地准备清单.md`
- `round2/16-互联网碎片证据整合.md`
- `round2/17-时间轴迁移证据链.md`
- `round2/18-外部实验与团队实践证据表.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`
- `round3/00-README.md`
- `round3/21-round3 验证假设-样本分层与证据评分.md`
- `round3/22-brownfield 第三方公开案例证据表.md`
- `round3/23-durable context 失败案例与失效条件.md`
- `round3/24-brownfield 任务-系统类型 证据矩阵.md`
- `round3/25-brownfield 结论收拢与判决矩阵.md`
- `round3/26-brownfield 验证升级最终总稿.md`
- `round4/00-README.md`
- `round4/27-round4 残余问题冻结-假设与排除项.md`
- `reference/00-README.md`
- `reference/phase6-round4 残余问题来源池与摘录.md`
- `reference/phase1-brownfield 第三方案例底稿.md`
- `reference/phase1-brownfield 候选来源池与待复审清单.md`
- `reference/phase1-brownfield 来源内容摘要集.md`
- `reference/phase3-brownfield 任务-系统类型矩阵底稿.md`
- `reference/phase4-brownfield 判决矩阵底稿.md`
- `reference/phase5-brownfield 最终结论底稿.md`
- `reference/enterprise-thoughtworks-legacy-modernization-ai.md`
- `reference/enterprise-epam-spec-kit-brownfield-portal.md`
- `reference/enterprise-rei-regulated-legacy-ai-adoption.md`
- `reference/blog-guru-ai-effectiveness-matrix-brownfield.md`
- `reference/enterprise-salesrabbit-acquisition-legacy-review.md`
- `reference/blog-hackafterdark-monolith-modernization-agents.md`
- `reference/blog-andrea-brownfield-multi-repo-ai-agents.md`
- `reference/news-infoq-stale-code-intelligence.md`
- `reference/news-infoq-agents-context-file-value-review.md`
- `reference/enterprise-c3-legacy-code-translation-modernization.md`
- `reference/tool-github-copilot-agentic-memory.md`
- `reference/tool-github-copilot-validation-tools.md`
- `reference/blog-buildmvpfast-repository-intelligence-2026.md`
- `reference/tool-github-agents-md-lessons-2500-repos.md`
- `reference/enterprise-ibm-brownfield-modernization-deterministic-agentic.md`
- `reference/tool-understand-anything-knowledge-graph.md`
- `reference/enterprise-firstline-behavior-first-legacy-modernization.md`
- `reference/enterprise-oteemo-energy-utility-modernization.md`
- `reference/paper-legacytranslate-api-aware-modernization.md`
- `reference/paper-model-driven-legacy-modernization-scale.md`
- `reference/blog-heavythought-legacy-modernization-control-plane.md`
- `reference/paper-lacy-expert-mentoring-code-tours.md`
- `reference/paper-archagent-architecture-recovery-cross-repo.md`
- `reference/blog-madewithlove-onboard-ai-like-developer.md`
- `reference/blog-joe-toppe-growing-agentic-codebase.md`
- `reference/blog-alex-context-infrastructure-bottleneck.md`
- `reference/paper-wink-coding-agent-misbehaviors.md`
- `reference/paper-codified-context-complex-codebase.md`
- `reference/community-reddit-legacy-ai-nearly-broke-everything.md`
- `reference/blog-aliou-coding-agents-team-scale.md`
- `reference/blog-addy-stop-using-init-agents-md.md`
- `reference/blog-clawstack-memory-system-v2.md`
- `reference/tool-anthropic-session-memory-compaction.md`
- `reference/paper-evaluating-agents-md-context-files.md`
- `reference/paper-impact-agents-md-efficiency.md`
- `reference/paper-cognigent-bug-localization-dynamic-cognition.md`
- `reference/paper-sgagent-repository-software-repair.md`
- `reference/paper-debug2fix-interactive-debugging.md`
- `reference/paper-reporepair-documentation-enhanced-repair.md`
- `reference/paper-microservice-bug-localization-nl-summaries.md`
- `reference/paper-dual-helix-webgis-governance.md`
- `reference/blog-yduman-agentic-coding-brownfield.md`
- `reference/platform-salesforce-brownfield-agentic-ai.md`
- `reference/tool-claude-fix-software-bugs-faster.md`
- `reference/tool-kiro-bug-fix-paradox.md`
- `reference/tool-github-playwright-mcp-ui-debugging.md`
- `reference/blog-armin-agentic-coding-things-didnt-work.md`
- `reference/paper-contextcov-executable-constraints.md`
- `reference/paper-knowledge-activation-institutional-knowledge.md`
- `reference/paper-failed-agentic-prs-github.md`
- `reference/paper-logiclens-multi-repo-semantic-graph.md`
- `reference/platform-sourcegraph-shared-intelligence-layer.md`
- `reference/paper-risky-maintainers-breaking-changes.md`
- `reference/paper-agile-v-compliance-ready-engineering.md`
- `reference/paper-codedelegator-context-pollution.md`

## 更新规则

- 每完成一个阶段，就更新本索引中的当前阶段和文件清单。
- 中间判断如果变化，要在对应产物文件中显式记录，不只保留在对话里。
