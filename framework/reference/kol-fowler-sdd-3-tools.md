# Martin Fowler — Understanding SDD: Kiro, spec-kit, and Tessl

- **原始 URL**：https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- **作者**：Martin Fowler (Thoughtworks)
- **发布日期**：2026（Exploring Gen AI 系列）
- **与棕地工程的关联**：Fowler 对三大 SDD 工具的深度评测，特别指出棕地引入成本高、现有工具未充分解决棕地问题。

## 核心定义

> "A spec is a structured, behavior-oriented artifact — or a set of related artifacts — written in natural language that expresses software functionality and serves as guidance to AI coding agents."

### 三级成熟度模型

1. **Spec-first**：写规范→用于开发→任务完成后可丢弃
2. **Spec-anchored**：规范持久化，持续用于功能演进与维护
3. **Spec-as-source**：规范为唯一人类编辑制品，人类永不直接修改代码

### 关键棕地观察

> "For two of the three tools I tried it also seems to be even more work to introduce them into an existing codebase, therefore making it even harder to evaluate their usefulness for brownfield codebases."

### 核心批评

1. **One-size-fits-all 问题**：Kiro 和 spec-kit 各提供一个固定工作流，对不同规模问题适配差
2. **Markdown 审查过载**：spec-kit 生成大量 Markdown 文件，"I'd rather review code than all these markdown files"
3. **虚假控制感**：即便有模板/工作流/检查清单，AI 仍频繁不遵循指令
4. **MDD 前车之鉴**：Spec-as-source 让 Fowler 联想到 Model-Driven Development——MDD 从未在业务应用中普及，LLM 去掉了部分约束但引入了非确定性
5. **德语词 "Verschlimmbesserung"**：在试图改善的过程中反而使事情变得更糟

### Spec vs Memory Bank 区分

- **Spec**：仅与创建/变更特定功能的任务相关
- **Memory bank**（如 rules files、产品描述）：所有 AI 编码会话中通用的上下文
