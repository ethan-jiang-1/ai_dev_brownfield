# Amazon Vibe Coding 灾难：90 天内 4 起 Sev-1 事故

- **原始 URL**：https://www.getautonoma.com/blog/amazon-vibe-coding-lessons
- **作者**：Autonoma AI
- **发布日期**：2026-03
- **与棕地工程的关联**：企业级 Vibe Coding 失败的最重量级案例——Amazon 内部 AI 编码强制推行导致多起生产事故。

## 事件概要

2025 年 12 月至 2026 年 3 月间，Amazon 至少发生 **4 起 Sev-1 生产事故**，内部文件将事故与「Gen-AI assisted changes」关联。

## 背景

- Amazon 强制要求 **80% 工程师每周使用 Kiro**（Amazon 自研 AI 编码助手）
- 部署了 **21,000 AI 代理**横跨 Amazon Stores
- 目标：**$2B 成本节省**
- 其中一次事故：**6 小时宕机**，估计损失 **630 万订单**

## 关键数据

- **16/18 工程领导人**报告在采用 Vibe Coding 的**前 90 天内**发生过重大质量事故
- Bug 率在采用后 **4-12 周内上升 2-3 倍**
- AI 协助编写的代码包含的重大问题是人工代码的 **1.7 倍**
- **45%** AI 生成代码在首次安全测试中不通过

## SWE-CI Benchmark 实证

对 233 天历史代码库的测试发现：
- **75%+ 模型会引入回归**
- 仅 Claude Opus 超过 50% 零回归率
- 大多数模型在 68 个真实 Python 仓库的 100 个任务中，零回归率低于 0.25

## CodeScene 研究

> AI tools cannot distinguish between code that works and code that's maintainable, generating code that passes tests today but creates bugs later.

不健康的代码库中 AI 生成代码的缺陷风险**显著高于**健康代码库。
