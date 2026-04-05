# durable context 失败案例与失效条件

> 状态：已产出
> 轮次：第三轮
> Phase：2
> 目的：不只证明 durable context 在哪些条件下有效，也明确它在什么条件下会失效、退化成污染层，或者根本不值得做重
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

## 一、先下判断

到 Phase 2 为止，我认为现在最稳的判断不是：

- durable context 很重要，所以应该多做

而是：

- durable context 只有在少数工程条件同时满足时才会产生复利
- 一旦缺少这些条件，它最常见的退化路径不是“没什么帮助”，而是：
  - 让 agent 更忙
  - 让错误更自信
  - 让团队更难区分什么是真的、什么是旧的

也就是说，durable context 的真正风险不是“投入白费”，而是：

- 它会把错误知识、错误范围、错误假设做成可复用资产

这正是 `H4` 要验证的核心。

## 二、当前最清晰的 6 类失败模式

### F1：大而全总说明书失败

表现：

- context file 很长
- 既写架构、又写流程、又写命令、又写约定
- 但 agent 既抓不住重点，也不能把规则稳定映射到当前任务

当前证据：

- [`news-infoq-agents-context-file-value-review.md`](../reference/news-infoq-agents-context-file-value-review.md)
  - LLM 生成的 context file 比无 context file 平均还差
  - 人工文件只有边际收益，且会增加成本
- [`paper-evaluating-agents-md-context-files.md`](../reference/paper-evaluating-agents-md-context-files.md)
  - 论文摘要直接下结论：不必要的 context-file requirements 会让任务更难，并把成本拉高 `20%+`
- [`blog-addy-stop-using-init-agents-md.md`](../reference/blog-addy-stop-using-init-agents-md.md)
  - `/init` 默认产出的 repo overview 往往是可发现信息的重复；根级单文件还会把不同模块和不同任务的规则混在一起
- [`tool-github-agents-md-lessons-2500-repos.md`](../reference/tool-github-agents-md-lessons-2500-repos.md)
  - GitHub 反复强调命令具体、边界明确、示例优先，而不是大段概述
- [`blog-hackafterdark-monolith-modernization-agents.md`](../reference/blog-hackafterdark-monolith-modernization-agents.md)
  - 直接反对大一统 `AGENTS.md`

失效机理：

- 大文件通常把“模型可推断的常识”和“模型不可推断的项目私有规则”混在一起
- 自动生成的 repo overview 会和代码、README 形成重复来源，徒增核对成本
- flat static file 还会把与当前任务无关的全局规则长期常驻
- 最后变成 token 噪音，不是行动约束

对 `brownfield` 的直接含义：

- 如果要做 instructions，优先做短入口 + 分层 rules
- root file 更像 routing / protocol file，不像项目圣经
- 不是先做项目圣经

### F2：文档陈旧化失败

表现：

- 文档曾经有价值
- 但仓库变化后无人更新
- agent 继续把过期规则当当前事实

当前证据：

- [`tool-github-copilot-agentic-memory.md`](../reference/tool-github-copilot-agentic-memory.md)
  - GitHub 明说 stale memory 是第一类现实风险，所以做 citations + read-time verification
- [`news-infoq-stale-code-intelligence.md`](../reference/news-infoq-stale-code-intelligence.md)
  - repository-specific knowledge 会 stale，通用模型无法自动修正
- [`enterprise-epam-spec-kit-brownfield-portal.md`](../reference/enterprise-epam-spec-kit-brownfield-portal.md)
  - stale repo docs 会直接污染 Constitution
- [`blog-buildmvpfast-repository-intelligence-2026.md`](../reference/blog-buildmvpfast-repository-intelligence-2026.md)
  - stale index 是明确风险
- [`blog-aliou-coding-agents-team-scale.md`](../reference/blog-aliou-coding-agents-team-scale.md)
  - 从 `Kysely` 切到 `Drizzle` 之后，短小的 `AGENTS.md` 也会因过期命令持续制造错路，而且 agent 的自我纠正会把问题藏起来
- [`blog-addy-stop-using-init-agents-md.md`](../reference/blog-addy-stop-using-init-agents-md.md)
  - 即使 fresh file 在实验里都可能拖后腿，真实世界里几个月没维护过的文件只会更糟

失效机理：

- 旧文档给 agent 一个过度自信但错误的 prior
- agent 偶尔能靠读代码自我纠错，但这反而会延缓团队发现文档已经 stale
- 错误不一定立即显现，往往在跨模块任务里才爆炸

对 `brownfield` 的直接含义：

- durable context 没有 freshness loop，比没有 durable context 更危险
- freshness loop 不是“有空再补”，而是要有 owner、cadence 和 drift audit

### F3：无验证回路失败

表现：

- 文档、spec、memory 都有
- 但没有 tests / lint / review / compiler feedback 去校正

当前证据：

- [`enterprise-salesrabbit-acquisition-legacy-review.md`](../reference/enterprise-salesrabbit-acquisition-legacy-review.md)
  - AI coding tools 先引入更多 bug，真正改善来自 PR-stage review
- [`enterprise-epam-spec-kit-brownfield-portal.md`](../reference/enterprise-epam-spec-kit-brownfield-portal.md)
  - 无中间检查时 cumulative quality 掉到约 `33%`
- [`enterprise-c3-legacy-code-translation-modernization.md`](../reference/enterprise-c3-legacy-code-translation-modernization.md)
  - verifier role 是整个 pipeline 的必要组成
- [`tool-github-copilot-validation-tools.md`](../reference/tool-github-copilot-validation-tools.md)
  - validation 已经成为主流 agent 平台的默认组成层
- [`paper-failed-agentic-prs-github.md`](../reference/paper-failed-agentic-prs-github.md)
  - 真实 GitHub agent PR 里，bug-fix / performance 任务表现最差；没 merge 的 PR 更常不过 CI/CD，也暴露出 review dynamics 的重要性
- [`paper-risky-maintainers-breaking-changes.md`](../reference/paper-risky-maintainers-breaking-changes.md)
  - 维护任务比生成任务更容易引入 breaking changes；reported confidence 也不能替代 review / verification

失效机理：

- knowledge layer 只能提高“自我一致性”
- 不能自动保证“和真实系统一致”
- 在真实仓库里，CI/CD 和 reviewer engagement 本身就会决定 agent 产物是否被接受

对 `brownfield` 的直接含义：

- tests / lint / review / compiler feedback 不是附加层，而是 durable context 成立的底座之一
- maintenance task 尤其不能把“看起来合理”误当成“不会破坏行为边界”

### F4：隐性约束未外化失败

表现：

- agent 拿到了很多代码和很多概览
- 但真正决定任务正确性的 repo-specific rules 仍然只在人脑里

当前证据：

- [`blog-guru-ai-effectiveness-matrix-brownfield.md`](../reference/blog-guru-ai-effectiveness-matrix-brownfield.md)
  - rate limiting 例子里，真正重要的是 tenant limits、fallback、bypass 等隐藏规则
- [`blog-madewithlove-onboard-ai-like-developer.md`](../reference/blog-madewithlove-onboard-ai-like-developer.md)
  - 最该写进 context 的，恰恰是你平时 onboarding 时口头提醒新人的那些怪规则
- [`paper-lacy-expert-mentoring-code-tours.md`](../reference/paper-lacy-expert-mentoring-code-tours.md)
  - AI-only tours 明显弱于 expert-guided tours
- [`paper-contextcov-executable-constraints.md`](../reference/paper-contextcov-executable-constraints.md)
  - `AGENTS.md` / `CLAUDE.md` 这类 instruction files 本身只是 passive text，会因 context limitations 和 legacy code 冲突而 drift；真正更稳的是 executable checks

失效机理：

- agent 不是不知道“怎么写代码”
- 而是不知道“这套系统为什么不能按教科书写”
- 就算 instruction 已写下来，只要它还是 passive text，也不等于会被稳定执行

对 `brownfield` 的直接含义：

- 高价值上下文不是越全越好，而是越接近隐性约束越值钱
- 对约束重系统，passive instructions 往往不够；更高价值的是把规则变成 executable protocol / validator / guardrail

### F5：跨会话 / 跨任务漂移失败

表现：

- 一个 session 里还能自洽
- 一跨 feature、跨任务、跨周，就开始把旧上下文带到新任务里

当前证据：

- [`blog-joe-toppe-growing-agentic-codebase.md`](../reference/blog-joe-toppe-growing-agentic-codebase.md)
  - Ghost context、requirement drift、context hygiene 都是明确 failure mode
- [`paper-wink-coding-agent-misbehaviors.md`](../reference/paper-wink-coding-agent-misbehaviors.md)
  - production traffic 中约 `30%` agent trajectories 出现 misbehavior，其中包含 Specification Drift
- [`blog-hackafterdark-monolith-modernization-agents.md`](../reference/blog-hackafterdark-monolith-modernization-agents.md)
  - ambiguity debt 会让旧工具/旧技能/旧规则持续污染当前工作单元
- [`tool-github-copilot-agentic-memory.md`](../reference/tool-github-copilot-agentic-memory.md)
  - stale branch memory 会污染后续 agent 判断
- [`blog-clawstack-memory-system-v2.md`](../reference/blog-clawstack-memory-system-v2.md)
  - `MEMORY.md` 会自然重新膨胀，`/new` 会丢 working state，session 里真正把窗口塞满的往往还是旧 tool results
- [`tool-anthropic-session-memory-compaction.md`](../reference/tool-anthropic-session-memory-compaction.md)
  - 官方已把长会话超 context、丢关键内容、需要主动 compaction 视为常见工程问题
- [`blog-armin-agentic-coding-things-didnt-work.md`](../reference/blog-armin-agentic-coding-things-didnt-work.md)
  - sub-agents、static commands 和 hooks 没有自然沉成稳定 workflow；作者反而更信开新 session + Markdown handoff

失效机理：

- 模型会努力维持已有 narrative coherence
- session 内部积累的 tool output、短期 working state 丢失、粗糙 summary 都会把旧叙事继续带进新任务
- 这会让它在长任务里更容易“捍卫错误前提”
- 如果团队误以为“更多 helper / 更多 agent 层级”会自动解决 continuity，往往会把问题藏得更深

对 `brownfield` 的直接含义：

- handoff artifacts 必须短、清楚、最新
- 跨 feature 开新 session 往往是必要纪律，不是麻烦流程
- compaction / handoff 机制本身也得被设计，而不是指望人记得手工总结
- sub-agent continuity 和预制 commands 都不该默认当成可复用资产；没沉淀出复用频率的 helper，应允许被删除或降级

### F6：过度建设失败

表现：

- 问题本来主要是导航层没打通
- 团队却先投重文档、重图谱、重平台
- 结果维护成本先上来，复用收益没跟上

当前证据：

- [`enterprise-ibm-brownfield-modernization-deterministic-agentic.md`](../reference/enterprise-ibm-brownfield-modernization-deterministic-agentic.md)
  - 先右尺化 modernization scope，本身就说明不是所有历史包袱都值得一起投
- [`paper-model-driven-legacy-modernization-scale.md`](../reference/paper-model-driven-legacy-modernization-scale.md)
  - 有些 bespoke parts 仍然需要 targeted manual adaptation
- [`blog-buildmvpfast-repository-intelligence-2026.md`](../reference/blog-buildmvpfast-repository-intelligence-2026.md)
  - raw dump / brute-force 不是 intelligence，结构才是
- [`paper-codified-context-complex-codebase.md`](../reference/paper-codified-context-complex-codebase.md)
  - 如果没有 hot/cold memory 分层、retrieval hooks 和 orchestration，复杂代码库里会持续出现 coherence loss 与 repeated mistakes
- [`blog-addy-stop-using-init-agents-md.md`](../reference/blog-addy-stop-using-init-agents-md.md)
  - 静态 flat instruction 会把不相关的测试/迁移/性能规则强行带到每个任务里
- [`paper-evaluating-agents-md-context-files.md`](../reference/paper-evaluating-agents-md-context-files.md)
  - 不必要 requirements 会直接让任务更难
- [`blog-clawstack-memory-system-v2.md`](../reference/blog-clawstack-memory-system-v2.md)
  - 团队以为自己在解决 memory，结果量出来发现真正的大头是 tool-result tax
- [`blog-armin-agentic-coding-things-didnt-work.md`](../reference/blog-armin-agentic-coding-things-didnt-work.md)
  - `/fix-bug`、`/commit`、`/add-tests`、hooks 等 helper 没留下来；有些还会制造额外 context tax

失效机理：

- 如果没先量清瓶颈，团队很容易在错误层级上投入
- 在局部 bugfix、短会话、小团队场景里，重上下文层的维护成本可能大于收益
- 有些结构不是“效果一般”，而是根本进不了 muscle memory，最后就会自然废弃

对 `brownfield` 的直接含义：

- 不是所有 brownfield 都值得先上重知识层
- 有些场景先补 navigation / search / local commands 更值
- 如果 rules 大多只是 repo overview 或全局背景，说明你建的更像 tax，不像 leverage
- 如果一个 helper 建了但团队不再用，应该把它当 rollback signal，而不是继续堆着

## 三、这些失败模式背后的共同结构

把上面六类失败压回去看，背后其实是三个总问题。

### 1. 把“知道很多”误当成“知道得对”

- 大文件
- 自动生成 overview
- 没更新的 memory

都会制造一个错觉：

- agent 好像知道很多

但对 brownfield 来说，真正值钱的是：

- 它知道的那些约束现在还真不真

### 2. 把“有文档”误当成“有闭环”

- 没有 tests
- 没有 lint
- 没有 review
- 没有 compiler feedback

时，文档和 spec 都只是高质量建议，不是事实校验器。

### 3. 把“更多上下文”误当成“更少理解税”

只有当上下文满足：

- 新鲜
- 作用域明确
- 能服务当前任务
- 有验证回路

时，它才会减少理解税。  
否则它只会把上下文窗口填满。

## 四、什么时候导航层就够了

这是 Phase 2 必须说清的一点。

下面这些场景里，通常先做导航层比先做重知识层更合理：

- 已知文件里的局部 bug
- 一次性脚本小修
- 团队很小、沟通成本低
- 任务生命周期短、不会跨会话复用
- 代码变化极快，文档几乎来不及稳定

这些场景下，合理组合通常是：

- repo map / search
- 少量项目 instructions
- tests / lint / review

而不是先建重 memory / graph / wiki 层。

## 五、什么时候 durable context 最容易退化成污染层

如果要压成一句 operational rule，我会写成：

> 当上下文比代码更旧、比任务更宽、比验证更强势时，它就最容易伤人。

更具体地说，下面四个信号一起出现时，风险最高：

1. 文件越来越长，但没有分层。
2. 文档更新频率明显落后于代码变更。
3. agent 引用规则越来越自信，但真实验证越来越少。
4. 团队已经分不清哪些约束来自事实，哪些来自历史解释。

## 六、新补到的公开带伤案例

这轮再往下挖之后，有三张卡把“失败不是抽象风险”这件事压得更实了。

### 1. 短而旧的 `AGENTS.md` 也会伤人

- [`blog-aliou-coding-agents-team-scale.md`](../reference/blog-aliou-coding-agents-team-scale.md)

它最值钱的地方是：

- 不是大文件才会坏
- 一个并不长的 `AGENTS.md`，只要命令和依赖切换没跟上，也会持续制造错路
- 更糟的是，agent 还可能靠读代码自我纠正，从而把 stale 问题藏住

所以这类失败不是“明显报错”，而是：

- inference tax
- hidden wrong turns
- team trust erosion

### 2. memory system 会自己长回坏形态

- [`blog-clawstack-memory-system-v2.md`](../reference/blog-clawstack-memory-system-v2.md)

这张卡把另一种现实写得很具体：

- 即使你已经修过一次 `MEMORY.md` bloat
- 只要 write-time discipline 不够，系统还是会重新长回 catch-all file
- 同时 session 里真正拖垮上下文窗口的，常常是 tool results，不是 memory 本身

这很重要，因为它说明：

- “多做一点 memory”不是自动变好的方向
- 不做层级定义和 write-time constraint，memory 会自发退化

### 3. 主流平台已经把 compaction / handoff 当作必需层

- [`tool-anthropic-session-memory-compaction.md`](../reference/tool-anthropic-session-memory-compaction.md)

Anthropic 专门写这类 cookbook，本身就是一个公开信号：

- 长任务超 context 并丢关键内容，已经足够常见
- proactive compaction 和 background memory 不是花活，而是 continuity 机制

这意味着 `F5` 不是小众担心，而是正在被平台层吸收成默认问题定义。

### 4. 有些 helper 不是慢慢冷掉，而是应该被明确删掉

- [`blog-armin-agentic-coding-things-didnt-work.md`](../reference/blog-armin-agentic-coding-things-didnt-work.md)

这张卡最值钱的地方是：

- 作者不是说“有些命令我偶尔不用”
- 而是明确把不再使用的 automation 视为 failed automation，并删除

里面最直接的几个 rollback / abandon 信号包括：

- `/fix-bug` 没明显优于 issue URL + 现场解释
- 多个 slash commands 没形成复用频率
- hooks 没带来稳定效率收益
- sub-agents 没有自然变成可靠 continuity 方案

这说明：

- 公开世界里已经有明确的“建过，但没留下”信号
- `round3` 不是只能靠推断去写 rollback risk

## 七、低证据但真实的公开失败信号

除了上面的机制证据和方法型失败之外，当前还出现了一些公开但低证据的社区伤口帖。

例如：

- [`community-reddit-legacy-ai-nearly-broke-everything.md`](../reference/community-reddit-legacy-ai-nearly-broke-everything.md)

它的证据等级不高，但有三个信号很值得记：

1. legacy data 没 contract 时，AI 接入会先放大数据脏乱问题。
2. latency 和 trust 不是体验问题，而是 adoption 成败问题。
3. legacy stack 需要稳定 API layer、fallback 和 circuit breakers，不能让 AI 直接碰核心路径。

这类材料不能单独支撑结论，但可以作为 Phase 2 的现实补充：

- 失败往往不是 spectacular collapse
- 更常见的是一连串“看起来能跑，但团队越来越不敢信”的失控

## 八、对 `H4` 的当前判断

到 Phase 2 当前为止，我认为 `H4` 已经从“合理猜测”升级成了：

- 强支持判断

也就是：

> 一旦缺少更新回路、验证回路、作用域控制，durable context 在遗留系统里确实很容易退化成污染层。

但我要保留一个边界：

- 这不等于 durable context 本身危险
- 更准确的说法是：
  **坏形态的 durable context 非常危险**
- [`paper-impact-agents-md-efficiency.md`](../reference/paper-impact-agents-md-efficiency.md)
  也提醒我们，某些 `AGENTS.md` 形态确实会带来效率收益
- 但那篇正向论文看的是 runtime / token，不是 correctness，也没有覆盖 stale / long-lived / cross-session 风险

所以更稳的表述应该是：

- 好形态的 repo-level instructions 可能省时
- 坏形态的 durable context 会持续伤人
- `round3` 真正要做的是把两者的边界压清楚

## 九、当前还缺什么

Phase 2 现在还可以继续补，但缺口已经比前一版小了。  
目前主要还缺两类更硬的材料：

1. 团队级、而不是个人级的 explicit rollback / abandon 复盘仍然偏少；虽然现在已经补到至少一条高质量个人公开复盘。
2. 更贴近企业 brownfield 的 executable governance / passive-instruction drift 样本仍然偏少；不过任务级失败样本现在已不再像前一版那样缺。

也就是说，当前已经足够支撑：

- 一套比较硬的 failure taxonomy
- 一组“何时不该做重”的 operational conditions

但如果还想把 `Phase 2` 再压得更狠，最好继续补：

- 团队级 explicit rollback / abandon story
- passive instructions 变 executable governance 之后的更多企业公开样本

## 十、当前下一步

基于 Phase 2 当前状态，下一步最自然的是：

1. 以当前 failure taxonomy 为底，开始 `Phase 3` 的任务-系统类型矩阵。
2. 失败样本继续 opportunistic 地补，但不再阻塞矩阵化工作。
3. `Phase 3` 里重点把：
   - 任务类型
   - 系统类型
   - 组织前提
   - 推荐路径
   压成矩阵。
