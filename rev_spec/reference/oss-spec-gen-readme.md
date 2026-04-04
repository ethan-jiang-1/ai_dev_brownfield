# spec-gen README

- 原始链接：https://raw.githubusercontent.com/clay-good/spec-gen/main/README.md
- 来源类型：oss
- 作者或机构：clay-good / spec-gen
- 发布时间：README 当前版本，未单列发布日期
- 适用主轴：06-规范恢复、SDD 与 spec-from-code

## 核心摘录

> "Reverse-engineer OpenSpec specifications from existing codebases, then keep them in sync as code evolves."

> "Most software has no specification. The code is the spec."

> "It analyzes your codebase through static analysis, generates structured specifications using an LLM, and continuously detects when code and specs fall out of sync."

> "`spec-gen analyze` ... `spec-gen generate` ... `spec-gen drift`"

## 这份材料说明了什么

- spec-gen 正好命中 `rev_spec` 的关键问题：如何从现有代码逆出规范，并持续检查 drift。
- 它把静态分析、LLM 生成、验证和 drift 检测串起来，明显比“手写 spec”更贴近 brownfield recovery。
- README 中还把 MCP / GraphRAG 风格检索写入定位，说明它不只是导出 OpenSpec 文档，也在试图做代码导航底座。

## 为什么可信

- 官方 README，直接描述项目目标、命令链、阶段和输出结构。

## 对 `rev_spec` 的帮助

- 是 `06` 最重要的一手材料之一，可让“spec-from-code”从概念变成具体流水线。
- 也能向前连接 `01`、`02`：规范恢复依赖静态分析与结构化上下文，而不是纯 prompt。

## 需要继续核实的点

- 真实生成质量、验证准确率和 drift 误报率。
- 对多语言、多服务、复杂历史仓库的成熟度。
