# First Line Software — Behavior-First 的遗留系统现代化

- **原始 URL**：https://firstlinesoftware.com/case-study/ai-accelerated-engineering-for-legacy-modernization/
- **作者 / 机构**：First Line Software
- **发布日期**：2026（抓取时可见）
- **与本研究的关联**：这是一个非常贴近 `brownfield` 主问题的 `2026` 案例，因为它明确把 modernization 定义成“保行为、控风险、做验证”，而不是更快重写。

## 场景

- 金融服务领域的内部 Peer Review 系统
- 服务于 portfolio managers、team leads、operations staff
- 老系统建在 `VB6 + ADO` 上
- 业务关键、合规要求强、几乎不能中断

文章开头就写得很符合我们的研究主轴：

- 文档极少
- 关键系统知识主要存在于当前或前任员工脑中
- UI、业务逻辑、数据访问紧耦合
- 小改动都慢、风险高、容易回归

## 方法核心

### 1. behavior-first modeling

- 不按行翻译 legacy code
- 先把系统行为写成 `Gherkin scenarios`
- 这些 scenarios 在整个 SDLC 中都当 behavioral contracts

这一步很关键，因为它说明：

- 对某些 brownfield 系统，第一层 durable context 不一定是架构总览
- 也可能是“行为契约层”

### 2. separation of migration from enhancement

- 先做 `1:1` behavioral parity
- 新功能故意延后

这和很多失败 modernization 项目正好相反。  
它本质上是在减少变量，先把旧系统知识稳定迁移，再谈新价值。

### 3. component-level decomposition

- 把单体中的部分隔离成独立组件
- 让变化可以局部验证、局部回收

### 4. AI-assisted implementation + continuous validation

- AI 用于加速代码和测试生成
- 但前提是已有明确 scenario 和架构决策
- 每一步都持续拿 legacy 行为做对照
- human-in-the-loop QA 明确在场

## 时间与交付信息

- `1` 名 full-stack engineer
- 与 client-side domain experts 持续协作
- `1` 个月交 MVP
- `2` 个月交 production-ready 版本

这类信息很重要，因为它说明：

- 这里并不是“大团队重平台”路线
- 而是中等强度 stack + 很强行为约束

## 对本研究的意义

- **支持 `H3`**：
  durable context 真正起作用时，通常要和明确的行为契约、验证回路和人工审校一起出现。
- **支持 `H5`**：
  对受监管 brownfield，最佳路线往往不是先追知识层的“丰富度”，而是先把 parity 和 decomposition 做稳。
- **强提醒 `H6`**：
  这个案例里的收益显然不只是“有文档/有上下文”，而是 behavior-first discipline + AI + QA + domain experts 共同作用。

## 不能过度解读的边界

- 这是 vendor case study。
- 它没细拆出 repo-local docs / memory 的独立贡献。
- 但它非常适合当 Phase 1 的有效样本，因为它把 brownfield 里最关键的成功前提讲得很清楚。
