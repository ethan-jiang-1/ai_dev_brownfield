# 棕地工程溯源与 AI 时代的「屎山」现实

> **自包含深挖**：本篇为整个系列的**基础篇**，回答一个根本问题：**为什么棕地（Brownfield）/屎山工程与绿地（Greenfield）有本质的不同？** 从术语的城市规划起源追溯到 AI 时代的新矛盾，梳理关键 KOL 的立场，建立后续所有深挖的共同地基。

---

## 一、术语考古：Brownfield 的三段旅程

### 1.1 城市规划源头（1976）

「Brownfield」一词最早出现在城市规划领域。1976 年，英国 Tyne & Wear 地方规划师 **Alan Wenban-Smith** 在与 Strathclyde 规划团队讨论不可持续的绿地开发压力时创造了这个词。Strathclyde 首先将其用于印刷出版物。

在环境法中，brownfield 指「曾经有过污染活动、土壤或水源仍受污染需要清理的地块」。2002 年 George W. Bush 签署美国 Brownfields 法，正式将其法律化。

> 参见：[paper-brownfield-term-etymology.md](../reference/paper-brownfield-term-etymology.md)

**关键隐喻映射**：

| 城市规划 | 软件工程 |
|---------|---------|
| 土壤/水源污染 | 技术债、遗留依赖、过时框架 |
| 必须清理才能使用 | 必须理解/重构才能扩展 |
| 法律/合规负担 | 向后兼容、监管要求 |
| 已有基础设施（管道、电力） | 已有代码、数据、集成 |
| 开发成本高于绿地 | 维护/现代化成本远高于新建 |

### 1.2 软件工程正式引入（2008）

**Hopkins & Jenkins (2008)** 被广泛引用为将 brownfield 概念正式引入软件工程的里程碑：

> Brownfield development describes problem spaces requiring **new software systems to be developed and deployed alongside existing legacy software applications**.

这个定义的精髓在于「alongside」——不是替换，而是**共存**。你不能拆掉旧楼再建新楼，因为旧楼里还有人在住、在办公。

### 1.3 AI 时代再定义（2024–2026）

进入 AI 编码时代，brownfield 的含义进一步扩展：

- **AI 生成代码也在快速变成遗留代码**：Steve Yegge 指出软件现在的「保质期」不到一年；Yonatan Sason 论证 AI 生成的模块在几天内就可能成为「黑盒」——缺少文档、无显式契约、未声明的隐式依赖。
- **AI 工具的「绿地偏差」**：vFunction CEO Moti Rafalin 系统总结了 LLM 在棕地中的 6 大失败模式——缺乏领域上下文、无运行时感知、绿地偏差、Token 限制、分布式盲区、提示词脆弱性。
- **Bluefield 概念**：介于全新和全旧之间的混合迁移场景——例如保留数据和配置、切换技术栈。

> 参见：[enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md)

### 1.4 相关术语谱系

| 术语 | 含义 | 提出者/来源 | 年份 |
|------|------|------------|------|
| Greenfield | 全新开发，无遗留约束 | 城市规划 → 软件 | — |
| Brownfield | 在已有系统上开发 | Wenban-Smith → Hopkins & Jenkins | 1976 / 2008 |
| Bluefield | 新旧混合场景 | ERP 行业 | 2010s |
| Strangler Fig | 逐步替换遗留系统 | Martin Fowler | 2004 |
| Big Ball of Mud | 无架构的混乱系统 | Foote & Yoder | 1997 |
| Technical Debt | 代码质量的金融隐喻 | Ward Cunningham | 1992 |
| Legacy Code | 没有测试的代码 | Michael Feathers | 2004 |

---

## 二、屎山的工程学定义

### 2.1 Ward Cunningham 的技术债（1992）

Ward Cunningham 在 1992 年 OOPSLA 会议上首次提出技术债隐喻：

> **Shipping first-time code is like going into debt.** A little debt speeds development so long as it is paid back promptly with a rewrite. **The danger occurs when the debt is not repaid. Every minute spent on not-quite-right code counts as interest on that debt.**

隐喻的力量在于它将代码质量问题翻译成了管理层已经理解的语言——「本金」、「利息」、「偿还」。但 Cunningham 的**原意**是指有意识的设计权衡，不是「写烂代码」。三十年来这个区别不断被模糊。

> 参见：[kol-cunningham-technical-debt-origin.md](../reference/kol-cunningham-technical-debt-origin.md)

### 2.2 Michael Feathers 的重新定义（2004）

Feathers 在 *Working Effectively with Legacy Code* 中给出了更具操作性的定义：

> **Legacy code is code without tests.**

这个定义的革命性在于它将「遗留」从时间维度转移到了**可验证性维度**——一个只有两周的代码库，如果没有测试，也是遗留代码。反过来，一个 20 年的系统如果有完善的测试覆盖，在 Feathers 看来并不算「遗留」。

Feathers 同时提出了**遗留代码困境**（The Legacy Code Dilemma）：

> When we change code, we should have tests in place. To put tests in place, we often have to change code.

以及解决困境的核心概念——**接缝（Seam）**：代码中可以**不修改代码本身**就改变行为的位置。接缝使得 Sensing（验证效果）和 Separation（隔离测试）成为可能。

> 参见：[kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md)

### 2.3 Big Ball of Mud（1997）

Brian Foote 和 Joseph Yoder 在 1997 年 PLoP 会议上发表的论文给出了对遗留系统最诚实的架构描述：

> A Big Ball of Mud is a **haphazardly structured, sprawling, sloppy, duct-tape-and-baling-wire, spaghetti-code jungle**. These systems show unmistakable signs of unregulated growth, and repeated, expedient repair.

他们的核心洞察是：Big Ball of Mud **不是少数团队的失败，而是软件开发中最常见的结果**。导致它出现的力量——时间压力、需求变化、人员流动、缺乏前期设计、系统成功后的持续扩展——在每个组织中都存在。

> 参见：[paper-foote-yoder-big-ball-of-mud.md](../reference/paper-foote-yoder-big-ball-of-mud.md)

### 2.4 从技术债到屎山的演变路径

```
有意识的设计权衡（Cunningham 原意的技术债）
  ↓ 不偿还
利息累积（代码变得难以修改）
  ↓ 持续不偿还
结构性退化（模块边界消失）
  ↓ 人员流动 + 文档缺失
Big Ball of Mud（Foote & Yoder）
  ↓ 叠加：多年无序补丁、零测试覆盖、关键人离职
屎山（当代中文开发者对极端遗留系统的口语描述）
```

「屎山」本质上是 Big Ball of Mud 的极端形态加上 Feathers 定义的遗留代码（无测试）再加上机构记忆丧失。

---

## 三、真实企业的「科学怪人」式架构

### 3.1 规模有多大

硬数据说明棕地/遗留系统的规模：

- **220-344 十亿行 COBOL 代码**仍在生产运行
- 这些系统每日处理 **$3 万亿**商务交易
- **70% 的 Fortune 500 公司软件已超过 20 年**
- 95% ATM 交易、80% 面对面信用卡交易运行在 COBOL 上
- 美国累计技术债估计达 **$1.52 万亿**（2022 年）
- 遗留系统维护消耗某些行业 IT 预算的 **80%**

> 参见：[data-enterprise-legacy-cobol-statistics.md](../reference/data-enterprise-legacy-cobol-statistics.md)

### 3.2 人才断层

- 全球仅约 **24,000 名 COBOL 程序员**仍活跃，平均年龄接近 60 岁
- 大学在 1990s 停止教授 COBOL
- 60% 使用 COBOL 的组织将「找到 COBOL 开发者」列为最大挑战
- 2025/2026 年 IBM Z 大型机收入同比增长 48%——企业并没有在逃离大型机

### 3.3 复杂性的叠加

典型企业的「科学怪人」式架构并非简单的「旧代码」，而是多层历史积累：
- OT（运营技术）+ IT（信息技术）混合
- 多代 ERP 并存（SAP R/3 + S/4HANA + 自建系统）
- 古董中间件（CICS、MQSeries、Tuxedo）
- 无人理解的集成层（ESB 蜘蛛网）
- 机构记忆丧失——构建系统的人早已离开

---

## 四、AI 时代的新矛盾

### 4.1 传统路径为何行不通

**「靠人堆」**的维护模式面临人才断层和成本天花板。但**「大爆炸重写」**同样失败率极高——70% 的遗留重写项目失败或严重超时。Joel Spolsky 在 2000 年的经典文章「Things You Should Never Do」中警告不要重写，因为它丢弃了多年积累的隐性知识。

Steve Yegge 在 2026 年挑战了这个经典观点：当 AI 使软件「保质期」缩短到一年以下时，重写的经济学可能发生逆转。但他同时承认，这取决于 AI 模型的持续改进——对于目前的大多数企业遗留系统，渐进式现代化仍是唯一现实路径。

### 4.2 AI 给棕地带来的特有风险

ModernPath 精确总结了 AI 在棕地中的生产力陷阱：

> 1. AI generates code based on training data patterns
> 2. Those patterns violate your existing architecture
> 3. You debug and fix the output
> 4. The "fix" introduces more inconsistency
> 5. Technical debt compounds
> **The AI makes your codebase worse, not better.**

vFunction 的 Moti Rafalin 将此系统化为六大失败模式：

1. **缺乏领域上下文**：LLM 无法推断你的组织需要的「限界上下文」
2. **无运行时感知**：只看代码，不知道系统在生产中如何运行
3. **绿地偏差**：优化写新代码，而非做行为保持的手术式重构
4. **Token 限制**：无法在工作记忆中持有百万行系统的全局视图
5. **分布式系统盲区**：忽略最终一致性、延迟、故障模式、背压
6. **提示词脆弱性**：同一任务不同提示词产生不同架构决策，在企业规模上导致一致性债务

> 参见：[enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md)
> 参见：[kol-modernpath-brownfield-ai-architect.md](../reference/kol-modernpath-brownfield-ai-architect.md)

### 4.3 具体灾难案例

- 一个 10,247 行 Java 支付服务（日处理 $2.4M、0% 测试覆盖）被 Claude Code 在 4 小时内「成功」重构——周一生产环境爆出 NullPointerException，AI 破坏了关键功能
- 67% 的遗留系统缺乏准确文档，AI 在此基础上的推断更容易产生幻觉
- AI 重构遗留代码时常「发明」看似合理但实际不存在的逻辑路径（Behavioral Drift）

---

## 五、KOL 立场图谱：各流派如何看待同一个问题

### 5.1 Martin Fowler — Harness Engineering

Fowler 将问题框架为**系统化约束**：

> Agent = Model + Harness

harness 包括 Guides（前馈控制，预防问题）和 Sensors（反馈控制，自我纠正），在 Computational（确定性）和 Inferential（推断性）两个维度运作。

**关键棕地洞察**：

> Greenfield teams can bake harnessability in from day one. **Legacy teams, especially with applications that have accrued a lot of technical debt, face the harder problem: the harness is most needed where it is hardest to build.**

> 参见：[kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md)

### 5.2 Mechanical Orchard / Rob Mee — 运行时行为 > 源码

Rob Mee 的哲学是棕地工程中最务实的：

> **运行中的系统，才是最好的需求文档。**

不试图通读源码，而是通过 Imogen 平台捕获组件接口间的实时数据流，逆向建立行为规约（Behavioral Specification）。Steel Thread 策略选择一条关键业务路径端到端验证，与 Fowler 的 Strangler Fig 模式异曲同工。

> 参见：[enterprise-mechanical-orchard-steel-thread.md](../reference/enterprise-mechanical-orchard-steel-thread.md)

### 5.3 Geoffrey Huntley — 循环即一切

Huntley 将棕地迁移（React v16→v19 等）重新框架为**编排模式**：

> Ralph is monolithic. Ralph works autonomously in a single repository as a single process that performs one task per loop.

每次迭代使用全新上下文窗口，避免 context rot；背压机制（max iterations + completion signals）防止无限循环。失败域驱动改进——观察循环中的失败，工程化解决后永不再犯。

> 参见：[kol-huntley-ralph-wiggum-loop.md](../reference/kol-huntley-ralph-wiggum-loop.md)

### 5.4 Steve Yegge — 软件保质期与 Vibe Maintainer

Yegge 代表了最激进的立场：软件现在的保质期不到一年，Joel Spolsky 的「永远别重写」建议可能过时了。他通过 Vibe Maintainer 模式（日处理 50+ AI PR，88% 合并率）证明 AI 辅助的大规模维护是可能的。

但他的立场有重要的隐含前提：他管理的是**自己从零创建的开源项目**，不是企业级遗留系统。这是 Vibe Maintainer 模式在棕地适用性的关键边界。

> 参见：[kol-yegge-vibe-maintainer.md](../reference/kol-yegge-vibe-maintainer.md)

### 5.5 Thoughtworks — AI 辅助的渐进式现代化

Thoughtworks 的案例（Angular v2.2 → React，6 周完成原估 6 个月的工作）展示了中间路线：

- 用 Claude Code 在几分钟内理解代码库和业务能力
- 隐式护栏（文档、现有代码）+ 显式护栏（自动化测试、Linter）
- 持续开发循环：理解行为 → 形成提示 → AI 执行 → 人类评估 → 改进护栏 → 重复

核心结论：**AI 是强力工具，但必须有熟练的人类引导才能产出非凡结果。**

> 参见：[enterprise-thoughtworks-legacy-modernization-ai.md](../reference/enterprise-thoughtworks-legacy-modernization-ai.md)

### 5.6 立场光谱总结

```
← 保守（人类主导）                                  激进（AI 主导）→

Feathers          Fowler         Mechanical      Thoughtworks    Huntley      Yegge
(接缝+测试)     (Harness 系统)   Orchard        (AI 辅助渐进)   (Ralph Loop)  (Vibe
                                 (行为规约)                                   Maintainer)

"没有测试       "harness 最需     "运行时行为     "AI 是工具，    "编程循环，   "保质期不到
 就是遗留       要的地方最难       比源码重要"     人类引导"       自动化一切"   一年，接受
 代码"          建设"                                                         AI PR"
```

---

## 六、开放问题与研究边界

1. **AI 生成代码的遗留化速度**：Steve Yegge 和 Sason 的观察暗示 AI 代码可能比手写代码更快成为遗留代码。但缺乏系统性的实证数据。

2. **Harness 的棕地冷启动**：Fowler 承认「harness 最需要的地方最难建设」，但没有给出具体的冷启动策略。这是后续深挖的重要方向。

3. **测试覆盖为零的系统怎么办**：Feathers 的方法假设可以找到接缝来写 Characterization Tests，但某些系统（如古董 COBOL 批处理）的接缝可能极其有限。Mechanical Orchard 的行为规约可能是替代路径。

4. **组织阻力**：技术方案再完美，如果组织不愿承担现代化的短期成本和风险，一切无从谈起。这是管理维度深挖的关键。

5. **屎山的分级**：不是所有遗留系统都是同等程度的屎山。需要一个可操作的分级框架来决定在哪个级别使用哪种策略（这将在 07-deepdive 选型决策中深入探讨）。

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | Brownfield 词源与术语演变 | 综合 | [paper-brownfield-term-etymology.md](../reference/paper-brownfield-term-etymology.md) |
| 2 | Ward Cunningham, "The WyCash Portfolio Management System", OOPSLA 1992 | KOL | [kol-cunningham-technical-debt-origin.md](../reference/kol-cunningham-technical-debt-origin.md) |
| 3 | Michael Feathers, *Working Effectively with Legacy Code*, 2004 | KOL | [kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md) |
| 4 | Brian Foote & Joseph Yoder, "Big Ball of Mud", PLoP 1997 | 学术 | [paper-foote-yoder-big-ball-of-mud.md](../reference/paper-foote-yoder-big-ball-of-mud.md) |
| 5 | Martin Fowler, "Harness Engineering for Coding Agent Users", 2026 | KOL | [kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md) |
| 6 | Martin Fowler, "Strangler Fig Pattern", 2004/2024 | KOL | [kol-fowler-strangler-fig-pattern.md](../reference/kol-fowler-strangler-fig-pattern.md) |
| 7 | Mechanical Orchard, 行为规约与 Steel Thread | 企业 | [enterprise-mechanical-orchard-steel-thread.md](../reference/enterprise-mechanical-orchard-steel-thread.md) |
| 8 | Geoffrey Huntley, "Everything is a Ralph Loop", 2026 | KOL | [kol-huntley-ralph-wiggum-loop.md](../reference/kol-huntley-ralph-wiggum-loop.md) |
| 9 | Steve Yegge, "Vibe Maintainer", 2026 | KOL | [kol-yegge-vibe-maintainer.md](../reference/kol-yegge-vibe-maintainer.md) |
| 10 | Thoughtworks, "Legacy Modernization in the Age of AI", 2026 | 企业 | [enterprise-thoughtworks-legacy-modernization-ai.md](../reference/enterprise-thoughtworks-legacy-modernization-ai.md) |
| 11 | vFunction / Moti Rafalin, "LLMs vs. Brownfield Reality" | 企业 | [enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md) |
| 12 | ModernPath, "Brownfield AI: Architect, Not a Copilot" | 企业 | [kol-modernpath-brownfield-ai-architect.md](../reference/kol-modernpath-brownfield-ai-architect.md) |
| 13 | 企业遗留系统与 COBOL 统计数据 | 数据 | [data-enterprise-legacy-cobol-statistics.md](../reference/data-enterprise-legacy-cobol-statistics.md) |
