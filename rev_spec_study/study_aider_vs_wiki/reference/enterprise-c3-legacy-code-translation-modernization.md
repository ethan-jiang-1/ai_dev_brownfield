# C3 AI — Documenting and Modernizing Legacy Codebases

- **原始 URL**：https://c3.ai/blog/documenting-and-modernizing-legacy-codebases-with-c3-generative-ai/
- **作者 / 机构**：Alexander Glynn, Ravi Sharma / C3 AI
- **发布日期**：2026-01-28
- **与本研究的关联**：这是一个 `2026` 年面向 legacy modernization 的完整方法型材料，重点不在 IDE 助手，而在“文档生成 + 代码翻译 + 多 agent + 持续验证”如何一起工作。

## 文章试图解决什么问题

- 很多关键 legacy systems 仍然支撑政府、科研、防务和关键基础设施。
- 这些系统经常写在 `Fortran / C / COBOL` 等语言里。
- 专家在退休，文档又不全，手工现代化要花几个月甚至几年。

文章把问题定义得很像我们自己的 brownfield 主问题：

- 系统仍关键
- 但理解成本和变更成本越来越高
- 最难的不是“写新代码”，而是“恢复系统知识并保持可验证”

## 文档生成流程

文章把 documentation workflow 写成了一个很清楚的链条：

### 1. 先做结构化解析

- 把代码 ingest 成 AST
- 画 internal module dependencies 和 call graph
- 识别外部库、API、系统集成
- 跟踪 data flow
- 划分逻辑边界

### 2. 生成初稿和文件级解释

- 生成高层架构总结
- 生成模块级说明
- 从代码推 user stories
- 文档化 public APIs / interfaces
- 标出关键算法、业务规则和 domain-specific logic

### 3. 扩成完整文档

- 抽取核心 API 使用例子
- 基于实际代码行为写 functional requirements
- 深挖复杂算法和核心业务逻辑

### 4. 让 agent 反复校对

- agent 会反复检查文档一致性
- 交叉对照真实代码
- 自动生成例子
- 最终再送人审和编辑

## 文章里最值钱的判断

### 1. 文档必须 grounded in fact and traceable code snippets

这句话的含义非常重要：

- 文档不是“高层作文”
- 文档要能追回具体代码位置
- 否则它很快会从知识层退化成幻觉层

### 2. 单一 coding agent 不适合大仓长任务

文章直说：

- “Just opening your favorite code agent and tasking it to translate the repo alone is not going to produce a viable result.”

原因是：

- 上下文太大
- 模型很难在整仓长任务里保持一致性
- 需要更结构化的 process，而不是让 agent 自由跑

### 3. 多 agent 的意义不在“更炫”，而在“分责”

文章把 multi-agent 的价值拆成：

- tactical planning
- modular implementation
- continuous feedback loops
- orchestrator 管 context transitions
- consistency and traceability across stages

这和我们的 `H2/H3` 高度同向。

## 验证与反馈机制

这一段对我们很有价值，因为它把 validation 写成了方法核心，而不是附属层：

- 系统先根据 documentation 和 repository overview 生成 user stories
- 用户可以改这些 stories，强化关键 test coverage
- 再基于 stories + 原代码仓生成 unit tests
- 主 coding agent 迭代组件，直到 tests 通过

文章还点了一个非常关键的问题：

- 同一个模型如果既写代码、又写测试、又评判自己，容易过度乐观

因此他们专门做了 verifier 角色：

- 让 verifier 专门找代码和测试的问题
- 不负责写，只负责挑错

这相当于把 “model can become its own worst critic” 变成了流程设计。

## translation pipeline 的过程信号

文章给出两个对我们很有用的过程性观察：

### 1. 可以把测试通过率映射到 user stories

- 不是只看“仓库最终能不能跑”
- 而是看 stories 对应的 tests 是否逐步被满足

### 2. translation 是先快后慢

- 初期会很快完成一波明显进展
- 中期进入 debugging / blockers 阶段
- 后期才进入更扎实的 verification

这类过程信号很适合后面 Phase 3 或 Phase 4 写“收益结构不是线性的”。

## 示例与边界

文章的演示对象是 Fortran 神经网络库，并演示了：

- 自动生成 README / high-level overview
- 自动翻译到 C++
- 用翻译后代码训练 MNIST，拿到约 `85%` accuracy

但这张卡对我们真正有价值的，不是这个数字，而是它证明：

- legacy modernization 不是单回合生成任务
- 它需要 documentation、translation、tests、checkpoints、human feedback 一起出现

## 对本研究的意义

- **支持 `H2`**：有效单位是 documentation + stories + tests + agents + orchestration 的 stack。
- **强支持 `H3`**：traceability、verification、checkpoints 是关键。
- **支持 `H4`**：如果没有 verifier 和 feedback loops，长任务很容易跑偏。
- **支持 `H5`**：这明显不是最小 stack，而是更重的 modernization stack。
- **强提醒 `H6`**：收益不能被误归因为“文档层自己厉害”，因为整套多 agent + test-driven pipeline 一起起作用。

## 不能过度解读的边界

- 这是 C3 AI 自家方法文，不是外部独立复盘。
- 重点偏 code translation，不完全等于日常仓库维护。
- 但它在“如何让 durable context、multi-agent 和 validation 真正闭环”这件事上，仍然很有参考价值。
