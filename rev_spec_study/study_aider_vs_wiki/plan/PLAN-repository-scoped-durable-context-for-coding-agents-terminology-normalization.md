# Progressive Plan：术语归一到 `repository-scoped durable context for coding agents`

> 状态：进行中
> 创建日期：2026-04-07
> 适用目录：`rev_spec_study/study_aider_vs_wiki/`
> 计划类型：渐进式术语归一化与文稿回扫

---

## 计划目标

把这组研究从历史题目 `Aider vs Wiki`，稳定收束到更适合 `2025-2026` coding agent 语境、且与外部正式说法更一致的总术语：

- **总术语**：`repository-scoped durable context for coding agents`
- **中文建议**：`面向 coding agents 的仓库范围持久上下文`

这份计划不是为了抹掉研究演化痕迹，而是为了做到五件事：

1. 保留历史题目和早期探索过程
2. 明确哪些词是历史阶段词，哪些词是当前主口径
3. 让入口、结论稿、关键收口稿的术语一致
4. 避免读者把 `repo map`、`wiki`、`repo-local`、`memory` 混成同一层东西
5. 让 `final_result_*` 优先服务“最终结论和可执行判断”，而不是回放研究过程

---

## 最终要达到的状态

完成后，整套研究应呈现出以下结构：

- 目录名仍然是历史连续的 `study_aider_vs_wiki`
- 研究对象的当前正式总称是 `repository-scoped durable context for coding agents`
- `repo map` 明确是导航层
- `wiki` 明确只是历史题目来源词，或早期独立 code wiki 产品层用语
- `repo-local` 明确只是子集词，专指物理上在仓库里的文件性工件
- `durable context stack` 明确是研究内部归纳词，不冒充外部统一官方品类名

---

## 术语裁决

### A. 外部正式术语，保持原词不动

- `repo map` / `repository map`
- `AGENTS.md`
- `CLAUDE.md`
- `repository custom instructions`
- `repository-scoped memory`
- `validation`
- `harness`

### B. 本研究当前主口径

- `repository-scoped durable context for coding agents`

使用原则：

- 它是本研究当前采用的总称
- 它不是声称“全行业唯一官方统一品类名”
- 它优于 `wiki` 和 `repo-local durable context stack`，因为它能覆盖：
  - repo 内文件
  - 仓库范围的 memory
  - 与 coding agent 配套的验证与执行闭环

### C. 子集词或阶段性词

- `wiki`
  - 只用于解释历史题目、或指早期独立 code wiki 产品
- `repo-local`
  - 只用于指物理上在仓库里、与代码一起版本化的文件性工件
  - 不能再承担整个研究对象的总称
- `durable context stack`
  - 保留为研究内部结构化归纳词
  - 首次出现时要说明它是研究抽象，不是假装外部统一术语

---

## 执行原则

### 原则 1：先让 final 稿像 final，再做术语归一，再回写中间稿

先把最容易误导读者的入口层修正，再把 `final_result_*` 改成真正面向最终读者的交付物，然后才做术语归一，最后再碰历史稿和中间过程稿。

### 原则 2：保留演化痕迹，不做“伪历史”

不能把早期文稿全部重写成现在的口径，避免让研究过程看起来像一开始就想得很清楚。

### 原则 3：只在必要处回写

不是所有 `wiki` 都要删掉；关键是让每次出现时都能看出它属于哪一层、哪个阶段。

### 原则 4：每一阶段必须可独立停下

即使只完成前两三个 phase，目录入口和最终结论也已经足够清楚，不会继续对外制造混乱。

---

## Phase 总览

| Phase | 目标 | 范围 | 状态 |
|---|---|---|---|
| `Phase 0` | 术语定标与边界冻结 | 本计划文件 | ✅ 已完成 |
| `Phase 1` | 入口层归一 | `README.md`、`00-INDEX.md`、`plan/` | ✅ 已完成 |
| `Phase 2` | 最终稿去历史噪音，按 final reader 重写 | `final_result_short/`、`final_result_detailed/` | ✅ 已完成 |
| `Phase 3` | 最终交付物术语归一 | `final_result_short/`、`final_result_detailed/` | ✅ 已完成 |
| `Phase 4` | 关键收口稿归一 | `round2/`、`round3/` 关键文件与高风险支撑稿 | ✅ 已完成 |
| `Phase 5` | 历史材料加注而不重写 | `round1/`、`reference/` | ✅ 已完成 |
| `Phase 6` | 全目录一致性复核 | 全目录 | ✅ 已完成 |
| `Phase 7` | 收口与交付说明 | `README.md`、`00-INDEX.md`、本计划文件 | ✅ 已完成 |

**状态说明**：

- `Phase 0` 到 `Phase 7` 已全部完成。
- `final_result_*` 已按 final-reader 标准和统一术语口径全面复核。
- `round2/round3` 的关键收口稿与高风险支撑稿已补齐当前口径说明。
- `round1/*` 与 `reference/*` 已加上最小必要的历史口径护栏，不再裸露旧总称。

### 收口 checkpoint（2026-04-07）

本轮术语归一与历史材料护栏已收口完成。

如果未来新增文稿或重写现有文稿，直接按这个顺序维护：

1. 先套用本计划里的“术语裁决”和“每一阶段的写作规则”
2. 再执行 `Phase 6` 风格的全目录一致性扫描
3. 最后更新 `README.md`、`00-INDEX.md` 与本计划文件的完成状态

---

## 2026-04-07 首轮一致性扫描发现

这轮扫描确认的问题，不是简单的旧词残留，而是几类会让读者真正误解层级关系的冲突：

### 问题 A：部分最终稿还把 `wiki` 直接当成最终泛称

高风险文件：

- `final_result_short/05_action_guide.md`
- `final_result_detailed/06_knowledge_organization.md`
- `round3/27-知识文件的组织方式与内容优先级.md`

具体表现：

- 把 `wiki` 直接解释成“仓库里的 markdown 文件”
- 容易让读者误以为当前最终总称仍然是 `wiki`

修理原则：

- 改成“`wiki` 是历史题目词或产品层词”
- 当前正式总称改写为 `repository-scoped durable context for coding agents`
- `repo-local markdown` 只保留为子集说明

### 问题 B：部分最终稿还把 `durable context stack` 写成最终总称

高风险文件：

- `final_result_detailed/01_research_overview.md`
- `round2/00-README.md`
- `round2/11-强论点版总稿.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`

具体表现：

- 术语表或摘要段仍写“`durable context stack` 是研究总称”
- 与当前目录入口的总术语裁决冲突

修理原则：

- 改成“`durable context stack` 是 round2 常用的研究归纳词”
- 当前最终总称统一到 `repository-scoped durable context for coding agents`

### 问题 C：部分结论稿仍把 `repo-local` 当成整个研究对象

高风险文件：

- `final_result_detailed/03_evidence_base.md`
- `final_result_detailed/07_evolution_and_context.md`
- `round2/18-外部实验与团队实践证据表.md`
- `round2/20-社区与开源采纳证据补强.md`

具体表现：

- 用 `repo-local 持久上下文`、`repo-local durable context`、`repo-local persistent context` 直接指代整个增长单元
- 会把 repo 内文件子集误写成总对象

修理原则：

- 把总称提升为 `repository-scoped durable context for coding agents`
- 同时保留一句：`repo-local` 是最常见、最可见的文件性子集

### 问题 D：实验设计和边界讨论里还留着“仅 wiki”这类组名

高风险文件：

- `final_result_detailed/08_boundaries_and_future.md`
- `round2/15-实验落地准备清单.md`

具体表现：

- 对比组命名仍使用 `wiki only`
- 读者容易把实验对象误读成“独立 wiki 产品”

修理原则：

- 改成“仅知识层文件组”或补注“这是 round2 草案里的历史简写”

### 问题 E：新总术语还没有进入若干关键对外文件

首批缺失文件：

- `final_result_short/05_action_guide.md`
- `final_result_detailed/01_research_overview.md`
- `final_result_detailed/03_evidence_base.md`
- `final_result_detailed/06_knowledge_organization.md`
- `final_result_detailed/08_boundaries_and_future.md`
- `round2/11-强论点版总稿.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`
- `round3/26-brownfield 验证升级最终总稿.md`
- `round3/27-知识文件的组织方式与内容优先级.md`

结论：

- 入口层已经统一
- 但正文层还存在“入口用新口径、正文用旧口径”的断层
- 这正是 `Phase 3` 与 `Phase 4` 的主要修复目标

### 问题 F：部分最终稿仍保留过多研究过程信息，不像最终交付物

高风险文件：

- `final_result_detailed/01_research_overview.md`
- `final_result_detailed/07_evolution_and_context.md`

具体表现：

- 用较大篇幅解释“这个研究是怎么一步步研究出来的”
- 把研究过程性叙述放在 final-facing 文稿前部
- 对最终读者来说，这些内容的优先级低于“最后结论是什么、我现在该怎么判断”

修理原则：

- final-facing 文稿先给最终判断、定义、决策方法
- 历史过程只保留最小必要说明
- 研究过程性内容尽量留在 `round*/`、`reference/`、`00-INDEX.md` 这类可追溯层

结论：

- 这正是新的 `Phase 2` 的主要修复目标
- 也意味着已经提前做过的 `Phase 3/4` 局部修改，之后都要重新过一遍 final-reader 标准

---

## Phase 0：术语定标与边界冻结

### 目的

先把“哪个词是最终总称、哪些词只能做子集词”定死，否则后面回扫越改越漂。

### 动作

1. 确认总术语为 `repository-scoped durable context for coding agents`
2. 明确 `repo-local` 不是总称，只是子集
3. 明确 `wiki` 不再承担最终正文的总称角色
4. 明确目录名保留 `study_xxx` 形式，不做目录重命名

### 产物

- 本计划文件中的“术语裁决”部分

### 完成门槛

- 后续所有回写动作都不再重新争论总术语

---

## Phase 1：入口层归一

### 目的

先修正最容易被读者看到、也最容易传播错误印象的入口层。

### 范围

- `README.md`
- `00-INDEX.md`
- `plan/PLAN-repository-scoped-durable-context-for-coding-agents-terminology-normalization.md`

### 动作

1. 在入口明确说明：
   - 目录名保留历史题目 `study_aider_vs_wiki`
   - 当前研究总称已经升级
2. 在索引中加入当前术语标准：
   - `repo map`
   - `repository-scoped durable context for coding agents`
   - `repo-local`
   - `wiki`
3. 把当前计划文件纳入索引清单

### 已完成结果

- `README.md` 已写明当前术语口径
- `00-INDEX.md` 已写明当前总术语与目录命名说明
- `plan/` 已新增独立术语归一化计划

### 完成门槛

- 读者仅看入口文件，也不会再把研究对象理解成单纯的“wiki vs Aider”

---

## Phase 2：最终稿去历史噪音，按 final reader 重写

### 目的

先把 `final_result_*` 改成真正面向最终读者的交付物，而不是“研究过程回放 + 最终结论”混在一起的文稿。

这个 phase 的核心标准不是术语，而是读者体验：

- 读者首先关心的是什么
- 哪些历史信息对 final reader 是必要的
- 哪些研究过程应该退出 final-facing 正文

### 范围

- `final_result_short/*`
- `final_result_detailed/*`

### 动作

1. 压缩或删除“这个研究在做什么”“三轮演进”“我们是怎么一步步发现的”这类过程性段落
2. 把开头改成：
   - 最终结论
   - 当前定义
   - 决策方法
   - 使用边界
3. 只有在会影响理解时，才保留最小必要的历史注释
4. 把研究过程叙述尽量留给：
   - `round*/`
   - `reference/`
   - `README.md`
   - `00-INDEX.md`

### 已完成结果（2026-04-07）

- `final_result_short/01-05` 已全部按 final-reader 标准复核
- `final_result_detailed/01-08` 已全部按 final-reader 标准复核
- 其中做了较重首屏/结构降噪或措辞压平的文件包括：
  - `final_result_short/01_executive_summary.md`
  - `final_result_short/05_action_guide.md`
  - `final_result_detailed/01_research_overview.md`
  - `final_result_detailed/02_core_findings.md`
  - `final_result_detailed/03_evidence_base.md`
  - `final_result_detailed/06_knowledge_organization.md`
  - `final_result_detailed/07_evolution_and_context.md`
  - `final_result_detailed/08_boundaries_and_future.md`

### 产物

- 一套更像最终交付物、而不是研究日志的 `final_result_*`

### 完成门槛

- 任意读者打开任一 `final_result_*` 文件，第一屏就能看到“最后判断是什么”
- 不需要先理解研究是怎么一路演化出来的，才能拿到有用结论

---

## Phase 3：最终交付物术语归一

### 目的

优先修正最容易被直接转发、引用、摘抄的最终成品稿。

### 范围

- `final_result_short/01_executive_summary.md`
- `final_result_short/02_decision_framework.md`
- `final_result_short/03_task_system_matrix.md`
- `final_result_short/04_failure_modes.md`
- `final_result_short/05_action_guide.md`
- `final_result_detailed/01_research_overview.md`
- `final_result_detailed/02_core_findings.md`
- `final_result_detailed/03_evidence_base.md`
- `final_result_detailed/04_decision_matrices.md`
- `final_result_detailed/05_failure_analysis.md`
- `final_result_detailed/06_knowledge_organization.md`
- `final_result_detailed/07_evolution_and_context.md`
- `final_result_detailed/08_boundaries_and_future.md`

### 动作

1. 统一所有“总称句”和“一句话结论”
2. 修正术语表，明确层级关系
3. 保留 `wiki` 但改成：
   - 历史词
   - 产品层词
   - 不是最终总称
4. 把 `repo-local` 从总称改成子集说明
5. 对首次出现的 `durable context stack` 加“研究内部归纳词”说明

### 已完成结果（2026-04-07）

- `final_result_short/01-05`
- `final_result_detailed/01-08`
- 已统一的关键点包括：
  - 总称统一到 `repository-scoped durable context for coding agents`
  - `repo-local` 退回到文件性子集
  - `wiki` 仅保留为历史题目词或独立产品层词
  - `durable context stack` 明确为研究内部归纳词

### 产物

- 一套对外可直接引用、术语稳定的 `final_result_*`

### 完成门槛

- 任取一份最终稿，读者都能清楚分辨：
  - 导航层
  - 指令层
  - 知识层
  - memory 层
  - validation / harness 层

---

## Phase 4：关键收口稿归一

### 目的

让真正承接推理链条的 `round2/round3` 关键稿，与最终稿口径一致。

### 范围

- `round2/00-README.md`
- `round2/11-强论点版总稿.md`
- `round2/13-同仓同题实验设计.md`
- `round2/15-实验落地准备清单.md`
- `round2/16-互联网碎片证据整合.md`
- `round2/17-时间轴迁移证据链.md`
- `round2/18-外部实验与团队实践证据表.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`
- `round3/00-README.md`
- `round3/26-brownfield 验证升级最终总稿.md`
- `round3/27-知识文件的组织方式与内容优先级.md`
- `round3/28-四个悬而未决的边界问题.md`

### 动作

1. 改写核心结论句和段首定义句
2. 给“历史词 -> 当前词”的过渡加一层解释
3. 避免同一篇里同时把 `wiki`、`repo-local`、`durable context stack` 当总称轮流使用
4. 保留历史过程，但在收口段落统一当前口径

### 产物

- 关键论证稿与最终稿术语一致

### 当前已完成结果（2026-04-07）

- `round2/00-README.md`
- `round2/11-强论点版总稿.md`
- `round2/13-同仓同题实验设计.md`
- `round2/15-实验落地准备清单.md`
- `round2/16-互联网碎片证据整合.md`
- `round2/17-时间轴迁移证据链.md`
- `round2/18-外部实验与团队实践证据表.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`
- `round3/26-brownfield 验证升级最终总稿.md`
- `round3/27-知识文件的组织方式与内容优先级.md`
- `round3/28-四个悬而未决的边界问题.md`

### 完成门槛

- 从 `round2/11` 读到 `round3/28`，不会感觉研究对象在不同稿里突然换了名字却没解释

---

## Phase 5：历史材料加注而不重写

### 目的

给历史材料补最少量的说明，避免它们继续误导，但不破坏研究演化的真实性。

### 范围

- `round1/*`
- `reference/*`

### 动作

1. 只处理高风险入口和高频引用文件
2. 优先做：
   - 文件头说明
   - 回链到 `README.md` 或本计划文件
   - 简短的“本文使用的是阶段性术语”提示
3. 不做大规模全文改写

### 当前已完成结果（2026-04-07）

- `round1/00-README.md`
- `round1/01-统一指标对照表.md`
- `round1/02-时间线表.md`
- `round1/03-工作流分层图.md`
- `round1/04-采用摩擦矩阵.md`
- `round1/05-信任与陈旧化风险清单.md`
- `round1/06-社区信号摘要.md`
- `round1/07-公开热度与实际采用错位笔记.md`
- `round1/08-brownfield 决策结论.md`
- `round1/09-最终分析稿.md`
- `round1/10-研究反思与升级计划.md`
- `reference/00-README.md`
- `reference/tool-github-agents-md-lessons-2500-repos.md`
- `reference/blog-guru-ai-effectiveness-matrix-brownfield.md`
- `reference/tool-claude-fix-software-bugs-faster.md`
- `reference/enterprise-rei-regulated-legacy-ai-adoption.md`
- `reference/paper-cognigent-bug-localization-dynamic-cognition.md`
- `reference/tool-terminology-repo-map-agentic-execution-durable-context.md`

### 产物

- 历史稿可继续保留
- 但读者不会误以为这些旧词就是当前最终术语

### 完成门槛

- 高风险历史材料都至少有一处能把读者带回当前标准口径

---

## Phase 6：全目录一致性复核

### 目的

在主要修改完成后，检查有没有残留的高冲突表述。

### 范围

- `study_aider_vs_wiki/` 全目录

### 动作

1. 全局搜索以下关键词：
   - `wiki`
   - `repo-local`
   - `durable context stack`
   - `repo map`
2. 逐类判断是：
   - 应保留
   - 应加注
   - 应替换
3. 重点复核：
   - 标题
   - 摘要段
   - 术语表
   - 一句话结论
   - 索引与导航文本

### 产物

- 一份残留问题清单
- 一轮针对性修补

### 已完成结果（2026-04-07）

- 已对 `README.md`、`00-INDEX.md`、`final_result_*`、`round1/*`、`round2/*`、`round3/*`、高风险 `reference/*` 执行关键词复核
- 剩余旧词只出现在：
  - 历史口径注记
  - 术语注记
  - 本计划文件对已解决问题的描述

### 完成门槛

- 不再存在“同层级概念被多个总称混用且无解释”的高风险段落

---

## Phase 7：收口与交付说明

### 目的

让这次术语归一化本身也成为目录内可追溯的一部分。

### 范围

- `README.md`
- `00-INDEX.md`
- 本计划文件

### 动作

1. 在索引中更新当前阶段与完成状态
2. 在本计划文件中标记各 phase 完成状态
3. 视需要在 `README.md` 增加一句“术语归一已完成”的说明

### 产物

- 一份可追溯的术语归一化收口记录

### 已完成结果（2026-04-07）

- `README.md` 已标注 `术语归一状态：已完成（2026-04-07）`
- `00-INDEX.md` 已标注 `术语归一化已完成（2026-04-07）`
- 本计划文件已更新各 phase 的最终状态与维护顺序

### 完成门槛

- 后续读者能看懂：
  - 为什么目录名没改
  - 为什么总术语改了
  - 改到了哪一层

---

## 每一阶段的写作规则

后续回写时统一遵守：

1. 第一次出现 `repository-scoped durable context for coding agents` 时，给中文解释
2. 第一次出现 `wiki` 时，标明它是历史词或产品层词
3. 第一次出现 `repo-local` 时，标明它是子集词
4. 第一次出现 `durable context stack` 时，标明它是研究归纳词
5. `repo map` 保持原样，不做替换

---

## 目录命名原则

- 当前目录名 **不改**
- 保持 `study_xxx` 形式
- `study_aider_vs_wiki` 作为历史研究题目继续保留

如果未来确实要开更贴近当前口径的平行目录，新名字也应保持 `study_xxx` 格式，例如：

- `study_repository_scoped_durable_context_for_coding_agents`

但这不是当前动作。

---

## 当前建议的执行顺序

本轮已收口完成。

如果未来还有新增文稿，默认从：

1. `Phase 6`：全目录一致性复核
2. `Phase 7`：入口与计划状态回写

这个顺序的原因很简单：

- 最终稿最容易对外传播，且必须先像最终稿
- 术语归一应该建立在“哪些内容值得保留”已经先判断过的基础上
- 关键收口稿决定推理链是否一致，优先级随后
- 历史稿主要是防误读，不需要先动

---

## 完成标准

- 入口文件不再把研究对象写成单纯的 `wiki / knowledge base`
- `final_result_*` 第一屏先给最终判断、定义或决策方法，不再先回放研究过程
- 最终稿与关键收口稿全部采用一致总口径
- 读者能明确分清：
  - `repo map`
  - `repository-scoped durable context for coding agents`
  - `repo-local` 子集
  - `wiki` 历史词
  - `durable context stack` 研究归纳词
- 目录名保留历史连续性，不强行重命名
