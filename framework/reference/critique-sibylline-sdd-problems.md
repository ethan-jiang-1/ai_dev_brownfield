# Sibylline Software — The Problems with Spec Driven Development

- **原始 URL**：https://sibylline.dev/articles/2026-01-28-problems-with-spec-driven-development/
- **作者**：Sibylline Software
- **发布日期**：2026-01-28
- **与棕地工程的关联**：技术层面最深入的 SDD 批评——量化了 Markdown 规范的"有损压缩"问题（50K tokens → 15K tokens Markdown → 70-90% 执行率），提出结构化规范（CUE 语言）替代 Markdown。

## 核心内容摘录

### 核心问题：Markdown 无法捕捉意图

> They'll burn 50,000 tokens eliciting precise requirements from you, which they'll turn around and lossily summarize in 15,000 tokens worth of markdown. Even if you spend the time thoroughly reviewing and correcting the spec, when they actually implement it, agents will typically only do 80-90% of what they were instructed to do, and you can't tell what's missing until you actually QA the software.

### 验证瓶颈论

> The agent community has been hyped about orchestration lately, but **the bottleneck in software delivery is currently validation**. Without automated validation, the total quality of the software you're delivering remains constant; you're shipping more, but the quality is proportionately lower given constant effort.

### 解决方案：结构化规范替代 Markdown

推荐的软件建模工具：
- **Gherkin 行为模型**：可理解、有工具支持，可生成 E2E 测试和图表
- **C4 系统模式**：简单有表现力，适合代码生成和高层理解
- **OpenAPI 契约**：互操作性标准
- **UML 序列图**：文档和代码生成的单一真相源

### Arbiter 工具

作者开发了 Arbiter（GitHub 开源），使用 CUE 语言作为规范格式：
- CUE 是声明式语言，看起来像 JSON 但有额外功能
- 可建模 OpenAPI 模式、Zod/Pydantic 类型、Java POM、UML 等
- 规范应足以**可重现地生成系统**——理想情况下可删除现有代码库并用代理群重新生成

### 关键洞见

> Take one thing away from this: **ditch the markdown specs and start getting your agent to create structured artifacts that you can validate and transform.**
