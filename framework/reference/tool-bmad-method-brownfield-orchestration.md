# BMAD-METHOD v6 — 多智能体棕地编排框架

- **原始 URL**：https://github.com/bmad-code-org/BMAD-METHOD
- **文档站**：https://docs.bmad-method.org/
- **作者**：Brian Madison (@bmadcode / @briantmadison)
- **版本**：v6.2.2（2026-03-26）
- **GitHub Stars**：43,400+
- **与棕地工程的关联**：BMAD 是目前 GitHub 上最大的 AI 多智能体开发框架，v6 起明确支持棕地/已建项目（established projects）工作流，包含 document-project 逆向扫描、project-context.md 约定发现、Quick Flow 轻量路径。

## 核心架构

### 12+ Persona 与 Agent Manifest

BMAD 通过 `agent-manifest.csv` 注册 12+ 特化角色，每个角色拥有独立系统提示、记忆与沟通风格。实际角色包括：

| Agent 代号 | 名称 | 角色定位 |
|-----------|------|---------|
| PM (John) | Product Manager | 协作式 PRD 创建，追问「WHY」 |
| Architect | 架构师 | 技术方案设计 |
| DEV | 开发者 | Story 实现 |
| SM | Scrum Master | Sprint 规划、Story 创建 |
| TEA (Murat) | Test Architect | 企业级测试策略（独立模块） |
| QA (Quinn) | 质量工程师 | 快速测试生成 |
| UX Designer | UX 设计师 | 用户体验设计 |
| Analyst | 分析师 | 头脑风暴与需求分析 |
| Tech Writer | 技术写作 | 文档生成 |
| BMad Master | 编排大师 | 会话协调、Party Mode 主持 |
| Quick-Flow Solo Dev (Barry) | 快速开发者 | Quick Flow 一站式开发 |
| Game Dev agents (6个) | 游戏开发 | BMGD 模块 |

每个 Agent 使用 Loader Stub 模式：`.claude/commands/` 下仅放 ~10 行的薄加载器，真正的 agent 定义存放在 `_bmad/` 目录下的 XML/YAML 文件中。

### 棕地工作流

| 工作流 | 棕地适用性 | 说明 |
|-------|-----------|------|
| `bmad-document-project` | 核心 | 扫描现有代码库，生成 project-knowledge/ |
| `bmad-generate-project-context` | 核心 | 发现既有约定，生成 project-context.md |
| `bmad-quick-dev` | 推荐 | 小修复和小功能，自动检测现有技术栈 |
| `bmad-correct-course` | 推荐 | 需求变更时同步所有制品 |
| `bmad-create-prd` | 兼容 | 为已有系统添加新模块定义需求 |
| `bmad-create-architecture` | 兼容 | 加载 project-context.md 尊重现有模式 |
| `bmad-party-mode` | 兼容 | 多代理对抗审查 |

### document-project 工作流

三种模式：
- **Initial Scan**：首次项目文档化，分析整个代码库结构
- **Full Rescan**：完整文档更新
- **Deep-Dive**：聚焦特定模块或目录

状态管理：通过 `project-scan-report.json` 追踪进度，支持断点续扫（24小时内自动恢复）。

### Party Mode

`bmad-party-mode` 将多个 Agent 拉入同一会话，BMad Master 编排各代理按相关性回应。适用于：
- 重大决策的权衡讨论
- 头脑风暴会议
- 事后复盘（post-mortem）
- Sprint 回顾与规划

已知问题：Party Mode 常运行到 50-100K token 范围，导致 lost-in-the-middle 效应——父工作流的指令被推入上下文中段而被 LLM 遗忘。PR #1569 添加了 Return Protocol 缓解方案。

### Token 经济学

Issue #1343 的详细数据：

| 组件 | Token 占用 | 占 200K 上下文比 |
|------|-----------|-----------------|
| Claude Code 系统提示 + MCP Tools | ~35,000 | 17.5% |
| TEA + ATDD 工作流（最小） | ~16,750 | 8% |
| TEA + ATDD 工作流（完整知识库） | ~172,750 | **86%** |
| SM + Create-Story 工作流 | ~22,130 | 11% |
| DEV + Dev-Story 工作流 | ~19,830 | 10% |

v6 JIT 优化后预期效果：
- TEA 激活：从 86% → 8%（节省 147,600 token）
- DEV 激活：从 25% → 10%
- SM 激活：从 22% → 10%

### Quick Flow vs Full Method 分流

| 维度 | Quick Flow | Full Method |
|------|-----------|-------------|
| 故事规模 | 1-15 stories | 10-50+ stories |
| 适用场景 | Bug 修复、小功能、重构、原型 | 新产品、多组件复杂功能 |
| 跳过制品 | Product Brief、PRD、Architecture | 无 |
| 规划耗时 | 分钟级 | 2-8 小时 |

棕地的 Quick Flow 特点：
- 自动检测现有技术栈
- 分析现有代码模式
- 检测约定并询问确认
- 生成尊重现有代码的上下文丰富 spec

### 棕地 Epic 设计问题

Issue #1823 揭示了 BMAD 在棕地中的 Epic 分拆问题：
- Epic 设计原则假设绿地领域分离架构（auth → content → social）
- 但棕地功能常常所有 Epic 修改同一组文件
- 导致不必要的文件翻搅（file churn）

提议的改进：
1. Epic 提出后做文件重叠检查
2. 预设计方案感知门控
3. 棕地特定的 Epic 范围划定指南

## 参考源

- GitHub: https://github.com/bmad-code-org/BMAD-METHOD
- 文档: https://docs.bmad-method.org/
- DeepWiki: https://deepwiki.com/bmad-code-org/BMAD-METHOD/4.9-brownfield-development
- Issue #1343 (Token 优化): https://github.com/bmad-code-org/BMAD-METHOD/issues/1343
- Issue #1823 (棕地 Epic): https://github.com/bmad-code-org/BMAD-METHOD/issues/1823
- Issue #1629 (架构对比): https://github.com/bmad-code-org/BMAD-METHOD/issues/1629
- PR #1569 (Party Mode 修复): https://github.com/bmad-code-org/BMAD-METHOD/pull/1569
- Issue #2031 (PRD 跳过问题): https://github.com/bmad-code-org/BMAD-METHOD/issues/2031
- Established Projects FAQ: https://docs.bmad-method.org/explanation/established-projects-faq/
- Party Mode 文档: https://docs.bmad-method.org/explanation/party-mode/
- Project Context 文档: https://docs.bmad-method.org/explanation/project-context/
- Quick Flow (DEV.to): https://dev.to/jacktt/bmad-quick-flow-15en
