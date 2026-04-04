# GitHub Spec Kit README

- 原始链接：https://raw.githubusercontent.com/github/spec-kit/main/README.md
- 来源类型：official
- 作者或机构：GitHub
- 发布时间：README 当前版本，未单列发布日期
- 适用主轴：06-规范恢复、SDD 与 spec-from-code

## 核心摘录

> "Spec-Driven Development flips the script on traditional software development."

> "Specifications become executable, directly generating working implementations rather than just guiding them."

> "`specify init . --ai claude`"

> "Use the `/speckit.constitution` command ... `/speckit.specify` ... `/speckit.plan` ... `/speckit.tasks` ... `/speckit.implement`"

## 这份材料说明了什么

- Spec Kit 的官方叙事非常明确：它是从规范到实现的工作流套件，而不是逆向恢复工具。
- 它强调阶段化命令链和宪章/规范/计划/任务/实现五段式流程。
- 这说明它更天然偏 greenfield 或 feature-level planning，而不是直接从旧代码恢复规范。

## 为什么可信

- GitHub 官方 README，直接定义项目哲学、命令和推荐流程。

## 对 `rev_spec` 的帮助

- 可帮助 `06` 更准确地区分“规范驱动开发框架”和“spec-from-code 逆向工具”。
- 也能避免把 Spec Kit 误写成 brownfield recovery 主工具；它更像后续治理框架。

## 需要继续核实的点

- brownfield extension 与官方主线之间的关系。
- 在已有老系统上导入这套流程时的实际冷启动成本。
