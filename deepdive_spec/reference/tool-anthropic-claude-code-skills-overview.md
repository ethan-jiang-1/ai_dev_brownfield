# Anthropic — Claude Code Skills（官方文档摘录）

- **原始 URL**：https://docs.anthropic.com/en/docs/claude-code/skills  
- **机构**：Anthropic  
- **与 OpenSpec 协同**：Skills 是 **执行与工具编排层** 的「剧本」；**变更意图与可审计 SoT** 仍应由 `openspec/specs/` + `openspec/changes/` 承担。团队须约定：**proposal 未定稿前**是否禁用会自动分解任务、spawn 子代理的 bundled skills（避免与 OpenSpec 规划链重复）。

## 机制摘要（原文意译 + 摘录）

> Skills extend what Claude can do. Create a `SKILL.md` file with instructions, and Claude adds it to its toolkit. Claude uses skills when relevant, or you can invoke one directly with `/skill-name`.

- **Custom commands merged into skills**：`.claude/commands/deploy.md` 与 `.claude/skills/deploy/SKILL.md` 均可产生 `/deploy`；**skill 与 command 同名时 skill 优先**。
- **标准**：Claude Code skills 遵循 [Agent Skills](https://agentskills.io/) 开放标准；Claude Code 扩展了 invocation 控制、subagent、动态上下文注入等。

## Bundled skills（与棕地/大规模变更相关）

官方表格（节选）说明 bundled skills 为 **prompt-based**，可 spawn parallel agents、读文件、适配代码库：

- **`/batch`**：大规模并行变更；分解为 5–30 个独立单元；每单元 **独立 git worktree**、测试、开 PR。**Requires a git repository.**

## 存放位置与优先级（摘录）

| Location | Path | Applies to |
| --- | --- | --- |
| Personal | `~/.claude/skills/` … | All your projects |
| Project | `.claude/skills/` … | This project only |
| Plugin | plugin `/skills/` … | Where plugin is enabled |

> When skills share the same name across levels, higher-priority locations win: **enterprise > personal > project**. Plugin skills use a `plugin-name:skill-name` namespace.

## Monorepo 嵌套发现

> When you work with files in subdirectories, Claude Code automatically discovers skills from nested `.claude/skills/` directories… supports monorepo setups where packages have their own skills.

## SKILL.md 结构

- YAML frontmatter（`name` → slash command，`description` → 自动加载触发）+ markdown 指令正文。  
- 可附带 `templates/`、`examples/`、`scripts/` 等，由 `SKILL.md` 引用说明。

## 交叉引用

- 篇 05 深挖正文：`deepdive_spec/digested/05-Agent契约与Skills.md`  
- OpenSpec × Superpowers 治理：`community-openspec-superpowers-integration-issues.md`  
