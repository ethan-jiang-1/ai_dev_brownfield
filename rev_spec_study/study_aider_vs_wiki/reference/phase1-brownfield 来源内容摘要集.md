# phase1-brownfield 来源内容摘要集

> 状态：执行中
> 对应阶段：`round3 / Phase 1`
> 作用：把 Phase 1 已检索到的重要外部来源，转写成与本研究直接相关的本地摘要，避免后续必须重新联网回看

## 时间窗口说明

- `round3` 核心证据默认只保留 `2025-06-01` 之后
- `2026` 年材料优先级最高
- 更早材料保留在这里时，会显式标成“历史背景”

## 说明

- 这里不是全文备份
- 这里是“与本研究有关的本地内容抓取”
- 默认只保留：
  - 场景
  - 方法
  - 收益
  - 限制
  - 与 `H1-H6` 的关系

## 1. Thoughtworks Technology Radar / Using GenAI to understand legacy codebases

- 来源：
  https://www.thoughtworks.com/radar/techniques/using-genai-to-understand-legacy-codebases
- 本地摘要：
  - Thoughtworks 把“用 GenAI 理解 legacy codebases”放到 `Adopt`，说明在其客户与项目经验中，这已经不是实验性技巧。
  - 文章强调的不是“AI 替代工程师”，而是让逆向工程、代码理解、可视化和高层解释变得可行。
  - 它把 `legacy understanding` 明确提升成一类工程活动，而不是现代化之前的纯人工前置成本。
- 和本研究直接相关的点：
  - 支持 `H1`：大遗留系统的理解成本是真问题。
  - 支持 `H2/H3`：起作用的是系统级理解增强，不是单 prompt。
  - 对 Phase 1 的意义主要是“跨客户 Adopt 信号”，不是单个案例明细。

## 2. Martin Fowler / Thoughtworks / Legacy Modernization meets GenAI

- 来源：
  https://martinfowler.com/articles/legacy-modernization-gen-ai.html
- 当前定位：
  历史背景；不参与 `round3 / Phase 1` 核心判分
- 本地摘要：
  - 案例核心是 `COBOL / IDMS` 遗留系统逆向工程。
  - 团队把遗留系统抽成知识图谱，再把代码、文档、AI 生成解释和流程图接到图节点上，形成可问答的系统理解层。
  - 文中估算 `10,000` 行代码的逆向工程从 `6` 周降到 `2` 周。
  - 更大价值不只是速度，而是把 BA 和 SME 从反复解释底层代码中解放出来。
- 和本研究直接相关的点：
  - 支持 `H1`：只靠导航层不够，特别是在业务知识重、代码表达弱的系统里。
  - 支持 `H2`：有效单位是图谱 + 文档 + 问答 + domain language，不是单工具。
  - 支持 `H3`：知识层不是静态说明书，而是可链接、可问答、可持续扩展的结构。
  - 也提醒 `H6`：SME、方法学、咨询经验贡献很大。

## 3. Thoughtworks / Legacy modernization in the age of AI

- 来源：
  https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai
- 本地摘要：
  - 核心样本是老旧 Angular `v2.2` 仪表盘改造。
  - 原团队无法联系，文档和环境都不完整，初始估算至少 `6` 个月。
  - 团队先让 Claude Code 理解旧系统，再生成静态 HTML 重建 UI 认知，然后逐步重写。
  - 上线时间缩到 `6` 周，工作量约为原估算的 `20%`。
  - 真正稳定产出的关键不是“AI 自己写”，而是文档、现有代码、自动化测试、accessibility、clean-code 指南等 guardrails。
- 和本研究直接相关的点：
  - 强支持 `H3`：durable context 要和验证/约束一起工作。
  - 支持 `H5`：最佳路径是 stack，不是“自由探索”。
  - 强提醒 `H6`：资深前端专家与人工测试是不可忽略贡献项。

## 4. EPAM / How to Use Spec-Driven Development to Explore Legacy Codebases

- 来源：
  https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase
- 本地摘要：
  - 场景是 `280,000` 行、`10` 名开发者维护的企业门户。
  - 使用 `constitution / spec / plan / tasks` 等文件化工件，先把架构图转成文本技术说明，再进入 AI-assisted planning。
  - across phases 约 `80%` 结构化工作可以自动化，但最终结果通常还需要 `20%-40%` refinement。
  - 如果没有中间 review，累计质量可能掉到约 `33%`。
  - AI 在 brownfield 里更像 collaborator，不像 autonomous delegate。
- 和本研究直接相关的点：
  - 强支持 `H2`：有效单位是 spec/plan/tasks/review stack。
  - 强支持 `H4`：无验证回路会快速退化。
  - 强支持 `H6`：human review fatigue 和 engineering discipline 是关键变量。

## 5. REI Systems / Coding in the Age of AI

- 来源：
  https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/
- 本地摘要：
  - 场景是受监管的联邦奖项管理遗留系统。
  - REI 把 AI 用在代码生成、重构、测试和文档，但同时强调 provenance、audit logs、security/compliance。
  - 文中给出一些收益指标：
    - 每个 team / sprint 多 `5–7` story points
    - 单测速度提升 `40–60%`
    - 文档工作减少 `60–80%`
  - 同时作者直接指出 trust、repository indexing、structured workflows 仍是主要障碍。
- 和本研究直接相关的点：
  - 支持 `H1`：复杂 legacy maintenance 成本高。
  - 更强地支持 `H6`：这里的可见收益更像 governance + validation + automation 的混合效果。
  - 对 `H2/H3` 的支持较弱，因为 durable context 本体描述不够细。

## 6. Guru Prasad / The AI Effectiveness Matrix

- 来源：
  https://medium.com/%40guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a
- 本地摘要：
  - 作者基于 `40+` 开发者、`3` 个月内部实践，做了 greenfield / brownfield × simple / complex 的四象限。
  - 对 simple brownfield，没有上下文时仅 `0–30%` 提升，甚至会负收益。
  - 但在把 `copilot-instructions.md`、pattern docs、incident context、integration requirements 等上下文补进来后，示例任务可以达到 `150–250%` 提升。
  - 对 complex brownfield，AI 仍无法负责迁移策略或系统设计，只能在架构师先定路径后协助实现。
- 和本研究直接相关的点：
  - 强支持 `H1/H2/H3`。
  - 强支持 `H5`：复杂大山工程仍然需要架构师定边界。
  - 强提醒 `H6`：上下文收益往往和人类架构决策一起出现。

## 7. CodeRabbit / Tackling a legacy codebase and high defect rate after an acquisition

- 来源：
  https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition
- 本地摘要：
  - 背景是并购后接手多语言遗留代码库，覆盖 `PHP / C# / Elixir / Python / C`。
  - 团队发现 inherited codebase 难评估，review 很慢，而 AI coding tools 还让 junior engineers 引入更多 bug。
  - 解决点不是知识层，而是 PR-stage AI review / bug detection / style governance。
  - 文中称 defect escape rate 至少下降 `30%`，部署速度提升 `25%`。
- 和本研究直接相关的点：
  - 这是一个强 `H6` 样本：收益主要来自 validation / governance，不是 durable context 本身。
  - 也支持 `H4`：没有验证层时，AI 很容易放大质量问题。

## 8. HackAfterDark / Refactoring the Monolith

- 来源：
  https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/
- 本地摘要：
  - 场景是旧单体向 Go 迁移的 modernization。
  - 作者把问题定义成 context management，而不是简单代码生成。
  - 关键做法包括：
    - `reference isolation`
    - hierarchical `AGENTS.md`
    - MCP / Context Sherpa
    - tests + human oversight
  - 作者明确指出 refactoring 比 greenfield 更消耗上下文，因为必须背着 legacy weight。
  - 还提醒过多 tools / skills / MCP 会带来 ambiguity debt。
- 和本研究直接相关的点：
  - 支持 `H2/H3`：起作用的是分层 context stack。
  - 支持 `H5`：适合大型 modernization，但门槛不低。
  - 强提醒 `H6`：human architects 和 tests 仍然是最终兜底。

## 9. Andrea Schiona / Brownfield Multi-Repo with AI Agents

- 来源：
  https://medium.com/%40andrea.schiona/from-chaos-to-clarity-how-we-transformed-a-brownfield-multi-repo-project-with-ai-agents-f75c2d26511d
- 本地摘要：
  - 当前主要基于搜索摘要保留。
  - 场景明确是 `brownfield multi-repo`。
  - 作者选择本地 workspace 聚合多个 repo，而不是为了 AI 强行迁到 monorepo。
  - specs/docs 放进独立 `spec` repo，保持版本化与 review 流程。
  - 工作流是 `spec -> plan -> tasks -> implementation`。
- 和本研究直接相关的点：
  - 这很像 `B2` 多仓 brownfield 的直接样本。
  - 如果后续拿到更完整正文，可能是 Phase 1 / Phase 3 的高价值补样。

## 10. InfoQ / Refreshing Stale Code Intelligence

- 来源：
  https://www.infoq.com/news/2026/03/stale-code-intelligence/
- 本地摘要：
  - 文章主题是“代码库在变，模型和既有代码情报会变 stale”。
  - 核心问题不是模型能力不足，而是 repository-specific knowledge 会过期。
  - 这类材料更像机制解释，不是单个 brownfield 复盘。
- 和本研究直接相关的点：
  - 强服务 `H3/H4`。
  - 适合在 Phase 2 写“无更新回路 -> 陈旧化 -> 污染层”时调用。

## 11. Kasava / Everything as Code Monorepo

- 来源：
  https://www.kasava.dev/blog/everything-as-code-monorepo
- 本地摘要：
  - 作者在 monorepo 的主目录下放 `CLAUDE.md`。
  - 文件里记录 stack、commands、architecture decisions、patterns，直接服务 AI coding assistants。
  - 更像“context-as-code” 实践，而不是 legacy modernization 复盘。
- 和本研究直接相关的点：
  - 间接支持 `P3/P4`。
  - 当前不够 brownfield，只作为边界样本保留。
