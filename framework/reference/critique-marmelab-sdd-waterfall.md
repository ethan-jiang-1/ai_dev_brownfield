# Marmelab — Spec-Driven Development: The Waterfall Strikes Back

- **原始 URL**：https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html
- **作者**：François Zaninotto (Marmelab CEO, react-admin 主要开发者)
- **发布日期**：2025-11-12
- **与棕地工程的关联**：对 SDD 最尖锐的批评之一——指出 SDD 在既有代码库上"基本不可用"（diminishing returns），棕地越大 SDD 越失效。提出"自然语言开发"作为替代。

## 核心内容摘录

### SDD 的七大缺点

1. **上下文盲区（Context Blindness）**：SDD 代理通过文本搜索和文件导航发现上下文，经常遗漏需要更新的现有函数
2. **Markdown 泛滥（Markdown Madness）**：设计阶段产生过多文本，开发者 80% 时间在读冗长 Markdown
3. **系统性官僚（Systematic Bureaucracy）**：三步设计流程对大多数情况过于繁重，规范含大量重复和想象角落案例
4. **伪敏捷（Faux Agile）**：生成的"用户故事"经常滥用术语
5. **双重代码审查（Double Code Review）**：技术规范中已含代码，需审查两次
6. **虚假安全感（False Sense of Security）**：代理并不总是遵循规范
7. **边际递减（Diminishing Returns）**：SDD 在新项目启动时表现好，但**随应用增长，规范越来越不切题、拖慢开发。对大型既有代码库，SDD 基本不可用**

### 1,300 行规范案例

> Here's an example using GitHub's spec-kit, where a developer wanted to display the current date on a time-tracking app, resulting in **8 files and 1,300 lines of text**.

### 对立方案：自然语言开发（Natural Language Development）

> Give a coding agent a simple enough problem, and it won't go off the rails. Instead of translating complex requirements into complex design documents, we should split complex requirements into multiple simple ones.

作者用 Claude Code 在约 10 小时内构建了一个 3D 雕刻工具，没写任何规范。方法：小功能逐个添加、实时纠正。

### 关键判断

> SDD seems born from the minds of CS graduates who know their project management textbooks by heart and dream of removing developers from the loop. I think it's a missed opportunity to use coding agents to empower a new breed of developers.

> For large existing codebases, SDD is mostly unusable.
