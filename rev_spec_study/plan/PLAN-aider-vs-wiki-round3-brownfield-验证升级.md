# Aider vs Wiki round3 brownfield 验证升级计划

> 状态：待启动
> 所属研究：`rev_spec_study/study_aider_vs_wiki/`
> 前置轮次：`study_aider_vs_wiki/round2/`
> 用途：防止 `round3` 漂成泛 AI coding 研究，明确它只承接 `brownfield` 主问题上的验证升级

---

## 一、为什么 round3 需要单独立计划

`round2` 到目前为止，已经把公开互联网证据压得比较厚了。  
如果继续留在 `round2` 里无差别补材料，最容易发生两件事：

1. 文稿继续变长，但验证强度不再明显增加。
2. 题目开始从 `brownfield` 漂向泛 agent workflow。

所以如果进入 `round3`，必须先把边界写死：

- 它不是继续平铺资料
- 它也不是研究新项目开发怎么更顺
- 它只处理 `brownfield` 里最头疼的问题

---

## 二、round3 只研究什么

### 主问题

- 在 `brownfield` 大仓、遗留系统、隐性知识重的工程里，哪些新的 durable context 做法，真的比“每次重新扫仓”更有效

### 具体会研究的子问题

1. 在什么条件下，`precision navigation` 仍然是主角？
2. 在什么条件下，导航层已经不够，必须建设 durable context？
3. `AGENTS.md / CLAUDE.md / plans / runbooks / repo memory / docs` 这类新做法，在哪些 `brownfield` 条件下真正产生复利？
4. 它们在什么条件下会失效，甚至变成污染层？
5. 对“大山工程”而言，最小可行 stack 和升级到完整 wiki / knowledge system 的边界在哪里？

---

## 三、round3 明确不研究什么

- `greenfield` 新项目从零开发的快乐路径
- 单次 demo 很强但和 brownfield 无关的 agent showcase
- 纯 prompt 技巧
- 脱离遗留系统条件的泛化“下一代工作流”

原因：

- 用户主痛点不是这部分
- 新项目现在不是 AI coding agent 最难的部分
- 如果不把 `brownfield` 这根线抓紧，研究会迅速失焦

---

## 四、为什么要从 round2 升级到 round3

`round2` 已经给出了足够强的公开推断：

- `repo map` 火，是上一代约束下的高价值能力
- `knowledge layer` 的价值在上升
- 新增热度先被 `agentic execution` 截流
- 真正增长中的单位更像 `durable context stack`

但这些仍然主要是：

- 公开资料归纳
- 跨厂商、跨社区的一致信号

`round3` 要解决的是更硬的问题：

- 这些做法在 `brownfield` 条件下，到底什么情况下真有效
- 什么情况下会失败
- 有没有比官方叙事更强的第三方公开验证

---

## 五、round3 的推荐验证方向

### 方向 A：第三方企业/团队公开复盘

目标：

- 找到不是厂商自己写的、但明确发生在遗留系统/大仓里的公开实践

优先找的证据：

- onboarding 到大型老系统
- 多团队共享老仓
- 大仓中断后恢复上下文
- 长任务分段接力
- 文档/记忆层的维护与失效教训

### 方向 B：失败案例与反例

目标：

- 不只看“什么有效”，还要看“什么条件下 durable context 失效”

优先找的反例：

- 文档腐烂太快
- AGENTS/CLAUDE 文件过大导致噪音
- 计划层和代码脱节
- 知识层没有验证，误导 agent
- 仓库变化太快，沉淀层维护成本过高

### 方向 C：任务型验证

目标：

- 如果公开世界有片段实验，就整合它们；如果没有，再考虑我们是否真的需要自己跑

注意：

- 任务必须是 `brownfield` 问题

例如：

- 理解遗留模块边界
- 接手旧 bug 修复
- 跨模块变更前的风险识别
- 中断一周后继续做第二阶段改动

不优先研究：

- 从零搭新 feature
- 一次性 demo 项目

---

## 六、round3 的产物建议

如果启动，建议至少产出下面三类文件：

1. `21-brownfield 第三方公开案例证据表.md`
2. `22-durable context 失败案例与失效条件.md`
3. `23-brownfield 验证升级总稿.md`

如果后续真的出现足够硬的实验材料，再追加：

4. `24-brownfield 任务型验证汇总.md`

---

## 七、启动条件

下面任一条件满足，就可以正式开启 `round3`：

1. 明确决定把题目正式升级成：
   - `brownfield` 下的 `precision navigation vs durable context stack`
2. 明确决定主要补的是：
   - 第三方企业/团队公开复盘
   - 或失败案例与反例
3. 明确决定进入新的验证机制，而不是继续平铺资料

---

## 八、当前默认判断

我当前的默认判断是：

- `round2` 的公开证据层已经基本站住
- `round3` 值得开启
- 但开启后必须把题目收窄到 `brownfield`

如果不收窄，下一轮很容易沦为：

- 泛 agent 趋势评论

这不是我们要做的研究。
