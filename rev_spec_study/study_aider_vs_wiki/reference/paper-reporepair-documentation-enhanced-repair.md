# RepoRepair — Leveraging Code Documentation for Repository-Level Automated Program Repair

- **原始 URL**：https://arxiv.org/abs/2603.01048
- **作者 / 机构**：Zhongqiang Pan, Chuanyi Li, Wenkang Zhong, Yi Feng, Bin Luo, Vincent Ng
- **发布日期**：2026-03-01
- **与本研究的关联**：这张卡主要补 `round3/24` 的 `T2/T3`。它最值钱的地方不是又证明“多写文档就更好”，而是更细地说明：repository-level repair 需要的是层级化、任务导向的语义抽象，用来辅助 fault localization，而不是把整仓原始代码直接塞进上下文。

## 核心问题定义

论文开头把 repository-level repair 的难点说得很直白：

- 自动程序修复从单函数扩到整仓会失真
- 因为它要求 global、task-aware 的仓库级理解
- 只靠浅层检索或高成本 agent 迭代，在跨文件问题上容易失效

这和 `round3` 里我们对 `T2/T3` 的判断高度一致：

- 复杂 bug 修复不是“找一处就改”
- 真正贵的是跨文件依赖、影响面和修复边界

## 方法上最值钱的地方

RepoRepair 的核心不是大上下文，而是先做语义压缩：

- 用文本 LLM 生成函数级、文件级的层级化 code documentation
- 把这些文档作为 auxiliary knowledge，引导 fault localization
- 再根据 localization 结果和 issue 描述，用更强模型尝试修复

这对本研究很有启发，因为它说明：

- 文档在 repair 任务里不是“背景说明书”
- 而是帮助 agent 形成 repository-level semantic abstraction 的中间层

换句话说，真正起作用的不是厚知识层，而是：

- hierarchical docs
- fault localization guidance
- task-aware repair path

## 结果

论文报告：

- 在 `SWE-bench Lite` 上，repair rate 为 `45.7%`
- 单次修复成本约 `$0.44`
- 在 `SWE-bench Multimodal` 上，repair rate 为 `37.1%`
- 单次修复成本约 `$0.56`

作者把这个结果解释成：

- 通过层级化文档增强 fault localization
- 能在 repository-level repair 中同时兼顾效果和成本

## 对本研究的意义

- **支持 `T2` 的细化边界**：复杂 bug 默认仍可从导航起步，但当问题已经上升到 repository-level repair 时，结构化中间层会开始有价值。  
- **支持 `T3`**：跨文件 maintenance 任务需要 global contextual awareness，但这不等于直接喂原始全仓代码。  
- **支持 `H6`**：收益来自“文档如何作为 task-aware semantic abstraction 被使用”，而不是来自“文档越多越好”。  
- **修正对 docs 的粗糙理解**：对 repair 任务，真正有效的 docs 更像 localization scaffold，而不是 overview。  

## 不能过度解读的边界

- 这是 benchmark 研究，不是企业 brownfield 实战日记。
- 它支持的是“结构化文档可作为 repository-level repair 的中间层”，不等于直接支持重 wiki / 平台化知识层。
- 它也不意味着 `T2` 默认应从 `S1/S2` 起步；更合理的读法是：当 bug 已进入跨文件 repair 区间时，局部升档是有机制基础的。
