# LACY — 用 Code Tours 模拟专家带教做遗留系统 Onboarding

- **原始 URL**：https://arxiv.org/abs/2603.25391
- **作者 / 机构**：Zeynep Begüm Kara 等 / 与 Beko 的年度产业合作
- **发布日期**：2026-03-26
- **与本研究的关联**：这是当前非常贴近 round3 Phase 1 主问题的一篇 `2026` 强样本，因为它直接研究“如何让新人更快进入遗留系统”，而且不是概念文，而是部署 + 对照研究。

## 它解决的是什么问题

论文开头把 onboarding 问题定义得很准：

- 新人要进入复杂代码库
- 文档往往不够
- 代码又不是自己写的
- 专家 walkthrough 很有效，但昂贵、重复且不可扩展

这几乎就是我们现在想在 round3 里验证的那类 “重复理解税”。

## LACY 是什么

LACY 是一个 hybrid human-AI onboarding system。

它的关键不是“AI 自己讲解代码”，而是：

- 先把专家 mentoring 捕捉下来
- 再变成 reusable code tours

支持的功能包括：

- Voice-to-Tour capture
- comprehension quizzes
- podcasts
- dashboard

这个设计很重要，因为它说明：

- 真正高价值的 durable context 可能不是一份说明文档
- 而是把专家带教过程产品化

## 研究设置

- 与 Beko 做了一年期产业合作
- 设计要求来自 `20+` 次会议、调研和访谈
- 部署到 Beko 的生产环境
- 在一个 legacy finance system（`30K+ LOC`）上做 controlled study

这让它比很多经验博客更硬，因为：

- 有真实生产环境
- 有真实 legacy system
- 有对照设计

## 主要结果

- expert-guided tours 组：
  `83%` quiz scores
- AI-only tours 组：
  `57%` quiz scores
- 参与者更偏好 tours，而不是传统 self-study
- 参与者报告说之后需要更少 expert consultations
- 专家也认为创建 tours 比反复 live walkthrough 更不费力

这组结果很适合我们，因为它不只是说“感觉更好”，而是直接把 onboarding gain 表成了：

- 理解质量
- 后续对专家依赖程度
- 专家自身负担

## 对本研究的意义

- **强支持 `H1`**：
  legacy onboarding 明显不是导航层单独能解决的问题。
- **强支持 `H3`**：
  真正有效的知识层是经过 expert curation 的、可复用的、可回看的 onboarding artifact。
- **强支持 `H6`**：
  AI-only tours 明显不如 expert-guided tours，这直接提醒我们不能把“有 AI 参与”误当成“知识层已经成立”。
- **间接支持 `H2`**：
  有效单元更像 tours + quizzes + dashboard + expert capture，而不是单一 wiki 页面。

## 不能过度解读的边界

- 这是 onboarding 场景，不是实际改代码场景。
- 代码规模 `30K+ LOC`，比很多超大 brownfield 要小。
- 但它对 round3 很重要，因为它正好覆盖了我们当前最缺的一块：
  新人 / 新 agent / 新线程接手旧系统时，什么样的 durable context 真能提升进入效率。
