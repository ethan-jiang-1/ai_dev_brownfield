# GitHub 关键仓库元数据快照（2026-04-04）

- 原始链接：
  - https://github.com/yamadashy/repomix
  - https://github.com/coderamp-labs/gitingest
  - https://github.com/Aider-AI/aider
  - https://github.com/tree-sitter/tree-sitter
  - https://github.com/cogniplex/codemem
  - https://github.com/FSoft-AI4Code/CodeWiki
  - https://github.com/AIDotNet/OpenDeepWiki
  - https://github.com/daeisbae/open-repo-wiki
  - https://github.com/Fission-AI/OpenSpec
  - https://github.com/clay-good/spec-gen
  - https://github.com/bmadcode/BMAD-METHOD
  - https://github.com/qodo-ai/qodo-cover
  - https://github.com/github/spec-kit
  - https://github.com/swark-io/swark
- 来源类型：official
- 作者或机构：GitHub 上各项目官方仓库页面
- 发布时间：快照采集时间为 2026-04-04
- 适用主轴：01-上下文工程；02-AST 与语义锚点；03-Wiki；04-架构恢复；05-测试安全网；06-规范恢复；07-智能体编排；08-综合路线图；09-选型对照表

## 采集口径

- 本快照只记录 GitHub 官方仓库页可直接读取的**创建时间**与**stars**，用于判断“生态热度”和“出现时间”这类弱信号。
- 这些信号**不能直接等价**于 brownfield 适配性、工程成熟度或推荐优先级。
- 闭源产品（如 Google Code Wiki、Claude Code、Cursor）不适用 GitHub stars 口径，应另看官方发布、生态位置和部署约束。

## 核心数据

| 仓库 | stars（2026-04-04 快照） | GitHub 仓库创建时间 |
|------|--------------------------|---------------------|
| `Aider-AI/aider` | 42,785 | 2023-05-09 |
| `tree-sitter/tree-sitter` | 24,476 | 2013-11-06 |
| `yamadashy/repomix` | 22,995 | 2024-07-13 |
| `coderamp-labs/gitingest` | 14,259 | 2024-11-29 |
| `github/spec-kit` | 85,167 | 2025-08-21 |
| `bmadcode/BMAD-METHOD` | 43,504 | 2025-04-13 |
| `Fission-AI/OpenSpec` | 37,150 | 2025-08-05 |
| `qodo-ai/qodo-cover` | 5,347 | 2024-05-18 |
| `AIDotNet/OpenDeepWiki` | 3,031 | 2025-04-27 |
| `swark-io/swark` | 1,656 | 2024-10-25 |
| `FSoft-AI4Code/CodeWiki` | 831 | 2025-06-25 |
| `daeisbae/open-repo-wiki` | 273 | 2024-12-14 |
| `clay-good/spec-gen` | 72 | 2026-01-31 |
| `cogniplex/codemem` | 7 | 2026-02-27 |

## 这份材料说明了什么

- `Aider`、`repomix`、`tree-sitter` 这类基础设施已经有明显生态热度，可视作“公开市场已经验证有大量人在试”的路线。
- `OpenSpec`、`Spec Kit`、`BMAD` 在 2025 年之后增长很快，说明“AI 编码工作流/规范工作流”本身是高热方向，但这不等于它们已经天然适配遗留系统冷启动。
- `spec-gen`、`CodeMEM` 很新，方向值得跟踪，但在选型时应归入“可信线索/早期项目”，不宜直接写成成熟主方案。
- `qodo-cover` stars 不低，但结合 README 的停维护声明，能说明“热度高 != 当前应优先采用”。

## 为什么可信

- 全部数据来自项目官方 GitHub 仓库页面本身，而不是第三方榜单。
- 对“仓库何时公开可见”“当前大概有多少 stars”这类问题，GitHub 官方页面是最直接的一手来源。

## 对 `rev_spec` 的帮助

- 可为 `09-选型对照表与决策矩阵` 提供“热度信号”和“出现时间”两类辅助维度。
- 也能帮助 `08-综合路线图` 区分“经典基础设施”“高热工作流框架”“仍偏早期的探索项目”。

## 需要继续核实的点

- stars 增长速度和活跃维护状态需要持续复查，尤其是新项目。
- GitHub 热度无法覆盖闭源产品和企业内部采用情况。
- 真正影响 brownfield 选型的仍是：是否需要 LLM、是否可自托管、是否有安全网、是否适配项目规模、是否能持续维护。
