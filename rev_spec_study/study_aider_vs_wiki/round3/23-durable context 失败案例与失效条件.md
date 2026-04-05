# durable context 失败案例与失效条件

> 状态：执行中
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
- [`tool-github-agents-md-lessons-2500-repos.md`](../reference/tool-github-agents-md-lessons-2500-repos.md)
  - GitHub 反复强调命令具体、边界明确、示例优先，而不是大段概述
- [`blog-hackafterdark-monolith-modernization-agents.md`](../reference/blog-hackafterdark-monolith-modernization-agents.md)
  - 直接反对大一统 `AGENTS.md`

失效机理：

- 大文件通常把“模型可推断的常识”和“模型不可推断的项目私有规则”混在一起
- 最后变成 token 噪音，不是行动约束

对 `brownfield` 的直接含义：

- 如果要做 instructions，优先做短入口 + 分层 rules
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

失效机理：

- 旧文档给 agent 一个过度自信但错误的 prior
- 错误不一定立即显现，往往在跨模块任务里才爆炸

对 `brownfield` 的直接含义：

- durable context 没有 freshness loop，比没有 durable context 更危险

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

失效机理：

- knowledge layer 只能提高“自我一致性”
- 不能自动保证“和真实系统一致”

对 `brownfield` 的直接含义：

- tests / lint / review / compiler feedback 不是附加层，而是 durable context 成立的底座之一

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

失效机理：

- agent 不是不知道“怎么写代码”
- 而是不知道“这套系统为什么不能按教科书写”

对 `brownfield` 的直接含义：

- 高价值上下文不是越全越好，而是越接近隐性约束越值钱

### F5：跨会话 / 跨任务漂移失败

表现：

- 一个 session 里还能自洽
- 一跨 feature、跨任务、跨周，就开始把旧上下文带到新任务里

当前证据：

- [`blog-joe-toppe-growing-agentic-codebase.md`](../reference/blog-joe-toppe-growing-agentic-codebase.md)
  - Ghost context、requirement drift、context hygiene 都是明确 failure mode
- [`blog-hackafterdark-monolith-modernization-agents.md`](../reference/blog-hackafterdark-monolith-modernization-agents.md)
  - ambiguity debt 会让旧工具/旧技能/旧规则持续污染当前工作单元
- [`tool-github-copilot-agentic-memory.md`](../reference/tool-github-copilot-agentic-memory.md)
  - stale branch memory 会污染后续 agent 判断

失效机理：

- 模型会努力维持已有 narrative coherence
- 这会让它在长任务里更容易“捍卫错误前提”

对 `brownfield` 的直接含义：

- handoff artifacts 必须短、清楚、最新
- 跨 feature 开新 session 往往是必要纪律，不是麻烦流程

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

失效机理：

- 在局部 bugfix、短会话、小团队场景里，重上下文层的维护成本可能大于收益

对 `brownfield` 的直接含义：

- 不是所有 brownfield 都值得先上重知识层
- 有些场景先补 navigation / search / local commands 更值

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

## 六、对 `H4` 的当前判断

到 Phase 2 当前为止，我认为 `H4` 已经从“合理猜测”升级成了：

- 强支持判断

也就是：

> 一旦缺少更新回路、验证回路、作用域控制，durable context 在遗留系统里确实很容易退化成污染层。

但我要保留一个边界：

- 这不等于 durable context 本身危险
- 更准确的说法是：
  **坏形态的 durable context 非常危险**

## 七、当前还缺什么

Phase 2 现在还没完全结束，主要还缺两类更硬的材料：

1. 明确写出“我们后来弃用了某种 context file / knowledge layer 结构”的公开复盘。
2. 更直接的第三方任务级失败样本，而不是机制型和方法型失败说明。

也就是说，当前已经够写出 failure taxonomy，但还可以继续补更“带伤口”的失败故事。

## 八、当前下一步

基于 Phase 2 当前状态，下一步最自然的是：

1. 继续补少量失败/回滚样本。
2. 同时开始 Phase 3，把：
   - 任务类型
   - 系统类型
   - 组织前提
   - 推荐路径
   压成矩阵。
