# Harness 落地：护栏、熵减与 AGENTS.md

> **本篇自包含**：前馈与反馈如何协同；计算型与推断型工具在流水线中的分工；为何要把「清 AI 垃圾」做成持续进程而非周末大扫除；AGENTS.md 与 README 的分工、写作要点与 Monorepo 分层——读完即可单独推进仓库治理，无需前后篇。

## 前馈指南与反馈传感器

- **前馈（Feedforward）**：行动**前**生效——系统提示、架构原则、规范引用等，预判并减少不良尝试。  
- **反馈（Feedback）**：行动**后**观测——如带修复建议的 Lint/类型错误，驱动模型自我修正循环。

## 计算型 vs 推断型

| 类型 | 特征 | 典型手段 | 棕地中的位置 |
|------|------|----------|----------------|
| **计算型** | 确定、快、成本低（CPU） | 单测、Lint、类型检查、结构化分析 | 每次生成后**立刻**跑，挡语法与结构越界 |
| **推断型** | 非确定、慢、贵（GPU/NPU） | 语义分析、AI 审查、LLM-as-judge | 多放在 **CI 后段**，看「语法对但意思对不对」、抑制过度重构 |

## 熵减与持续「垃圾回收」

遗留腐化是**熵增**；Harness 里**熵减**决定能否长期维持。**AI Slop**（模型在无约束下产生的冗余/低价值代码）若靠人工定时清理，难以规模化。做法是把清理当作**持续后台进程**：扫描偏离架构的模式、更新质量信号、生成小步重构 PR；在强治理下配合**高吞吐合并**，让修正成本低于积压等待（具体实践与数字见原引文）。

## AGENTS.md：机器可读契约

- **README.md**：主要给人看（愿景、人类贡献指南）。  
- **AGENTS.md**：给智能体的**机器可读**约束——构建/测试/Lint 的**可复制命令**、目录心智模型、架构纪律、**禁止触碰的接口与反模式**。

写作要**极度具体**，避免「做个好助手」式空话；体量宜控制（原文建议约 **300 行内**）、多用祈使句。**Monorepo** 可分层：根目录全局约束，子包局部不变量，特性目录写边缘情况；智能体优先读**最近**的 AGENTS.md，省上下文。

## 引用

11. Harness engineering — Martin Fowler: https://martinfowler.com/articles/harness-engineering.html  
9. Harness Engineering: Complete Guide — nxcode: https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026  
16. Agent-Native Repo / AGENTS.md — Harness blog: https://www.harness.io/blog/the-agent-native-repo-why-agents-md-is-the-new-standard  
17. AGENTS.md: https://agents.md/  
18. How to write a great agents.md — GitHub Blog: https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/  
