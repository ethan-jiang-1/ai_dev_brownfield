# Repomix 官方指南

- 原始链接：https://repomix.com/guide/
- 来源类型：official
- 作者或机构：Repomix
- 发布时间：未在页面显式标注
- 适用主轴：01-上下文工程与仓库摄取

## 核心摘录

> "Repomix is a tool that packs your entire repository into a single, AI-friendly file."

> "Core Features: AI-Optimized Output, Token Counting, Git-Aware, Security-Focused, Multiple Output Formats."

> "You'll find a `repomix-output.xml` file containing your entire repository in an AI-friendly format."

## 这份材料说明了什么

- Repomix 的定位非常明确：它首先是“整仓打包器”，把仓库变成单个 AI 友好文件，而不是语义级仓库理解系统。
- 官方强调的价值点是输出格式、token 计数、遵守 `.gitignore`、安全检查，而不是跨文件语义建模。
- 这意味着它更适合作为“广度摄取”入口，而不是“深度理解”本身。

## 为什么可信

- 官方产品文档，直接描述项目的设计目标、核心特性与基本工作方式。
- 对“它到底是什么工具”这类问题，可信度高于二手评测或社区口碑。

## 对 `rev_spec` 的帮助

- 可作为 `01` 中“扁平化摄取工具”的一手依据。
- 支撑“整仓打包解决的是上下文可用性，不等于高质量结构理解”的论点。

## 需要继续核实的点

- 大仓分片与压缩策略的具体实现细节。
- 与同类工具相比的真实成本、token 规模和效果差异。
