# OpenSpec 增量隔离在混沌遗留库中的实战

> **自包含深挖**：对应 `digested_spec/03-OpenSpec变更隔离与Spec-Delta.md`。本篇不再复述 OpenSpec 的基本架构和 Spec Delta 定义，而是深挖：**在完全没有规范、充满隐式耦合的混沌遗留代码库中，OpenSpec 的物理隔离和增量覆盖如何真正落地？** 用一手证据回答五个问题：冷启动策略、Delta 冲突处理、Git 版本控制集成、Repomix/MCP 切片策略、以及归档历史在运维排障中的价值。

---

## 一、从零 Spec 到渐进覆盖：冷启动的三条路径

遗留代码库面对 OpenSpec 的第一个问题是：`openspec/specs/` 目录里**什么都没有**。没有规范，没有行为文档，唯一的「规范」是代码本身——而且可能是几十年积累的、无人完全理解的代码。

### 1.1 官方推荐：增量覆盖（Incremental Approach）

intent-driven.dev 在 2026 年 3 月的棕地专文中明确给出了 OpenSpec 项目核心贡献者的立场：

> In practice, AI-generated specs are often inaccurate. The model doesn't fully capture the original developer's intent or the subtle nuances embedded in the code. The result is a spec that looks plausible on the surface but diverges from reality. **This can't be trusted as a foundation for future development.**

这一判断直接否定了「用 AI 一次性逆向生成全库 spec」的路线。其论证引用了 Michael Feathers 在 *Working Effectively with Legacy Code* 中对 TDD 棕地策略的类比：

> When dealing with legacy code which does not have tests, should we start by writing all the tests first? That is not practical. The approach taken is largely to **cover the area of code change** with tests to first establish current behavior (characterization tests).

同理，OpenSpec 的棕地冷启动应走**增量路径**：不尝试描述整个系统，而是在每次变更前为涉及的领域编写局部 spec。

> 参见：[blog-intentdriven-openspec-brownfield-incremental.md](../reference/blog-intentdriven-openspec-brownfield-incremental.md)

**具体工作流**：

1. **`/opsx:explore`**——在写任何 spec 前先探索代码库，理解现有实现
2. **审查探索输出**——确认 AI 对现有行为的理解是否准确
3. **`/opsx:continue`**——逐个生成 proposal、spec、design、tasks，每个工件单独审查

这条路径的关键洞察是**复利效应**：

> Each change leaves behind a spec that covers its slice of the system. As spec density grows in frequently touched areas, those sections start to behave like greenfield zones. The coverage builds naturally where it matters most.

### 1.2 社区探索：opsx-discovery 基线引导

对于有紧迫需求（例如审计合规或团队大规模上线 AI 编码）的遗留项目，纯增量方式可能太慢。GitHub Issue #690 中，用户 kleysonr 提出了 `opsx-discovery` 方案：

> I would like to use the openspecs to evolve legacy codes. The idea would be to **bootstrap some specs files beforehand** to be used as input in a new opsx-explore / opsx-new call.

该方案创建了一个自定义 `discovery` schema，产出两个工件：
- **system-spec**：系统概览（业务上下文、技术栈、架构模式）
- **domain-map**：领域边界图（含 Mermaid 图支持，多技术栈分析指令）

社区分析给出了三种将 discovery 输出接入 OpenSpec 主流程的路径：

| 路径 | 做法 | 优势 | 局限 |
|------|------|------|------|
| **Option A: 两阶段** | 先跑 discovery 生成上下文文件，手动移到 specs/ 或通过 `config.yaml` context 注入 | 最简单，不依赖自定义 schema 支持 | 手动步骤多，不自动化 |
| **Option B: 匹配 spec 目录** | 修改 schema 的 `generates` 路径为 `specs/system/spec.md` | archive/sync 自动工作 | 产出格式可能不符合 OpenSpec 验证器的硬编码预期（Issue #666） |
| **Option C: config.yaml 注入** | 将 discovery 结果写入 `config.yaml` 的 `context` 字段 | 不修改 specs 目录结构 | 上下文注入是文本级的，缺乏结构化验证 |

**关键障碍**：Issue #666——OpenSpec 的 Markdown 解析器硬编码了 `## Requirements`、`### Requirement:`、`#### Scenario:` 格式。自定义 schema 的非标准输出会被验证器拒绝。这是 discovery 方案的最大拦路虎。

> 参见：[community-openspec-brownfield-cold-start-issues.md](../reference/community-openspec-brownfield-cold-start-issues.md)

### 1.3 第三方工具：spec-gen 自动化逆向

spec-gen（clay-good/spec-gen，71 stars）试图自动化逆向生成 OpenSpec 规范：

- **静态分析**：跨语言依赖图构建（TypeScript、Python、Go、Rust、Java 等）
- **LLM 驱动生成**：提取业务逻辑，产出标准 OpenSpec 格式
- **Drift 检测**：监控 specs 与代码的偏离
- **MCP 服务器**：语义搜索辅助代码导航

然而，需要警惕 intent-driven.dev 的核心警告：逆向生成的 spec 是**派生工件**（derived artifact），其可靠性取决于 AI 对原始开发者意图的推断能力——在隐式耦合密布的遗留系统中，这一推断往往不可靠。

> 参见：[tool-spec-gen-reverse-engineer-openspec.md](../reference/tool-spec-gen-reverse-engineer-openspec.md)

### 1.4 OpenSpec 核心团队的规划方向

Issue #724 中，OpenSpec collaborator alfred-openspec 提出了新建 `opsx:discover` 技能的方案，作为第 11 个内置工作流模块。其来源是一个真实的 15 人团队滚动推广场景：

> For team members who prefer to implement features manually with minimal AI assistance, is it possible to generate the specifications and documentation after the code is written?

推荐的实现方案（Option A）会在 `src/core/templates/workflows/discover.ts` 中添加新的工作流，复用 `onboard.ts` 已有的代码库扫描模式。但**关键设计约束**是：逆向生成的 specs 必须捕获**行为契约**（externally observable behavior），而非实现细节——实现细节属于 `design.md`。

### 1.5 冷启动决策框架

综合以上路径，棕地团队应根据紧迫性和系统规模选择：

```
团队刚接触 SDD，无紧迫需求？
  → 增量路径：每次变更前写局部 spec，让覆盖率自然增长
     ↓
团队需要快速建立全局概览（审计/合规/新人上手）？
  → 两步走：先用 Repomix + /opsx:explore 生成非正式基线文档
    （project.md + 领域概览），再逐步转化为正式 specs
     ↓
团队有工程化自动化能力且愿意承受误差？
  → 使用 spec-gen 或自定义 discovery schema 自动生成初始 specs
    但必须逐模块人工审查，确认行为契约的准确性
     ↓
所有路径的共同前提：
  不要信任 AI 生成的 specs 作为绝对真相
  specs/ 中的每一条 Requirement 和 Scenario 都需要人类确认
```

---

## 二、Spec Delta 冲突处理：并行变更的合并语义

### 2.1 问题的本质

在棕地项目中，多个团队同时修改同一业务域是常态。例如：

- Team A 在 `changes/add-oauth/` 中为 auth 模块添加 OAuth 支持
- Team B 在 `changes/add-jwt/` 中为同一 auth 模块修改 Token 处理

两个 changes 都产生了指向 `specs/auth/spec.md` 的 Spec Delta。当其中一个先 archive，另一个的 Delta 基准就过时了。

### 2.2 OpenSpec 的冲突检测机制

Bulk Archive 技能通过构建 **capability → changes 映射** 来检测冲突：

```
auth → [add-oauth, add-jwt]    ← CONFLICT（2+ 个 changes 触及同一 capability）
api  → [add-graphql]           ← OK（仅 1 个 change）
```

这是一个纯文件系统级的检测——只要两个 changes 的 `specs/` 子目录中出现同名的 capability 目录，就标记为冲突。

> 参见：[community-openspec-bulk-archive-conflict-resolution.md](../reference/community-openspec-bulk-archive-conflict-resolution.md)

### 2.3 冲突解决策略：Agent 驱动的实现检查

OpenSpec 的冲突解决**不是纯 spec 层面的文本合并**，而是一个 **Agent 驱动的代码库调查过程**：

**Step 1**：读取冲突双方的 delta specs，理解各自声称添加/修改/删除了什么

**Step 2**：搜索代码库，寻找各 delta 声称的行为是否已实际实现

**Step 3**：根据实现证据决定合并策略：

| 情况 | 策略 |
|------|------|
| 仅一方已实现 | 同步该方的 specs，另一方的 delta 保留在 archive 但不合并 |
| 双方均已实现 | 按时间顺序应用——先旧后新，新覆盖旧 |
| 均未实现 | 跳过 spec 同步，警告用户 |

**示例**：

```
Conflict: specs/auth/spec.md touched by [add-oauth, add-jwt]

Checking add-oauth:
- Delta adds "OAuth Provider Integration" requirement
- Searching codebase... found src/auth/oauth.ts implementing OAuth flow ✓

Checking add-jwt:
- Delta adds "JWT Token Handling" requirement
- Searching codebase... no JWT implementation found ✗

Resolution: Only add-oauth is implemented. Will sync add-oauth specs only.
```

### 2.4 Archive 合并的语言转换问题

Issue #678 揭示了一个容易被忽视的语义问题：Delta specs 中的**变更导向语言**在合并到主 specs 后会变得不合理。

**问题示例**：

| Delta 中的描述（描述「变了什么」） | 合并后的 specs 应该变成（描述「是什么」） |
|---|---|
| `AND no "Monte Carlo" tab exists` | `THEN the tab navigation shows exactly 3 tabs: "Portfolio", "Simulate", and "Compare"` |
| `THEN the API receives the same Portfolio JSON structure as before` | `THEN the API receives a single Portfolio JSON containing both portfolio data and simulation assumptions` |
| `AND no backend API changes are required` | （应删除——这只在变更上下文中有意义） |

用户 marvingreenberg 发现此问题后手动修复了 specs，并提出在 `/opsx:sync` 技能提示词中添加语言转换指引：

> When writing content to main specs, **rewrite any change-oriented or evolutionary language** from the delta to describe the current system state. Delta specs describe what CHANGED — main specs describe what IS.

**架构上的关键发现**：OpenSpec 存在两条独立的 sync 路径——agent 驱动同步（LLM 读取 delta 并编辑主 specs，可做语义转换）和程序化同步（`openspec archive` CLI，纯结构性块操作，**无法**做语义转换）。这意味着使用 CLI 归档的团队可能需要额外的人工语言清理步骤。

### 2.5 标签场景的严格验证

Issue #847 提出了另一个合并正确性问题：当 delta 中的 `#### Scenario: Foo (MODIFIED)` 在主 spec 中找不到匹配项时，当前行为是**静默创建新场景**——这隐藏了 delta 中的笔误，导致 specs 与实际意图脱节。

修复建议是：只有**无标签**的 Scenario 才能作为新场景追加；标签为 MODIFIED 或 REMOVED 但找不到匹配的应抛出显式错误。

### 2.6 棕地场景的特殊挑战

在混沌遗留库中，冲突问题比绿地项目更加严峻：

1. **隐式耦合**：两个看似无关的 changes 可能通过共享的全局状态、数据库表或消息队列产生实际冲突，但因为它们没有触及同一 capability 目录，OpenSpec 的冲突检测**不会报警**
2. **Agent 搜索的局限**：当冲突解决依赖 AI 搜索代码库来判断「是否已实现」时，在高度耦合的遗留系统中，AI 可能无法正确判断——因为实现可能散布在多个模块中，通过间接调用链完成
3. **缓解策略**：
   - 在 `project.md` 中明确声明模块间的关键依赖关系
   - 将共享基础设施（数据库 schema、消息格式）也纳入 specs/ 管理
   - Archive 后运行全局一致性检查（人工或 CI 自动化）

---

## 三、与版本控制集成：openspec/ 在 Git 分支策略中的位置

### 3.1 核心原则：specs/ 是 Main 的真相

OpenSpec 的 Git 集成遵循一个核心原则：`openspec/specs/` 是 main 分支上的 **Source of Truth**。所有 propose 操作应在 main 上进行，所有 archive 操作应在 merge 回 main 后进行。

intent-driven.dev 2026 年 4 月的博文明确阐述了这一原则：

> Always run `/opsx:propose` on the main branch, never inside a worktree branch. OpenSpec's proposal step analyses your active changes alongside the source-of-truth specifications to detect conflicts and gaps. If you propose from a worktree branch, **OpenSpec only sees that branch's delta** — it loses visibility into other in-flight changes and the authoritative specs on main.

> 参见：[blog-openspec-git-worktrees-parallel.md](../reference/blog-openspec-git-worktrees-parallel.md)

### 3.2 两种 Git 集成模式

#### 模式一：Feature Branch 模式

```
main ─── propose ──┬── feature/add-oauth ── apply ── verify ── PR ── merge ── archive
                   │
                   └── feature/add-jwt ── apply ── verify ── PR ── merge ── archive
```

这是最传统的模式。GitHub Issue #332 提议 OpenSpec 自动创建 feature branch，但截至 2026 年 4 月仍在讨论中。Tabish Bidiwale 回应正在重做核心内部机制。

社区讨论中出现了分歧：
- **@BretJohnson**：建议用变更名称的 kebab-case 作为分支名（如 `add-oauth`），仅在名称冲突时加数字后缀
- **@askpatrickw**：反对自动创建分支，倾向 Git WorkTree 方案
- **@c4jquick**：引用 Ralph 的简单分支策略作为替代——每次迭代提交带描述性 commit message，但从不自动合并回 main

#### 模式二：Git WorkTree 并行模式

```
main (propose A, propose B)
  ├── worktree/A ── apply ── verify
  ├── worktree/B ── apply ── verify
  │
  ├── merge A back to main ── archive A
  └── merge B back to main ── archive B (or bulk-archive A+B)
```

WorkTree 模式的关键规则：

1. **Propose 在 main**：确保全局可见性
2. **Apply 在隔离 WorkTree**：物理隔离实现
3. **先 Merge 再 Archive**：避免在不完整视图上同步 specs
4. **密集提交**：每个逻辑边界都是恢复点

> More commits means more recovery points. If a SubAgent session goes wrong mid-apply, a dense commit history gives you a clean point to resume from rather than starting over.

### 3.3 PR 审查中同时审 Spec Delta

OpenSpec 的文件系统架构天然支持在 PR 中同时审查代码和 spec：

> When submitting PRs, reviewers see not just code (diff) but also proposal.md and specs/ under changes/. This lets reviewers **first judge "whether intent is correct" before seeing "whether implementation is correct."**

**实际操作建议**：

1. PR 模板中增加「Spec Delta 审查」检查项
2. 要求 reviewer 先看 `changes/<name>/proposal.md` 和 `changes/<name>/specs/` 再看代码 diff
3. CI 中加入 `openspec validate <change-name>` 作为门禁

### 3.4 棕地特有的 Git 集成问题

**问题一：Archive 时的 Git 历史丢失**

Issue #709 揭示了一个运维痛点：`openspec archive` 使用文件系统级的 `fs.rename`/`mv` 而非 `git mv`，导致归档时 Git 历史丢失。在 PR 中会看到不必要的文件移动变更，回溯时无法用 `git log --follow` 追踪。

**问题二：遗留系统的多仓问题**

大型遗留系统通常是多仓（polyrepo）架构。`openspec/` 目录放在哪个仓？如果跨仓变更需要协调 specs，OpenSpec 当前的单仓假设就成为瓶颈。

**缓解方案**：
- 考虑在「主服务仓」中放置 `openspec/`，其他仓通过 `config.yaml` 或 `project.md` 引用
- 对于需要强协调的跨仓变更，先在主仓的 `changes/` 中完成 spec 设计，再在各仓独立 apply

---

## 四、大规模遗留上的 Repomix/MCP 切片策略

### 4.1 核心问题：AI 看不到的代码等于不存在

遗留系统动辄数十万甚至数百万行代码，远超 AI 的上下文窗口（通常 130K–200K Token）。如果 AI 在 propose 或 apply 阶段「看不到」关键的遗留代码，它产生的 spec 和实现就可能与现实脱节——在棕地场景中，这比绿地更危险，因为「看不到的代码」中可能隐藏着关键的业务规则或隐式依赖。

### 4.2 Repomix 的切片能力

Repomix MCP 提供了灵活的切片机制：

**按目录/模块切片**（最常用）：
```json
{
  "directory": "/path/to/legacy-project",
  "includePatterns": "src/auth/**,src/payment/**",
  "ignorePatterns": "**/*.test.js,node_modules/,dist/"
}
```

**压缩模式用于全局概览**：
```json
{
  "directory": "/path/to/legacy-project",
  "compress": true
}
```
Tree-sitter 压缩保留函数签名、类结构、接口定义，移除函数体实现——约 70% Token 减少。适合 AI 快速理解架构而非深入逻辑。

**Token 使用量分析**：
```bash
repomix --token-count-tree
```
按文件/目录显示 Token 分布，帮助决定切多大。

> 参见：[tool-repomix-mcp-legacy-slicing.md](../reference/tool-repomix-mcp-legacy-slicing.md)

### 4.3 棕地切片策略

#### 策略一：依赖引导切片

在 `/opsx:explore` 阶段，先用压缩模式打包全局，让 AI 识别模块结构和依赖关系。然后基于依赖图决定每次 propose 应该包含哪些模块的详细代码。

```
Step 1: repomix --compress（全局概览，~30% Token）
  → AI 产出模块依赖图
Step 2: repomix --include "src/auth/**,src/shared/models/**"（目标模块 + 共享依赖）
  → AI 在完整上下文中写 spec
```

#### 策略二：关键路径切片

对于特定变更，只打包**业务关键路径**涉及的文件。例如修改支付流程时，打包：
- `src/payment/` — 目标模块
- `src/auth/` — 支付前的认证依赖
- `src/shared/models/` — 共享数据模型
- `src/database/migrations/` — 数据库 schema

不打包不相关的模块（如 `src/reporting/`、`src/admin/`）。

#### 策略三：分层打包

对于超大系统，可以分层打包：

| 层 | 内容 | Token 预算 |
|---|---|---|
| **全局概览层** | compress 模式全量打包 | ~30K Token |
| **架构层** | 接口定义、API 契约、数据库 schema | ~20K Token |
| **焦点层** | 目标模块的完整源码 | ~50K Token |
| **依赖层** | 直接依赖模块的关键文件 | ~30K Token |

总计 ~130K Token，留出空间给 AI 的推理和输出。

### 4.4 防止关键依赖被切掉

这是棕地场景中最危险的问题。切片策略的核心风险是：**你不知道你不知道什么**——遗留系统的隐式依赖不在显式 import 中，可能通过全局变量、事件总线、数据库触发器、或者运行时反射产生。

**缓解措施**：

1. **在 `project.md` 中记录已知的隐式依赖**——例如「payment 模块通过 Redis pub/sub 触发 notification 模块」
2. **首次 explore 时打包全局（压缩模式），让 AI 标记可能的隐式耦合点**——然后人工确认
3. **建立 `.repomixignore` 反向策略**——不是决定包含什么，而是明确排除什么（测试、文档、构建产物等），默认包含所有源码
4. **渐进发现**：每次 apply 后如果出现意外行为，回查是否因为切片遗漏了关键依赖，将其添加到 `project.md` 的依赖记录中

### 4.5 Context Rot 的风险

MCP 协议本身面临「Context Rot」问题——工具定义、schema 等元数据注入模型上下文，在工具数量多时可消耗大量 Token。对于已经安装了多个 MCP 工具的开发环境，Repomix 的有效上下文空间会被进一步压缩。

**实测建议**：在正式使用前，用 `--token-count-tree` 评估目标模块的 Token 消耗，与当前模型的有效上下文窗口（减去 MCP 开销后）做对比。

---

## 五、运维：Archive 历史在事后排障中的价值

### 5.1 Archive 的物理结构

每个变更在 archive 后保留完整的工件链：

```
openspec/changes/archive/2026-03-15-add-oauth/
├── proposal.md    # 变更动机、范围、预期影响
├── design.md      # 技术决策、风险评估
├── tasks.md       # 实现任务列表（已完成）
└── specs/         # Spec Deltas（ADDED/MODIFIED/REMOVED）
    └── auth/
        └── spec.md
```

这构成了一个**时间线索引的意图记录**——不是代码做了什么（那是 Git），而是**为什么这样做**（proposal.md）、**打算改变什么行为**（spec delta）、**做了哪些技术决策**（design.md）。

### 5.2 生产故障回查：「这个行为是什么时候加的？」

当生产环境出现故障，需要回查某个行为的引入时间和原因时，传统的 Git blame 和 commit log 只能告诉你**代码是什么时候改的**和**改了什么**，但很难回答**为什么改**和**原始意图是什么**。

OpenSpec 的 archive 历史提供了额外的排障维度：

**场景**：支付模块出现异常的 session 超时行为

```
排障路径：
1. git blame 找到相关代码行的最后修改 commit
2. commit message 指向 changes/add-remember-me 
3. 检查 archive/2026-02-20-add-remember-me/proposal.md
   → 发现变更动机是「添加 Remember Me 功能」
4. 检查 archive/2026-02-20-add-remember-me/specs/auth-session/spec.md
   → 发现 Spec Delta：
     MODIFIED: Session expiration
     - 原本 24 小时无活动后失效
     - 新增 "Remember Me" 场景：30 天后失效
5. 检查 design.md
   → 发现决策：「使用 persistent cookie 而非 session storage」
6. 定位根因：persistent cookie 的清理逻辑缺失导致跨浏览器泄露
```

### 5.3 Discussion #739：Extract + Trace 的合规追溯愿景

社区讨论 #739 提出了更进一步的可追溯性方案：

- **`/opsx:extract`**：扫描仓库，AI 自主确定领域、边界和分解方式，产出 specs
- **`/opsx:trace`**：将每行生产代码映射到 specs，产出追溯性 YAML

```yaml
target:
  id: legacy
  repo: canopy-device-service
  language: java
mappings:
  - spec_id: "Session Validation"
    files:
      - path: src/main/java/com/canopy/auth/SessionFilter.java
        ranges:
          - [23, 67]
          - [102, 118]
unmapped:
  - path: src/main/java/com/canopy/ratelimit/RateLimiter.java
    ranges:
      - [1, 312]
```

**零余额约束**：trace 映射必须覆盖每行生产代码——要么映射到 spec，要么列入 unmapped。unmapped 部分就是缺口报告——需要 spec 的代码或死代码。

这对棕地运维的价值是：
- **合规审计**（SOC-2/ISO）：证明每行代码都有规范支撑
- **Drift 捕获**：OpenSpec 工作流之外提交的代码会作为 unmapped 行浮出
- **现代化对比**：用多 target 追踪旧实现和新实现的覆盖差异

### 5.4 实际运维建议

| 运维场景 | 使用 archive 历史的方式 | 辅助工具 |
|----------|------------------------|----------|
| **生产故障根因分析** | 从 git blame → commit → change name → archive/proposal.md + spec delta | Git + 文件系统 |
| **行为变更审计** | 按时间列出 archive/ 中涉及目标 capability 的所有变更 | `ls -la openspec/changes/archive/ \| grep auth` |
| **回滚决策** | 对比当前 specs/ 与 archive 中的 delta，理解撤销影响 | `diff openspec/specs/auth/ openspec/changes/archive/2026-03-15-*/specs/auth/` |
| **知识传承** | 新人通过 archive 的 proposal + design 文档理解历史决策 | 直接阅读 |

### 5.5 Archive 历史的局限

1. **依赖 commit 与 archive 的关联**：如果团队没有在 commit message 中引用 change name，从 git blame 到 archive 的链路就断了
2. **Git 历史丢失**（Issue #709）：`openspec archive` 使用 `mv` 而非 `git mv`，导致文件级的 Git 历史在归档时中断
3. **archive 目录膨胀**：长期运行的项目会在 `changes/archive/` 中累积大量历史。目前没有自动清理或分层存储机制
4. **跨变更因果链**：如果一个行为是多个 changes 逐步累积的结果，单个 archive 记录可能不足以重建完整因果链——需要多个 archive 的关联阅读

---

## 六、管理视角：何时引入 OpenSpec 隔离

### 6.1 引入时机

OpenSpec 的物理隔离机制在以下条件下价值最大：

| 条件 | 指标 |
|------|------|
| **AI 代理修改遗留代码的回归率高** | 每 4 次 AI 修改中 > 1 次引入回归（SWE-CI 数据暗示这是常态） |
| **多个开发者/团队用 AI 并行修改同一系统** | 提示词脆弱性 + 缺乏共享上下文导致一致性债务 |
| **变更的意图审查比代码审查更重要** | 金融/医疗/政府等强监管领域 |
| **团队频繁出现「修 A 坏 B」** | 上下文污染的典型症状——正是 OpenSpec 物理隔离要解决的核心问题 |

### 6.2 OpenSpec vs Spec Kit 的棕地适用性

| 维度 | OpenSpec | Spec Kit |
|------|----------|----------|
| **核心场景** | 棕地演化（1→n） | 绿地构建（0→1） |
| **隔离机制** | 集中式：每个变更独立 changes/ 文件夹 | 分布式：直接修改多个 spec 文件 |
| **冷启动成本** | 低——可从零 spec 开始增量覆盖 | 高——需要初始的宪章（constitution.md）和完整 spec 结构 |
| **并行冲突处理** | Agent 驱动的代码库检查 + 时间序合并 | 依赖 Git 合并 + 人工解决 |
| **轻量级** | 极高——纯 CLI + Markdown，无服务器依赖 | 中——生成大量脚手架文件 |

### 6.3 团队过渡成本

基于当前实践的估算：
- **安装与初始化**：30 秒（`npm install -g @fission-ai/openspec && openspec init`）
- **团队学习曲线**：1-2 周适应 Propose → Apply → Archive 心智模型
- **每次变更的额外开销**：10-20 分钟用于 spec 审查和精化
- **ROI 拐点**：通常在第 3-4 个变更后开始感受到价值（specs 积累产生复利）

---

## 七、开放问题

1. **opsx:discover 何时正式发布**：Issue #724 提出的内置逆向生成工作流目前仍是 Feature Request。这对大规模棕地冷启动至关重要——一旦发布，可以大幅降低遗留系统的 SDD 门槛。

2. **隐式依赖的冲突检测**：OpenSpec 的冲突检测基于 capability 目录的重叠，无法检测通过全局状态、事件总线、数据库触发器产生的隐式冲突。是否可以集成静态分析工具（如 spec-gen 的依赖图）来增强检测？

3. **Archive 长期存储策略**：随着项目运行，`changes/archive/` 目录会持续膨胀。需要分层存储策略——例如超过 6 个月的 archive 移到独立 Git 仓或压缩存档。

4. **多仓遗留系统的 spec 协调**：OpenSpec 当前假设单仓。对于 polyrepo 架构的遗留系统，跨仓 spec 协调缺乏内置支持。

5. **Repomix 切片的自动化**：当前的切片策略完全依赖人类判断。是否可以基于 Git 变更历史和静态依赖图自动推荐切片范围？

6. **Archive 与 Git blame 的自动关联**：Issue #709（用 `git mv` 替代 `mv`）解决后，是否可以进一步实现 Git blame → change name → archive 的自动跳转？

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | OpenSpec / Fission AI（Tabish Bidiwale, YC W26）— 官方文档与 GitHub | 工具 | [tool-openspec-fission-ai-brownfield-first.md](../reference/tool-openspec-fission-ai-brownfield-first.md) |
| 2 | intent-driven.dev — SDD with Brownfield Projects, 2026-03-10 | 博客 | [blog-intentdriven-openspec-brownfield-incremental.md](../reference/blog-intentdriven-openspec-brownfield-incremental.md) |
| 3 | intent-driven.dev — OpenSpec, Git WorkTrees and OpenCode, 2026-04-01 | 博客 | [blog-openspec-git-worktrees-parallel.md](../reference/blog-openspec-git-worktrees-parallel.md) |
| 4 | OpenSpec Issues #690, #724, #678, #847; Discussion #739 — 社区讨论 | 社区 | [community-openspec-brownfield-cold-start-issues.md](../reference/community-openspec-brownfield-cold-start-issues.md) |
| 5 | OpenSpec Bulk Archive Conflict Resolution — 社区技能 | 社区 | [community-openspec-bulk-archive-conflict-resolution.md](../reference/community-openspec-bulk-archive-conflict-resolution.md) |
| 6 | Repomix MCP — 代码库打包与切片 | 工具 | [tool-repomix-mcp-legacy-slicing.md](../reference/tool-repomix-mcp-legacy-slicing.md) |
| 7 | spec-gen — OpenSpec 规范逆向生成 | 工具 | [tool-spec-gen-reverse-engineer-openspec.md](../reference/tool-spec-gen-reverse-engineer-openspec.md) |
| 8 | Michael Feathers, *Working Effectively with Legacy Code*, 2004 | KOL | [kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md) |
| 9 | OpenSpec Issue #332 — Auto-create feature branch | 社区 | https://github.com/Fission-AI/OpenSpec/issues/332 |
| 10 | OpenSpec Issue #709 — Use git move for archive | 社区 | https://github.com/Fission-AI/OpenSpec/issues/709 |
| 11 | OpenSpec Issue #666 — Hardcoded spec format | 社区 | https://github.com/Fission-AI/OpenSpec/issues/666 |
| 12 | Abhinav Dobhal, "Stop Vibe Coding, Start Building with OpenSpec", 2026-02 | 博客 | https://medium.com/@abhinav.dobhal/stop-vibe-coding-start-building-with-openspec-b713cc6bb475 |
| 13 | redreamality, "OpenSpec Deep Dive", 2026 | 博客 | https://redreamality.com/garden/notes/openspec-guide/ |
| 14 | OpenSpec 官方网站 | 工具 | https://openspec.dev/ |
