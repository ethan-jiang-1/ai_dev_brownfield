# 规范驱动开发（SDD）与「意念编程」对照

> **自包含摘要**：定义 **SDD** 如何颠倒代码与文档的地位（**Spec 为单一事实来源**）；给出 **Idea → Spec → 架构计划 → 任务拆解 → 代理执行 → 代码验证** 的防御性链路；并用对照表总结 Vibe Coding 与 SDD 在驱动力、优化目标、逻辑保全、上下文存储与棕地适用性上的差异——可脱离具体工具（Spec Kit 等）单独使用。

## SDD 是什么：哲学而不仅是工具

2025–2026 年形成的 **Spec-Driven Development（SDD）** 是开发哲学的重构：传统上**代码**是最终资产、文档滞后；在 SDD 下**规范（Specification）**成为**唯一真相来源（Source of Truth）**，是活的、可执行制品；**代码**更像规范的编译产物或中间物（类比 SQL→计划、Terraform→基础设施）。

## 工作流：从线性提示到多层防御

棕地改造从高风险线性 **Prompt → Code**，转为：

**理念 → 规范 → 架构计划 → 任务拆解 → 代理执行 → 代码验证**

通过正式规范层与多道机器可审门槛，在 AI 写第一行代码前就把生成空间**限制在业务边界内**。

## 对照表（意念编程 vs SDD）

| 评估维度 | 意念编程（Vibe Coding） | 规范驱动开发（SDD） |
|----------|-------------------------|---------------------|
| **核心驱动力** | 开放式自然语言提示 | 结构化、机器可读的 Spec |
| **首要优化目标** | 首版原型速度 | 全生命周期意图对齐与可维护性 |
| **业务逻辑保全** | 对话中反复纠偏 | 预先评审门槛、契约与规范校验防漂移 |
| **架构与上下文** | 随聊天记录流失 | 随版本库持久化（如 Markdown） |
| **棕地适用性** | 低（易污染上下文、系统性崩溃） | 高（隔离变更、抑制债务扩散） |

## 延伸阅读（同目录）

- 为何需要换范式：`01-棕地危机与意念编程的失效.md`  
- Spec Kit / OpenSpec / BMAD 等：`03-Spec-Kit-OpenSpec-BMAD与制衡层.md`

## 本片段引用

4. Spec-driven development — GitHub Blog: https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/  
5. From Vibe Coding to SDD — Medium (Elevate Tech): https://medium.com/elevate-tech/from-vibe-coding-to-spec-driven-development-building-software-that-scales-4d459e77d8fb  
6. SDD / agentic coding map — Medium (@visrow): https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484  
8. Vibe vs SDD — intent-driven.dev: https://intent-driven.dev/blog/2025/12/15/vibe-coding-vs-spec-driven-development/  
15. Spec-driven development — Thoughtworks: https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices  
16. SDD OpenReview paper: https://openreview.net/attachment?id=bw5mNj75h9&name=pdf  
34. Spec-driven development — Thoughtworks Radar: https://www.thoughtworks.com/en-us/radar/techniques/spec-driven-development  
49. Vibe Coding vs SDD guide — AugmentCode: https://www.augmentcode.com/guides/vibe-coding-vs-spec-driven-development  
