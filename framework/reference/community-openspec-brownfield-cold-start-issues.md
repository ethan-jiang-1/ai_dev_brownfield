# OpenSpec 棕地冷启动相关 GitHub Issues 与社区讨论

- **URL**: https://github.com/Fission-AI/OpenSpec/issues/690 | /issues/724 | /issues/678 | /issues/847 | /discussions/739
- **作者**: kleysonr, alfred-openspec (collaborator), marvingreenberg, steveardis, Ousama Esbel 等
- **日期**: 2026-02-07 至 2026-03-16
- **类型**: 社区讨论 / Feature Request

## Issue #690: opsx-discovery — 遗留代码基线 Spec 引导

**作者**: kleysonr | **日期**: 2026-02-10 | **状态**: Open

> I would like to use the openspecs to evolve legacy codes. The idea would be to bootstrap some specs files beforehand to be used as input in a new opsx-explore / opsx-new call.

**提案内容**：自定义 discovery schema，产出两个工件：
1. `system-spec`：系统概览（业务上下文、技术栈、架构）
2. `domain-map`：领域边界图（含 Mermaid 图支持）

**社区分析的三种集成路径**：
- **Option A**：两阶段工作流——先运行 discovery 生成上下文文件，再手动移到 specs/ 或通过 config.yaml 注入上下文
- **Option B**：修改 generates 路径匹配 spec 目录结构，使 archive/sync 自动工作
- **Option C**：使用 config.yaml 的 context 字段注入 discovery 结果

**关键限制**：Issue #666（硬编码的 spec 格式解析器拒绝非标准格式）是最大障碍。

## Issue #724: 从已实现代码逆向生成 Specs

**作者**: alfred-openspec (Collaborator) | **日期**: 2026-02-18 | **状态**: Open

来源于 Discord 用户 Ousama Esbel（15 人团队滚动推广）的真实需求：

> For team members who prefer to implement features manually with minimal AI assistance, is it possible to generate the specifications and documentation after the code is written?

**三种实现方案**：
- **Option A（推荐）**：新建 `opsx:discover` 技能作为第 11 个工作流模块
- **Option B**：扩展 `/opsx:verify`（不推荐——模糊单一职责）
- **Option C**：集成 #690 的 discovery schema

**关键设计考虑**：逆向生成的 specs 必须捕获**行为契约**（WHAT），而非实现细节（HOW）。

## Issue #678: Archive 合并时的演化语言转换

**作者**: marvingreenberg | **日期**: 2026-02-07 | **状态**: Open

> Delta specs naturally use change-oriented language that makes sense in context... But when these deltas get synced to main specs, that language ends up in the permanent spec, where it reads oddly.

**问题示例**：
- Before: `AND no "Monte Carlo" tab exists` → After: `THEN the tab navigation shows exactly 3 tabs: "Portfolio", "Simulate", and "Compare"`
- Before: `THEN the API receives the same Portfolio JSON structure as before` → After: `THEN the API receives a single Portfolio JSON containing both portfolio data and simulation assumptions`

**关键架构发现**：存在两条独立的 sync 路径：
1. **Agent 驱动同步**（`/opsx:sync`）——LLM 直接编辑主 specs，可以做语义转换
2. **程序化同步**（`openspec archive` CLI）——结构性块操作，无法检测演化语言

## Issue #847: Delta Spec 中未匹配标签场景的严格错误检查

**作者**: coderabbitai[bot] | **日期**: 2026-03-16 | **状态**: Open

MODIFIED 或 REMOVED 标签的 Scenario 如果在主 requirement 中找不到匹配项，当前会静默失败或创建新场景。提案要求产生显式错误。

## Discussion #739: Extract 和 Trace 命令实现代码到 Spec 的可追溯性

**作者**: steveardis | **日期**: 2026-02-21

提案两个新命令：
- **`/opsx:extract`**：扫描整个仓库，AI 自主确定领域边界，产出标准格式 specs
- **`/opsx:trace`**：将每行生产代码映射到 specs，产出追溯性 YAML 文件

**Extract/Trace 循环**：`extract → human review → trace → review gaps → extract again → trace again → repeat until unmapped is empty`

**用例**：理解遗留系统、证明覆盖率（SOC-2/ISO 合规）、捕获 Drift、多目标现代化对比。

## 与棕地工程的关联

这些社区讨论揭示了 OpenSpec 在棕地场景中的关键缺口和演进方向：冷启动尚无内置方案（依赖社区自定义），归档语义需要语言转换，代码到 spec 的可追溯性是强需求但尚未实现。
