# Spec Kit、OpenSpec、BMAD 与 Traycer / Tessl 制衡层

> **自包含摘要**：在「代理编码堆栈」语境下对比四类代表：**Spec Kit**（宪章 + Specify/Plan/Tasks 阶段门控）、**OpenSpec**（棕地优先、Spec Delta、变更隔离）、**BMAD v6**（多智能体、派对模式、步进文件与 JIT 上下文）、**Traycer / Tessl**（外循环架构师、规范原生与评估）——文末保留原文**框架总表**，便于选型讨论独立使用。

## 1. Spec Kit（GitHub）：宪章与全局阶段控制

面向**大型、高成熟度棕地**：将 AI 定位为需无歧义指令的「字面结对程序员」，而非自由黑客。

- **Constitution（constitution.md）**：不可谈判的非功能原则与栈偏好；EPAM 案例强调需写清**代码复用策略**（新建前必须搜库）、**架构阻断**（如禁止 AI 按通用模式强塞不需要的服务层）。  
- **Specify CLI（uvx）三阶段**：`/specify` 仅从 Jira 等产出「是什么/为什么」、可生成数十条结构化需求；`/plan` 由人类架构师注入 API 契约/架构图，产出细到目录树的 `plan.md`；`/tasks` 拆成极小任务与依赖顺序再执行。  
- **效果**：瀑布式细粒度控制，每步可监督。

## 2. OpenSpec：轻量增量与棕地优先

YC 相关叙事：**不为十几年遗留一次性建完美全局规范**，而在混乱中渐进有序。

- 目录：`openspec/specs/`（当前真实行为）、`openspec/changes/`（变更）。  
- **Spec Delta**：变更在独立文件夹协作；AI 先产出相对基线的 **ADDED/MODIFIED/REMOVED**（如 G/W/T 行为描述），而非直接堆代码。  
- **优势**：变更隔离防**上下文污染**；斜杠命令兼容多种 IDE/代理；Propose → Apply → Archive 循环。  
- 对比 Spec Kit：见 intent-driven 等「Spec Kit vs OpenSpec」讨论。

## 3. BMAD-METHOD（v6）：工业化多智能体

「工匠时代」→「生产线」：**多角色 Persona**（12+）、行为约束 Markdown；**派对模式**让产品/架构/测试等代理先辩论再定架构，抑制单代理盲自信；**步进文件 + JIT 上下文**控制百万行库的 Token 与幻觉，未过人类/QA 代理 gate **禁止跳步编码**。

**规模分流**：简单缺陷快速流；标准重构完整 PRD/架构/UX/Epic；极复杂剥离/合规走企业级方案（DevOps、安全审查等叙事）。

## 4. Traycer 与 Tessl：外循环与规范中心

- **Traycer**：**外循环架构师**——不写业务代码，做规划与**验证/漂移检测**；内循环（Cursor/Claude Code 等）改完后，用子代理群并行扫库，比对架构意图与网关/限流/监控等是否被破坏，分级 Critical/Major/Minor 并强制纠偏。  
- **Tessl**：规范为**持久系统状态**，代码为可丢弃渲染；CI 沙箱持续验证规范→代码能否扛真实流量，降低「推倒重来」成本（叙事层面）。

## 框架总表（摘自原文）

| 框架 | 核心范式 | 棕地特色 | 上下文/状态 |
|------|----------|----------|-------------|
| **Spec Kit** | 宪章 + 阶段门控 | 高标成熟系统、模式阻断 | 文档级联、前期架构契约 |
| **OpenSpec** | 轻量增量、变更隔离 | 混乱中渐进有序 | 独立变更文件夹、防污染 |
| **BMAD-METHOD** | 多智能体流水线 | 复杂合规、派对共识 | 步进文件 + JIT 加载 |
| **Traycer** | 内外循环分离 | 全局波及防御扫描 | 多模型检索、意图比对 |

## 延伸阅读（同目录）

- SDD 总理念：`02-规范驱动开发SDD与对比框架.md`  
- 落地保全手段：`04`、`05`

## 本片段引用

4. GitHub Blog — Spec Kit 入门: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/  
17. EPAM — Spec Kit 棕地探索: https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase  
18. Microsoft — Spec Kit: https://developer.microsoft.com/blog/spec-driven-development-spec-kit  
20. arXiv — AI coding agents scaffolding: https://arxiv.org/html/2603.05344v2  
21. Spec Kit vs OpenSpec — intent-driven.dev: https://intent-driven.dev/knowledge/spec-kit-vs-openspec/  
22. OpenSpec — Y Combinator: https://www.ycombinator.com/companies/openspec  
23. OpenSpec — GitHub: https://github.com/Fission-AI/OpenSpec  
24. GSD vs Spec Kit vs OpenSpec — Medium: https://medium.com/@richardhightower/agentic-coding-gsd-vs-spec-kit-vs-openspec-vs-taskmaster-ai-where-sdd-tools-diverge-0414dcb97e46  
25. BMAD-METHOD Guide: https://redreamality.com/garden/notes/bmad-method-guide/  
26. BMAD V6 ecosystem — bennycheung.github.io: https://bennycheung.github.io/bmad-v6-intellectual-ecosystem  
27. BMAD v6 token savings — Medium: https://medium.com/@hieutrantrung.it/from-token-hell-to-90-savings-how-bmad-v6-revolutionized-ai-assisted-development-09c175013085  
28. BMAD-METHOD — GitHub: https://github.com/bmad-code-org/BMAD-METHOD  
29. What is BMAD-METHOD — Medium: https://medium.com/@visrow/what-is-bmad-method-a-simple-guide-to-the-future-of-ai-driven-development-412274f91419  
30. Traycer — Build With Intent: https://traycer.ai/blog/build-with-intent-ship-with-confidence  
31. Traycer multi-model: https://traycer.ai/blog/multi-model-architecture  
32. Traycer review — YouTube: https://www.youtube.com/watch?v=rYaazajbCEE  
33. Tessl: https://tessl.io/  
35. SDD tools — Martin Fowler: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html  
7. Reddit 批评 SDD 工具（对立观点）: https://www.reddit.com/r/ChatGPTCoding/comments/1o6j1yr/specdriven_development_for_ai_is_a_form_of/  
