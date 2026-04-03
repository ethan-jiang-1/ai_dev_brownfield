# OpenSpec 棕地落地：技术栈协同深挖计划

> **状态**：待执行  
> **主线**：你已选定 **OpenSpec** 作为棕地 SDD 的核心（依据 `deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md` 中八维矩阵与「日常迭代 → OpenSpec」的映射，以及对变更隔离理念的熟悉）。  
> **扩展锚点**：在 `deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md` 基础上，向外辐射**与 OpenSpec 易配合**的框架、工程能力与 Agent Skills——仍统一锚定在 `00-deepdive-棕地工程溯源与屎山现实.md` 的棕地命题（隐式耦合、无测试、机构记忆丧失、AI 绿地偏差等）。  
> **方法**：与上一轮 SDD 棕地深挖一致——**深度 Web 检索 + 一手链接归档 + 本地 `reference/` 可复查**，深挖文中论断须能指回 reference 文件。

---

## 一、与既有产出的关系

| 资产 | 路径 | 本计划如何使用 |
|------|------|----------------|
| 棕地总纲 | `deepdive/digested_spec_deepdive/00-deepdive-棕地工程溯源与屎山现实.md` | 每篇协同深挖的「最小必要棕地语境」与风险清单（不重复展开，只引用） |
| OpenSpec 深挖 | `deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md` | **基线**：冷启动、Delta、Git、Repomix/MCP、归档排障——本计划在其**外围**补全「和谁搭、怎么搭、证据在哪」 |
| 选型收束 | `deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md` | 组合模式 A/B 中 OpenSpec 的定位；本计划把「组合」落成**可执行技术栈清单** |
| 已有证据库 | `deepdive/reference/` | **继续追加**，新文件建议前缀 `openspec-stack-` 或 `companion-`，避免与首轮材料混淆 |
| 首轮计划 | `deepdive/plan/PLAN-SDD棕地深挖.md` | 方法论继承；本文件为**第二阶段**独立计划 |

**建议产出目录**（执行阶段创建）：

```
deepdive_spec/
  plan/
    PLAN-OpenSpec棕地技术栈深挖.md    ← 本文件
  reference/                          ← OpenSpec 协同专题证据库（可与 deepdive/reference 二选一或双写摘要）
  digested_openspec_stack/            ← 协同深挖正文
    00-目录与阅读顺序.md
    01-上下文与切片层（MCP-Repomix-图谱）.md
    02-Harness与CI门控（与openspec/同仓）.md
    03-验证与行为锚定（特征测试-影子-外循环）.md
    04-规划上游与宪章借用（轻量SpecKit-BMAD触点）.md
    05-Agent契约与Skills（AGENTS-规则-OWASP技能）.md
    06-Git团队工作流与多变更并行.md
    07-OpenSpec技术栈总图与采纳路线图.md
```

若你希望**全部留在** `deepdive/` 下而不拆 `deepdive_spec/`，执行时可改为 `deepdive/digested_openspec_stack/` + `deepdive/reference/openspec-stack-*.md`；本计划以 `deepdive_spec/` 为逻辑边界，便于你单独维护「OpenSpec 专题」。

---

## 二、核心原则（继承并收窄）

1. **一切以已有老系统为前提**：协同技术选型须回答「在屎山上，OpenSpec 之后/之外还缺什么」，而不是替代 OpenSpec 做绿地叙事。  
2. **OpenSpec 是变更与规范的枢纽**：`specs/` SoT、`changes/` 沙箱、Delta、Archive 流程不动；其他工具**接入**该流程，而非另起一套 SoT。  
3. **证据优先**：KOL / 官方文档 / Issue & Discussion / 企业博客 / 可复现实验；**禁止**无出处的「最佳实践」断言。  
4. **可组合、可渐进**：每一层协同能力须标注 **MVP（仅 OpenSpec）→ 推荐增强 → 重型可选**，对应不同 D1–D8 评分（见 07-deepdive 八维矩阵）。

---

## 三、协同分层与研究问题（按深挖篇）

### 篇 01：上下文与切片层（MCP / Repomix / 图谱）

**目的**：让 `/opsx:explore`、proposal、tasks 在百万行级库上**不丢依赖、不幻觉邻域**。

研究问题：

- Repomix、官方/社区 MCP（含 OpenSpec 文档提到的打包切片）的**边界**：什么必须进包、什么必须人工点名？  
- **GraphRAG / 代码图谱 / 语义搜索**产品与 OpenSpec 的对接模式（只读探索 vs 写回 specs）。  
- 与 Issue **#666**（Markdown 结构硬编码）相关的实践：discovery / 非标准输出如何**不污染**可验证的 `specs/`？  
- 增量路径（intent-driven.dev）与自动化逆向（spec-gen）的**组合策略**：何时禁止自动升 SoT？

**优先信息源**：Fission-AI/OpenSpec 官方文档与 Discussions、Repomix 文档、各 MCP 市场说明、Augment/Graph 类产品公开材料、已有 `tool-repomix-mcp-legacy-slicing.md`、`blog-intentdriven-openspec-brownfield-incremental.md`。

---

### 篇 02：Harness 与 CI 门控（与 `openspec/` 同仓）

**目的**：OpenSpec 管「意图与增量」；**Harness** 管「生成物不越界」——落实 Fowler **Agent = Model + Harness** 在棕地的最低闭集。

研究问题：

- 在 **Propose → Apply → Archive** 各阶段，哪些检查应放在 **pre-commit / PR / merge 后**？  
- **Computational**（lint、type、test、自定义静态规则）与 **Inferential**（LLM review）如何与 OpenSpec 工件（proposal、delta、tasks）对齐？  
- 单仓内如何约定：`openspec/` 变更与代码变更的 **同一 PR 还是分 PR**（与 03 篇 Git 节衔接）？  
- 是否有开源 **spec↔code drift** 工具可专门守护 `openspec/specs/`（承接 06 篇 CI 工具全景，但聚焦 OpenSpec 目录结构）？

**优先信息源**：martinfowler.com harness engineering、OpenSpec CI 相关讨论、Stripe/OpenAI harness 案例（作类比，非绑定）、`kol-fowler-harness-engineering.md`、`tool-drift-detection-ci-landscape.md`。

---

### 篇 03：验证与行为锚定（特征测试 / Golden / 影子 / 外循环）

**目的**：棕地缺测试时，OpenSpec 的「文本真相」必须靠**运行时或近似运行时**证据闭环，避免 AI 自信偏离（vFunction 失败模式 2、3）。

研究问题：

- **Characterization Tests / Golden Master** 如何与 **Spec Delta** 的 Scenario 对齐（一条 Scenario 对应一组可自动化断言？）？  
- **影子双轨 / 金丝雀** 与 Archive 节奏如何配合（先行为等价再合并 specs）？  
- **Traycer** 或同类外循环是否适合作为「仅验证层」接入（不重做规划）？成本与延迟的棕地阈值？  
- **Approved fixtures**（Fowler 文中）在局部模块的适用条件？

**优先信息源**：Feathers 遗留代码、Mechanical Orchard 行为规约叙事、Traycer 博客、intro 系列影子双轨片段、`enterprise-traycer-outer-loop-verification.md`、`kol-feathers-legacy-code-definition.md`。

---

### 篇 04：规划上游与「宪章」借用（轻触 Spec Kit / BMAD）

**目的**：OpenSpec 不擅长从零拍「大迁移愿景」时，**最小化**引入上游规划或全局约束，避免整仓 Spec Kit 化。

研究问题：

- 何种变更仍留在 OpenSpec，何种应 **先** 用 BMAD `document-project` / Quick Flow 产出输入物再进 `changes/`？（与 07 模式 A 对齐）  
- **Spec Kit `constitution.md` 的思想**能否抽成「轻量宪章」片段（例如安全与目录约束）注入 OpenSpec 的 `config.yaml` context 或团队 AGENTS.md，而不跑全套四阶段？  
- **bmalph** 类组合中，能否把 Phase 4 从 Ralph 换成 **OpenSpec Apply**（文件契约如何设计）？证据与反例？

**优先信息源**：bmalph 仓库、BMAD brownfield FAQ、EPAM Spec Kit 棕地文、Vishal Mysore 生态分层、`community-bmalph-ralph-hybrid.md`、`research-redreamality-sdd-framework-comparison.md`。

---

### 篇 05：Agent 契约与 Skills（AGENTS.md / Cursor Rules / OWASP）

**目的**：统一「人写约束、机器可读」层，降低 OpenSpec 代理误读仓库与栈。

研究问题：

- Addy Osmani 的 **AGENTS.md** 研究结论在 **openspec 工作流**下的落地检查表（分层、不写可发现信息、遗留锚定陷阱）？  
- **OWASP Secure Agent Playbook** 与 OpenSpec 任务拆分如何映射（哪些进 constitution 借用、哪些进 Skills）？  
- Fission/OpenSpec 官方 **skills / slash commands** 与团队自定义 skills 的版本治理？

**优先信息源**：OpenSpec 官方 skills 文档、OWASP 材料、Osmani 博文、`kol-osmani-spec-before-code-agents-md.md`、`community-owasp-secure-agent-playbook.md`。

---

### 篇 06：Git 与团队工作流（并行变更、冲突、Code Review）

**目的**：把 03 篇中的 Git/Worktree/冲突机制扩展为**可复制的团队规范**。

研究问题：

- Feature branch vs Git worktree 在「多 `changes/` 并行」下的标准操作？  
- Code review：**先审 Delta 再审代码** 的检查清单；与 CODEOWNERS、`specs/` 保护分支策略？  
- Bulk archive 冲突（capability 映射）在**规模化团队**下的流程（RFC、排期、锁能力域）？

**优先信息源**：OpenSpec Issues（#678、#847、#739 等）、`blog-openspec-git-worktrees-parallel.md`、`community-openspec-bulk-archive-conflict-resolution.md`。

---

### 篇 07：OpenSpec 棕地技术栈总图与采纳路线图

**目的**：给你一份「以 OpenSpec 为中心的一张图 + 3/6/12 月路线」，明确每步依赖的 evidence。

交付物：

- **ASCII / Mermaid 技术栈图**：OpenSpec 居中，外围分层（上下文、Harness、验证、规划借用、Agent 契约、Git）。  
- **与八维矩阵的映射**：你方若 D2 升高，哪几条边必须加厚（例如合规 → 宪章借用 + CI 安全门）。  
- **任务清单**：与 `deepdive_spec/plan` 中 TODO 同步（执行阶段用）。

---

## 四、Reference 归档规范（继承）

- 路径：`deepdive_spec/reference/`（推荐）或 `deepdive/reference/openspec-stack-*.md`  
- 命名：`{类型}-{机构或作者}-{主题}.md`，类型含 `tool` / `kol` / `enterprise` / `community` / `paper`  
- 每个文件必填：**原始 URL**、作者/机构、日期、**原文摘录**、**与 OpenSpec 协同的一句话说明**

---

## 五、执行阶段任务清单（TODO）

| ID | 内容 | 产出 |
|----|------|------|
| os-01 | 深挖 01：上下文与切片层 | `digested_openspec_stack/01-*.md` + reference |
| os-02 | 深挖 02：Harness 与 CI 门控 | `02-*.md` + reference |
| os-03 | 深挖 03：验证与行为锚定 | `03-*.md` + reference |
| os-04 | 深挖 04：规划上游与宪章借用 | `04-*.md` + reference |
| os-05 | 深挖 05：Agent 契约与 Skills | `05-*.md` + reference |
| os-06 | 深挖 06：Git 团队工作流 | `06-*.md` + reference |
| os-07 | 深挖 07：技术栈总图与路线图 | `07-*.md` + `00-目录与阅读顺序.md` |

---

## 六、开放决策（执行前你可拍板）

1. **目录**：是否坚持所有新文放在 `deepdive_spec/`，还是合并到现有 `deepdive/digested_spec_deepdive/`（例如 `08-` 起编号）？  
2. **语言**：深挖正文仍以中文为主、引用保留英文原文摘录？  
3. **验证层预算**：是否把 Traycer 等商业产品限定为「架构参考」而以开源门控为主（控制成本叙事）？

---

## 七、与「Open SPA」的说明

你在需求中提到的 **「open 和 open SPA」**：若指 **OpenSpec 与某前端/应用栈（如 SPA）** 的协同，可在 **篇 01（上下文切片）** 或 **篇 02（CI）** 增加一节「前后端分仓 / 单体中的前端岛」——执行阶段请明确产品形态（单仓、monorepo、分仓）后补研；本计划暂将「SPA」理解为 **与 OpenSpec 并行的工程面（构建、测试、契约）**，不预设具体框架以免无证据泛化。

---

*本计划由上一轮 `PLAN-SDD棕地深挖.md` 的方法论延伸而来，主线收窄为 **OpenSpec + 可协同技术栈**，服务于棕地持续迭代与可审计增量。*
