# Harness 治理工程与自动化背压

> **自包含摘要**：给出 **Agent = Model + Harness** 的心智模型；说明为何要用**确定性**工程框住**非确定性**模型；**AI 可消费的 Lint/报错**如何把违规变成自愈循环；以及 **Ralph Wiggum Loop** 一类持续脚本如何用测试/类型/扫描形成**背压**，防止长时自主运行失控。

## Agent = Model + Harness

Martin Fowler 等在棕地语境下的提法：**智能体 = 大模型 + 治理约束（Harness）**。模型输出概率性；必须通过**确定性系统**限制越界行为并提供纠错闭环。

## AI 专用的 Lint 与修复指令

OpenAI 内部 **Agent-first** 代码库实践（文中叙述）：传统「测挂了再改」不够；可编写自定义 **Linter**（语法与架构边界检查），在违规时抛出**面向模型的修复说明（Remediation instructions）**，使智能体能据报错**自修复**，减轻人类逐条审查负担。

（该点为行业转述；落地时请结合自家静态分析与 CI 设计。）

## Ralph Wiggum Loop 与背压

开源社区流行的自动化模式：持续运行的脚本循环——**读规范 → 取最高优先级未完成项 → 改代码 → 标记完成 → 再循环**。关键在于 **Backpressure**：以测试、类型检查、安全扫描等作为**下游阻力**；不符合现存规范的产出会被**打回重做**，避免智能体长时间无人看管后偏离轨道。

## 延伸阅读（同目录）

- 行为等效与钢线：`01-行为规约与钢线策略.md`  
- 规范先行与工作流：`03-SDD与BMAD文档切片.md`  
- 重构前安全网：`04-特征表述测试.md`

## 本片段引用

6. Harness engineering for coding agent users — Martin Fowler: https://martinfowler.com/articles/harness-engineering.html  
7. Harness Engineering: What It Means for QA — Test Collab: https://testcollab.com/blog/harness-engineering  
10. learn-harness-engineering（Harness 学习/示例仓库，可与 Loop 实践对照）: https://github.com/walkinglabs/learn-harness-engineering  

（OpenAI 内部 Linter 叙事、Ralph Wiggum 具体仓库见社区讨论与原文上下文；未单独列入源文编号表。）
