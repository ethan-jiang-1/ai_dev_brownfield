# tree-sitter 官方介绍

- 原始链接：https://tree-sitter.github.io/tree-sitter/
- 来源类型：official
- 作者或机构：tree-sitter 项目
- 发布时间：未在页面显式标注
- 适用主轴：02-AST、语义锚点与类型解析

## 核心摘录

> "Tree-sitter is a parser generator tool and an incremental parsing library."

> "It can build a concrete syntax tree for a source file and efficiently update the syntax tree as the source file is edited."

> "Fast enough to parse on every keystroke in a text editor."

> "Robust enough to provide useful results even in the presence of syntax errors."

## 这份材料说明了什么

- tree-sitter 的官方定位是“增量解析基础设施”，不是高层语义理解产品。
- 它最重要的价值在于：可构建具体语法树、可增量更新、对语法错误有韧性、可嵌入各种工具。
- 对逆向恢复来说，它更像统一底座，让后续的符号抽取、结构切片、查询与图谱构建成为可能。

## 为什么可信

- 项目官方文档，对其目标、边界和支持生态的表述具有最高优先级。

## 对 `rev_spec` 的帮助

- 支撑 `02` 中“为什么 AST 是深度理解的底座，而不是可有可无的增强项”。
- 也有助于把 tree-sitter 与上层工具区分开：前者是基础设施，后者是应用层封装。

## 需要继续核实的点

- tree-sitter 与类型系统、语义索引、SCIP 等更强语义层的组合效果。
- 在多语言混合仓和不完整代码上的真实边界。
