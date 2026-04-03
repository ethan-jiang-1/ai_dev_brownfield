# OpenSpec (Fission AI) — 棕地优先的 SDD 框架

- **URL**: https://github.com/Fission-AI/OpenSpec | https://openspec.dev/
- **作者/机构**: Tabish Bidiwale / Fission AI (YC W26)
- **日期**: 2025–2026（持续更新，v1.1.1+）
- **类型**: 开源工具 + 方法论
- **GitHub Stars**: 37K+（截至 2026-04）

## 核心定位

> Unlike tools optimized for new projects, OpenSpec excels at adding SDD to legacy code.

OpenSpec 是一个轻量级 Spec-Driven Development 框架，CLI 工具 + Markdown 文件系统，无 SaaS 依赖，无 API Key 需求。核心设计面向棕地场景（1→n 演化），而非绿地新建（0→1）。

## 架构：物理隔离

```
openspec/
├── AGENTS.md              # AI 代理指令
├── project.md             # 全局上下文（技术栈、架构约束、领域知识）
├── specs/                 # 生产真实行为的 Source of Truth
│   ├── auth-login/spec.md
│   └── payment/spec.md
└── changes/               # 瞬态沙箱：每个变更独立子目录
    └── add-oauth-login/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/          # Spec Delta（增量规范）
```

**关键隔离语义**：
- `specs/` 是**持久态**，AI 代理可读但严禁直接修改
- `changes/` 是**瞬态沙箱**，每个需求/Bug 独立子目录
- 可并行多个 changes/ 而不交叉污染

## Spec Delta 机制

变更用 ADDED / MODIFIED / REMOVED 声明行为变化，结合 GIVEN/WHEN/THEN 格式：

```markdown
## ADDED Requirements
### Requirement: Two-Factor Authentication
#### Scenario: OTP Verification Required
- GIVEN User has 2FA enabled
- WHEN Correct username and password provided
- THEN System should return OTP challenge request rather than directly issuing token
```

## 工作流：Propose → Apply → Archive

1. **`/opsx:propose`**（或 `/opsx:explore` + `/opsx:continue`）：生成 proposal.md、design.md、tasks.md 和 Spec Deltas
2. **`/opsx:apply`**：AI 严格按 tasks.md 执行，引用 specs/ 作为不可违反的指令
3. **`/opsx:archive`**：将 Spec Deltas 合并回 `specs/`，变更目录移至 `changes/archive/YYYY-MM-DD-<name>/`

## Archive 合并语义

- 新需求追加（ADDED → append）
- 修改需求覆写旧版本（MODIFIED → overwrite）
- 删除需求移除（REMOVED → remove）
- **语言转换问题**（Issue #678）：Delta 中的变更导向语言（如「no Monte Carlo tab exists」）在合并到主 specs 时应转换为当前状态描述（如「tab navigation shows exactly 3 tabs」）
- **标签场景验证**（Issue #847）：MODIFIED/REMOVED 标签的 Scenario 如果找不到匹配项应报错，而非静默忽略

## 棕地冷启动

1. **官方推荐：增量方式**——不尝试一次性逆向生成全库 specs，而是每次变更前为涉及的领域编写局部 spec
2. **社区探索：opsx-discovery**（Issue #690）——自定义 schema 生成 system.md 和 domains.md 作为遗留系统的基线分析
3. **Feature Request: 逆向生成**（Issue #724）——`opsx:discover` 技能提案，从已实现代码反向生成 specs
4. **第三方工具：spec-gen**（clay-good/spec-gen）——静态分析 + LLM 生成 + Drift 检测的自动化逆向方案

## 批量归档与冲突解决

Bulk Archive 技能检测同一 capability 被多个 changes 修改时的冲突：
- 检查代码库确定哪个变更实际已实现
- 仅一方实现 → 同步该方的 specs
- 双方均已实现 → 按时间顺序应用（旧先新后，新覆盖旧）
- 均未实现 → 跳过同步，警告用户

## 工具集成

支持 20+ AI 编码工具：Claude Code、Cursor、GitHub Copilot、Windsurf、Codex、Gemini CLI 等。通过 AGENTS.md 提供通用兼容性。

## 与棕地工程的关联

OpenSpec 的物理隔离（specs/ vs changes/）直接解决了棕地场景中 AI 代理修改大型代码库时的「上下文污染」和「修 A 坏 B」问题。增量覆盖策略避免了遗留系统一次性全量规范化的不现实性。
