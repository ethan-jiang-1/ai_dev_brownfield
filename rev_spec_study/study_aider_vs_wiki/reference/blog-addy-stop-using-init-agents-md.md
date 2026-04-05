# Addy Osmani — Stop Using /init for AGENTS.md

- **原始 URL**：https://addyosmani.com/blog/agents-md/
- **作者 / 机构**：Addy Osmani
- **发布日期**：2026-02-23
- **与本研究的关联**：这篇文章几乎是 `Phase 2` 的现成素材。它不只是复述 `AGENTS.md` 研究，还把几个我们在 `brownfield` 里特别在意的失败点讲明了：自动生成 overview 为什么会伤人、根级单文件为什么不够、静态 instruction 为什么会和动态任务错位、旧技术名为什么会锚定 agent。

## 核心判断

作者给出的 mental model 很值得直接搬进本研究：

- `AGENTS.md` 更像“代码库里还没修掉的 smell 清单”
- 而不是一份永久配置文件

这句话的含义很重：

- 如果某条规则必须长期靠 prose 才能让 agent 不犯错
- 那它可能暴露的是代码组织、命名、验证链或目录边界本身的问题

## 这篇文章最值钱的 6 个点

### 1. 两篇 `2026` 研究不是互相冲突，而是在逼你关注“内容形态”

作者把两篇论文压在一起读：

- `Lulla et al.`：`124` 个真实 GitHub PR，带 `AGENTS.md` 时中位 runtime 下降 `28.64%`，output token 下降 `16.58%`
- `ETH Zurich / Gloaguen et al.`：LLM 生成的 context file 会把成功率拉低 `2-3%`，同时把成本拉高 `20%+`；开发者写的文件只带来约 `4%` 的小幅提升，但也会提高成本

作者的判断不是“有用”或“没用”，而是：

- 真正的问题不在有没有 `AGENTS.md`
- 而在“什么内容配得上写进去”

这对我们非常重要，因为它直接限制了“只要 durable context 增长，就应该多堆一点”的冲动。

### 2. `/init` 生成的内容大多是 agent 本来就能发现的

作者直接点名 `/init` 的问题：

- 目录结构
- 技术栈说明
- 模块概览
- 仓库 overview

这些东西 agent 会自己去读目录、README 和代码。  
把同一类信息再塞进 `AGENTS.md`，实际上会变成：

- 多一个来源
- 多一次核对
- 多一些 reasoning token
- 多一些潜在的 source-of-truth 冲突

这非常适合支撑 `F1/F6`：

- “大而全”不仅是长，而是重复
- 重复信息会把上下文从资产变成噪音

### 3. 根级单文件对复杂代码库不够

作者很明确地反对“一个根级 `AGENTS.md` 管全仓”的思路，理由是：

- 真正复杂的代码库需要按目录、模块、任务作用域放置分层文件
- 让 agent 只拿到当前工作区真正需要的那层 context

换句话说：

- 问题不是有没有 file
- 而是有没有 scoped hierarchy

这对 `brownfield` 很关键，因为大仓和多模块遗留系统最怕的就是把全部约束混成一锅。

### 4. 旧技术名会制造 anchoring effect

作者举了一个非常适合 `brownfield` 的例子：

- 如果 `AGENTS.md` 提到后端用了 `tRPC`
- 但实际那只是少数 legacy endpoint 的旧模式
- 模型会在后续任务里持续被这个旧技术名锚定

这意味着：

- `durable context` 不只是可能 stale
- 它还可能因为“历史上曾经正确”而持续给当前任务输送错误 prior

这张卡因此特别适合支撑“历史解释会污染当前任务”这一点。

### 5. 静态 instruction 天生会和动态任务错位

作者指出一个非常现实的失败：

- 文件写着“提交前总是跑完整测试”
- agent 其实只在做文档改动
- 结果它忠实执行了一条在当前任务里并不合适的规则

这个问题的本质是：

- 静态 instruction set 不理解 task type
- 同一份文件会被不同任务一视同仁地加载

所以一个 flat file 经常会出现：

- CSS 改动也背着数据库迁移告警
- 小文档修复也背着完整测试命令

这非常适合说明 `F6`：不是所有项目都值得先上重上下文层，更不是所有规则都该全局常驻。

### 6. 更好的结构是 routing layer，而不是更大的说明书

作者给出的更优结构分三层：

1. `AGENTS.md` 作为 protocol / routing file  
2. 按任务按 persona 加载的 focused context  
3. 负责维护准确性的 maintenance subagent

这里最值钱的一句不是“分层更好”，而是：

- 文档会 rot
- 六个月没维护过的 `AGENTS.md`，实际表现只会比实验里的 fresh file 更差

这正好卡住了我们 `Phase 2` 的主轴：

- 坏形态 durable context 不是轻微无效
- 而是越久越危险

## 对本研究的意义

- **强支持 `F1`**：自动生成的大说明书会重复 agent 可发现的信息。  
- **强支持 `F2`**：文档 rot 不是边角问题，而是结构性风险。  
- **强支持 `F6`**：flat static instruction 会把不该常驻的规则常驻化。  
- **也为 `H3/H5` 提供边界**：真正可持续的路径更像 scoped routing + focused files，而不是单一大文件。

## 不能过度解读的边界

- 这是一篇 synthesis / practice article，不是独立实验。
- 文中引用的量化结果来自外部论文，若要做核心评分，仍应同时保留原论文卡。
- 它的最大价值不在“新增数据点”，而在把几类 failure mode 压成了非常清楚的工程语言。
