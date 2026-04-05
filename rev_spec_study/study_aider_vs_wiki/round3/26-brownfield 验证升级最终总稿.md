# brownfield 验证升级最终总稿

> 状态：已完成（定稿）
> 轮次：第三轮
> Phase：5
> 目的：把 `round3` 从 progressive validation 收束成一份最终结论稿，明确 `brownfield` 下 `precision navigation` 与 `durable context stack` 的最终关系、成立边界与推荐路线
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

> 说明：这一稿已吸收 `24/25` 的任务矩阵与判决矩阵结果，作为 `round3` 的最终总稿定稿；文末保留的只是残余未决问题，不影响本轮最终结论成立。

## 一、最终中心句

如果要把 `round3` 全部压成一句话，我会写成：

> 在 `brownfield` 里，最优路线不是“只靠导航”或“多堆知识”，而是按任务类型、系统类型和组织前提，选择刚好够用的 stack 深度。

这句话比 `round2` 更硬，也比 `round2` 更克制。  
因为 `round3` 做完之后，我们已经不需要再停留在：

- durable context 正在增长
- repo-local instructions / docs / plans / memory 正在变常见

这些趋势判断上了。  
真正有用的收束，已经变成：

- 它在 `brownfield` 里到底什么时候成立
- 什么时候不成立
- 什么时候会伤人

## 二、`round3` 最终支持了哪些判断

### 1. `precision navigation` 仍然必要，但不再足够

`round3` 并没有推翻导航层的地位。  
相反，它把导航层放回了正确位置：

- 它仍然是底座
- 也是任何 stack 的第一层

但对真正的 `brownfield` 来说，只靠它已经覆盖不了：

- 冷启动理解中的系统私有事实
- 跨模块任务的影响面与边界条件
- 中断后续做的 continuity
- onboarding 时的隐性规则传递

所以 `round3` 最终不是在说：

- repo map 不重要了

而是在说：

- repo map 不能单独覆盖全部理解税

### 2. `T2` 局部 bug 仍以导航起步，但它不是纯文件定位题

`round3` 现在已经可以把 `T2` 说得更精确：

- 大多数已知局部 bug，默认仍从 `N0` 起步
- 但一旦出现 `symptom/cause` 分离、runtime diagnosis 很贵、preservation boundary 难说清，或任务落在 `B4` 的 hidden rules 区间
- 就需要在 `N0` 上临时补 task artifact，而不是直接跳到泛化重知识层

这点很重要，因为它说明：

- `round3` 不是在夸大 bug fix 对 durable context 的需求
- 而是在修正另一个误解：bug fix 并不总是“找到文件就结束”
- 而且从真实 GitHub agent PR 的大样本看，bug-fix 本身也是 merge success 偏低的一类任务

### 3. 真正有效的单位是 stack，不是单独产品

`round2` 已经把增长趋势压到了：

- `instructions + docs + plans + memory + validation`

`round3` 进一步把它压成工程判决：

- 在 `brownfield` 里，真正可工作的单位就是 stack
- 而不是单一 wiki、单一 memory、单一 AGENTS 文件

公开世界里最有说服力的材料，几乎都支持这一点：

- Thoughtworks / EPAM / Guru / LACY 这类案例
- 以及 Claw-Stack、Anthropic Cookbook、GitHub / ETH Zurich 相关材料

都说明：

- 真正稳定的收益很少来自单层知识资产
- 更常来自：
  - 导航
  - scoped instructions
  - modular docs
  - task artifacts
  - validation
  之间的组合

### 4. `T4` continuity 真正需要的是 clean handoff，不是无限累积上下文

`round3` 对 continuity 的最终判断，现在也更硬了：

- 中断后续做的高价值项不是“永远不要清空上下文”
- 而是 handoff、summary、freshness、compaction 和 state separation 的组合

也就是说：

- continuity 不是更大的单线程记忆
- 而是更干净的续接机制

### 5. `brownfield` 的推荐路线，主要由三件事决定

当前最稳的总框架是：

1. 任务类型
2. 系统类型
3. 组织前提

也就是：

- 先看你在做什么任务
- 再看你面对的是哪类遗留系统
- 最后看你的更新、验证、ownership 和可写回性是否足够

因此 `round3` 最终不支持“一条路线打天下”。

### 6. `B3` 低测试遗留仓是最危险的类型之一

`round3` 一个很重要的修正，是把 `B3` 从“可能也适合 durable context”的泛化想象里拉出来。

现在更稳的判断是：

- 低测试遗留仓不是最适合先堆知识层的类型
- 而是最容易出现“知识越多、错误越自信”的危险型

这里最该优先补的，往往不是重知识层，而是：

- tests
- lint
- citations
- freshness checks

### 7. `B4` 业务知识重而代码表达弱，是 durable context 最有价值的高区间之一

与 `B3` 相对，`B4` 是当前最支持 durable context 产生硬价值的区间之一。

原因不是它更适合大文档，而是因为：

- 关键约束本来就不在代码里
- 如果不把这些隐性规则写回 repo
- 每次进入都要重新交接一次

这里真正值钱的不是：

- repo overview

而是：

- runbook
- expert-guided tour
- path-specific rules
- executable protocol / governance rule
- institutional knowledge unit
- audit-ready artifact loop
- task rationale

## 三、`round3` 修正了 `round2` 的哪些表述

`round2` 最强的地方，是把增长趋势和最小 stack 讲出来了。  
`round3` 对它做了三层修正。

### 修正 1：从“趋势成立”改成“边界成立”

`round2` 的重心是：

- durable context stack 正在增长

`round3` 的重心变成：

- 哪些任务和系统类型下，它真的值得上
- 哪些区间只做导航更合理
- 哪些区间应该先补验证，而不是先建知识层

### 修正 2：从“最小 stack 成立”改成“stack 深度要判型”

`round2` 已经提出：

- 最小 durable context stack 通常先于完整 wiki 平台成立

`round3` 进一步把它压成：

- `N0`
- `S1`
- `S2`
- `S3`

四级路径，并明确：

- `S3` 不能当默认答案
- `2026` 的 graph / shared substrate 研究已经说明它对 multi-repo 大系统有吸引力，但公开世界还没给出足够硬的长期 ROI 证据
- 连企业平台自己的 2026 叙事也更像“shared intelligence substrate + pruning”，而不是“平台层已经无条件成立”

### 修正 3：把 `H6` 从提醒变成主约束

`round2` 已经意识到：

- 很多收益不一定来自知识层本身

`round3` 走完后，这点已经升级成主约束：

- planning
- validation
- ownership
- expert curation

这些因素，必须和知识层收益分开看。  
否则你会高估 durable context 本身。

## 四、哪些旧直觉应当被放弃

我认为 `round3` 结束时，至少有七个旧直觉应该被放弃。

### 旧直觉 1

- 只要搜索够强，`brownfield` 的长期理解问题就会自然解决

应改成：

- 搜索解决定位问题，不自动解决 continuity、hidden rules 和 onboarding

### 旧直觉 2

- 只要把知识写下来，agent 就会更稳定

应改成：

- 旧、宽、弱验证的知识层会伤人

### 旧直觉 3

- `wiki product` 才是知识层是否成立的主要观察口

应改成：

- 真实增长单位是 stack，而不是单独产品类别

### 旧直觉 4

- `brownfield` 一旦复杂，就应该尽快上平台化知识层

应改成：

- 绝大多数情况先问能否停在 `S1/S2`

### 旧直觉 5

- 低测试遗留仓最需要更多文档和 memory

应改成：

- 低测试遗留仓最先需要的是验证底座

### 旧直觉 6

- bug fix 基本就是找到文件、改一行、跑下测试

应改成：

- `T2` 默认仍从导航起步，但复杂 bug 常常还要补 runtime context、preservation boundary 和 bugfix artifact

### 旧直觉 7

- continuity 的关键是尽量把旧上下文一直带着

应改成：

- continuity 的关键是 clean handoff、freshness 和 state separation

## 五、对 `brownfield` 实操，最终推荐路线是什么

如果一定要把最终建议压成工程动作，我会写成五步。

### 第一步：先判是不是短根因链的局部 bug

如果是：

- 先做 `N0`

也就是：

- `repo map / search`
- 少量 instructions
- 基本验证

### 第二步：再判 `symptom/cause` 是否分离，或 preservation boundary / incident rules 是否难说清

如果是：

- 在 `N0` 上补 `S1` 级 task artifact

也就是：

- bugfix document / fix-attempt file / task plan
- preservation tests / rationale / runtime clues

### 第三步：再判关键约束是不是不在代码里，或任务是否会跨模块、跨人复用

如果是：

- 升到 `S1/S2`

也就是：

- 加 modular docs / runbooks / specs
- 加 scoped context files
- 加 task-level context

### 第四步：再判工作是不是经常中断续做、多人接力或高频 onboarding

如果是：

- 升到 `S2`

也就是：

- 加 handoff / session summary / memory
- 加 freshness loop
- 加 clean handoff / state separation

### 第五步：如果验证层弱，先暂停重知识层建设

尤其是 `B3`：

- 先补测试和验证
- 再谈知识层加厚

只有在共享度、复杂度和维护纪律都足够强时，才考虑 `S3`

当前更稳的条件是：

- `B2/B4` 为主
- onboarding 高频
- 多团队共享
- `O1/O2/O3/O5` 多数为强
- `S1/S2` 已经跑顺

## 六、最终推荐路径图

可以把最终路线压成下面这张最短路径图：

1. 不会跨 session 复用：`N0`
2. `symptom/cause` 分离或 preservation boundary 难说清：`N0 -> S1`
3. 隐性规则不在代码里 / 任务跨模块复用：`S1/S2`
4. 经常中断续做 / 多人接力 / 高频 onboarding：`S2`
5. 验证弱：先补验证，不急着升重知识层
6. 高共享、高复杂、高纪律：再考虑 `S3`

## 七、残余未决问题

即使到 `round3` 定稿，我也仍保留四个未决问题。

### 边界 1

- `S3` 的真实 ROI 边界，当前仍然不算被公开证据完全踩实

### 边界 2

- `T2` 局部 bug 修复在 `B4` 里何时从 `N0` 升到 `S1`，当前仍缺企业公开对照；但机制本身已经不算弱推断

### 边界 3

- 多团队共享知识服务何时明显优于高质量 `S2`，当前还缺够硬的公开对照

### 边界 4

- explicit rollback / abandon story 现在已有个人高质量公开复盘，但团队级公开复盘仍少

所以 `round3` 的价值不是“把一切都判死”，而是：

- 把能判的边界先判清

## 八、最终结论

如果必须给 `brownfield` 团队一句最终建议，我会写成：

- 不要问“该不该上 wiki”
- 先问“我们当前的问题到底是定位、外化、续做、还是共享”

因为对 `brownfield` 来说，最优路线从来不是：

- 只靠导航
- 或直接堆一个更大的知识层

而是：

- 先用导航打底
- 再按任务与系统逐层升级到刚好够用的 durable context stack
- 而且在 bug fix 和 continuity 这两类任务上，要优先补 task artifact 与 clean handoff，而不是先堆大上下文

这就是 `round3` 最终留下的判决。
