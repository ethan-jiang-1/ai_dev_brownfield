# BSWEN — OpenSpec vs Superpowers：选型与互补框架

- **原始 URL**：https://docs.bswen.com/blog/2026-03-27-openspec-vs-superpowers/  
- **作者**：BSWEN（docs.bswen.com）  
- **发布日期**：2026-03-27  
- **与 OpenSpec 协同**：提供**可引用的第三方实证对比**（一周双框架真项目测试），结论偏向 **OpenSpec = 决策可追溯 / 合规审计 / specs 知识库**；**Superpowers = TDD 强制、worktree、子代理审查**。

## 核心论断（原文摘录）

> After spending a week testing both frameworks on real projects, I finally understand the core difference: **OpenSpec excels at decision traceability, while Superpowers excels at execution quality.**

> Here's the fundamental question you need to answer: **Does your team care more about documenting why changes were made, or enforcing how changes are implemented?**

## OpenSpec 侧「痛点」（文中对棕地/企业语境有用）

- **No TDD Enforcement**：框架假设团队自律写测试。  
- **Single Agent Model**：无内置多代理 code review，依赖自检或人工 PR。  
- **Manual Git Workflow**：分支隔离需团队自行规范。

## Superpowers 侧「痛点」

- **No Spec Management**：无独立 `specs/` 知识库，设计易散落在 design/plan 中。  
- **Platform Dependency**：需支持 subagent 的平台（Claude Code、Cursor、Codex、Gemini CLI 等）。  
- **Token Cost**：多代理成本显著。

## 对比表（文中维度摘要）

| 维度 | OpenSpec | Superpowers |
|------|----------|-------------|
| Core Focus | Change management | Code quality |
| TDD | Optional | Mandatory |
| Multi-Agent | No | Yes |
| Spec Storage | Independent specs/ | Embedded in design flow |
| Change Audit Trail | proposal→archive 完整 | plan→PR 偏部分 |

## 最终归纳（原文）

> The choice between OpenSpec and Superpowers isn't about which is "better" - it's about which problem you're solving. **OpenSpec solves the "why did we make this change?" problem. Superpowers solves the "is this code correct?" problem.**
