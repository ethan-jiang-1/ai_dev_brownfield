# SDD 范式演进与三阶成熟度

> **自包含摘要**：说明 **Vibe Coding** 在棕地上的结构性问题（上下文污染、架构决策丢失、契约幻觉、状态一致性）；**SDD** 如何将 **规范**置于 **源码** 之前作为真相源与工作流链；以及 **Spec-first / Spec-anchored / Spec-as-source** 三档成熟度——读完可独立理解「为何需要 SDD」与后文四类框架的分工语境。

## 从概率生成到确定性意图

LLM 早期融合阶段流行的 **自由编码（Vibe Coding）**：自然语言提示 + 概率推理直接出码，在绿地或原型中快，在**企业级、多服务棕地**中脆弱——复杂度上升后出现窗口污染、架构决策丢失、API 契约幻觉、状态管理崩塌；数百万行遗留上「先编码后修复」易使维护崩溃。

## SDD 的核心命题

**规范驱动开发（SDD）**将 **Specification** 重新定位为生命周期**首要产物**，**源代码**在流程上后移。规范作为不可篡改的 **Source of Truth**，强制 **多阶段门控**：业务意图 → 规范 → 技术架构 → 拓扑排序任务图 → 最后才由代理生成代码。洞察：**在明确契约与边界下执行细分、有序任务**，比开放式宏大目标更可靠。

## 三阶成熟度（规范如何「绑定」生命周期）

| 层级 | 特征 | 架构影响 |
|------|------|----------|
| **规范优先 (Spec-first)** | 规范作高维前置文档，指导初始生成 | 脚手架作用；完成后规范可能与实现**脱节**（文档漂移） |
| **规范锚定 (Spec-anchored)** | 规范作持久上下文参数，变更持续与原始规范**比对校验** | 规范是演进**基准线**，强制防漂移 |
| **规范即源码 (Spec-as-source)** | 人只直接编辑规范；源码为可丢弃的**渲染物** | 逻辑变更驱动自动重构，从机制上消灭文档/代码双轨不一致 |

## 后文路线图

四类代表框架：**Spec Kit**（宪章+全局门控）、**OpenSpec**（轻量增量+隔离）、**BMAD-METHOD v6**（工业化多智能体）、**Traycer / Tessl**（外循环与规范原生）。

## 本片段引用

1. AWS Kiro / workflow — Medium: https://medium.com/@averageguymedianow/what-is-aws-kiro-and-why-you-need-it-in-your-development-workflow-b31af4fc0659  
3. SDD technical deep dive — Rushi's: https://www.rushis.com/spec-driven-development-sdd-a-technical-deep-dive-into-the-methodologies-reshaping-ai-assisted-engineering/  
4. SDD map of frameworks — Medium (@visrow): https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484  
5. Inside SDD / Spec Kit — EPAM: https://www.epam.com/insights/ai/blogs/inside-spec-driven-development-what-githubspec-kit-makes-possible-for-ai-engineering  
6. Kiro, spec-kit, Tessl — Martin Fowler: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html  
8–9. SDD arXiv: https://arxiv.org/abs/2602.00180  
