# LegacyTranslate — API-Aware 的多 Agent 遗留代码翻译

- **原始 URL**：https://arxiv.org/abs/2603.14054
- **作者 / 机构**：Zahra Moti, Heydar Soudani, Jonck van der Kogel
- **发布日期**：2026-03-14
- **与本研究的关联**：这是一篇 `2026` 的研究型材料，但不是玩具 benchmark。它直接建立在金融机构正在进行的 legacy modernization 上，且把“为什么光靠模型翻译不行”讲得很准。

## 场景

- 金融机构正在把约 `2.5 million` 行 `PL/SQL` 迁到 `Java`
- 目标不是仅生成能编译的 Java
- 还要符合内部 architectural frameworks 和 shared APIs

这正是一个典型的 brownfield modernization 约束：

- domain-specific logic 必须保留
- 组织内共享 API 必须对齐
- syntactically valid 远远不够

## 为什么单模型直接翻译不够

论文开头的判断很重要：

- 直接上 LLM 翻译，虽然常能产出语法正确结果
- 但经常无法编译
- 或者无法集成进现有生产框架

这和我们研究里 `H1/H6` 很一致：

- 真问题不是“模型会不会写 Java”
- 而是“它能不能写出这个组织能接得住的 Java”

## 三个 agent 的分工

### 1. Initial Translation Agent

- 先生成初始 Java 翻译
- 用 retrieved in-context examples 帮助起步

### 2. API Grounding Agent

- 从 API knowledge base 里取相关条目
- 把翻译结果拉回组织现有 API 体系

### 3. Refinement Agent

- 利用 compiler feedback
- 再结合 API suggestions 继续改

这个结构本身就很有参考意义，因为它不是：

- “一个 agent 更努力一点”

而是：

- 先翻译
- 再 grounding 到现有组织资产
- 再通过反馈迭代修正

## 结果

论文摘要给了几个关键指标：

- Initial Translation Agent 单独：
  - compilable outputs：`45.6%`
  - test-pass rate：`30.9%`
- 加上 API Grounding Agent 与 Refinement Agent 后：
  - compilation 再提高约 `8%`
  - test-pass accuracy 再提高约 `3%`

这些数字不是“完全解决问题”，但足够说明：

- API-aware grounding 和 feedback refinement 确实提供了实质增益

## 对本研究的意义

- **支持 `H2`**：
  真正起作用的不是单 agent，而是 translation + API knowledge base + feedback loop 的 stack。
- **强支持 `H3`**：
  grounding 和 compiler feedback 本质上都是可验证、可回收的机制。
- **支持 `H5`**：
  对大规模 modernization，增强栈才是现实路径。
- **支持 `H6`**：
  收益明显来自 shared APIs 和 compiler feedback，不应被错归为“LLM 本身更强”。

## 不能过度解读的边界

- 当前能看到的主要是摘要层信息。
- 这是 ongoing modernization context，不是完整对外复盘。
- 但作为研究型 Phase 1 证据，它已经比很多营销案例更扎实。
