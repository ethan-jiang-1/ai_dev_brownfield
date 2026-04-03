# bmalph — BMAD 规划 + Ralph 自主循环统一框架

- **原始 URL**：https://github.com/LarsCowe/bmalph
- **DEV.to 文章**：https://dev.to/lacow/bmalph-bmad-planning-ralph-autonomous-loop-glued-together-in-one-command-14ka
- **作者**：LarsCowe
- **GitHub Stars**：336
- **版本**：v2.11.0（2026-03）
- **与棕地工程的关联**：bmalph 将 BMAD 的结构化规划（Phase 1-3）与 Ralph 的自主实现循环（Phase 4）胶水整合，解决了「AI 编码助手不记上下文」的棕地核心痛点。

## 核心理念

> I built Bmalph because I kept running into the same problem: AI coding assistants are great at writing code, but terrible at remembering why you made a decision three features ago.

**思考与执行分离**：Phase 1-3 是人机协作的 BMAD 规划（Analyst → PM → Architect），Phase 4 是 Ralph 自主实现循环（从 `@fix_plan.md` 取故事 → TDD → 实现 → 提交 → 下一个）。

## 四阶段架构

| Phase | 引擎 | 模式 | 产出 |
|-------|------|------|------|
| 1-3 | BMAD | 人机交互 | Product Brief, PRD, UX, Architecture, Stories |
| 4 | Ralph | 自主循环 | 代码、测试、Git 提交 |

关键区别：Ralph 实现 Story 8 时仍能参考 Story 1 的决策，因为 BMAD 规划文档持久化在 `_bmad-output/` 中。

## 多平台支持

| 平台 | 层级 | 功能 |
|------|------|------|
| Claude Code | Full (Phase 1-4) | BMAD + Ralph loop |
| OpenAI Codex | Full (Phase 1-4) | BMAD + Ralph loop |
| OpenCode | Full (Phase 1-4) | BMAD + Ralph loop |
| Cursor | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |
| GitHub Copilot | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |
| Windsurf | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |
| Aider | Instructions-only (Phase 1-3) | 仅 BMAD 规划 |

层级分裂原因：Ralph 是 bash 循环，需要可脚本化的 CLI（`claude` 或 `codex` 命令行）。

## 棕地意义

bmalph 试图回答一个棕地核心问题：如何在多会话 AI 开发中保持上下文连续性？

- BMAD 规划文档作为持久化上下文锚点
- Ralph 循环每次迭代使用新上下文窗口（避免 context rot）
- 自动升级不覆盖 `_bmad-output/` 制品

**路线图**：
- Story 级 diff 摘要
- 自动上下文再生（Ralph 卡住时自动运行 GPC 刷新上下文）
- 多代理 Ralph（测试/实现/评审分离会话）

## 参考源

- GitHub: https://github.com/LarsCowe/bmalph
- DEV.to: https://dev.to/lacow/bmalph-bmad-planning-ralph-autonomous-loop-glued-together-in-one-command-14ka
- Ralph 原项目: https://github.com/snarktank/ralph
