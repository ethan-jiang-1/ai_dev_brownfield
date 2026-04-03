# Traycer 与 Tessl：外循环架构师与规范原生

> **自包含摘要**：**内循环**（IDE 补全/改码）与 **外循环**（需求、边界、数周后才爆的架构冲突）分离；**Traycer** 作外循环架构师、Epic/微规范、多模型矩阵、语义 diff 与 **Drift** 分级纠偏；**Tessl** 的 **Spec-as-Source**、三合一规范形态、**Spec Registry** 抗 API 幻觉、**CI 沙箱（LXD/lincubate、Snyk、真实流量模型）**——本篇自成一体，便于与 Spec Kit/OpenSpec 对比「验证层」。

## 内循环与外循环

内循环：自动补全、检索仓库、微调逻辑（Cursor、Claude Code 等）。灾难常来自外循环缺失：模糊需求、隐藏边界、延迟爆发的架构冲突。

## Traycer：外循环架构师

**不**写业务代码，专注高维规划、任务分解与**持续验证**。

- **Epic / 微规范**：反对单一大规范易坍塌；拆为松耦 **Mini-specs**（PRD、技术计划、契约等）；双向问答把隐性约束（兼容、暂不限流等）固化为结构化票据。  
- **多模型矩阵（叙事）**：不同模型分工规划、侦察扫描、日志压缩、**独立验证者**等（文中列举 Claude / Grok / GPT 等型号，以厂商更新为准）。  
- **验证**：内循环改完后触发引擎；**语义差异** + 硬/软断路器，查 **意图漂移**（如改计费误伤网关限流/鉴权）；**Critical/Major/Minor** 分级并强制纠偏。

## Tessl：规范即源码（Spec-as-Source）

规范 = **持久系统状态与唯一 SoT**；各语言代码 = **可丢弃渲染物**。开发者主要改 **Markdown 规范**，需求变则重渲染代码，从机制上消灭文档/代码分歧。

- **规范结构（叙事）**：自然语言组件描述、带边界测试的能力清单、API 签名；`@generate` 等指令建立规范→代码刚性映射。  
- **Tessl Spec Registry**：类似包管理器但分发的是**上下文**（主流库「用法规范」）；`tessl install ...` 注入，压制 **Version Blur** 与虚构 API。  
- **CI 沙箱**：**LXD**（如 lincubate）隔离执行；**Snyk** 规则扫描；导入**真实流量模型**验性能与响应——形成「设计→渲染→流量验证→持续重构」闭环叙事。

## 延伸阅读（同目录）

- BMAD 多智能体内审：`04-BMAD-v6多智能体与JIT上下文.md`  
- SDD 批评与边界：`06-SDD批评维护税与敏捷之辩.md`

## 本片段引用

3. SDD deep dive — Rushi's: https://www.rushis.com/spec-driven-development-sdd-a-technical-deep-dive-into-the-methodologies-reshaping-ai-assisted-engineering/  
6. Fowler — Kiro, spec-kit, Tessl: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html  
41. Traycer multi-model architecture: https://traycer.ai/blog/multi-model-architecture  
42. traycer.ai: https://traycer.ai/  
43. Build With Intent — Traycer: https://traycer.ai/blog/build-with-intent-ship-with-confidence  
44. Epic mode / ultimate SDD — Traycer: https://traycer.ai/blog/epic-mode-turning-intent-to-code  
45. Traycer + Claude Code — YouTube: https://www.youtube.com/watch?v=twg5G8cxe-A  
46. Traycer docs: https://docs.traycer.ai/  
47. Prevent agent drift — DEV: https://dev.to/singhdevhub/how-we-prevent-ai-agents-drift-code-slop-generation-2eb7  
49. Tessl launch blog: https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry/  
50. Tessl Spec Registry — YouTube: https://www.youtube.com/watch?v=PAy2c4r_UEM  
51. SDD with Tessl — docs: https://docs.tessl.io/use/spec-driven-development-with-tessl  
52. Tessl blog: https://tessl.io/blog/  
