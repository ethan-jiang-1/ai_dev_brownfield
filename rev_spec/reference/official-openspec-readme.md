# OpenSpec README

- 原始链接：https://raw.githubusercontent.com/Fission-AI/OpenSpec/main/README.md
- 来源类型：official
- 作者或机构：Fission AI / OpenSpec
- 发布时间：README 当前版本，未单列发布日期
- 适用主轴：06-规范恢复、SDD 与 spec-from-code

## 核心摘录

> "built for brownfield not just greenfield"

> "OpenSpec adds a lightweight spec layer so you agree on what to build before any code is written."

> "Run `/opsx:propose` ... `/opsx:apply` ... `/opsx:archive`"

> "OpenSpec is lighter and lets you iterate freely."

## 这份材料说明了什么

- OpenSpec 官方明确把自己放在 brownfield-friendly 的位置上，这一点和 Spec Kit 的主叙事不同。
- 它更轻、更迭代式，以 change folder / artifact-guided workflow 为中心。
- 这也说明在 `rev_spec` 里讨论 OpenSpec 时，要把它放在“恢复后治理与持续变更”层，而不是把它当成理解代码的前端工具。

## 为什么可信

- 官方 README，对项目哲学、CLI 工作流和与竞品的自我定位有直接说明。

## 对 `rev_spec` 的帮助

- 强化 `06` 中 “OpenSpec 更适合 brownfield 增量治理” 的论述。
- 也能为 `08` 的 agent 编排提供接口，因为它的命令式流程天然适合被 agent 调用。

## 需要继续核实的点

- 当前支持工具列表、不同 profile 的稳定性。
- 在大型多模块遗留仓中的冲突管理、归档追溯与团队协作细节。
