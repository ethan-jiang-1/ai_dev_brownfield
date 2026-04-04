# C4 Model 官方网站

- 原始链接：https://c4model.com/
- 来源类型：official
- 作者或机构：Simon Brown
- 发布时间：页面未单列发布日期
- 适用主轴：04-架构恢复与可视化

## 核心摘录

> "The C4 model is an easy to learn, developer friendly approach to software architecture diagramming"

> "A set of hierarchical abstractions - software systems, containers, components, and code."

> "A set of hierarchical diagrams"

> "Notation independent" / "Tooling independent"

## 这份材料说明了什么

- C4 的核心价值在于分层抽象，而不是某一种具体工具或渲染格式。
- 它天然适合逆向恢复，因为可以从系统、容器、组件逐层向下，和代码恢复的颗粒度匹配。
- 官方还强调与工具无关，这意味着 Mermaid、PlantUML、Structurizr、LLM 生成器都只是实现载体。

## 为什么可信

- 作者官方站点，对模型本身的目标和层次定义是标准一手来源。

## 对 `rev_spec` 的帮助

- 可作为 `04` 中“为何 C4 适合作为逆向后的人类可读产物”的硬依据。
- 也能帮助把“图工具”与“架构表达模型”分开，不混成一个层次。

## 需要继续核实的点

- 在自动生成场景下，LLM 产物如何保证跨层一致性。
- 代码级与组件级之间的映射策略在复杂遗留系统中的稳定性。
