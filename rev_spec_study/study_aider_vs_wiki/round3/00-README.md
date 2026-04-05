# round3

> 状态：已完结
> 前置：[`../round2/00-README.md`](../round2/00-README.md)
> 计划：[`../../plan/PLAN-aider-vs-wiki-round3-brownfield-验证升级.md`](../../plan/PLAN-aider-vs-wiki-round3-brownfield-验证升级.md)

## 文件状态

| 文件 | 内容 | 状态 |
|---|---|---|
| [`21-round3 验证假设-样本分层与证据评分.md`](21-round3%20验证假设-样本分层与证据评分.md) | 这轮研究的前提、问题与评判标准 | ✅ 已完成 |
| [`22-brownfield 第三方公开案例证据表.md`](22-brownfield%20第三方公开案例证据表.md) | 11 个真实老系统案例，含故事段落和证据评分 | ✅ 已完成 |
| [`23-durable context 失败案例与失效条件.md`](23-durable%20context%20失败案例与失效条件.md) | 6 类失败模式、自测清单、危险信号表 | ✅ 已完成 |
| [`24-brownfield 任务-系统类型 证据矩阵.md`](24-brownfield%20任务-系统类型%20证据矩阵.md) | 5 类任务 × 4 类系统的方案选择矩阵 | ✅ 已完成（定稿） |
| [`25-brownfield 结论收拢与判决矩阵.md`](25-brownfield%20结论收拢与判决矩阵.md) | 7 种判决条目 + 决策流程 | ✅ 已完成（定稿） |
| [`26-brownfield 验证升级最终总稿.md`](26-brownfield%20验证升级最终总稿.md) | 面向读者的完整报告，研究主结论 | ✅ 已完成（定稿） |
| [`27-知识文件的组织方式与内容优先级.md`](27-知识文件的组织方式与内容优先级.md) | 文件怎么放、写什么、wiki 概念溯源 | ✅ 已完成 |
| [`28-四个悬而未决的边界问题.md`](28-四个悬而未决的边界问题.md) | 四个证据较薄的边界问题的保守判断，研究完结声明 | ✅ 已完成（收口） |

**研究已完结。** 如果还有新问题，从 26 或 28 的收口声明判断是否值得开新轮次。

---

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

## 写作风格约定

`round3` 后期文稿经过一次较大的重写，已经形成了更适合本研究的默认写法。  
后续如果还要在这一层继续补充说明、补章节或补附件，默认应遵守下面这些规则，而不是回到早期那种“逻辑可能完整，但阅读负担很重”的写法。

### 1. 先回答读者最想知道的问题，再展开论证

每份文稿开头都应先写清：

- 这份文稿是做什么的
- 读者为什么要看它
- 它解决的是哪一个具体问题

不要一上来就堆背景、假设、术语和层层递进的研究话语。

### 2. 先给结论，再给证据和展开

更推荐的顺序是：

1. 先给中心结论
2. 再给判断框架 / 分流结构
3. 最后再补案例、证据和边界

而不是把读者一路拖到最后，才知道作者真正想说什么。

### 3. 抽象判断要翻译成“大白话”

像 `N0 / S1 / S2 / S3`、`T1-T5`、`B1-B4`、`D1-D7` 这样的抽象标签可以保留，  
但每次引入时都要配一句人能立刻理解的话：

- 这是什么意思
- 适用于什么感觉的场景
- 它和别的档位差在哪

也就是：保留研究结构，但不能让读者替我们做术语翻译。

### 4. 文稿优先写成“决策工具”，不是“论证长链”

后期 `24/25/26/27` 的一个明显改进，是把文稿写成了可直接使用的东西：

- 判断框架
- 决策路径
- 判决条目
- 风险信号
- 组织方式建议
- 内容优先级

以后默认优先写这种东西。  
如果一段文字不能帮助读者：

- 判断自己属于哪种情况
- 选择下一步做法
- 理解为什么不是另一种做法

那就说明它还不够“可用”。

### 5. 必须同时写“推荐做法 / 次选 / 不要做 / 容易遗漏”

只写“推荐做法”不够，读者真正容易卡住的，往往是：

- 为什么不是更重的方案
- 哪种直觉虽然自然但其实是错的
- 哪种内容最容易被漏写
- 哪种投入在当前场景里是过度建设

所以后续文稿默认优先把这四类内容一起写出来。

### 6. 多用短段落、表格、清单，少用长段连续推演

这类研究最怕“作者自己觉得结构完整，但读者读起来要不断回滚”。  
后续默认优先使用：

- 短段落
- 表格
- 总结框
- 自测题
- 危险信号清单
- 操作规则

而不是连续几屏的抽象推导。

### 7. 案例不是为了堆材料，而是为了支撑判断

案例进入正文时，要优先回答：

- 它支持哪条判断
- 它削弱哪条判断
- 它说明为什么不能简单外推

如果一个案例只是“看起来很厉害”，但不能帮助判型、判边界、判风险，就更适合留在 `reference/`，而不是在主文稿里展开。

### 8. 主文稿负责“翻译和判决”，reference 负责“落盘和复用”

后期更好的写法还有一个关键变化：

- `reference/` 存原始材料、本地化内容、摘录和底稿
- `round3/*.md` 负责把这些材料翻译成判断、路线和规则

后续不要再把主文稿写成“半篇 source card + 半篇结论”的混合体。

### 9. 标题也要服务可读性

更好的标题不是研究腔的：

- `brownfield 验证升级最终总稿`

而是更接近读者问题的：

- 什么情况下用什么方案
- 判断你的情况该用什么方案
- 知识文件怎么写、怎么放、写什么

这类标题的好处是：读者不用先理解研究框架，先看标题就知道这篇文稿能帮自己解决什么问题。

### 10. 可作为后续写法样板的文稿

后续如果要延续 `round3` 风格，优先参考这些文件：

- [`24-brownfield 任务-系统类型 证据矩阵.md`](24-brownfield%20任务-系统类型%20证据矩阵.md)
- [`25-brownfield 结论收拢与判决矩阵.md`](25-brownfield%20结论收拢与判决矩阵.md)
- [`26-brownfield 验证升级最终总稿.md`](26-brownfield%20验证升级最终总稿.md)
- [`27-知识文件的组织方式与内容优先级.md`](27-知识文件的组织方式与内容优先级.md)

这几份文稿共同代表的方向是：

- 先结论
- 先用途
- 先分流
- 再证据
- 最后边界

而不是：

- 先铺背景
- 再堆概念
- 最后才隐约出现结论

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
- `27-知识文件的组织方式与内容优先级.md`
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
