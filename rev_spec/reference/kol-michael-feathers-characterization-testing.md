# Michael Feathers《Characterization Testing》

- 原始链接：https://michaelfeathers.silvrback.com/characterization-testing
- 来源类型：kol
- 作者或机构：Michael Feathers
- 发布时间：2016-08-08
- 适用主轴：05-测试安全网与行为恢复

## 核心摘录

> "The purpose of characterization testing is to document your system’s actual behavior, not check for the behavior you wish your system had."

> "When a system goes into production, in a way, it becomes its own specification."

> "Characterization testing is a simple process."

## 这份材料说明了什么

- Characterization Test 的重点不是“证明代码正确”，而是“先搞清楚系统现在到底怎么表现”。
- 这正是遗留系统与文档恢复场景最需要的测试哲学：先冻结行为，再谈修正。
- Feathers 还直接把生产系统视为一种事实上的规范来源，这和 spec recovery / behavior recovery 很贴近。

## 为什么可信

- 作者本人是 legacy code 领域最经典的思想来源之一，这篇文章属于直接的一手阐释。

## 对 `rev_spec` 的帮助

- 能让 `05` 的出发点更稳：AI 改码前的测试不是附属品，而是行为恢复与风险隔离的基础层。
- 也能和 `07` 的“规范恢复”形成对照：规范未必先来自文档，也可能先来自行为。

## 需要继续核实的点

- 在 AI 辅助测试生成时代，Characterization Test 与自动生成测试如何组合最有效。
- 企业团队在大规模遗留改造中如何把这套方法流程化。
