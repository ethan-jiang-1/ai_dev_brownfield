# OpenSpec：变更隔离、Spec Delta 与微循环

> **自包含摘要**：**Fission AI OpenSpec** 的棕地优先叙事（不为十几年遗留一次性建完美全局规范）；**openspec/specs/** 与 **openspec/changes/** 物理隔离防 **上下文污染** 与「修 A 坏 B」；**Spec Delta（ADDED/MODIFIED/REMOVED + G/W/T）**；**Propose → Apply → Archive** 与合并回真相源；结合 **Repomix/MCP** 等打包切片——本篇与 Spec Kit 对照阅读即可，不必依赖 BMAD 篇。

## 哲学：在混乱中渐进有序

相对 Spec Kit 的宏大宪章与瀑布门控，OpenSpec（YC 文化影响叙事）强调：**在混乱现实中渐进有序**，用轻量 **CLI** 解决从「1」到「n」的演化。

## 变更隔离：斩断上下文污染

大库修改时，代理易卷入无关代码，引发 **AI Gaslighting**（修一处坏多处）类问题。OpenSpec 在**文件系统层**隔离「真实状态」与「拟议变更」。

| 目录 | 定位 | 机制 |
|------|------|------|
| **openspec/specs/** | 生产真实行为的 **SoT**；按域（auth/、payments/ 等）组织 | **持久态**；开发中代理可读但**严禁直接改**此树 |
| **openspec/changes/** | 每需求/Bug 独立子目录（如 `add-dark-mode/`） | **瞬态沙箱**：proposal、design、tasks、专属 specs 增量 |

工作区限制在 `changes/<feature>/`，代理聚焦局部；可并行长重构与 **`/opsx:new`** 紧急缺陷而不交叉污染。

## Spec Delta：显式意图

修改时 AI **先**产出增量规范，用 **ADDED / MODIFIED / REMOVED** 声明行为变化；身份认证等场景用 **GIVEN/WHEN/THEN** 写清保留基线与变更点。人类可在碰业务代码前审增量，低成本纠偏。

## Propose → Apply → Archive

1. **`/opsx:propose`**：生成提案、设计、任务与增量规范——人类审查点。  
2. **`/opsx:apply`**：严格按 `tasks.md` 执行并勾选完成。  
3. **`/opsx:archive`**：将 Spec Deltas **合并**回 `openspec/specs/`，变更目录归档，历史可追溯。

全局规范随迭代「长出来」，契合棕地演进。探索期可配合 **Repomix** 等 **MCP** 工具打包遗留切片，生成接地气增量规范（叙事）。

## 延伸阅读（同目录）

- Spec Kit 重门控：`02-Spec-Kit宪章与阶段流水线.md`  
- 多智能体工业化：`04-BMAD-v6多智能体与JIT上下文.md`

## 本片段引用

2. OpenSpec Deep Dive — redreamality: https://redreamality.com/garden/notes/openspec-guide/  
3. SDD deep dive — Rushi's: https://www.rushis.com/spec-driven-development-sdd-a-technical-deep-dive-into-the-methodologies-reshaping-ai-assisted-engineering/  
23. Vibe to structured SDD — zarar.dev: https://zarar.dev/spec-driven-development-from-vibe-coding-to-structured-development/  
24. Stop AI gaslighting loop — Reddit: https://www.reddit.com/r/cursor/comments/1r4ghx5/how_i_stopped_the_ai_gaslighting_loop_in_bigger/  
25. Best SDD tools 2026 — AugmentCode: https://www.augmentcode.com/tools/best-spec-driven-development-tools  
26. OpenSpec getting-started — GitHub: https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md  
27. Stop Vibe Coding, OpenSpec — Medium: https://medium.com/@abhinav.dobhal/stop-vibe-coding-start-building-with-openspec-b713cc6bb475  
28. OpenSpec follow spec — recca0120: https://recca0120.github.io/en/2026/03/08/openspec-sdd/  
29. SDD brownfield — intent-driven.dev: https://intent-driven.dev/blog/2026/03/10/spec-driven-development-brownfield/  
