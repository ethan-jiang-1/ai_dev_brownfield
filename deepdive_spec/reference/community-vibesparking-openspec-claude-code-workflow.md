# Vibe Sparking — OpenSpec + Claude Code 工作流（实操长文）

- **原始 URL**：https://www.vibesparking.com/en/blog/ai/openspec/2025-10-17-openspec-claude-code-dev-process/  
- **作者 / 站点**：Vibe Sparking AI  
- **日期**：2025-10-17  
- **与 OpenSpec 协同**：**命令级** happy path、CLI cheat sheet、`validate --strict`、delta 头格式、**何时 propose vs 直接改**——适合团队 onboarding。**版本注意**：文内部分表述针对 **pre-1.0**（例如根目录 `AGENTS`、`openspec apply`、三阶段措辞）；**v1.0 OPSX** 后请以 [tool-openspec-github-release-v1-opsx.md](./tool-openspec-github-release-v1-opsx.md) 与官方 [migration guide](https://github.com/Fission-AI/OpenSpec/blob/main/docs/migration-guide.md) **校准命令名**。

## 核心原则（摘录）

- `openspec/specs` = 已交付真相。  
- 行为/架构/安全/性能类变更从 `changes/[id]` 出发。  
- 三阶段循环：Create change → Implement tasks → Archive。  
- Claude Code 以 OpenSpec 为权威上下文。

## CLI 备忘（摘录；子命令以当前 CLI 为准）

```
openspec list
openspec list --specs
openspec show [item]
openspec diff [change]
openspec validate [item] --strict
openspec init [path]
openspec update [path]
openspec archive [change] [--yes|-y]
```

常用 flag：`--json`、`--strict`、`--yes`（CI 友好）。

## Delta 格式提醒（摘录）

- `## ADDED|MODIFIED|REMOVED|RENAMED Requirements`  
- `MODIFIED` 须 **完整替换块** 而非 diff 片段。  
- Scenario 须 `#### Scenario:` 四级标题。

## Propose vs 直接改（文中决策表摘要）

**Propose**：新能力、破坏式 API/Schema、架构模式迁移、影响行为的性能/安全策略。  

**可直接改**：恢复意图的 bugfix、文案/注释、非破坏依赖升级、小配置、覆盖既有行为的测试。

## 交叉引用

- [05-Agent契约与Skills-AGENTS-规则-OWASP.md](../digested/05-Agent契约与Skills-AGENTS-规则-OWASP.md)  
- [02-Harness与CI门控-与openspec同仓.md](../digested/02-Harness与CI门控-与openspec同仓.md)  
