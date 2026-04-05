# Aider vs Wiki round3 brownfield 验证升级计划

> 状态：执行中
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

## 三、先自我反省：当前 round3 逻辑哪里对，哪里还不够

### 当前逻辑对的地方

1. 方向收窄是对的。
   `round3` 没有继续做泛 AI coding，而是重新锁回 `brownfield` 主问题。
2. 从“继续补证”转向“验证升级”是对的。
   `round2` 的公开证据层已经够厚，再继续平铺资料，边际收益很低。
3. 同时看成功条件和失效条件是对的。
   如果只看“什么有效”，研究还是会偏自我说服。

### 当前逻辑不够的地方

1. 还偏“找案例”，不够“建判尺”。
   如果没有统一判尺，第三方案例还是会重新堆成故事集。
2. 还缺 `brownfield` 分层。
   不同遗留系统根本不是同一种东西：
   - 大单体
   - 多服务仓
   - 老旧低测试仓
   - 业务规则很重但代码组织差的系统
   如果不先分层，结论会过度泛化。
3. 还缺“反因果”检查。
   很多案例看起来像 durable context 生效，真实原因也可能是：
   - 团队本来就更强
   - 计划 discipline 更强
   - validation 更好
   - ownership 更清楚
   如果不主动拆这个因果，结论会虚。
4. 还缺“组织前提”维度。
   在 `brownfield` 里，很多成败不只取决于工具，还取决于：
   - 有没有人维护文档
   - 有没有人对知识层负责
   - 是否允许把隐性知识写回 repo
   - 合规 / 权限 / 安全约束是否允许
5. 还缺“无增益区间”。
   不是所有 brownfield 都值得投 durable context。
   有些场景导航层就够了；如果不把这类边界讲明白，结论会显得贪心。

### 这意味着什么

所以 `round3` 的整体方向是对的，但方法学上必须补三样东西：

- `brownfield` 样本分层
- 证据判尺与因果检查
- 组织前提与无增益区间

如果不补这三样，`round3` 还是会有“看起来更聚焦，但实质还是一轮材料整理”的风险。

---

## 四、round3 明确不研究什么

- `greenfield` 新项目从零开发的快乐路径
- 单次 demo 很强但和 brownfield 无关的 agent showcase
- 纯 prompt 技巧
- 脱离遗留系统条件的泛化“下一代工作流”

原因：

- 用户主痛点不是这部分
- 新项目现在不是 AI coding agent 最难的部分
- 如果不把 `brownfield` 这根线抓紧，研究会迅速失焦

---

## 五、从 round2 继承什么，不再重复研究什么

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

## 六、round3 的核心验证假设

这一轮建议固定 6 条验证假设，不要边做边漂。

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

### 假设 H6

- durable context 的收益，不能简单按“有文档/有 memory”来归因；必须和 planning discipline、validation discipline、ownership clarity 区分开，否则会高估知识层本身的作用

---

## 七、progressive phases

### Phase 0：继承假设冻结

目标：

- 把 `round2` 已经成立的内容和 `round3` 仍需验证的内容切开，避免新一轮继续回头证明老问题
- 建立 `round3` 自己的判尺，避免后面又把案例堆成故事集

要做的事：

- 把 `round2/20` 里的“跨厂商收敛 / 开源第二层工具 / 社区高频实践”整理成 `round3` 的前提清单
- 把上面的 6 条假设落成一页验证表
- 把 H6 的反因果检查写成显式判读规则，而不是附注
- 明确排除项：什么不属于 `brownfield` 验证范围
- 建立 `brownfield` 样本分层：
  - 单体老系统
  - 多服务/monorepo
  - 低测试遗留仓
  - 业务知识重但代码表达弱的系统
- 建立组织前提分类口径：
  - 文档/知识层是否有人负责维护
  - planning discipline 是否稳定存在
  - validation discipline 是否稳定存在
  - ownership 是否清楚
  - permissions / compliance 是否允许把隐性知识写回 repo
- 建立证据评分尺：
  - 来源类型
  - 是否第三方
  - 是否可观察到具体任务收益
  - 是否存在 confounders
  - 是否能支持或削弱某条假设

产物：

- `study_aider_vs_wiki/round3/21-round3 验证假设-样本分层与证据评分.md`

完成标准：

- 每条假设都明确写出“支持它需要什么证据”
- 每条假设都明确写出“什么证据会削弱它”
- 明确说明 `round3` 不再重复验证 `round2` 已成立的公共趋势判断
- 至少形成一套稳定的 `brownfield` 分层口径和证据评分口径
- 至少形成一套稳定的组织前提分类口径，供后续案例和任务矩阵复用

推进门槛：

- 只有当“前提 / 待验证 / 排除项”三者边界清楚后，才进入下一阶段

### Phase 1：第三方 brownfield 案例收集

目标：

- 把证据重心从“官方与半官方材料”推进到“第三方公开 brownfield 复盘”

要做的事：

- 收集明确发生在遗留系统、大仓、老系统迁移、多人协作、长任务接力场景下的公开案例
- 每个案例都标注：
  - 系统类型
  - 所属 `brownfield` 分层
  - brownfield 痛点
  - 用了什么 durable context 做法
  - 解决了什么问题
  - 仍然没解决什么问题
  - 有哪些可能的 confounders
  - 证据强度等级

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
- 每个案例都能明确映射到 H1-H6 中至少一条假设
- 每个案例都必须显式回答：它支持哪条正向假设，以及哪些 confounders 可能削弱 `H6`
- 案例表里不能只有“成功”，还要标出“收益有限”或“主要受其他因素驱动”的样本

推进门槛：

- 如果第三方案例仍然偏少，可以继续进入下一阶段，但必须显式写出：
  - 第三方证据不足在哪里
  - 当前样本偏倚会把哪些判断变弱
  - 哪些结论因此只能保留为中证据或强推断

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
  - durable context 的引入成本大于复用收益
  - 真实瓶颈其实是 validation / ownership / permissions，而不是 context 本身

产物：

- `study_aider_vs_wiki/round3/23-durable context 失败案例与失效条件.md`

完成标准：

- 失败模式不能只写成抽象风险，必须尽量绑定真实公开案例或明确实践信号
- 至少能形成一个“何时不该做重”的条件清单
- 必须显式写出“哪些场景导航层就够了”这类无增益区间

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
- 每类任务都要补一列：
  - 哪类 `brownfield` 系统更适用
  - 需要哪些组织前提
  - 最常见的误判点是什么
- 这里的组织前提必须沿用 Phase 0 建立的统一分类口径，不能临时自由发挥

产物：

- `study_aider_vs_wiki/round3/24-brownfield 任务-系统类型 证据矩阵.md`

完成标准：

- 每类任务都能回答：什么路径更可能有效，前提是什么，失败点是什么
- 如果公开证据不足，要明确写出“不足在哪里”，而不是硬下结论
- 至少能把“任务类型 x 系统类型 x 组织前提”三维关系讲清一版

推进门槛：

- 只有当任务型差异已经能说清，才进入总稿收束

### Phase 4：跨阶段收拢与判决矩阵

目标：

- 不让前面各 phase 只停留在各自有结论，而是把它们压成同一套 `brownfield` 判决框架

要做的事：

- 把 Phase 0-3 的结果收拢成统一矩阵：
  - 任务类型
  - 系统类型
  - 组织前提
  - 推荐路径
  - 失效风险
  - 证据强度
- 强制回答下面 5 个问题：
  1. `brownfield` 下为什么不能只靠 `precision navigation`
  2. durable context 在什么条件下真的更有效
  3. 它在什么条件下反而会伤人
  4. 对大山工程，最小 stack、增强 stack、平台化 stack 的边界分别在哪里
  5. 哪些看起来像 durable context 的收益，其实主要来自 planning / validation / ownership 改善，而不是知识层本身
- 明确写出：
  - 哪些结论已经踩实
  - 哪些仍然只是强推断
  - 哪些问题如果还想继续推进，必须进入 `round4` 或新验证机制

产物：

- `study_aider_vs_wiki/round3/25-brownfield 结论收拢与判决矩阵.md`

完成标准：

- 不是泛泛“都有价值”
- 而是能给出更硬的 `brownfield` 判断边界
- 读者应当能明确知道：
  - 什么情况下只做导航
  - 什么情况下上最小 durable context stack
  - 什么情况下才值得上完整 wiki / 平台化知识层
  - 什么情况下暂时不要建设知识层

推进门槛：

- 只有当判决矩阵已经形成，才进入最终总稿

### Phase 5：验证升级最终总稿

目标：

- 把 `round3` 真正收束成一份最终结论文稿，而不是只留一张矩阵

要做的事：

- 在 `Phase 4` 判决矩阵基础上，输出一份面向读者的最终结论稿
- 明确回答：
  - `round3` 最终支持了哪些判断
  - 修正了 `round2` 的哪些表述
  - 哪些旧直觉应当被放弃
  - 对 `brownfield` 实操，最终推荐路线是什么
- 给出一句最终中心句，作为整个研究在 `brownfield` 方向上的收束

产物：

- `study_aider_vs_wiki/round3/26-brownfield 验证升级最终总稿.md`

完成标准：

- 前面各 phase 的结论都被统一吸收，而不是并列罗列
- 有明确最终判断，而不是只给材料和选项
- 能直接作为 `round3` 的对外主文稿

---

## 八、证据优先级

这一轮继续按下面顺序取证：

1. 第三方企业/团队公开复盘
2. 官方之外的工程博客、长帖、conference talk、社区深帖
3. 开源项目 README / docs / issues / discussions 中能反映真实场景的材料
4. 厂商官方材料
5. 零散论坛经验帖

说明：

- 厂商官方材料在 `round2` 已经用得比较多，`round3` 不再把它们当主菜，只当补充对照
- 但也不能把“第三方公开材料少”直接解释为“真实采用少”，因为 `brownfield` 企业实践天然更私有；这类缺口要单独标记，不得偷换成反证

### 时间窗口约束

- `round3` 的核心证据，默认只取 `2025-06-01` 之后的材料
- 在同等条件下，`2026` 年材料优先级高于 `2025` 年下半年材料
- `2025-06-01` 之前的材料，只能作为历史背景或旧范式参考，不再参与 `Phase 1-4` 的核心判分
- 如果必须引用更早材料，必须显式标注：
  - 它只是历史背景
  - 它不能单独支撑当前 `round3` 的结论

---

## 九、落盘规则

### study 落盘

- `round3/` 里的文件负责承接研究叙事、验证过程和最终判断

### reference 落盘

- 任何跨阶段、跨文稿可复用的关键资料，都同步搬到本地 `study_aider_vs_wiki/reference/`
- 不把辛苦爬来的材料只埋在研究稿里

硬规则：

- 从 `round3` 开始，每个 phase 除了研究主文稿外，都至少同步一份 `reference/*.md`
- 只有当 `study` 文稿和 `reference` 底稿都落盘后，该 phase 才算真正完成
- 所有进入 `study` 主文稿的外部来源，都先在 `study_aider_vs_wiki/reference/` 形成一份本地 MD 摘录或底稿
- `reference` 默认采用“单来源一文件”的 source card 形式，不只保留汇总表
- `reference` 里的文稿优先沉淀：
  - 可复用的案例相关内容摘录
  - 失败模式清单
  - 证据分级底稿
  - 后续 phase 还会反复引用的判断依据

建议：

- 每完成一个 phase，就同步新增或更新至少一份 `reference` 底稿
- `study` 负责研究叙事，`reference` 负责长期复用材料，不混写
- 汇总型 reference 可以保留，但不能替代 source card
- `reference` 的目标不是整篇归档，而是把与本研究直接相关的内容搬到本地，方便后续索引、复用和交叉引用
- 每张 source card 默认至少写清：
  - 原始 URL
  - 作者 / 机构
  - 日期
  - 与本研究的关联
  - 关键内容提炼
  - 可复用结论
  - 不能过度解读的边界

---

## 十、当前进度看板

| 阶段 | 目标 | 核心产物 | 状态 |
|------|------|----------|------|
| Phase 0 | 冻结继承假设、样本分层与证据评分 | `21-round3 验证假设-样本分层与证据评分.md` | 已完成 |
| Phase 1 | 补第三方 brownfield 案例 | `22-brownfield 第三方公开案例证据表.md` | 已完成 |
| Phase 2 | 补失败模式与失效条件 | `23-durable context 失败案例与失效条件.md` | 已完成 |
| Phase 3 | 压成任务-系统类型证据矩阵 | `24-brownfield 任务-系统类型 证据矩阵.md` | 执行中（`v1`，已补 `T2/T3/T4` 任务级证据，待整体复核） |
| Phase 4 | 收拢成判决矩阵 | `25-brownfield 结论收拢与判决矩阵.md` | 执行中（`v1`，已补 `T2/T4/B4` 判决边界，待进一步复核） |
| Phase 5 | 收束成最终总稿 | `26-brownfield 验证升级最终总稿.md` | 执行中（`v1`，已根据 `24/25` 补证回写总稿，待最后总复核） |

---

## 十一、当前默认判断

我当前的默认判断是：

- `round2` 的公开证据层已经基本站住
- `round3` 已完成 Phase 0-2；`24/25/26` 已从首版 `v0` 综合稿回写到当前 `v1`，但还没有完成各自应有的进一步复核
- `Phase 2` 已经补到一批 `2026` 的 stale context、memory bloat、compaction / handoff 公开材料
- `Phase 3` 已把 `2025-12` 到 `2026-03` 的 bug localization / debugging / summaries / governance / graph source card 压回任务级矩阵
- `Phase 4` 已把复杂 bug 的例外边界、`B4` 治理层约束、`T4` clean handoff 判决，以及 explicit rollback / passive-instruction drift 信号写回判决矩阵
- `Phase 5` 已同步吸收上述边界，形成当前 `v1` 收束稿
- 但它们当前仍应视为继续执行中的工作稿，而不是最终完成稿
- 但它必须继续锁在 `brownfield`
- 当前最需要警惕的，不是“材料不够多”，而是：
  - 缺少判尺
  - 缺少分层
  - 缺少反因果检查
- 同时还要避免把重要材料只留在 `study` 叙事里，必须同步落到 `study_aider_vs_wiki/reference/`
- 而且必须按 progressive phases 推进，不能重新回到“看到什么就往里加什么”

如果做不到这一点，`round3` 很容易重新退化成：

- 泛 agent 趋势评论
- 或另一轮更长但不更硬的资料整理
