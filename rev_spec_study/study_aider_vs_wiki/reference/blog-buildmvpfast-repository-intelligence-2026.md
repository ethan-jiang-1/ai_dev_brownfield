# BuildMVPFast — Repository Intelligence in AI Coding Tools (2026)

- **原始 URL**：https://www.buildmvpfast.com/blog/repository-intelligence-ai-coding-codebase-understanding-2026
- **作者 / 机构**：BuildMVPFast
- **发布日期**：2026-03（当前抓取可见）
- **与本研究的关联**：这是一篇二手技术综述，不是第一手案例，但它把 `2026` 年代码库理解技术路线拆得很清楚，对我们梳理 navigation、graph、agentic exploration 的边界很有帮助。

## 文章把 repository understanding 分成三条路

### 1. RAG over code

- 把代码 chunk 成片段
- 做 embedding
- 存到向量库
- 查询时检索相关片段

文章指出其主要问题是：

- semantic similarity 不等于 architectural relation
- 长得像的代码，不一定是系统里真的相关的代码

这对我们很有启发，因为它解释了“为什么简单相似性检索不一定适合 brownfield 影响面分析”。

### 2. code graphs / knowledge graphs

- 像 Augment / Sourcegraph 这种路线，会把依赖路径、跨服务关系、symbol references 等做成结构化图
- 文章特别强调：
  这和单纯 embedding 不同，重点是系统关系而不是语义相似

这和我们研究中的 durable context 有一个重要交点：

- 某些“系统关系知识”如果不结构化，模型很难稳定推断

### 3. agentic exploration

- 以 Claude Code 这类方式为代表
- 不预先建立索引
- 让 agent 用 grep、file search、glob、AST parsing 等工具实时探索

文章写得比较平衡：

- 好处：
  - 没有 stale index
  - 代码无需外发索引
  - 能根据任务动态调整探索路径
- 代价：
  - tool calls 更多
  - token 成本更高
  - 更依赖模型知道该去哪里找

## context window trap

这篇文章里最值得保留的一段不是 vendor benchmark，而是这条判断：

- “1M context 直接全仓 dump” 并不是 repo intelligence

它给出的理由包括：

- accuracy 反而下降
- hallucination rate 更高
- response time 和 cost 都显著上升
- “Lost in the Middle” 会让关键上下文被埋没

这对我们的 `P4` 很有帮助，因为它支持：

- 不是上下文越大越好
- 关键是结构化、选择性、与任务相关

## 一段很像真实 brownfield 的例子

文章举了一个 `Next.js + backend API + shared types` 的跨仓改名案例：

- file-level tool 只改了当前文件
- 漏掉 API route handlers
- 漏掉 DB query builder
- 漏掉 WebSocket authorization
- 编译能过，但 integration tests 在多个地方炸掉

repo-aware tool 则追到了：

- type definition
- API routes
- database layer
- WebSocket handler
- test fixtures
- utilities

这段虽然不是严格实验，但很像我们后面任务矩阵里的“跨模块改动前的风险识别”。

## 文章里另外两个可复用提醒

### 1. stale indexes

- 像 Cursor 这种周期性 re-index，在高变化仓库里会有 subtle context pollution 风险

### 2. generated code blind spot

- 自动生成代码（如 Prisma schema / GraphQL types / proto）对 RAG 是麻烦点
- 因为结构看起来像，但项目语义差异很大

## 对本研究的意义

- **支持 `H1`**：不同导航与理解架构，能力边界不同。
- **支持 `H5`**：大仓最佳路线不是单一路线，而是图、检索、实时探索等能力的合理组合。
- **支持 `H4`**：stale index 和 raw dump 都可能形成 context pollution。

## 不能过度解读的边界

- 这是二手综述，里面有不少 vendor benchmark 转述。
- 不适合单独承担结论。
- 但它对技术路线分层和失败模式提示仍然有参考价值。
