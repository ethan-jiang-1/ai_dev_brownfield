# GitHub spec-kit 社区：棕地讨论与扩展提案

- **原始 URL**：
  - Discussion #746: https://github.com/github/spec-kit/discussions/746
  - Issue #1436: https://github.com/github/spec-kit/issues/1436
  - Issue #1541: https://github.com/github/spec-kit/issues/1541
  - brownfield-extensions: https://github.com/wcpaxx/spec-kit-brownfield-extensions
- **作者/机构**：GitHub spec-kit 社区
- **发布日期**：2025-2026
- **与棕地工程的关联**：社区对 spec-kit 棕地适配需求的一手讨论，包括多仓协调、宪章模板保护、brownfield-bootstrap 扩展提案。

## Discussion #746：复杂棕地项目

核心挑战：
- 如何集成已有的架构指南和编码约定（可从 constitution.md 引用外部 .cursor/rules/ 文件）
- 跨多个仓库（Web app + 微服务 + 公共模块）的协调变更
- 规范变更时不可能重新实现整个特征——需要明确区分 spec 作为 source-of-truth 与实际特征变更工作量

## Issue #1436：Brownfield Bootstrap 扩展提案

提出 `/speckit.brownfield-bootstrap` 命令：

- **自动项目发现**：扫描项目结构识别技术栈、框架、模式
- **多模块支持**：Maven/Gradle 多模块、Node.js Monorepo、Go/Rust workspace
- **定制宪章**：生成反映实际项目原则的宪章（非通用模板）
- **TDD 纪律**：在所有模板中内嵌 TDD 要求
- **架构逆向工程**：从现有代码提取「架构 DNA」

## Issue #1541：宪章模板保护

- constitution 模板应放在 `.specify/templates/constitution.md`
- 首次初始化复制到 `.specify/memory/constitution.md`
- 后续重新初始化时保留用户定制版本，不覆盖

## wcpaxx/spec-kit-brownfield-extensions

社区第三方扩展（MIT 许可，v0.0.3-beta）：
- `/speckit.brownfield-bootstrap.init`：为已有项目初始化 SDD 工作流
- `brownfield-skills`：从项目分析生成高级开发者专业知识
- `brownfield-ears`：将需求转换为 EARS 格式
