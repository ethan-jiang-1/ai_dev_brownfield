# Brownfield: 术语从城市规划到软件工程的演变

- **原始 URL**（词源）：https://www.etymonline.com/word/brownfield
- **原始 URL**（Wikipedia 软件）：https://en.wikipedia.org/wiki/Brownfield_(software_development)
- **原始 URL**（用法讨论）：https://english.stackexchange.com/questions/141836/
- **作者**：多来源综合
- **与棕地工程的关联**：追溯 brownfield 一词从实体土地到软件开发的完整谱系。

## 第一阶段：城市规划 / 环境术语（1976–2002）

### 词源

Brownfield = brown + field，字面意思是「棕色的地」，指被工业污染的废弃土地。

### 首次使用（1976）

> According to **Alan Wenban-Smith**, a former Structure Plan Team Leader at Tyne & Wear, he coined the term during a discussion between strategic planning teams from **Strathclyde and Tyne & Wear** concerning pressures for unsustainable greenfield development. It was first used in print by Strathclyde.

### 美国法律化（1992–2002）

- 1992 年：进入正式美国英语用法
- 2002 年：George W. Bush 签署美国 Brownfields 法，限制新业主对棕地清理的法律责任

### 正式定义

> A piece of land that formerly had polluting activities on it, and the land still has soil or water contamination that must be cleaned up.

对比 **Greenfield**：未被开发过的处女地，可以从零开始建设。

## 第二阶段：软件工程采纳（2008）

### Hopkins & Jenkins (2008)

> In software engineering, "brownfield development" describes problem spaces requiring **new software systems to be developed and deployed alongside existing legacy software applications**.

— Hopkins & Jenkins, 2008（被 Wikipedia 引用为软件领域 brownfield 一词的正式引入）

### 隐喻的精确性

城市规划的 brownfield 隐喻非常精确地映射到软件：
- **污染** → 技术债、遗留依赖、过时框架
- **必须清理才能使用** → 必须理解/重构才能扩展
- **法律/合规负担** → 向后兼容、监管要求
- **已有基础设施** → 已有代码、数据、集成
- **成本高于绿地** → 维护/现代化成本远高于新建

## 第三阶段：AI 时代再定义（2024–2026）

AI 时代的 brownfield 含义进一步扩展：
- 不仅是「已有代码」，还包括「已有的 AI 生成代码」（shelf life 问题）
- AI 工具的「绿地偏差」使 brownfield 问题更加突出
- 出现 **Bluefield** 概念：介于 greenfield 和 brownfield 之间的混合场景

## 相关术语谱系

| 术语 | 含义 | 提出者/来源 |
|------|------|------------|
| Greenfield | 全新开发，无遗留约束 | 城市规划 → 软件 |
| Brownfield | 在已有系统上开发 | Wenban-Smith 1976 → Hopkins & Jenkins 2008 |
| Bluefield | 新旧混合场景 | 近年出现 |
| Strangler Fig | 逐步替换遗留系统 | Martin Fowler 2004 |
| Big Ball of Mud | 无架构的混乱系统 | Foote & Yoder 1997 |
| Technical Debt | 代码质量的金融隐喻 | Ward Cunningham 1992 |
| Legacy Code | 没有测试的代码 | Michael Feathers 2004 |
