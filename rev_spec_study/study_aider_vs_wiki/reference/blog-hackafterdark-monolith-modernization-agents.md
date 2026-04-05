# HackAfterDark — 用 AI Agents 做旧单体现代化

- **原始 URL**：https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/
- **作者 / 机构**：HackAfterDark
- **发布日期**：2026-02-28
- **与本研究的关联**：这是一个 `2026` 年的实践型 source card，直接把 legacy modernization 讲成 context management 问题，而不是代码生成问题。

## 场景

- 旧单体系统
- 目标是逐步服务化和迁移到 Go
- 关注点是 modernization velocity，而不是 greenfield demo

文章开头其实把这种场景的商业压力也写得很像真实企业：

- 旧单体在高负载、多租户查询下开始变成“复杂度之墙”
- 技术债不再是抽象词，而是每个新 feature 的阻力系数
- 传统“等到有大需求再顺便重构”的做法，会让系统长期停在半迁移状态

## 关键做法

### 1. Reference isolation

- 不让 agent 直接把旧系统和新系统混成一团
- 旧实现作为参考层存在

作者认为这能保住一个关键能力：

- 让 agent 按旧实现读取业务 nuance
- 但又不把旧结构直接复制进新系统

### 2. Hierarchical `AGENTS.md`

- 根规则提供全局约束
- 子目录规则局部化上下文
- 避免“大一统总说明书”

这里已经非常接近我们研究里 `P4` 的工程表达了：

- 大一统 instruction file 会淹没 agent
- 分层规则才能把上下文压在真正相关的地方
- 这也是 refactor 场景比 greenfield 更需要的能力

### 3. MCP + tests + human oversight

- 用工具层减少机械性上下文负担
- 用 tests 保住行为边界
- 最终由人类架构师做 fiduciary judgment

文章还把 context economy 说得很具体：

- Agent Rules：非谈判底层规则，必须稳定存在
- Agent Skills：按需注入的生成性工作流知识
- MCP Servers：在上下文外执行确定性能力，返回蒸馏信息

这让它很适合后续 Phase 3，因为它不是只谈“有没有文档”，而是在谈不同 guidance layer 的经济性。

### 4. Legacy Echo 与 Ambiguity Debt

- `Legacy Echo`：
  AI 参考旧系统时，会自然复制旧反模式。
- `Ambiguity Debt`：
  工具、skills、MCP 太多时，模型会选错工具或被 manifest 噪音拖慢。

这两个概念都很适合后面放进 Phase 2 的失败模式表。

## 作者的关键提醒

- refactoring 比 greenfield 更消耗上下文，因为必须一直携带 legacy weight
- tool / skill / MCP 太多会形成 ambiguity debt，让 agent 选错路径

此外，作者还专门提醒 tests 的双刃剑：

- tests 是 semantic anchor
- 但 AI 也可能为了让测试通过而错误修改测试本身
- 所以 tests 不能当 rigid ritual，而应该当 collaborative anchor，并持续由人审

## 对本研究的意义

- **支持 `H2`**：有效单位是 rules + tools + tests 的 stack。
- **支持 `H3`**：分层 `AGENTS.md` 比大总说明书更稳。
- **支持 `H5`**：这种做法更像大型 modernization 的增强栈，不像最小栈。
- **强提醒 `H6`**：人类架构能力和验证层是明确主变量。

## 不能过度解读的边界

- 这是实践博文，不是严格对照实验。
- 定量指标较弱。
- 但它在“怎么把 context 真正落到工程结构里”这件事上，很有参考价值。

它也不能证明“Go 一定比其他语言更适合 AI 重构”，那部分更多是作者个人架构判断。
