# OWASP — Secure Agent Playbook

- **原始 URL**：https://github.com/OWASP/secure-agent-playbook
- **作者/机构**：OWASP Foundation
- **发布日期**：2025-2026（持续更新）
- **与棕地工程的关联**：为 AI 编码代理提供结构化安全操作手册，15 个安全技能覆盖 CWE/ASVS/WSTG/NIST 800-53，可直接作为棕地项目 constitution.md 中安全约束条目的模板来源。

## 定位

> The playbook is not a framework or library—it's a collection of documented security procedures that any AI agent can execute.

## 核心特性

- **15 个安全技能**：涵盖依赖 CVE 扫描、提示注入测试、多代理威胁建模等
- **结构化输出**：每个发现包含严重等级、CWE 映射、OpenCRE 交叉引用、证据片段、修复代码
- **跨标准追溯**：链接到 CWE、ASVS、WSTG、NIST 800-53（通过 OpenCRE）
- **Claude Code 插件集成**：支持本地开发的独立使用

## 与宪章的关系

OWASP Secure Agent Playbook 可以作为 constitution.md 中安全条目的**来源模板**：
- 每个安全技能对应一个或多个可编入宪章的约束条目
- CWE 映射与 Constitutional SDD 论文中的原则结构完全兼容
- 提供了从通用安全标准到具体 AI 代理行为约束的桥接

## 相关资源

- **OWASP Secure Coding Practices (Markdown)**：https://github.com/vchirrav/owasp-secure-coding-md
  - Markdown 优化版，面向 AI 代理和 LLM，22 个安全域
- **Microsoft Agent Governance Toolkit**：https://github.com/microsoft/agent-governance-toolkit
  - 策略执行、零信任身份、执行沙箱、覆盖 OWASP Agentic Top 10
