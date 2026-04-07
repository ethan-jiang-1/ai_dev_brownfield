# GitHub — How to write a great agents.md: Lessons from over 2,500 repositories

- **原始 URL**：https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/
- **作者 / 机构**：Matt Nigh / GitHub
- **发布日期**：2025-11-19（更新于 2025-11-25）
- **与本研究的关联**：这篇文章不是 brownfield 案例复盘，但它非常适合约束我们对 context files 的理解，因为它直接基于 `2500+` 个公开仓库里的 `agents.md` 文件总结“什么有效，什么失效”。

## 核心背景

GitHub 这里处理的不是单一 assistant，而是：

- 一个 repo 里定义多个 specialist agents
- 例如：
  - `@docs-agent`
  - `@test-agent`
  - `@security-agent`

每个 `agents.md` 文件都是一个 agent persona：

- 它知道什么
- 它能跑什么命令
- 它该写哪里
- 它绝对不能碰哪里

这已经很接近我们当前口径里“`repository-scoped durable context for coding agents` 的 repo-local 行动约束层”。

## GitHub 总结出来的有效模式

文章把“有效的 agent file”总结得非常具体。

### 1. 命令要放前面，而且要可执行

- 不是写“run tests”
- 而是写：
  - `npm test`
  - `npm run build`
  - `pytest -v`

而且要带 flags、带具体命令，不只是工具名。

这个细节很重要，因为它说明：

- 高价值 context 不是抽象说明
- 而是 agent 真能拿来执行的操作约束

### 2. 代码示例比大段解释更有效

- 一段真实代码风格示例，胜过三段抽象说明

这对我们后面写 Phase 2 很有价值，因为它说明：

- “讲理念”型上下文很可能不够稳
- “给模式样例”型上下文更容易约束生成行为

### 3. 边界必须明确

GitHub 说高质量文件都会明确写：

- never touch secrets
- never modify vendor directories
- never edit production configs
- 或者明确哪些目录不能碰

文章还说：

- “Never commit secrets” 是最常见且最有帮助的约束之一

### 4. 技术栈要具体到版本和依赖

- “React project” 太模糊
- “React 18 + TypeScript + Vite + Tailwind CSS” 才够用

这个点和我们后面做 brownfield 样本时很有关，因为它说明：

- repo-local 文件性上下文要尽可能写项目私有事实
- 不能只写业界通用标签

### 5. 六个领域最关键

GitHub 说最好的 files 通常都覆盖这六类信息：

- commands
- testing
- project structure
- code style
- git workflow
- boundaries

这组维度其实已经很像一个最小 `agent execution context` 清单。

## 文中的示例为什么有效

GitHub 给的 `docs-agent` 示例里，有几个设计特别值得记：

### 1. 角色定义非常窄

- expert technical writer
- 能读 TypeScript
- 只负责从 `src/` 读，往 `docs/` 写

### 2. 项目知识是具体的

- tech stack
- 目录结构
- 哪些目录读
- 哪些目录写

### 3. 命令直接对应验证

- `npm run docs:build`
- `markdownlint docs/`

这说明好的 agent file 不是“介绍项目”，而是：

- 给 agent 一个最小但可执行的行动闭环

### 4. 边界采用三层结构

- always do
- ask first
- never do

这点非常像我们自己后面要写的判决边界，因为它不是二元 yes/no，而是：

- 有些事情 agent 可以自己做
- 有些事必须升级给人
- 有些事默认禁止

## GitHub 给出的 agent 分类

文章建议优先做的 agent 有：

- docs-agent
- test-agent
- lint-agent
- api-agent
- dev-deploy-agent

这里的信号很有意思：

- 不是先做“万能工程师 agent”
- 而是先做边界清楚、验证明确、写入范围受控的 specialist

这对 `H5/H6` 很有帮助，因为它说明真实可落地的路径往往是：

- 先从小而清楚的 agent 开始
- 再逐步扩展

## 对本研究的意义

- **支持 `H2`**：context file 真实有效时，通常和 commands、testing、structure、boundaries 一起出现，而不是单独像说明书。
- **强支持 `H3`**：可作用域控制、可验证、可执行，都是高价值上下文的核心属性。
- **支持 `H4`**：太泛、太模糊、没有边界的 file 容易失败。
- **支持 `H6`**：文章本身就在强调可运行命令和明确边界，而不是只强调“多给点知识”。

## 不能过度解读的边界

- 这是 GitHub 对公开仓库 `agents.md` 文件的模式总结，不是 brownfield 企业案例。
- 但它非常适合拿来约束我们自己：
  - 什么样的 context file 值得保留
  - 什么样的 context file 只是看起来很完整、实际却没执行价值
