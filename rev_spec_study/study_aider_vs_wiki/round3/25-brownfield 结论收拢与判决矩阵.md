# brownfield 结论收拢与判决矩阵

> 状态：已完成（定稿）
> 轮次：第三轮
> Phase：4
> 目的：把 `21-24` 的判断压成统一的 `brownfield` 判决框架，不再停留在“有很多案例、也有很多失败模式”的材料状态
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

> 说明：当前版本已完成本阶段应有的判决收拢；复杂 bug 的例外边界、`B4` 的治理层约束，以及 `T4` 的 clean handoff / state separation 判决都已吸收进统一框架。文末保留的内容是残余边界，不再阻塞本阶段定稿。

## 一、先给当前中心句

到 Phase 4 当前为止，我认为最硬的一句话是：

- 对 `brownfield`，真正有效的不是“多做 durable context”，而是：
  **按任务类型、系统类型和组织前提，选择刚好够用的 stack 深度。**

更直接一点：

- 导航层仍然是底座
- durable context 只有在跨会话、跨模块、跨人接力和隐性知识外化这些问题真实存在时，才开始产生复利
- 一旦缺少更新、验证、作用域和 ownership，知识层就会从资产退化成污染层

所以 `round3` 走到这里，最该放弃的旧直觉有两个：

1. `brownfield` 里只要把搜索做强，长期理解税就会自然消失
2. 只要把更多知识写下来，agent 就会更稳定

这两个直觉，现在都不成立。

## 二、统一判决矩阵

| 情况 | 任务/系统组合 | 组织前提 | 推荐路径 | 为什么不是更低配 | 为什么不是更高配 | 主要失效风险 | 证据强度 |
|---|---|---|---|---|---|---|---|
| `D1` | `T2` 局部 bug，`B1/B2`，根因链短 | `O3` 至少中等 | `N0` | 至少需要基本 instructions 和验证，不然只是盲搜 | 重知识层通常覆盖不了维护成本 | 把定位问题误做成知识问题 | `中` |
| `D2` | `T2` 局部 bug，但 `symptom/cause` 分离或落在 `B4` | `O3` 中等；若有隐性规则则 `O1/O5` 不能太弱 | `N0 -> S1` | 只导航抓不到 preservation boundary、incident rationale 或 runtime 条件 | 还没到必须上 `S2/S3`；值钱的是 task artifact，不是全仓记忆 | 把复杂根因链误做成局部替换题 | `中` |
| `D3` | `T1` 冷启动理解，`B1` | `O1/O2/O3` 中等 | `S1` | 只靠导航抓不到系统私有事实 | 还没到必须做 handoff / memory / 平台层 | 总说明书化、stale docs、隐性规则未外化 | `中高` |
| `D4` | `T1/T3/T5`，`B2/B4` | `O1/O2/O3/O5` 中到强 | `S2` | 只靠导航无法承接 cross-module / hidden-rule / onboarding | 公开证据还不够支持默认跳 `S3` | stale context、作用域失控、handoff 缺失、治理约束未外化 | `高` |
| `D5` | `T4` 中断后续做，`B2/B4` | `O1/O2` 至少中等 | `S2（clean handoff）` | 没有 handoff / summary / freshness / state separation 就会反复重扫 | 平台层不是 continuity 的先决条件 | session drift、ghost context、旧叙事污染 | `高` |
| `D6` | 任意任务，`B3` 低测试遗留仓 | `O3` 弱 | `暂缓知识层建设，先补验证` | 没有验证时，任何知识层都缺乏纠错底座 | 上重层只会放大错误自信 | 文档比代码更旧、错知识跨 session 传播 | `中高` |
| `D7` | 高频 onboarding，多团队共享，`B2/B4` | `O1/O2/O3/O5` 多数为强 | `S2 -> 条件升级 S3` | `S1` 可能不足以服务多团队共享 | 只有在维护纪律强时，平台层才有正 ROI | 成本先行、维护滞后、最终退回搜索和人工讲解 | `中` |

这张表里最关键的一行不是“该上什么”，而是 `D6`：

- 有些 `brownfield` 并不是“先补知识层”
- 而是“先别建知识层，先把验证层补起来”

这点非常重要，因为它把 `round3` 从“知识层增长趋势判断”真正压成了工程判决。

## 三、为什么 `brownfield` 不能只靠 `precision navigation`

这是 Phase 4 必须强制回答的第一个问题。

当前最稳的回答是：

- 因为导航层解决的是“去哪里看”
- 但 `brownfield` 里真正贵的问题，常常是：
  - 为什么这里不能按常规改
  - 上次改到哪里了
  - 哪些模块必须一起看
  - 哪些历史例外和业务雷区不在代码里

所以导航层的真实地位是：

- 必要
- 但不充分

当前最支持这个判断的任务区间是：

- `T1` 冷启动理解旧系统
- `T3` 跨模块风险识别
- `T4` 中断后继续做第二阶段改动
- `T5` 新人 / 新 agent 接手历史上下文

而当前最不支持把 durable context 夸大的任务区间是：

- `T2` 已知局部 bug

也就是说，`round3` 不是在否定导航层，而是在给导航层画边界。

对 `T2` 来说，这个边界现在已经更具体了：

- 导航仍然是第一步
- 但复杂 bug 往往还要补 runtime / debugging context、preservation boundary 和 bugfix artifact
- 所以它反对的是“泛化重知识层”，不是反对任何任务级上下文

## 四、durable context 在什么条件下真的更有效

把 `21-24` 压到最短，我会写成下面四条成立条件：

1. 任务会被反复进入，而不是一次性完成
2. 关键约束不完全写在代码里
3. 有稳定的更新和验证回路
4. 上下文能按任务和路径作用域控制

对应到组织前提，就是：

- `O1` 不能太弱
- `O2` 不能太弱
- `O3` 不能太弱
- `O5` 至少要允许 repo-local 外化

如果这四条里至少有两三条明显成立，`S1/S2` 通常会开始比纯导航更有价值。

当前公开证据最硬的正向区间是：

- `B2/B4` 上的 `T3/T4/T5`

## 五、它在什么条件下反而会伤人

把 `23` 的 failure taxonomy 压成 operational rule，就是：

> 当上下文比代码更旧、比任务更宽、比验证更强势时，它就会伤人。

具体危险信号有七类：

1. 文件越来越长，但没有分层
2. 文档更新慢于代码变更
3. 验证层弱，却把知识层当真相
4. handoff / summary / memory 没有 freshness 机制
5. 把 debug traces、失败尝试和旧叙事整包延续到下一轮
6. 任务本来只需要定位，却先堆知识层
7. 团队已经分不清哪些约束来自事实，哪些来自历史解释
8. instructions 已写下来，但仍只是 passive text，没有 executable guardrails

最危险的系统类型是：

- `B3` 低测试遗留仓

最危险的任务类型是：

- `T4` 中断后续做

因为这两者叠加时，错知识最容易被反复复用。

## 六、最小 stack、增强 stack、平台化 stack 的边界

### `N0` 只做导航，适合什么

适合：

- 已知文件里的局部 bug
- 一次性小修
- 团队很小、沟通链路短
- 任务不会跨 session 复用

不适合：

- onboarding
- 跨模块影响面识别
- 跨周续做

### `S1` 最小 stack，什么时候成立

适合：

- 第一次理解旧系统
- 需要把系统私有规则、模块 runbook、任务计划写下来
- 但还没到频繁 handoff / memory orchestration 的程度

最关键组成：

- `N0`
- 模块化 docs / runbooks / specs
- task plan

### `S2` 增强 stack，什么时候有硬价值

适合：

- 任务跨模块
- 经常中断后续做
- 多人 / 多 agent 接力
- onboarding 不是一次性，而是高频动作

最关键组成：

- `S1`
- scoped context files
- handoff / session summary / memory
- freshness loop
- clean handoff / state separation
- 更强 validation

当前 `round3` 最支持的就是这一层。

### `S3` 平台化 stack，什么时候才值得上

只有当下面条件同时出现得比较多，才值得考虑：

1. `B2/B4` 为主
2. onboarding 高频
3. 多团队长期共享同一套系统知识
4. `O1/O2/O3/O5` 多数为强
5. 已经先把 `S1/S2` 跑顺

当前边界很明确：

- `S3` 不是默认答案
- 只是高条件下的升级项
- `LogicLens` 这类 `2026` graph 研究解释了它为什么有吸引力，但还不足以把它推成默认路线
- `Sourcegraph 7.0` 这类企业平台叙事也说明：这层确实在解决 shared context 问题，但同样伴随 feature pruning 和维护聚焦

## 七、哪些收益其实主要来自 planning / validation / ownership，而不是知识层本身

这是 `H6` 的收束点，也是 `round3` 最重要的自我约束。

当前最稳的判断是：

- 很多看起来像 durable context 的收益，实际主要来自：
  - planning discipline
  - validation discipline
  - ownership clarity
  - expert curation

最典型的几类情况：

1. EPAM / Spec Kit 这类案例里，真正发力的是 `spec + plan + review` 的整套协作链，而不是文档单层。
2. Kiro / Debug2Fix / Claude bug-fixing / Failed Agentic PRs / Risky Maintainers 这类材料里，收益更主要来自 property boundary、runtime debugging、validation、review dynamics 和 breaking-change control，而不是更厚的知识层。
3. Salesforce / Dual-Helix / ContextCov / Agile V 这类 `B4` 材料里，真正重要的是把隐性规则、行为协议和治理约束外化，甚至转成 executable guardrails、approval gates 或 audit artifacts，而不是堆更多背景说明。
4. LACY 这类 onboarding 案例里，真正强的是 expert-guided tours，而不是“AI 单独读代码”。
5. Claw-Stack / Anthropic / CodeDelegator / yduman 这类 continuity 材料里，真正重要的是 handoff、compaction 和 orchestration design，而不是静态 memory file 本身。
6. Armin 这类 rollback 复盘里，真正值得记住的不是“又造了什么 helper”，而是哪些 helper 最后没有留下来。

所以 `round3` 到这里的更硬表述应该是：

- durable context 很少单飞生效
- 它通常只是 stack 里一个必要层
- 但不等于主导层

## 八、当前已经踩实的结论

我认为下面这些结论现在已经可以算“踩实”：

1. 对 `brownfield`，导航层仍然必要，但并不覆盖全部理解税。
2. 当前有效单位更像 stack，而不是单独 wiki / memory / doc 产品。
3. `T2` 已知局部 bug 是最清晰的导航优先区间，但复杂根因链和 `B4` 隐性规则是清晰例外。
4. `T4` 中断后续做是最清晰的增强 stack 区间，而且它要求 clean handoff / state separation。
5. `B3` 低测试遗留仓是 durable context 最危险的系统类型之一。
6. `B4` 业务知识重而代码表达弱，是 durable context 最有价值的系统类型之一。
7. `S3` 平台化 stack 当前还不能当默认建议。

## 九、残余边界、不是已踩实部分

下面这些判断仍应保留为残余边界：

1. `S3` 在大企业私有大仓里的真实 ROI 边界到底在哪里；当前更多看到的是 graph / shared substrate 的技术吸引力和平台叙事，而不是长期团队 ROI 对照。
2. `T2` 旧 bug 修复场景下，`N0 -> S1` 的触发频率边界到底在哪里，当前仍缺企业公开对照；但其机制本身已经不算弱推断，而且真实大样本 PR 也已说明 bug-fix 是偏难任务类型。
3. explicit rollback / abandon story 现在已有个人高质量公开复盘，但团队级公开复盘仍少。
4. 多团队共享知识服务到底何时会明显优于高质量的 `S2`，当前公开世界还缺够硬的对照材料。

## 十、如果还想继续推进，哪些问题必须进 `round4`

如果后面还想把这条线继续推硬，我认为必须进入 `round4` 或新增验证机制的问题有三类：

1. 同任务、同系统类型下，`N0 / S1 / S2 / S3` 的更可控比较。
2. 明确回滚 / 弃用某种 context 结构的公开复盘收集。
3. 更靠近真实企业私有大仓的 platform-layer ROI 证据。

## 十一、当前最终判决

如果现在就要给一个面向工程实践的简短判决，我会写成：

1. 先问是不是短根因链的局部 bug。  
   如果是，先做 `N0`。

2. 如果 `symptom/cause` 分离，或 preservation boundary / incident rules 很难说清。  
   在 `N0` 上补 `S1` 级 task artifact，不要直接跳重平台。

3. 再问关键约束是不是不在代码里，或任务是不是会跨模块、跨人复用。  
   如果是，就上 `S1/S2`。

4. 再问工作是不是经常中断续做、多人接力。  
   如果是，`S2` 里必须包含 clean handoff、freshness 和 state separation。

5. 如果验证层弱，先别急着建重知识层；只有当共享度、复杂度和维护纪律都够强时，才考虑 `S3`。  

把这五句合起来，`round3` 当前最稳的中心句就是：

> 在 `brownfield` 里，最优路线不是“只靠导航”或“多堆知识”，而是按任务与系统选择刚好够用的 stack 深度。
