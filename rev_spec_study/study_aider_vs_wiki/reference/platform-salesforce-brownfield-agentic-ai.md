# Salesforce Developers Blog — Why Brownfield Salesforce Orgs Are AI’s Biggest Challenge

- **原始 URL**：https://developer.salesforce.com/blogs/2026/03/future-salesforce-developer-agentic-ai
- **作者 / 机构**：Salesforce Developers Blog
- **发布日期**：2026-03
- **与本研究的关联**：这张卡主要补 `B4` 和 `T3/T5`。它非常清楚地把“系统本身是规格、why 不在代码里、测试通过也可能仍然错”这些 brownfield 特征写出来了。

## Brownfield 定义写得很准

文章直接说：

- 大多数真实软件不是 greenfield
- 现有 org 里有多层自动化、managed packages、隐性历史决策
- “系统本身就是 specification”

最关键的是：

- structural layer，AI 越来越会看
- 但 why、trade-offs、constraint rationale 仍然主要在人脑里

这正好对应 `round3` 的 `B4` 定义。

## 一个很适合进矩阵的例子

文章举了一个 after-update trigger 例子：

- AI 生成的代码可编译，测试也通过
- 但 org 里已有两个 trigger
- 三者叠加后，在 bulk load 时超出 governor limit

这个例子很值钱，因为它说明：

- 通过编译和局部测试，不等于符合系统上下文
- 对 `T3` 跨模块 / 跨边界风险识别，AI 的弱点不是写代码，而是看不到累计约束

## 文章给出的 brownfield 框架

文章建议三步：

1. `Map before you build`
2. `Make the implicit explicit`
3. `Treat context as input`

这几乎可以直接映射到我们自己的判决路径：

- 先导航
- 再把隐性规则写出来
- 再把真实系统上下文喂给 agent

## 对本研究的意义

- **强支持 `B4`**：结构信息和真实规格不是一回事。  
- **支持 `T3`**：跨系统边界和累计约束，是 AI 在 brownfield 中最容易踩空的地方。  
- **支持 `H6`**：真正重要的不是“生成更快”，而是 system design、quality engineering 和 cross-system thinking。  

## 不能过度解读的边界

- 这是平台方开发者博客，不是第三方对照实验。
- 但它对我们很有价值，因为它把 “tests pass 仍然可能错” 这类 brownfield 现实说得很清楚。
