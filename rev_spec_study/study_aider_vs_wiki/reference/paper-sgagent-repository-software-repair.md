# SGAgent — Suggestion-Guided Multi-Agent Framework for Repository-Level Software Repair

- **原始 URL**：https://arxiv.org/abs/2602.23647
- **作者 / 机构**：Quanjun Zhang, Chengyu Gao, Yu Han, Ye Shang, Chunrong Fang, Zhenyu Chen, Liang Xiao
- **发布日期**：2026-02-27
- **与本研究的关联**：这张卡主要补 `24` 里的 `T2/T3`。它直接研究 repository-level software repair，尤其有价值的一点是：它把“从定位到修复”之间的 reasoning gap 单独拎出来了。

## 论文指出的问题

现有 agent-based repair 常见套路是：

- localize
- 然后直接 fix

论文认为这里存在一个 fundamental reasoning gap：

- 知道“bug 在哪”
- 不等于知道“为什么该这么修”

这和我们在 `brownfield` 里看到的现实非常一致：

- 定位只是第一步
- 真正容易错的是修复边界和上下文补全

## 方法设计

SGAgent 用的是：

- `localize -> suggest -> fix`

其中最值钱的是中间那层 `suggestion phase`：

- 从 buggy locations 出发
- 增量检索相关上下文
- 直到 agent “fully understands the bug”
- 再给出 actionable repair suggestions

同时：

- 构建 repository knowledge graph
- 用 KG toolkit 增强 global contextual awareness

## 结果

论文报告：

- `51.3%` repair accuracy
- `81.2%` file-level localization accuracy
- `52.4%` function-level localization accuracy
- 平均成本约 `$1.48` / instance

并且在 vulnerability repair 上也有一定泛化。

## 对本研究的意义

- **支持 `T2` 的更细判断**：bug 修复不是一条直线；对于复杂 bug，介于定位和修复之间的“suggest / understand”阶段很关键。  
- **支持 `T3`**：一旦问题跨文件、跨函数，global contextual awareness 开始变得重要。  
- **约束 `N0` 的边界**：`N0` 适合默认起点，但不是说“找到文件就能自然修好”。  

## 不能过度解读的边界

- 这是 benchmark 研究，不是企业 brownfield 任务日记。
- 它支持的是“repository-level repair 需要更好的上下文与中间推理”，不等于直接支持某个特定的 wiki / plan / memory 形态。
