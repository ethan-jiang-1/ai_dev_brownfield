# Traycer — 外循环架构师与验证引擎

- **原始 URL**：
  - https://traycer.ai/blog/multi-model-architecture
  - https://traycer.ai/blog/build-with-intent-ship-with-confidence
  - https://traycer.ai/blog/epic-mode-turning-intent-to-code
  - https://traycer.ai/blog/ralph-loops-bart-orchestrates
  - https://docs.traycer.ai/tasks/verification
  - https://docs.traycer.ai/tasks/phases
- **创始人**：Tanveer Gill（CEO），13 年软件开发经验，前 FluxNinja CTO（架构 Aperture 开源负载管理工具）、前 Nutanix Sr. Staff Architect
- **公司**：Traycer, Inc.，2024 年 2 月创立，旧金山湾区，SOC2 Type 2 认证，GDPR 合规，10 万+ 用户
- **与棕地工程的关联**：外循环验证、Drift 检测、多模型矩阵，直接回应 AI 在棕地中引发的架构漂移问题

## 核心定位：外循环（Outer Loop）

> Most AI dev tools live directly in the inner loop: generate code from a prompt, patch a file, and run tests. Traycer sits in the outer loop: Planning complex changes, Decomposing them into sensible phases and tasks, Gathering context from large codebases and the web, Verifying and reviewing the changes produced by code-gen agents.

Traycer **不写业务代码**，而是做外循环规划与验证：决定应该做什么、哪些文件/服务受影响、变更是否尊重约束并避免回归。

## 多模型矩阵（Multi-Model Ensemble）

Traycer 不依赖单一模型，而是将模型当作专家团队：

| 角色 | 模型 | 职责 |
|------|------|------|
| 规划与任务分解 | Sonnet-4.5 | 主干模型，生成阶段/计划 |
| 验证与代码审查 | GPT-5.1 | 代码分析、review、debugging |
| 快速上下文侦察 | Grok-4.1-fast (xAI) | 并行 scout，快速扫描相关文件 |
| 大上下文摘要 | GPT-5.1-mini | 总结大型工具调用输出 |
| 低延迟 Web 查询 | parallel.ai | 外部文档/模式查找 |

设计原则：
1. **用对的模型做对的事**：规划、验证、上下文收集是不同专业
2. **思考与收集分离**：快速模型收集原始素材，强模型深度思考
3. **处处并行**：扇出任务（repo 扫描、搜索）以降低延迟
4. **支持任意实现代理**：外循环结构化，内循环可换（Cursor、Claude Code、Copilot 等）

## Epic Mode — 微规范系统

> Giant specs fail for the same reason giant prompts fail. They collapse too many decisions into one blob.

Epic Mode 使用**微规范（Mini-specs）**替代巨型 PRD：
- 一个 Epic = 一个规范系统：PRD、技术计划、边缘情况澄清、线框图等，各自范围紧凑
- **双向对话式规范编写**：AI 不仅生成文本，还主动**引出（elicit）**约束、边缘情况、「隐形规则」
- **头脑风暴环节**：挑战假设、探索替代方案、从多角度压力测试
- **票据分解**：将意图直接分解为可执行票据，带验收标准

## 验证（Verification）

> Traycer analyzes agent's implementation against your original plan and creates categorized review comments for any issues found.

**验证评论分级**：

| 级别 | 含义 |
|------|------|
| Critical | 阻塞核心功能或计划需求，必须首先修复 |
| Major | 影响行为或 UX 的重大问题，可能有临时方案 |
| Minor | 不阻塞功能的打磨项 |
| Outdated | 因实现变更已不再相关的评论 |

**验证流程**：
- 比对代理的实现与原始计划
- 生成可操作的 review 评论
- 可逐条修复、批量选择修复、或全量修复
- 支持**重新验证**（聚焦已识别问题）和**全新验证**（完全重新分析）

## Bart 编排器 — 进化 Ralph Loop

> If Ralph is "keep iterating," Bart is: Observe what's happening across the system, Steer the task graph as reality changes, Verify continuously, Escalate to humans when needed.

Ralph Loop 的局限：单代理尝试过多、任务边界模糊、跨依赖破坏。
Bart（Smart YOLO）的差异化：
- **始终持有全局视图**：监控已实现内容、失败情况、约束违反、阻塞票据
- **持续转向**：拆分过大票据、合并不应分离的票据、重排依赖序
- **冲突升级**：当实现与规范冲突时，不幻觉新真相，而是暂停并呈现选项

## 关键引述

> "Unplanned codebases behave like unplanned cities: brittle, inconsistent, expensive to extend." — Traycer Blog

> "The magic fades when requirements are fuzzy, constraints are hidden, or a design choice unravels weeks later." — Tanveer Gill
