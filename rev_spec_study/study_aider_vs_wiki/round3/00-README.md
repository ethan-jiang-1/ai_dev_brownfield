# round3

> 状态：已完成
> 说明：这一层不再是预留目录，而是正式承接 `brownfield` 主问题上的第三轮验证升级。
> 当前前置：[`../round2/00-README.md`](../round2/00-README.md)
> round3 计划：[`../../plan/PLAN-aider-vs-wiki-round3-brownfield-验证升级.md`](../../plan/PLAN-aider-vs-wiki-round3-brownfield-验证升级.md)

## 当前阶段

- `Round 3：已完成`
- `24/25/26` 已定稿
- 后续承接：
  [`../round4/00-README.md`](../round4/00-README.md)
  [`../../plan/PLAN-aider-vs-wiki-round4-残余边界专项验证.md`](../../plan/PLAN-aider-vs-wiki-round4-残余边界专项验证.md)
- 前置完成：
  [`21-round3 验证假设-样本分层与证据评分.md`](21-round3%20验证假设-样本分层与证据评分.md)
  [`22-brownfield 第三方公开案例证据表.md`](22-brownfield%20第三方公开案例证据表.md)
  [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md)
- 当前执行稿：
  [`24-brownfield 任务-系统类型 证据矩阵.md`](24-brownfield%20任务-系统类型%20证据矩阵.md)
  [`25-brownfield 结论收拢与判决矩阵.md`](25-brownfield%20结论收拢与判决矩阵.md)
  [`26-brownfield 验证升级最终总稿.md`](26-brownfield%20验证升级最终总稿.md)
  [`27-知识文件的组织方式与内容优先级.md`](27-知识文件的组织方式与内容优先级.md)
- 当前状态：`24/25/26` 已由 `v0` 工作稿收束为定稿；`27` 为补充说明（文件组织与内容优先级）；文末四个残余边界问题已转入 `round4` 专项验证

## 推进方式

这一轮不按“继续搜资料”推进，而按 progressive phases 推进：

1. 先冻结继承假设、样本分层、证据评分与组织前提
2. 再补第三方 brownfield 案例
3. 再补失败模式与失效条件
4. 再压成任务型证据矩阵
5. 再收拢成统一判决矩阵
6. 最后才收束总稿

这样做的目的，是防止 `round3` 重复 `round2` 的公开补证逻辑，也防止题目从 `brownfield` 漂走。

## 不可漂移的主约束

这一轮已经启动，有一个不能再丢的主轴：

- 研究对象始终是 `brownfield`

也就是：

- 大仓
- 遗留系统
- 多年演化代码
- 隐性知识重
- 多次进入、多次中断、多角色接力
- AI agent 很容易反复付“重新理解税”的系统

这一轮默认不研究：

- `greenfield` 新项目怎么更快搭起来
- 纯 prompt engineering 技巧
- 与 brownfield 无关的一般性 agent 玩法

原因很简单：

- 新项目现在对 AI coding agent 已经不是最头疼的问题
- 真正难的是“大山工程”里的持续理解、持续协作、持续正确修改

所以 `round3` 必须继续沿着这个轨迹：

- `brownfield` 里的导航层为什么还必要
- `brownfield` 里的 durable context 为什么开始必要
- 哪些新做法在 `brownfield` 里真的更有效
- 它们在什么条件下成立，又在什么条件下失效

## 当前承接关系

`round3` 不是一个独立新题，而是承接前两轮的未闭合问题继续推进：

- [`../round1/00-README.md`](../round1/00-README.md)：负责把问题框架搭正
- [`../round1/10-研究反思与升级计划.md`](../round1/10-研究反思与升级计划.md)：定义了为什么必须从第一轮升级
- [`../round2/00-README.md`](../round2/00-README.md)：定义了第二轮如何继承第一轮
- [`../round2/16-互联网碎片证据整合.md`](../round2/16-互联网碎片证据整合.md)：给出了当前最重要的外部证据汇总
- [`../round2/19-brownfield 最小 durable context stack 与成立条件.md`](../round2/19-brownfield%20最小%20durable%20context%20stack%20与成立条件.md)：把第二轮结论压回了 `brownfield` 工程条件
- [`../round2/20-社区与开源采纳证据补强.md`](../round2/20-社区与开源采纳证据补强.md)：说明公开生态里已经出现 repo-local durable context 的真实增长信号

这一轮现在已经明确承接两件事：

- 它具体承接了 `round2` 的哪个未闭合问题
- 它为什么不能只作为 `round2` 的补丁，而必须单开一轮

更具体地说，`round2` 的尾巴其实已经把 `round3` 的方向暗示出来了：

- `precision navigation` 仍然必要，但不再是全部
- `durable context stack` 在更强 agent 时代开始更可行
- 对 `brownfield` 来说，真正值得继续研究的，不是“谁更火”，而是“哪些新做法在大山工程里真的更有效”

## 设计原则

后续新一轮如果继续推进，应该满足下面三条：

1. 不是简单重复 `round1` 或 `round2`。
2. 必须明确说明它承接了前一轮哪些结论，挑战了前一轮哪些判断。
3. 每一轮都尽量自包含：读者只看本轮 README，也能知道本轮的目标、输入、输出和局限。

## round3 研究问题应该怎样收窄

这一轮的问题不应再写成宽泛的：

- `Aider vs Wiki`

也不应漂成：

- AI coding agent 下一代工作流

更合适的写法是：

- 在 `brownfield` 大仓里，`precision navigation` 和 `durable context stack` 各自解决什么问题
- 在哪些真实条件下，新的 durable context 做法比旧的一次次重新扫仓更有效
- 哪些公开案例能说明“它有效”，哪些失败案例能说明“它为什么失效”

## 当前最可能的 round3 方向

- Phase 0 先冻结验证假设、样本分层、组织前提、反因果检查和证据评分
- 补第三方企业/团队公开复盘，专看 `brownfield` 大仓理解与协作
- 找失败案例：什么时候 durable context 反而变成污染层
- 真正执行或整理 `同仓同题` 型任务验证，但任务必须是 `brownfield` 问题，不是 greenfield feature 开发
- 把问题从 `Aider vs Wiki` 正式升级成：
  `brownfield` 下的 `precision navigation vs durable context stack`

## 文件

- `21-round3 验证假设-样本分层与证据评分.md`
- `22-brownfield 第三方公开案例证据表.md`
- `23-durable context 失败案例与失效条件.md`
- `24-brownfield 任务-系统类型 证据矩阵.md`
- `25-brownfield 结论收拢与判决矩阵.md`
- `26-brownfield 验证升级最终总稿.md`
- `../reference/phase3-brownfield 任务-系统类型矩阵底稿.md`
- `../reference/phase4-brownfield 判决矩阵底稿.md`
- `../reference/phase5-brownfield 最终结论底稿.md`
- `../reference/blog-aliou-coding-agents-team-scale.md`
- `../reference/blog-addy-stop-using-init-agents-md.md`
- `../reference/blog-clawstack-memory-system-v2.md`
- `../reference/tool-anthropic-session-memory-compaction.md`
- `../reference/paper-cognigent-bug-localization-dynamic-cognition.md`
- `../reference/paper-sgagent-repository-software-repair.md`
- `../reference/paper-debug2fix-interactive-debugging.md`
- `../reference/paper-reporepair-documentation-enhanced-repair.md`
- `../reference/paper-microservice-bug-localization-nl-summaries.md`
- `../reference/paper-dual-helix-webgis-governance.md`
- `../reference/blog-yduman-agentic-coding-brownfield.md`
- `../reference/platform-salesforce-brownfield-agentic-ai.md`
- `../reference/tool-claude-fix-software-bugs-faster.md`
- `../reference/tool-kiro-bug-fix-paradox.md`
- `../reference/tool-github-playwright-mcp-ui-debugging.md`
- `../reference/blog-armin-agentic-coding-things-didnt-work.md`
- `../reference/paper-contextcov-executable-constraints.md`
- `../reference/paper-knowledge-activation-institutional-knowledge.md`
- `../reference/paper-failed-agentic-prs-github.md`
- `../reference/paper-logiclens-multi-repo-semantic-graph.md`
- `../reference/platform-sourcegraph-shared-intelligence-layer.md`
- `../reference/paper-risky-maintainers-breaking-changes.md`
- `../reference/paper-agile-v-compliance-ready-engineering.md`
- `../reference/paper-codedelegator-context-pollution.md`
