# phase1-brownfield 候选来源池与待复审清单

> 状态：执行中
> 对应阶段：`round3 / Phase 1`
> 作用：收纳已检索但暂未正式升格进 `22-brownfield 第三方公开案例证据表.md` 的来源，避免重复搜索，也为 Phase 2 / Phase 3 预留线索

## 一、使用说明

这里的来源分三类：

- `高优先候选`：已经比较像目标材料，只是还没完全提炼
- `待复审`：有价值，但更适合后续 phase 或需要更强交叉验证
- `明确排除/低优先`：已经看过，暂不适合当前主线

## 二、高优先候选

### 1. Andrea Schiona / Brownfield Multi-Repo + AI Agents + SpecKit

- 来源：
  https://medium.com/%40andrea.schiona/from-chaos-to-clarity-how-we-transformed-a-brownfield-multi-repo-project-with-ai-agents-f75c2d26511d
- 当前状态：
  原文访问受限，但搜索摘要信息量足够高，值得保留
- 从检索摘要可确认的点：
  - 场景明确是 `brownfield multi-repo`
  - 作者明确拒绝“为让 AI 获得上下文而强行迁 monorepo”
  - 采用本地 workspace 聚合多个 repo，让 agent 跨前后端与 shared components 统一推理
  - specs/docs 放在单独 `spec` repo，强调独立版本化、review workflow 与治理
  - 采用 `spec -> plan -> tasks -> implementation` 流程
- 可能用途：
  - Phase 1：作为 `B2` 多仓 brownfield 的直接样本
  - Phase 3：作为跨 repo 任务型证据
- 为什么还没正式升格进主稿：
  - 目前主要依赖搜索摘要，缺少全文级核对
  - 量化结果较弱

### 2. InfoQ / Refreshing Stale Code Intelligence

- 来源：
  https://www.infoq.com/news/2026/03/stale-code-intelligence/
- 当前状态：
  适合作为 `Phase 2 / Phase 3` 的结构性论据
- 从检索摘要可确认的点：
  - 主题直指“模型 stale，而代码库是活的”
  - 强调模型缺少 repository-specific knowledge
  - 更像在解释为什么必须持续刷新仓库级知识，而不是只靠通用模型
- 可能用途：
  - Phase 2：解释无更新回路时为什么 durable context 会陈旧化
  - Phase 3：解释任务型差异为何会在活跃仓库里放大
- 为什么还没正式升格进主稿：
  - 这更像机制证据，不是完整案例复盘
  - 当前更适合服务 `H3/H4`

### 3. Kasava / Everything as Code Monorepo

- 来源：
  https://www.kasava.dev/blog/everything-as-code-monorepo
- 当前状态：
  可作为 repo-local `CLAUDE.md` 分层实践的边界样本
- 从检索摘要可确认的点：
  - 每个主目录放 `CLAUDE.md`
  - 明确面向 AI coding assistants 读取这些文件
  - 内容包括 stack、命令、架构决策、通用模式
- 可能用途：
  - 作为 `P3/P4` 的补充例子
  - 或 Phase 3 中“目录级作用域控制”的边界样本
- 为什么还没正式升格进主稿：
  - 更像 intentional monorepo 运营，不够 brownfield
  - 对当前主线支持偏间接

## 三、待复审

### 1. Thoughtworks Technology Radar / Using GenAI to understand legacy codebases

- 来源：
  https://www.thoughtworks.com/radar/techniques/using-genai-to-understand-legacy-codebases
- 当前状态：
  已在主稿来源里引用，但更适合作为“雷达级 Adopt 信号”保留在 reference
- 当前用途：
  给 `Case 1` 提供“这不是单点实验，而是跨客户 Adopt 信号”的背书
- 后续用途：
  可在总稿里补“为什么这类做法从 fringe 进入 adopt 区”

### 2. REI / AI adoption in regulated legacy delivery

- 来源：
  https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/
- 当前状态：
  已进主稿，但还可以继续拆
- 后续可再拆的方向：
  - 合规 / provenance / audit log 在 `brownfield` 中是否比知识层更关键
  - 何时 validation discipline 才是主贡献项

### 3. HackAfterDark / Legacy modernization with AI agents

- 来源：
  https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/
- 当前状态：
  已进主稿，但后续还可继续挖
- 后续可再拆的方向：
  - 分层 `AGENTS.md` 对大规模 refactor 的作用边界
  - 为什么 refactoring 比 greenfield 更吃 token 与 guardrails

## 四、明确排除 / 低优先

### 1. ReposLens 产品页

- 来源：
  https://reposlens.com/en
- 排除原因：
  - 更像产品营销页
  - 缺少明确 `brownfield` 第三方复盘
  - 适合做市场扫描，不适合做当前阶段主证据

### 2. Graia 平台页

- 来源：
  https://www.graia.ai/platform
- 排除原因：
  - 不是代码工程 `brownfield`
  - 属于企业 AI 平台营销

### 3. AIRA 酒店案例

- 来源：
  https://aira.fr/case-study/from-chaos-to-clarity-real-time-hotel-decisions/
- 排除原因：
  - 不是 software engineering `brownfield`
  - 不能直接支持当前研究主问题

## 五、当前下一步建议

这份候选池下一步最值得继续推进的，不是继续无差别加来源，而是：

1. 想办法把 Andrea Schiona 这类 `brownfield multi-repo` 文章拿到更完整正文或交叉来源。
2. 把 `InfoQ stale code intelligence` 提前挂到 Phase 2 的失败模式材料池。
3. 继续优先找“非咨询公司、非 vendor-hosted、且明确发生在大仓/遗留系统”的工程复盘。
