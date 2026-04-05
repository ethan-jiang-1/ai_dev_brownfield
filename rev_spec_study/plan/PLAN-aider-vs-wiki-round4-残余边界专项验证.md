# Aider vs Wiki round4 残余边界专项验证计划

> 状态：执行中
> 所属研究：`rev_spec_study/study_aider_vs_wiki/`
> 前置轮次：`study_aider_vs_wiki/round3/`
> 当前轮次：`study_aider_vs_wiki/round4/`
> 用途：把 `round3` 定稿后保留的四个残余边界问题单独冻结成一轮更窄的专项验证，避免继续把 `round3` 拉回“无止境补证”

---

## 一、为什么 round4 要单开

`round3` 已经完成的，不需要再重开：

- `brownfield` 下 `precision navigation` 仍然必要，但不再足够
- 真正有效的单位是 `instructions + docs + plans + memory + validation` 组成的 stack
- `S3` 不是默认答案，`S1/S2` 才是大多数团队更稳的主路径
- `B3` 应先补验证底座，`B4` 才是 durable context 更可能产生硬价值的高区间

但 `round3/26` 文末也明确保留了四个还没被公开证据彻底踩实的边界：

1. `S3` 的真实 ROI 边界
2. `T2` 在 `B4` 里何时从 `N0` 升到 `S1`
3. 团队级 `rollback / abandon` 公开故事仍偏少
4. 多团队共享知识服务何时明显优于高质量 `S2`

这四个问题有两个共同特征：

- 它们已经不是“brownfield 总论对不对”，而是更细的边界判定
- 它们需要新的取样方式和更克制的判尺，而不是继续把 `round3` 主稿越写越厚

所以 `round4` 的意义不是“第四次泛搜”，而是：

- 只打残余边界
- 只补真正会改变判决细节的证据
- 不再回头重证已经成立的主结论

---

## 二、round4 的主问题

这一轮不再问：

- durable context stack 在 `brownfield` 里是否成立

这一轮只问：

1. 什么条件下，团队值得从高质量 `S2` 升到 `S3`
2. 什么条件下，`T2` 局部 bug 修复在 `B4` 中必须从 `N0` 补到 `S1`
3. 哪些 context / memory / helper 结构会被团队明确收紧、降级或放弃
4. shared knowledge service 的硬价值，何时真的超过“写得好、维护得住的 repo-local `S2`”

换句话说，`round4` 研究的不是：

- “有没有价值”

而是：

- “边界到底画在哪里”

---

## 三、round4 明确继承什么，不再重开什么

默认直接继承 `round2/19`、`round2/20`、`round3/24`、`round3/25`、`round3/26` 的主判断：

- `N0 / S1 / S2 / S3` 四级路径本身成立
- `S1/S2` 是大多数 `brownfield` 团队的优先升级区间
- `S3` 目前更像条件升级项，而不是默认起点
- `T2` 默认仍从导航起步，但复杂 bug 不是纯文件定位题
- `H6` 仍然是硬约束：
  planning / validation / ownership / expert curation 不能和知识层收益混算

这一轮默认不再重开：

- `repo map` 有没有价值
- `durable context stack` 是否在增长
- `brownfield` 和 `greenfield` 是否不同
- `B3/B4` 的基础判型
- 泛化的 agent workflow 趋势综述

---

## 四、round4 的核心验证假设

### 假设 R1

- `S3` 只有在高共享、高变更、高 onboarding、高维护纪律同时出现时，才会比高质量 `S2` 更值得做

### 假设 R2

- `T2` 在 `B4` 里从 `N0` 升到 `S1` 的核心触发器，不是 bug 表面大小，而是：
  hidden rules、preservation boundary、runtime diagnosis 成本和 incident 复用价值

### 假设 R3

- 团队回滚或放弃 context 结构，主要不是因为“AI 完全没用”，而是因为：
  更新频率不够、信任阈值不够、维护成本过高、以及结构没有进入稳定工作流

### 假设 R4

- shared knowledge service 只有在跨团队复用频率、跨仓依赖复杂度和统一治理收益足够大时，才会明显优于高质量 `S2`

### 假设 R5

- 在合规 / 审计 / 组织约束重的 `brownfield` 里，真正决定 `S2/S3` 价值上限的，不是文本量，而是 executable governance / approval / audit loop

---

## 五、不可漂移的排除项

这一轮默认不做：

- `2025-06-01` 之前的旧材料主导判分
- 与 `brownfield` 无关的 greenfield 成功故事
- 只证明“agent 更强了”的一般材料
- 只给产品能力清单、不给任务机制或组织边界的营销材料
- 只存 URL、不做本地化摘录的“悬空引用”

特别约束：

1. 只要新增外部 URL 对本研究有价值，就必须先落盘到 `study_aider_vs_wiki/reference/`
2. 落盘形式默认是 `source card` 或 phase 底稿，不接受“只有链接”
3. 本地化内容要搬我们关心的实质，不是只摘一两句引用
4. 核心时间窗口仍然只取 `2025-06-01` 之后，且优先 `2026`

---

## 六、progressive phases

### Phase 0：残余问题冻结与排除项固化

目标：

- 把 `round3` 文末四个边界转成 `round4` 的唯一主问题
- 固化假设、排除项、证据口径和起始来源池

要做的事：

- 把四个残余问题逐条改写成可验证问题
- 明确每个问题的支持证据和削弱证据
- 把 `round3` 已有 source cards 重新映射到四个问题
- 明确哪些证据缺口以后算“证据不足”，而不是继续无限补搜

产物：

- `study_aider_vs_wiki/round4/27-round4 残余问题冻结-假设与排除项.md`
- `study_aider_vs_wiki/reference/phase6-round4 残余问题来源池与摘录.md`

完成标准：

- 四个残余问题都写清了“需要什么证据才能改变判决”
- 起始来源池已经从本地 cards 里重新整理完
- `reference` 落盘规则被写进本轮入口文稿

推进门槛：

- 只有当“问题边界 / 排除项 / 起始来源池”稳定后，才进入补新证据

### Phase 1：团队级 rollback / abandon 证据池

目标：

- 补齐当前最缺的“团队明确收紧、降级或放弃 context 结构”的公开故事

要做的事：

- 把个人经验复盘与团队级公开复盘分开
- 专看：
  - helper 被删除
  - shared memory 被收紧
  - hooks / automation 被降级
  - context governance 被 pruning 的案例
- 对每个案例标出：
  - 回滚对象
  - 回滚原因
  - 是否和频率 / 维护 / 信任 / 误伤有关
  - 是个人问题还是团队问题

产物：

- `study_aider_vs_wiki/round4/28-team rollback-abandon 证据表.md`
- `study_aider_vs_wiki/reference/phase7-round4 团队回滚与放弃案例底稿.md`

完成标准：

- 至少形成“个人高质量复盘”和“团队级公开信号”两层证据
- 不再把个人 anecdote 误写成团队规律

推进门槛：

- 如果团队级证据仍稀缺，要显式写成证据上限，而不是拿个人例子硬补

### Phase 2：`T2 + B4` 升级边界验证

目标：

- 把 `T2` 在 `B4` 中何时 `N0 -> S1` 的触发条件压硬

要做的事：

- 收集复杂 bug / incident / hidden-rule bug 的公开材料
- 区分：
  - 只是定位难
  - 还是 preservation boundary 难
  - 还是 runtime diagnosis 难
  - 还是 incident protocol / business rule 难
- 明确什么情况下：
  - `N0` 足够
  - `N0 + runtime tooling` 足够
  - 必须补 `S1` 级 task artifact

产物：

- `study_aider_vs_wiki/round4/29-T2-B4 升级边界证据表.md`
- `study_aider_vs_wiki/reference/phase8-round4 T2-B4 升级边界底稿.md`

完成标准：

- 至少形成一套清楚的触发器和非触发器
- 至少能区分“复杂 bug 要更多调试”与“复杂 bug 要更多 durable artifact”这两类不同升级

推进门槛：

- 没有对照样本时，不给强判决

### Phase 3：`S3` / shared knowledge service ROI 边界验证

目标：

- 说明什么条件下 shared substrate / graph / shared intelligence layer 值得做，什么条件下高质量 `S2` 已经够用

要做的事：

- 收集 multi-repo / multi-team / platform-layer 的最新公开材料
- 区分：
  - 技术吸引力
  - 使用场景吸引力
  - 长期 ROI 证据
  - 维护 / pruning / governance 成本
- 强制把 `S3` 和“高质量 `S2`”对比，而不是只和 `N0` 对比

产物：

- `study_aider_vs_wiki/round4/30-S3 与 shared knowledge service ROI 边界证据表.md`
- `study_aider_vs_wiki/reference/phase9-round4 S3-共享知识服务 ROI 边界底稿.md`

完成标准：

- `S3` 的成立条件和不成立条件都能写清
- 至少形成若干条“即使系统复杂，也先停在 `S2`”的反例规则

推进门槛：

- 厂商 why 叙事不能直接当 ROI 证据

### Phase 4：残余边界判决矩阵

目标：

- 把四个残余问题统一收束成一份判决矩阵

要做的事：

- 每个问题都给：
  - 当前判决
  - 证据强度
  - confounders
  - 仍未闭合点
- 把 `R1-R5` 的支持度重新评分

产物：

- `study_aider_vs_wiki/round4/31-round4 残余边界判决矩阵.md`
- `study_aider_vs_wiki/reference/phase10-round4 残余判决矩阵底稿.md`

完成标准：

- 四个残余问题都给出明确置信度，不留“模糊觉得”

推进门槛：

- 只有当四个问题都至少能写成 `高 / 中 / 低` 之一，才进入总稿

### Phase 5：最终收口与是否需要 round5 的判断

目标：

- 把 `round4` 收成一份明确结论，并判断研究是否还需要再开新轮次

要做的事：

- 压出 round4 最终中心句
- 写清：
  - 哪些残余问题已足够收口
  - 哪些只能判到“公开证据不足”
  - 这是否已经足够结束当前研究

产物：

- `study_aider_vs_wiki/round4/32-round4 残余边界最终结论.md`

完成标准：

- round4 不是再留一串松散 TODO，而是给出清楚的 stop/go 判断

---

## 七、证据纪律与 reference 落盘规则

这一轮继续沿用并强化 `reference/` first-class 规则：

1. 所有新增外部来源，先本地化，再进入 `round4` 主文稿
2. `source card` 至少写清：
   URL、日期、作者/机构、与本研究的关系、关键内容提炼、可复用结论、不能过度解读的边界
3. 对高价值材料，不只摘引用，要搬与本研究直接相关的实质内容
4. 优先使用：
   论文、官方技术文档、团队工作流复盘、真实对照或失败案例
5. 如果来源只是讲“功能很多”，但没有任务机制、组织前提或 ROI 线索，优先级下降

---

## 八、round4 的收口标准与 round5 触发条件

`round4` 应尽量在公开证据层收口，不默认再开 `round5`。

只有满足下面任一条件，才考虑 `round5`：

1. 公开互联网证据已经触顶，但关键边界仍必须靠：
   - 私有团队访谈
   - 同仓同题实验
   - 内部语料
   才能继续推进
2. `round4` 发现新的主问题，已经不再属于“残余边界专项验证”

如果只是：

- 公开证据不够完美
- 但已经足够给出保守判决

那就应该在 `round4` 收口，而不是机械续轮。

---

## 九、本轮建议文件布局

- `study_aider_vs_wiki/round4/00-README.md`
- `study_aider_vs_wiki/round4/27-round4 残余问题冻结-假设与排除项.md`
- `study_aider_vs_wiki/round4/28-team rollback-abandon 证据表.md`
- `study_aider_vs_wiki/round4/29-T2-B4 升级边界证据表.md`
- `study_aider_vs_wiki/round4/30-S3 与 shared knowledge service ROI 边界证据表.md`
- `study_aider_vs_wiki/round4/31-round4 残余边界判决矩阵.md`
- `study_aider_vs_wiki/round4/32-round4 残余边界最终结论.md`
- `study_aider_vs_wiki/reference/phase6-round4 残余问题来源池与摘录.md`
- `study_aider_vs_wiki/reference/phase7-round4 团队回滚与放弃案例底稿.md`
- `study_aider_vs_wiki/reference/phase8-round4 T2-B4 升级边界底稿.md`
- `study_aider_vs_wiki/reference/phase9-round4 S3-共享知识服务 ROI 边界底稿.md`
- `study_aider_vs_wiki/reference/phase10-round4 残余判决矩阵底稿.md`
