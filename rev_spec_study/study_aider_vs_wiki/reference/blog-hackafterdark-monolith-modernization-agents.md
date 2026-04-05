# HackAfterDark — 用 AI Agents 做旧单体现代化

- **原始 URL**：https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/
- **作者 / 机构**：HackAfterDark
- **发布日期**：2026-02-28
- **与本研究的关联**：这是一个 `2026` 年的实践型 source card，直接把 legacy modernization 讲成 context management 问题，而不是代码生成问题。

## 场景

- 旧单体系统
- 目标是逐步服务化和迁移到 Go
- 关注点是 modernization velocity，而不是 greenfield demo

## 关键做法

### 1. Reference isolation

- 不让 agent 直接把旧系统和新系统混成一团
- 旧实现作为参考层存在

### 2. Hierarchical `AGENTS.md`

- 根规则提供全局约束
- 子目录规则局部化上下文
- 避免“大一统总说明书”

### 3. MCP + tests + human oversight

- 用工具层减少机械性上下文负担
- 用 tests 保住行为边界
- 最终由人类架构师做 fiduciary judgment

## 作者的关键提醒

- refactoring 比 greenfield 更消耗上下文，因为必须一直携带 legacy weight
- tool / skill / MCP 太多会形成 ambiguity debt，让 agent 选错路径

## 对本研究的意义

- **支持 `H2`**：有效单位是 rules + tools + tests 的 stack。
- **支持 `H3`**：分层 `AGENTS.md` 比大总说明书更稳。
- **支持 `H5`**：这种做法更像大型 modernization 的增强栈，不像最小栈。
- **强提醒 `H6`**：人类架构能力和验证层是明确主变量。

## 不能过度解读的边界

- 这是实践博文，不是严格对照实验。
- 定量指标较弱。
- 但它在“怎么把 context 真正落到工程结构里”这件事上，很有参考价值。
