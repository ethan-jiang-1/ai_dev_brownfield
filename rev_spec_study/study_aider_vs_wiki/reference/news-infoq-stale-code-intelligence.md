# InfoQ — Refreshing Stale Code Intelligence

- **原始 URL**：https://www.infoq.com/news/2026/03/stale-code-intelligence/
- **作者 / 机构**：Daniel Dominguez / InfoQ，转述 Jeff Smith 在 QCon London 2026 的观点
- **发布日期**：2026-03-19
- **与本研究的关联**：这不是单个 brownfield 成功案例，而是一个非常强的 `2026` 机制型材料，直接解释为什么 repo-specific knowledge 会成为 agent 时代的核心问题。

## 核心论点

- AI coding models 正越来越 stale。
- 不是因为模型不会写代码，而是因为它们缺 repository-specific knowledge。
- 通用模型可以生成语法正确代码，但常常不符合某个仓库自己的架构约束和流程约束。

这篇材料的价值在于它把很多团队的体感问题，直接翻成了一个清晰判断：

- 生产环境里真正让 patch 被拒绝的，不是“写得不像代码”
- 而是“写得不符合这个仓库的隐性规则”

## 它把问题拆成了两类约束

### 1. Architectural rules

- 组件注册方式
- 依赖处理机制
- 跨文件版本同步
- 系统级结构规则

### 2. Procedural rules

- PR 约定
- 测试预期
- review workflow
- 代码引入方式

InfoQ 的转述很值钱的一点是：

- 这些规则经常不是显式写在工具里
- 而是隐含在 senior engineers 经验和项目 commit history 里

这和我们对 brownfield 的定义高度吻合：

- 代码只是系统的一部分
- 真正昂贵的是 repo-specific 约束长期藏在历史里

## 为什么这对我们的研究重要

这篇材料几乎直接在给 `round3` 的问题做定义：

- 真正的问题不是“模型能力够不够”
- 而是“团队是否把 repository-specific rules 显式化并接入工作流”

这和我们对 durable context 的定义高度一致。

## 文章里的几个强信号

- AI-assisted contributions 在变多，但 acceptance rate 没同步上升。
- 原因不是简单的 tooling gap，而是 knowledge management gap。
- 现有 benchmark 常测错东西，因为它们不测 repo-specific constraints。
- 作者提出 `repository fingerprinting`：
  系统性识别并记录某个代码库的独特约束。

`repository fingerprinting` 这个提法很值得保留，因为它几乎就是我们研究里 “durable context 不是泛文档，而是仓库指纹” 的另一种说法。

它隐含了三步：

1. 先识别哪些规则是这个仓库独有的
2. 再把这些规则从人脑里搬出来
3. 然后让人和 agent 都能访问到

## 对本研究的意义

- **强支持 `H1`**：仅靠导航或通用模型，无法覆盖持续理解成本。
- **强支持 `H2/H3`**：真正需要的是把 repo-specific constraints 显式化并可接入。
- **强支持 `H6`**：问题不是“AI 是否聪明”，而是知识有没有被外化和运营。

## 不能过度解读的边界

- 这是机制型报道，不是任务级实验。
- 它适合支撑“为什么要做 durable context”，不适合直接证明“哪种 stack 最有效”。

但对我们来说，这已经足够有用，因为 Phase 1 本来就不只需要“成功故事”，还需要“为什么这个问题在 2026 年变硬了”的机制材料。
