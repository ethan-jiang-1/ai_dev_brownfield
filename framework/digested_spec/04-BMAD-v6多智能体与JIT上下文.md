# BMAD-METHOD (v6)：多智能体工业化与 JIT 上下文

> **自包含摘要**：BMAD 从「工匠作坊」到「生产线」；**12+ Persona** 与 **agent-manifest**；**派对模式** 打破线性交接、做多代理对抗审查；**步进文件 + YAML 状态 + 懒加载 + project-context.md** 治理 Token 膨胀；**规模分流** 与 Quick Flow / Autopilot 叙事——本篇可单独支撑 BMAD 选型与上下文工程讨论。

## 定位：规模—领域自适应生态

BMAD v6 不是单代理壳，而是模拟敏捷部门、具备 **Scale-Domain-Adaptive** 能力的多智能体系统。

## 12+ Persona

单一模型兼全栈易导致**角色混淆**与注意力灾难。BMAD 用 **agent-manifest.csv** 注册 **12+** 特化角色（PM、Architect、QA/TDD、Scrum Master 等），各带独立系统提示、记忆与沟通风格。

## 派对模式（Party Mode）

线性交接（PM→架构→开发）易信息衰减与局部最优。派对模式把多专家**拉入同一会话并发协作**：架构提微服务方案时，测试从可测性诘问，开发从栈偏好给 Serverless 替代——在 LLM 层近似**对抗性审查**与**共识构建**，抑制单代理过度自信。

## Token 经济学：步进文件与 JIT

多代理交互易撑爆上下文（文中 TEA 加载知识库 **172,750 token** 占 **200K** 窗口 **86%** 类叙事）。v6 四层优化核心为 **JIT 加载**：

| 机制 | 作用 |
|------|------|
| **步进文件** | 工作流切为连续步骤文件，仅加载当前步约束，避免全量工作流入 Prompt |
| **YAML 前置元数据** | `stepsCompleted` 等，无状态恢复锚点，不必保留全对话历史 |
| **懒加载知识库** | 按领域切块，仅需要时入栈（如前端的指南不加载后端） |
| **project-context.md** | 高压缩全局硬约束（如禁 `any`、统一 JSON），各代理默认挂载 |

文中另述：懒加载可**释放大量窗口**、将激活占用压到较低比例（具体数字以原文/ Issue 为准）。

**规模分流**：简单 Bug → Quick Flow；标准重构 → 完整 PRD→Epic 流水线；极复杂剥离可接 **Autopilot** 与 CI/CD 中 TDD 循环（叙事）。

## 延伸阅读（同目录）

- Spec Kit 对照：`02-Spec-Kit宪章与阶段流水线.md`  
- 外循环验证：`05-Traycer与Tessl外循环与规范原生.md`

## 本片段引用

15. Spec Kit vs BMAD — Medium: https://medium.com/@visrow/github-spec-kit-vs-bmad-method-a-comprehensive-comparison-part-1-996956a9c653  
30. BMAD-METHOD — GitHub: https://github.com/bmad-code-org/BMAD-METHOD  
31. BMAD pattern architecture issue #1629: https://github.com/bmad-code-org/BMAD-METHOD/issues/1629  
32. Party Mode — BMAD Mintlify: https://mintlify.com/bmad-code-org/BMAD-METHOD/concepts/party-mode  
33. First Project tutorial — Mintlify: https://www.mintlify.com/bmad-code-org/BMAD-METHOD/tutorials/first-project  
34. Scribd LLMs PDF (cited in source): https://www.scribd.com/document/988456248/llms-full  
35. BMAD context window Issue #1343: https://github.com/bmad-code-org/BMAD-METHOD/issues/1343  
36. project-context — BMAD docs: https://docs.bmad-method.org/explanation/project-context/  
37. Framework Overview — Mintlify: https://mintlify.com/bmad-code-org/BMAD-METHOD/concepts/framework-overview  
38. BMAD Quick Flow — DEV: https://dev.to/jacktt/bmad-quick-flow-15en  
39. bmalph (Ralph + BMAD) — GitHub: https://github.com/LarsCowe/bmalph  
40. BMAD brownfield context — Reddit: https://www.reddit.com/r/vibecoding/comments/1pvaj4x/managing_ai_context_in_brownfield_projects_using/  
