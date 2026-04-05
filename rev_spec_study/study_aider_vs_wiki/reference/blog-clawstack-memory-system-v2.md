# Claw-Stack — Memory System v2: Solving the Context Bloat Problem

- **原始 URL**：https://claw-stack.com/en/blog/memory-system-v2/
- **作者 / 机构**：Orange, Qiushi Wu / Claw-Stack
- **发布日期**：2026-03-09
- **与本研究的关联**：这是 `Phase 2` 很少见的、把“记忆层为什么会重新膨胀”“为什么 session 会在中途失速”“为什么 `/new` 会丢工作状态”讲得非常具体的公开工程复盘。它虽然不是典型企业 brownfield 案例，但非常适合支撑 `F5/F6`。

## 这篇文章最值钱的地方：它不是泛泛说“context 太大”，而是先量出来了

作者先承认自己第一版 memory system 已经修过一次：

- 六周后 `MEMORY.md` 超过 `700` 行
- 他们改成 pointer-based entries
- 一度看起来解决了

但四周后又复发：

- `MEMORY.md` 回到约 `92,000` characters、`790` 行
- organizer pipeline 又开始把新事实直接写回主文件
- byte-size limit 没有稳定执行

这说明一个很重要的现实：

- memory bloat 不是“一次修完”的 bug
- 而是会自动回来的系统性倾向

## 三个公开伤口

### 1. 跨 session 的 `MEMORY.md` 会自然重新膨胀

作者的第一版修法只是“换一种存法”，没有把 index/content separation 真正写进写入规则。  
结果是：

- 主文件再次变成 catch-all
- 真正应该去 per-topic file 的内容又回流到 `MEMORY.md`

这对我们很有用，因为它说明：

- durable context 一旦没有写时约束
- 维护系统本身就会把它重新推回“什么都往里记”的坏形态

### 2. 真正塞满上下文窗口的，往往不是 memory，而是 tool results

作者写了 `session-stats.py` 去量最近 `15` 个 session 的上下文构成，结果是：

- `82.5%` 的上下文来自 tool results
- system prompt 占 `12.0%`
- assistant text 只占 `2.9%`
- user input 只占 `2.5%`

最极端的 session 里：

- tool results 约 `159,000` characters
- 用户和 assistant 文本加起来只有约 `1,500` characters

这类测量特别值钱，因为它说明：

- 很多团队以为自己在解决“memory”问题
- 但真正卡住 agent 的可能是 session 内部的工具输出累积

### 3. `/new` 会把短期工作状态整块丢掉

作者很直白地说，v1 的长期记忆能保存：

- facts
- preferences
- project knowledge

但保存不了：

- 当前任务做到哪了
- 刚做了什么决定
- 下一步该做什么

于是每次跑 `/new`：

- 要么用户记得先手工更新 memory files
- 要么就接受 working state 全丢

这正是我们在 `F5` 里要强调的那类跨 session 断裂。

## v2 怎么修

### 1. 把 tool output 变成 TTL 窗口，而不是永久上下文

他们给 tool results 加了 `30` 秒 TTL：

- 超过窗口的历史工具输出会被 placeholder 替换
- 保留“发生过”这个事实
- 但把正文移出 active context

作者的结论很硬：

- 对大多数任务来说，旧 tool output 是噪音，不是信号
- 真正需要长期保留的事实，本来就应该写进 memory，而不是寄希望于上下文缓存

### 2. 把 `MEMORY.md` 定义成 index，而不是 content store

修完后：

- `MEMORY.md` 从约 `92K` chars 降到约 `2.9K`
- session startup context tax 从约 `23K` tokens 降到约 `700`
- reduction 约 `97%`

同时把层级定义清楚：

- active context：当前 session 的 working state，激进裁剪
- `MEMORY.md`：启动时的 orientation，只保留 pointers
- per-topic files：按需加载的深层内容
- vector search：兜底检索

这对 `brownfield` 特别有启发，因为它直接给了我们一个“最小可持续分层”的公开样本。

### 3. 用 session handoff hook 自动写回

他们给 `/new` 前面挂了 summarization / handoff hook：

- 抽取 current work state
- decisions made
- lessons learned
- updated entities

再把这些结构化更新写回 `MEMORY.md`、`TODO.md` 和实体文件。  
这里的关键不是“总结很好”，而是：

- 他们已经不相信人或 agent 会稳定手写结束笔记
- 所以把 handoff 自动化了

## 他们最终学到的东西

作者把结论压得很准：

- memory management 是 information architecture 问题，不只是 storage 问题
- 新事实来了，不该先问“要不要记住”
- 而该先问“它属于哪一层”

这比一般“多做 memory”要成熟得多，因为它本质上是在做层级分配。

## 对本研究的意义

- **强支持 `F5`**：跨 session / 跨任务漂移和 working-state 丢失是非常真实的公开伤口。  
- **强支持 `F6`**：不是所有“记忆问题”都该通过更多文档解决，先量清楚 tool-output tax 更关键。  
- **也支持 `H3/H5`**：真正可持续的 durable context 需要 active / index / detail / retrieval 分层，而不是把所有东西堆进一个 memory file。

## 不能过度解读的边界

- 这是单一系统的公开工程复盘，不是通用对照实验。
- 文章里的数值主要反映他们自己的 agent architecture。
- 但它的价值很高，因为它公开展示了“上下文膨胀会复发”“`/new` 会伤人”“tool output 才是大头”这些现实问题。
