# Aider vs Wiki round3 brownfield 验证升级计划

> 状态：待启动
> 所属研究：`rev_spec_study/study_aider_vs_wiki/`
> 前置轮次：`study_aider_vs_wiki/round2/`
> 用途：把 `round3` 明确成一个 progressive plan，不再只是“下轮可以做什么”，而是定义每一阶段的输入、目标、产物、完成标准与推进门槛

---

## 一、为什么 round3 需要改成 progressive plan

`round2` 到目前为止，已经把公开互联网证据压得比较厚了。  
如果继续留在 `round2` 里无差别补材料，最容易发生三件事：

1. 文稿继续变长，但验证强度不再明显增加。
2. 题目从 `brownfield` 漂向泛 agent workflow。
3. 新增材料虽然不少，但读者看不出“现在做到哪一步、下一步为什么是这个”。

所以 `round3` 不能再写成静态方向清单，而必须写成 progressive plan：

- 前一阶段解决什么问题
- 它留下什么新问题
- 下一阶段为什么顺理成章
- 什么条件满足了才进入下一阶段

---

## 二、round3 的总目标

### 主问题

- 在 `brownfield` 大仓、遗留系统、隐性知识重、跨会话/跨人/跨 agent 反复进入的工程里，哪些新的 durable context 做法，真的比“每次重新扫仓”更有效

### 这轮要完成的升级

`round2` 已经说明：

- `durable context stack` 在公开生态里确实在增长
- 而且增长已经超出了“独立 wiki 产品”这个狭义观察口

`round3` 要做的是把这个公开趋势判断，升级成更贴近 `brownfield` 的验证判断：

- 哪些做法在大山工程里成立
- 哪些做法只是在公开社区看起来热
- 哪些条件一旦不满足，它就会失效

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

## 四、从 round2 继承什么，不再重复研究什么

`round3` 不是重新证明“durable context 在增长”。  
这件事在 `round2` 已经基本站住了，尤其是：

- [`../study_aider_vs_wiki/round2/17-时间轴迁移证据链.md`](../study_aider_vs_wiki/round2/17-时间轴迁移证据链.md)
- [`../study_aider_vs_wiki/round2/18-外部实验与团队实践证据表.md`](../study_aider_vs_wiki/round2/18-外部实验与团队实践证据表.md)
- [`../study_aider_vs_wiki/round2/19-brownfield 最小 durable context stack 与成立条件.md`](../study_aider_vs_wiki/round2/19-brownfield%20最小%20durable%20context%20stack%20与成立条件.md)
- [`../study_aider_vs_wiki/round2/20-社区与开源采纳证据补强.md`](../study_aider_vs_wiki/round2/20-社区与开源采纳证据补强.md)

特别是 `round2/20`，已经把下面三件事讲明白了：

1. 多厂商正在收敛到 repo-local instruction / memory / plan file。
2. 开源社区已经围绕这些文件做第二层工具与抽象。
3. 社区高频实践也在从“大窗口”转向“文件化记忆”。

所以 `round3` 不再把这些当成待证明命题，而是把它们当作前提，继续追问：

- 这些“已经长出来的做法”在 `brownfield` 里到底什么时候真有效
- 哪些只是公共趋势，不足以直接转化成遗留系统治理收益

---

## 五、round3 的核心验证假设

这一轮建议固定 5 条验证假设，不要边做边漂。

### 假设 H1

- 在 `brownfield` 里，`precision navigation` 仍然是高价值底层能力，但已经不足以单独覆盖跨会话、跨人、跨 agent 的持续理解成本

### 假设 H2

- `durable context stack` 的真实增长单元是：
  `instructions + docs + plans + memory + validation`
  而不是单独的 `wiki product`

### 假设 H3

- 只有在满足“可更新、可验证、可作用域控制”的条件下，durable context 才会在 `brownfield` 里产生复利

### 假设 H4

- 一旦缺少更新回路、验证回路、作用域控制，durable context 很容易在遗留系统里退化成污染层

### 假设 H5

- 对真正的大山工程，最佳路线不是“只投导航”或“只投知识层”，而是分层 stack；但具体 stack 深度和平台化程度，取决于系统规模、共享程度、知识挥发速度和维护纪律

---

## 六、progressive phases

### Phase 0：继承假设冻结

目标：

- 把 `round2` 已经成立的内容和 `round3` 仍需验证的内容切开，避免新一轮继续回头证明老问题

要做的事：

- 把 `round2/20` 里的“跨厂商收敛 / 开源第二层工具 / 社区高频实践”整理成 `round3` 的前提清单
- 把上面的 5 条假设落成一页验证表
- 明确排除项：什么不属于 `brownfield` 验证范围

产物：

- `study_aider_vs_wiki/round3/21-round3 验证假设与排除项.md`

完成标准：

- 每条假设都明确写出“支持它需要什么证据”
- 每条假设都明确写出“什么证据会削弱它”
- 明确说明 `round3` 不再重复验证 `round2` 已成立的公共趋势判断

推进门槛：

- 只有当“前提 / 待验证 / 排除项”三者边界清楚后，才进入下一阶段

### Phase 1：第三方 brownfield 案例收集

目标：

- 把证据重心从“官方与半官方材料”推进到“第三方公开 brownfield 复盘”

要做的事：

- 收集明确发生在遗留系统、大仓、老系统迁移、多人协作、长任务接力场景下的公开案例
- 每个案例都标注：
  - 系统类型
  - brownfield 痛点
  - 用了什么 durable context 做法
  - 解决了什么问题
  - 仍然没解决什么问题

优先证据：

- onboarding 到大型老系统
- 长寿命 monorepo / multi-service repo
- 中断恢复 / 接力开发
- 新人或新 agent 接手旧系统
- 复杂知识不在代码里而在 runbook / docs / plans 里的场景

产物：

- `study_aider_vs_wiki/round3/22-brownfield 第三方公开案例证据表.md`

完成标准：

- 至少形成若干个不同类型 brownfield 案例，而不是只堆同类故事
- 每个案例都能明确映射到 H1-H5 中至少一条假设

推进门槛：

- 如果案例仍然主要来自厂商自己，就不能进入下一阶段总结

### Phase 2：失败案例与失效条件

目标：

- 不只证明“它有效”，还要证明“它在什么条件下会失效”

要做的事：

- 系统搜集 durable context 的失败模式和反例
- 特别关注 `round2/20` 已经隐约露出的风险：
  - 文件过大
  - 结构失控
  - 计划与代码脱节
  - 无更新回路
  - 无验证回路
  - 跨 agent 格式碎片化
  - 仓库变化太快，沉淀层维护成本过高

产物：

- `study_aider_vs_wiki/round3/23-durable context 失败案例与失效条件.md`

完成标准：

- 失败模式不能只写成抽象风险，必须尽量绑定真实公开案例或明确实践信号
- 至少能形成一个“何时不该做重”的条件清单

推进门槛：

- 只有当成功条件和失效条件都已具备，才进入任务型验证汇总

### Phase 3：brownfield 任务型证据矩阵

目标：

- 把前两阶段的案例与反例，压回到实际任务型，而不是停留在组织实践层

要做的事：

- 用公开世界已有片段实验、案例叙述、实践复盘，映射到几类 `brownfield` 任务：
  - 冷启动理解旧系统
  - 接手旧 bug
  - 跨模块改动前的风险识别
  - 中断后继续做第二阶段改动
  - 新人 / 新 agent 接手历史上下文
- 对每类任务，比较：
  - 只靠导航
  - 只靠知识层
  - 分层 stack
  三类路径各自的得失

产物：

- `study_aider_vs_wiki/round3/24-brownfield 任务型证据矩阵.md`

完成标准：

- 每类任务都能回答：什么路径更可能有效，前提是什么，失败点是什么
- 如果公开证据不足，要明确写出“不足在哪里”，而不是硬下结论

推进门槛：

- 只有当任务型差异已经能说清，才进入总稿收束

### Phase 4：验证升级总稿

目标：

- 把 `round3` 收束成真正面向 brownfield 决策的结论，而不是继续积累材料

要做的事：

- 回答 4 个问题：
  1. `brownfield` 下为什么不能只靠 `precision navigation`
  2. durable context 在什么条件下真的更有效
  3. 它在什么条件下反而会伤人
  4. 对大山工程，最小 stack、增强 stack、平台化 stack 的边界分别在哪里

产物：

- `study_aider_vs_wiki/round3/25-brownfield 验证升级总稿.md`

完成标准：

- 不是泛泛“都有价值”
- 而是能给出更硬的 `brownfield` 判断边界

---

## 七、证据优先级

这一轮继续按下面顺序取证：

1. 第三方企业/团队公开复盘
2. 官方之外的工程博客、长帖、conference talk、社区深帖
3. 开源项目 README / docs / issues / discussions 中能反映真实场景的材料
4. 厂商官方材料
5. 零散论坛经验帖

说明：

- 厂商官方材料在 `round2` 已经用得比较多，`round3` 不再把它们当主菜，只当补充对照

---

## 八、落盘规则

### study 落盘

- `round3/` 里的文件负责承接研究叙事、验证过程和最终判断

### reference 落盘

- 任何跨研究都可复用的关键资料，都同步压到 `rev_spec/reference/`
- 不把辛苦爬来的材料只埋在研究稿里

建议：

- 每完成一个 phase，如果其中出现了可复用的长期资料，就同步新增一份 `reference` 底稿

---

## 九、当前进度看板

| 阶段 | 目标 | 核心产物 | 状态 |
|------|------|----------|------|
| Phase 0 | 冻结继承假设与排除项 | `21-round3 验证假设与排除项.md` | 待启动 |
| Phase 1 | 补第三方 brownfield 案例 | `22-brownfield 第三方公开案例证据表.md` | 待启动 |
| Phase 2 | 补失败模式与失效条件 | `23-durable context 失败案例与失效条件.md` | 待启动 |
| Phase 3 | 压成任务型证据矩阵 | `24-brownfield 任务型证据矩阵.md` | 待启动 |
| Phase 4 | 收束成验证升级总稿 | `25-brownfield 验证升级总稿.md` | 待启动 |

---

## 十、当前默认判断

我当前的默认判断是：

- `round2` 的公开证据层已经基本站住
- `round3` 值得开启
- 但它必须继续锁在 `brownfield`
- 而且必须按 progressive phases 推进，不能重新回到“看到什么就往里加什么”

如果做不到这一点，`round3` 很容易重新退化成：

- 泛 agent 趋势评论
- 或另一轮更长但不更硬的资料整理
