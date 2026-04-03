# Ward Cunningham — Technical Debt Metaphor: Origin and Evolution

- **原始 URL**：https://c2.com/doc/oopsla92.html (原始论文)
- **原始 URL**（历史追踪）：https://techdebt.guru/history-of-tech-debt/
- **作者**：Ward Cunningham
- **发布日期**：1992 (OOPSLA 会议)
- **与棕地工程的关联**：「技术债」是理解屎山的思想源头——Cunningham 用金融债务类比让非技术人员理解代码质量问题。

## 原始引文（1992 OOPSLA）

> **Shipping first-time code is like going into debt.** A little debt speeds development so long as it is paid back promptly with a rewrite. **The danger occurs when the debt is not repaid. Every minute spent on not-quite-right code counts as interest on that debt.**

— Ward Cunningham, "The WyCash Portfolio Management System", OOPSLA 1992, Vancouver

## 隐喻的力量

技术债隐喻之所以成功，因为它将代码质量问题翻译成了管理层已经理解的语言：

> Financial debt was already understood by managers, executives, and non-technical stakeholders. This gave the industry **a way to talk about a problem it had always felt but could never quite articulate**.

「本金」、「利息」、「偿还」的词汇突然让代码质量权衡可以跨组织边界讨论。

## 三十年演变

- **1992**：Cunningham 在 OOPSLA 首次提出
- **2003**：Martin Fowler 发表 TechnicalDebt bliki 文章，推广概念
- **2009**：Philippe Kruchten 提出「技术债景观」（Technical Debt Landscape）
- **2010**：Steve McConnell 区分「有意」与「无意」技术债
- **2012**：SEI/CMU 开始系统研究，首届技术债学术研讨会
- **2014**：Ward Cunningham 发布澄清视频，解释原意并非指「写烂代码」
- **2020s**：美国累计技术债估计达 $1.52 万亿（2022 年数据）
- **2025-2026**：AI 时代重新激活——AI 既能「偿还」技术债（自动重构），也能高速「产生」新技术债（AI slop）

## 常见误解

Cunningham 的原意是指**有意识的设计权衡**——为了快速交付先用不完美的设计，计划后续重构。而不是指「写烂代码」。

> Despite clarifications by Cunningham himself, debates continued about whether technical debt refers to "a mess," "cruft," or specific categories of compromises.

## 与屎山的关系

- 技术债的**长期不偿还** → 利息累积 → 系统退化 → Big Ball of Mud → 屎山
- 关键区别：技术债可以是有意识的（可管理），屎山往往是无意识的（不可逆退化）
