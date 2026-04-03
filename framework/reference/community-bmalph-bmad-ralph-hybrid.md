# bmalph — BMAD + Ralph 混合框架

- **原始 URL**：https://dev.to/lacow/bmalph-bmad-planning-ralph-autonomous-loop-glued-together-in-one-command-14ka
- **GitHub**：https://github.com/LarsCowe/bmalph
- **作者**：Lars Cowe (LarsCowe)
- **发布日期**：2026-01（首发），持续更新至 2026-03（v2.11.0）
- **与棕地工程的关联**：首个公开的 SDD 框架组合案例——BMAD 做规划 + Ralph 做自主实现，验证了「组合打法」的可行性。

## 核心理念

> "Separate thinking from doing."

解决的核心问题：AI 编码助手擅长写代码，但在跨 session 时丢失架构决策上下文。

## 工作流

- **Phase 1-3（BMAD 规划）**：Analyst → PM → Architect 三角色交互产出 PRD、架构、UX 规范、用户故事。文档持久化在 `_bmad-output/`。
- **Phase 4（Ralph 实现）**：自主循环——取故事→先写测试→实现→提交→下一个故事。持久规范使 story 8 仍可引用 story 1 的决策。

## 多平台支持

| 平台 | 层级 | 支持范围 |
|------|------|---------|
| Claude Code | Full (Phase 1-4) | BMAD + Ralph 循环 |
| OpenAI Codex | Full (Phase 1-4) | BMAD + Ralph 循环 |
| Cursor | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |
| Windsurf | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |
| GitHub Copilot | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |
| Aider | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |

## 作为「组合打法」的典型案例

bmalph 验证了框架组合的核心模式：
- **规划层**用 BMAD 的多智能体深度协作
- **执行层**用 Ralph 的 TDD 自主循环
- **粘合层**通过持久化文档（`_bmad-output/`）传递上下文

325+ GitHub stars（截至 2026-03），TypeScript 编写。
