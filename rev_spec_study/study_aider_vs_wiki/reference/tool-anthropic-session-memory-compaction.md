# Anthropic — Session Memory Compaction

- **原始 URL**：https://platform.claude.com/cookbook/misc-session-memory-compaction
- **作者 / 机构**：Joe Shamon / Anthropic Cookbook
- **发布日期**：2026-01-16
- **与本研究的关联**：这不是失败复盘，而是一份官方 mitigation 文档。但它的存在本身就是现实信号：长会话 agent 会因为 context limit 丢关键内容，所以 session memory、后台压缩和交接已经变成必须处理的工程问题。

## 官方为什么要写这篇

文档开头就把问题说得很明确：

- long-running conversations 会超过 context limits
- 然后造成 important information loss
- continuity 和 output quality 会一起受影响

它并不是把 compaction 当作“可选优化”，而是当作：

- 保持连续性
- 避免突然中断
- 维持长任务质量

所必需的机制。

## 这份材料最值钱的 4 个信号

### 1. compaction 不应该等上下文满了再做

Cookbook 明确反对 reactive compaction：

- 不要等到 context 已经满了才被动压缩
- 而要在后台持续构建 session memory
- 这样真正需要 compact 时可以 instant

这非常适合支撑我们在 `F5` 里的判断：

- 跨 session continuity 不是“快结束时顺手总结一下”
- 而是需要前置设计

### 2. session memory 的目标是保住 critical context

Cookbook 的 learning objectives 直接写了：

- 编写 memory prompt 的目的，是在 compaction event 发生时保住 critical context

这意味着：

- 所谓“压缩”不是单纯缩短文本
- 而是有选择地保留 goals、state、decision 和 unresolved item

这也解释了为什么坏形态的 summary 很容易反而变成漂移源。

### 3. background threading 和 prompt caching 已经成了官方推荐

Anthropic 推荐：

- 用 background threading 先生成 memory
- 用 prompt caching 降低后台更新成本

文档甚至直接给出：

- background memory updates 的成本可下降约 `80%`

这背后的含义是：

- 长任务里的 handoff / compaction 不是“有没有必要”的问题
- 而是“怎样把它做得足够便宜以便默认开启”的问题

### 4. compaction strategy 本身需要按 use case 选型

Cookbook 不是给一个万能做法，而是强调：

- 要在 traditional 和 instant compaction 之间按场景取舍

这个点很适合约束我们自己的研究：

- durable context 没有单一正确结构
- 不同任务长度、不同中断频率、不同成本约束，会决定不同压缩策略

## 对本研究的意义

- **支持 `F5`**：官方已经把“长会话会丢信息”视为常见问题，而不是边角情况。  
- **支持 `H3`**：durable context 若要成立，需要 freshness / continuity mechanism，而不只是更多文件。  
- **对 `H5` 有约束作用**：跨 session 体系要不要上重，取决于任务长度和 continuity 需求，而不是一刀切。

## 不能过度解读的边界

- 这是 cookbook，不是公开失败案例，也不是企业 brownfield 对照实验。
- 它更适合作为“主流平台为什么要建设这层能力”的佐证。
- 但放在 `Phase 2` 很有用，因为官方愿意专门写这篇，本身就在说明这类问题已经足够常见。
