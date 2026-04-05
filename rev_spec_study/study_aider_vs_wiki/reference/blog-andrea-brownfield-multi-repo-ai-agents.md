# Andrea Schiona — Brownfield Multi-Repo 项目的 AI Agent 工作流

- **原始 URL**：https://medium.com/%40andrea.schiona/from-chaos-to-clarity-how-we-transformed-a-brownfield-multi-repo-project-with-ai-agents-f75c2d26511d
- **作者 / 机构**：Andrea Schiona
- **发布日期**：2026-04（当前抓取可见为 2 天前）
- **与本研究的关联**：这是一个很贴近我们主线的 `2026` 样本，因为它直接处理 `brownfield + multi-repo`，而且明确拒绝“为了给 AI 上下文就强推 monorepo”。

## 目标

作者把目标写得非常明确：

- 给 AI 一个统一的多仓全景视图
- 自动生成并维护 “as-is” 技术文档
- 建立一个可重复的分析、开发、本地运行流程

## 为什么这个样本有价值

它处理的是企业里很真实的一类棕地问题：

- 一个应用跨多个 Git 仓
- 前端、后端、shared components 各自有独立生命周期
- 拆仓对团队自治有好处，但对 AI 理解全局非常不友好

作者明确反对为了 AI 把系统强行迁成 monorepo，理由也很符合现实：

- 要改 CI/CD
- 要改工具链
- 要改团队工作流
- 风险高，但短期收益不一定够大

## 具体落地步骤

### 1. 本地聚合多个 repo

- 建一个本地 workspace
- 把 frontend / backend / shared 等 repo 都 clone 到子目录
- 给 AI 一个统一文件结构去分析

### 2. 先确认基线干净

- 看各 repo 的 `git status`
- 看 remote
- 确认本地基线可复现

### 3. 单独建 `spec` 仓

- 不把 spec / docs 混进应用代码仓
- 用独立 repo 管文档和规范

作者给的理由很适合我们后续复用：

- 独立版本历史
- 专门 review workflow
- 减少代码仓噪音
- 更好治理 cross-repo 文档

### 4. 生成并维护 AS-IS 文档

- `speckit scan --source ../workspace`
- `speckit generate as-is`
- `speckit export --format md --out ./docs/as-is`

### 5. 迭代式 spec-first 开发

- 先写或更新 spec
- `/plan`
- `/tasks`
- 再实现

### 6. 用 Constitution 约束 AI

- 防止代码重复
- 强制架构分层
- 禁止反模式，例如 UI 组件里的 `try/catch`

## 文章给出的直接观察

- 当所有 repo 一起放进上下文后，AI 才能正确推理跨仓变更应该落在哪个 repo。
- 文档不是一次性生成，而是改完再重新扫、重新生成，保持 as-is。
- 作者把 specs/docs 放进单独 repo，而不是散落各仓或放在非版本化目录，是为了治理和可审查性。

## 对本研究的意义

- **强支持 `H2`**：有效单位不是单个 wiki，而是 workspace + docs + spec repo + plan/tasks + constitution 的 stack。
- **支持 `H3`**：as-is 文档是持续再生成的，不是一次性文档。
- **支持 `H5`**：对 multi-repo brownfield，不必先 monorepo 化，先做非侵入式 unified context 也可成立。
- **支持 `H6`**：这里的收益和治理方式、review 流程、spec-first discipline 明显缠在一起。

## 不能过度解读的边界

- 这是较短的实践文，不是长期追踪复盘。
- 目前看到的更多是 workflow 描述，量化收益较少。
- 但它对 `brownfield multi-repo` 这个细分场景非常对口，值得保留为高优先参考卡。
