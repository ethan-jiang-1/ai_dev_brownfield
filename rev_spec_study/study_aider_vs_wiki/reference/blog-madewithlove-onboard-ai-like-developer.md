# madewithlove — Onboard the AI like you'd onboard a developer

- **原始 URL**：https://madewithlove.com/blog/onboard-the-ai-like-youd-onboard-a-developer/
- **作者 / 机构**：Geoffrey Dhuyvetters / madewithlove
- **发布日期**：2026-03-18
- **与本研究的关联**：这不是案例，而是一篇非常简洁但很准的机制型文章，几乎把我们 round3 的主矛盾用 onboarding 语言说了一遍。

## 文章的核心句子

作者说：

- 代码库太复杂，AI 不适用

这种抱怨本身其实已经在做一件事：

- 它在给新开发者做 onboarding

也就是说：

- 你能口头解释给新人听的那些“奇怪规则”
- 其实就该写成 AI 能读的 onboarding context

## 最值钱的内容

### 1. 先写 complaints，而不是先写完整文档

作者建议从一个问题开始：

- “如果今天有个新开发者入职，你第一天会提醒他什么？”

典型答案包括：

- 支付模块别乱碰
- `/legacy` 里的测试不稳定，要跑两次
- 配置被拆在三个文件里，是 2019 年迁移遗留

这几类内容都很符合我们对 brownfield 高价值上下文的定义：

- 它们通常 repo-specific
- 通常不容易从代码静态推断
- 但又极其影响实际修改风险

### 2. instruction file 是 onboarding 文档

作者明确说：

- `claude.md`
- `.cursorrules`
- 或其他工具会自动读取的文件

本质上就是给“每天重新开始”的 AI 新人写的 onboarding 文档。

### 3. 后续顺序必须克制

作者给的顺序也很值得记：

- 先有 onboarding context
- 再让 AI 探索代码库结构
- 再基于实际行为而不是理想行为测试
- 再拆成很小、可逆的 refactor steps

这和我们自己的 Phase 2/3 很一致：

- 不能没上下文就直接重构
- 不能没测试就直接大改

## 对本研究的意义

- **强支持 `H1`**：
  复杂 brownfield 的贵，在于隐性规则和历史怪癖。
- **支持 `H3`**：
  高价值 durable context 经常就是 onboarding warnings 和 local invariants。
- **支持 `H6`**：
  真正的瓶颈不是模型能力，而是团队有没有把理解外化。

## 不能过度解读的边界

- 这是机制型短文，不是效果研究。
- 不该直接进 `22` 主案例表。
- 但很适合在 Phase 2/3 里作为“什么信息最值得写进 context” 的参考卡。
