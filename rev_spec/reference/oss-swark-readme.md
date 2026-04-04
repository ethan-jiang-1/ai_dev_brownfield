# Swark README

- 原始链接：https://raw.githubusercontent.com/swark-io/swark/main/README.md
- 来源类型：oss
- 作者或机构：swark-io
- 发布时间：README 当前版本，未单列发布日期
- 适用主轴：04-架构恢复与可视化

## 核心摘录

> "Swark is a VS Code extension that allows creating architecture diagrams from code automatically using large language models (LLMs)."

> "Swark is directly integrated with GitHub Copilot, and requires no authentication or API key."

> "Swark generates diagrams in Mermaid.js"

> "Swark automatically adjusts the number of retrieved files to match the LLM max token limit."

## 这份材料说明了什么

- Swark 明显属于“开发者桌面侧的轻量可视化工具”，强调几秒内从代码自动生成 Mermaid 图。
- 它不是确定性静态分析器，而是直接依赖 LLM + Copilot 的解释能力。
- 官方也承认会按 token 上限自动调节读取文件数，这说明它仍受上下文窗口约束。

## 为什么可信

- 官方 README，对工具的使用方式、依赖与能力边界描述清楚。

## 对 `rev_spec` 的帮助

- 可用于 `04` 中区分“便捷演示型工具”和“可持续集成的架构恢复流水线”。
- 也能说明 LLM 图生成虽然方便，但仍受文件采样与上下文预算影响。

## 需要继续核实的点

- Mermaid 图在复杂多层架构下的准确率和可维护性。
- 与 AST/依赖图驱动方案相比的稳定性差异。
