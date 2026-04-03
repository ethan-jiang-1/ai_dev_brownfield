# Spec Kit：宪章治理与阶段流水线

> **自包含摘要**：**GitHub Spec Kit** 的 CLI 哲学（AI = 需字面指令的结对程序员）；**constitution.md** 全局约束；**/specify → /plan → /tasks → /implement** 四阶段表与各自对代理的锁；**AIDE**（七步生命周期、行为等效网关）与 **DocGuard**（OWASP、ADR、合规）；棕地上 **变更级增量规范 + Research Doc + 架构上下文生成器**——本篇可脱离 OpenSpec/BMAD 单独用于 Spec Kit 落地讨论。

## 定位：重工业、高确定性

Spec Kit 通过 **CLI** 对编码助手施加**严格阶段控制**；AI 不是「黑客」，而是需**无歧义指令**的结对程序员。

## 宪章（Constitution）

基石常为 `.specify/memory/constitution.md`：最高**非功能原则**、编码标准、栈偏好；为后续代理行为提供持久锚点，抑制预训练泛化带来的**架构幻觉**。

**EPAM 案例（叙事）**：28 万行级生产门户中，宪章显式写 **代码复用策略**（新建组件前必搜内部库）、**架构阻断**（禁止按通用模式强塞不需要的服务层），压制过度工程与重复造轮；将 LLM 约束为 MDE 范式下的边界内执行器。

## 四阶段编排（阶段门控）

| 阶段 | 产出 | 对 AI 的约束 |
|------|------|----------------|
| **/specify** | `spec.md`，来自人类或 Jira | 只做「是什么/为什么」，**禁止**技术栈、路由、库表设计 |
| **/plan** | `plan.md`，注入人类架构约束 | API/模型/目录树/技术决策；生成代码前须体现对依赖与接口的理解 |
| **/tasks** | `tasks.md` 拓扑任务 | 极小粒度、依赖顺序（如先模型后控制器），防乱序编译失败 |
| **/implement** | 按任务生成代码与测试 | 严格按 `tasks.md`，偏离可被阶段审查拦截 |

## 扩展：AIDE 与 DocGuard

- **AIDE**：四步扩展为七步产品生命周期；含**迁移目标**与**行为等效性网关**，重构须证明输出与旧系统一致（叙事）。  
- **DocGuard**：规范驱动合规审查；零 NPM 运行时依赖；结合 **OWASP** 等扫描；合并前要求 **ADR**、公共 API 文档等格式正确。

## 棕地：局部上下文与架构感知

全库逆向成本高且易随演进失效。**变更级增量规范**：对微服务新功能，用**架构上下文生成器**对**修改邻域**做语义依赖图；AI 先局部探索产出高压缩 **Research Doc**，再进入 `/specify`、`/plan`，使新规范既对齐意图又尊重现有边界与契约。

## 延伸阅读（同目录）

- 轻量增量对照：`03-OpenSpec变更隔离与Spec-Delta.md`  
- 成熟度总览：`01-SDD范式演进与三阶成熟度.md`

## 本片段引用

10. GitHub Blog — Spec Kit: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/  
11. Spec Kit chaos to control — Medium (Mohit Wani): https://medium.com/@wanimohit1/spec-driven-development-how-github-spec-kit-transforms-ai-assisted-coding-from-chaos-to-control-11493341a237  
12. Spec Kit — Medium (Madhuk Dilhan): https://medium.com/@dilsh7/spec-driven-development-github-spec-kit-dd5227b7abe3  
13. Brownfield with Spec Kit — EPAM: https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase  
14. Spec-Grounded Modernization — Medium (Kairi AI): https://medium.com/kairi-ai/spec-grounded-modernization-leveraging-ai-specification-kits-for-brownfield-software-systems-e69bdaf04e32  
15. Spec Kit vs BMAD Part 1 — Medium: https://medium.com/@visrow/github-spec-kit-vs-bmad-method-a-comprehensive-comparison-part-1-996956a9c653  
16. github/spec-kit: https://github.com/github/spec-kit  
19. OWASP SecurityRAT: https://owasp.org/www-project-securityrat/  
20. SDD for brownfield — AugmentCode: https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases  
22. spec-kit brownfield Discussion #331: https://github.com/github/spec-kit/discussions/331  
