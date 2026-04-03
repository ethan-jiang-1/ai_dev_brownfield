# GitHub Release — OpenSpec v1.0.0（OPSX）

- **原始 URL**：https://github.com/Fission-AI/OpenSpec/releases/tag/v1.0.0  
- **发布日期**：2026-01-26  
- **与 OpenSpec 协同**：**事实源** 级变更——工作流从旧 slash 命令迁移到 **OPSX**；配置生成策略变化（见 Breaking changes）。

## Breaking changes（摘录）

- 旧命令移除：`/openspec:proposal`、`/openspec:apply`、`/openspec:archive` **不再存在**。  
- **不再生成** 工具专属文件：`CLAUDE.md`、`.cursorrules`、`AGENTS.md`、`project.md` 等（升级时 `openspec init` 会清理过时配置，**需确认**）。  
- 升级指引：https://github.com/Fission-AI/OpenSpec/blob/main/docs/migration-guide.md  

## OPSX 命令表（Release 摘录）

| Command | 作用 |
| --- | --- |
| `/opsx:explore` | 先想清楚再开 change |
| `/opsx:new` | 新建 change |
| `/opsx:continue` | 逐步生成各 artifact |
| `/opsx:ff` | 一次性生成规划类 artifacts |
| `/opsx:apply` | 按 tasks 实现 |
| `/opsx:verify` | 核对实现与工件一致 |
| `/opsx:sync` | delta → 主 specs |
| `/opsx:archive` | 归档 |
| `/opsx:bulk-archive` | 多 change 归档与冲突检测 |
| `/opsx:onboard` | 引导全流程 |

## 架构要点（摘录）

- **Action-based workflow**：任意时刻可编辑 artifact，**状态由 artifact graph 跟踪**（非死板线性）。  
- **Dynamic instructions**：context + rules + templates；AI 通过 CLI **查实时状态** 而非静态大 prompt。  
- **Semantic spec syncing**：delta 使用 `## ADDED Requirements` / `## MODIFIED Requirements` 等标记。  
- **Agent Skills**：**单一** `.claude/skills/`（等）目录，替代多文件散落；声称支持 Claude Code、Cursor、Windsurf 等 **21+ 工具**（以 release 列表为准）。  
- **Custom schemas**：`openspec/schemas/` 自定义工作流。

## 交叉引用

- `verify` 更早引入：[tool-openspec-github-release-v0.20-verify.md](./tool-openspec-github-release-v0.20-verify.md)  
- 深挖：[05-Agent契约与Skills-AGENTS-规则-OWASP.md](../digested/05-Agent契约与Skills-AGENTS-规则-OWASP.md)、[02-Harness与CI门控-与openspec同仓.md](../digested/02-Harness与CI门控-与openspec同仓.md)  
