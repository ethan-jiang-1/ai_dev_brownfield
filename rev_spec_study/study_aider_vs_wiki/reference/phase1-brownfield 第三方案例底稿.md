# phase1-brownfield 第三方案例底稿

> 状态：执行中
> 对应阶段：`round3 / Phase 1`
> 作用：把第三方公开 `brownfield` 案例的原始判断依据、标签与评分拆开存放，供 `22-brownfield 第三方公开案例证据表.md`、Phase 2 失败样本和后续矩阵复用

## 时间窗口说明

- `round3` 核心判分默认只取 `2025-06-01` 之后
- 更早材料可以存档，但只作为历史背景，不进入当前核心证据表

## 使用规则

- 这里优先保留：
  - 案例原始标签
  - `B1-B4 / O1-O5 / H1-H6` 映射
  - `S1-S5` 评分拆解
  - 关键可复用判断依据
- 这里不负责写完整研究结论

## 历史背景 H0：Thoughtworks / COBOL-IDMS 逆向工程

- 来源：
  - https://martinfowler.com/articles/legacy-modernization-gen-ai.html
  - https://www.thoughtworks.com/radar/techniques/using-genai-to-understand-legacy-codebases
- 日期：
  `2024-09` 起，雷达在 `2025-11-05` 仍保持 Adopt
- 当前定位：
  历史背景；不参与 `round3 / Phase 1` 核心判分
- 分层：
  `B3 + B4`
- 组织前提：
  `O1=强 O2=强 O3=中 O4=中 O5=中`
- 关键事实：
  - `10,000` 行逆向工程从 `6` 周估算降到 `2` 周
  - 通过知识图谱、AI 生成流程图、聊天问答减少 SME 压力
  - 文档与 domain knowledge 被显式接入图谱
- 主要支持：
  `H1 H2 H3 H5`
- 主要提醒：
  `H6`
- 关键 confounders：
  - 咨询方法学
  - 自有 accelerator
  - SME workshop 与 domain language
- 评分：
  `S1=2 S2=1 S3=2 S4=1 S5=2 => 8/10, B`

### 扩展内容摘录

- 这不是“给模型加点文档”那么简单，而是把遗留系统表示成可问答、可导航、可挂载文档的知识结构。
- 文章明确描述了两个层次的收益：
  - 对 BA：从面向模块的底层细节，提升到面向业务流程和 domain language 的抽象理解。
  - 对 modernization 团队：减少 SME 在重复解释旧系统上的负担。
- 一个关键演进是把已有和 AI 生成的文档接到 graph nodes 上，形成更完整的系统级解释层。
- 这说明 `brownfield` 里真正昂贵的不是“单次读代码”，而是把系统解释搬运到下一次任务、下一个角色时的持续成本。

## Case 1：Thoughtworks / Angular v2.2 仪表盘重写

- 来源：
  https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai
- 日期：
  `2026-01-15`
- 分层：
  `B1 + B4`
- 组织前提：
  `O1=中 O2=中 O3=中 O4=中 O5=中`
- 关键事实：
  - 原估算至少 `6` 个月
  - 两天 demo，六周生产上线
  - 主要 guardrails 是文档、现有代码、自动化测试、clean-code 指南、可访问性要求
  - 作者明确说 Claude 更像和人结对，而不是独立完成
- 主要支持：
  `H1 H3 H5`
- 主要提醒：
  `H6`
- 关键 confounders：
  - 人类前端专家持续介入
  - manual testing 与团队扩编同步发生
- 评分：
  `S1=2 S2=1 S3=2 S4=1 S5=2 => 8/10, B`

### 扩展内容摘录

- 团队先不是直接重写，而是先让 Claude Code 帮他们理解旧系统，并把当前系统外观重建成静态 HTML，这相当于先恢复“共享认知界面”。
- 文章把 guardrails 写得很具体：
  - 现有代码是隐式 guardrail
  - 文档是显式 guardrail
  - 自动化测试既是验证，也是文档
  - accessibility 与 clean-code 要求是额外约束
- 作者明确说 Claude 只是“for the most part”遵守规则，因此规则本身要持续迭代，不能假设一次写完就稳定生效。
- 这类样本很适合后续 Phase 3，因为它说明 durable context 要和 validation、design constraints、人工专家一起工作，而不是单飞。

## Case 2：EPAM / Spec Kit 探索 28 万行 brownfield 门户

- 来源：
  https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase
- 日期：
  `2026-03-11`
- 分层：
  `B1 + B2`
- 组织前提：
  `O1=强 O2=强 O3=强 O4=中 O5=强`
- 关键事实：
  - `280,000` 行代码
  - `80%` 结构化工作自动化
  - 正常应预期 `20%-40%` refinement
  - 若无中间 review，累计质量可掉到约 `33%`
  - agent 仍会错过已有可复用模块
- 主要支持：
  `H2 H3 H4 H5 H6`
- 关键 confounders：
  - 方法学成熟
  - human review 强
  - 自家实践，缺外部验证
- 评分：
  `S1=2 S2=1 S3=2 S4=2 S5=2 => 9/10, B`

### 扩展内容摘录

- 这篇文章有价值的地方在于它不是“AI 很神”的成功学，而是把适用边界写得非常明白：
  - 这套流程更像 collaboration，不像 delegation
  - feature integration 才是 brownfield 真问题，不是孤立生成新代码
- 具体 testing ground 也很有参考价值：
  - 生产运行超过一年半
  - `280,000` LOC
  - `10` active developers
  - 选的测试 feature 还涉及 UI、邮件、附件和 Amplitude 集成
- 文中最该复用的失败提醒有两个：
  - `0.8^5 = 0.33` 的 cumulative quality 问题
  - review fatigue：AI 生成的 markdown 读起来像对的，但审起来很耗心智
- 这实际上把 `H4` 的失败模式讲得比很多“失败复盘”还清楚。

## Case 3：REI / 联邦奖项管理遗留系统升级

- 来源：
  https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/
- 日期：
  `2025-11-20`
- 分层：
  `B1 + B2 + B3`
- 组织前提：
  `O1=中 O2=中 O3=强 O4=中 O5=中`
- 关键事实：
  - 复杂 legacy award management system
  - `5–7` extra story points / sprint / team
  - `40–60%` 更快 unit tests
  - `60–80%` 更少 documentation effort
  - 作者单独强调 trust、repository indexing、structured workflows 仍是主要挑战
- 主要支持：
  `H1 H5`
- 主要提醒：
  `H6`
- 关键 confounders：
  - 合规治理极强
  - AI adoption 范围比 durable context 更宽
  - 代码 review / provenance / audit logs 同时起作用
- 评分：
  `S1=2 S2=1 S3=2 S4=0 S5=2 => 7/10, B`

### 扩展内容摘录

- 这篇材料最值钱的不只是给了 story points 和测试/文档效率数字，而是把“regulated brownfield” 的约束说得很清楚。
- 文中明确把 AI adoption 放在：
  - FedRAMP / SOC2 约束
  - provenance tracking
  - audit logs
  - strict review
  的框架里看。
- 它同时点了一个很关键的后续议题：
  repository indexing 与 structured workflows 还是主要挑战，这直接连到 `H3`。
- 所以这个案例不适合被解释成“知识层自己赢了”，更适合被解释成：
  在强监管遗留系统里，AI 的收益往往是 context、validation、governance 一起出现。

## Case 4：Guru Prasad / Brownfield 效率矩阵

- 来源：
  https://medium.com/%40guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a
- 日期：
  `2025-10-09`
- 分层：
  `B4`
- 组织前提：
  `O1=中 O2=强 O3=中 O4=强 O5=强`
- 关键事实：
  - 同组织、同工具下，payment platform 仅 `10–20%` 提升，甚至负收益
  - 有 `copilot-instructions.md`、pattern docs、incident context 后，可达 `150–250%`
  - 对复杂 brownfield 迁移，AI 仍需 architect-defined approach
- 主要支持：
  `H1 H2 H3 H5`
- 主要提醒：
  `H6`
- 关键 confounders：
  - 数据来自团队内部
  - 架构决策先由资深工程师完成
- 评分：
  `S1=1 S2=2 S3=2 S4=1 S5=1 => 7/10, B`

### 扩展内容摘录

- 这篇文章的价值非常直接，因为它把同一组织里“为什么收益差这么大”讲成了可操作矩阵。
- 其中最值得复用的是 Quadrant 3 / Quadrant 4 的拆法：
  - `Q3`：simple tasks on brownfield，最该优先建设上下文
  - `Q4`：complex tasks on brownfield，AI 仍是 implementation assistant，不是 strategy owner
- 作者给了一个非常具体的例子：
  checkout API 的 rate limiting，如果没有租户级限流、Redis backend、特定 header、bypass logic、degradation policy 这些隐藏上下文，AI 会给出“教材答案”，然后把生产系统搞坏。
- 但一旦这些约束进了 `copilot-instructions.md` 和相关模式文档，任务就能从数小时降到几十分钟。
- 这类内容很适合后续压进 Phase 3 的任务矩阵里。

## Case 5：SalesRabbit / 并购后多语言遗留代码库

- 来源：
  https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition
- 日期：
  `2025-06-05`
- 分层：
  `B2 + B4`
- 组织前提：
  `O1=弱 O2=中 O3=强 O4=中 O5=中`
- 关键事实：
  - 并购后遗留代码库横跨多语言
  - 原先 AI 写码工具引入了很多 bug
  - 通过 PR-stage AI review / governance，defect 下降至少 `30%`
  - 更快判断 inherited codebase 质量
- 主要支持：
  `H4 H6`
- 关键 confounders：
  - vendor-hosted customer story
  - 价值核心更像 validation，而不是 durable context
- 评分：
  `S1=2 S2=0 S3=2 S4=1 S5=2 => 7/10, B`

### 扩展内容摘录

- 这个案例的重点不是 durable context，而是：
  当团队已经在用 Copilot 等写码工具时，如果缺少后端 validation / review layer，质量会先恶化。
- 并购后代码库跨 `PHP / C# / Elixir / Python / C`，这里的核心难点其实是 inherited code quality visibility。
- 文中 CTO 的行为路径也很有参考价值：
  - 先发现 acquisitions 后 inherited codebase 评估困难
  - 再发现 AI coding tools 让 junior engineers 引入很多 bug
  - 最后改从 PR-stage review / governance 下手
- 这对 `H6` 的帮助非常大，因为它明确告诉我们：
  某些“AI adoption 成功”样本的主贡献项可能根本不是知识层，而是质量门禁。

## Case 6：HackAfterDark / 旧单体到 Go 重构

- 来源：
  https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/
- 日期：
  `2026-02-28`
- 分层：
  `B1 + B2`
- 组织前提：
  `O1=中 O2=强 O3=强 O4=强 O5=强`
- 关键事实：
  - 强调 hierarchical `AGENTS.md`
  - 强调 reference isolation、MCP、tests、human oversight
  - 直接指出 refactoring 比 greenfield 更吃 token
  - 结果描述偏定性：速度明显提升，但没有严格对照
- 主要支持：
  `H2 H3 H5`
- 主要提醒：
  `H6`
- 关键 confounders：
  - 个人方法学与自建工具能力很强
  - 语言选择与工具链本身也贡献大量收益
- 评分：
  `S1=1 S2=2 S3=1 S4=1 S5=1 => 6/10, B`

### 扩展内容摘录

- 这篇文章的价值在于它把 refactor 场景讲成了 context management 问题，而不是单纯 code generation 问题。
- 有三个特别值得复用的实践点：
  - `reference isolation`：把旧实现隔离成可供 agent 参考的对照层
  - hierarchical `AGENTS.md`：用根规则 + 子目录规则局部化上下文
  - tests + human oversight：把人类架构师放在最终 fiduciary 位置
- 文中还明确指出 refactoring 比 greenfield 更贵，因为 context window 一直要背着 legacy weight。
- 另外一条对后续也有价值：
  太多 skill / MCP / tools 会形成 ambiguity debt，导致 agent 选错工具或浪费 token。

## 当前可复用结论

- 当前最稳的复用判断是：
  `brownfield` 真正高频起作用的，不是单一 `wiki`，而是带 guardrails 与 validation 的 stack
- 当前最需要继续追的空白是：
  - 非咨询公司、非 vendor-hosted 的企业内部复盘
  - 中断恢复 / 跨会话接力
  - 明确失败和回滚样本
