# SalesRabbit — 并购后遗留代码库的 AI Review 样本

- **原始 URL**：https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition
- **作者 / 机构**：CodeRabbit 客户案例 / SalesRabbit
- **发布日期**：2025-06-05
- **与本研究的关联**：这是一个很有价值的反因果样本。它说明很多“AI 成功”其实主要由 review / validation 驱动，而不是知识层本身。

## 场景

- 公司通过并购接手多套遗留代码库
- 语言覆盖 `PHP / C# / Elixir / Python / C`
- 团队面对 inherited codebase 质量评估困难、review 慢、缺陷率高

这个案例对我们很有用，因为并购后的 inherited codebase 是很典型的 brownfield：

- 历史上下文不在当前团队手里
- 代码风格、质量和约束不统一
- 迁移成本很高
- 又必须继续交付

## 关键转折

- 团队原本也在使用 Copilot 等 AI coding tools
- 但这些工具让 junior engineers 引入了更多 bug
- 真正带来改善的，不是“让 AI 多写”，而是“让 AI 在 PR 阶段多审”

换句话说，这个样本直接反驳了一个危险直觉：

- “AI 已经能写了，所以继续加生成能力就行”

在 inherited legacy codebase 上，情况可能正相反：

- 先把 review / detection / governance 补上，比先把生成做猛更重要。

## 可见结果

- defect escape rate 至少下降 `30%`
- 部署速度提升 `25%`
- 团队更快判断 inherited codebase 的质量

这里虽然不是纯 durable context 收益，但它至少说明：

- 当团队开始接触复杂遗留代码库时
- validation layer 对整体 adoption 成败的影响非常大
- 这与 `H4/H6` 是直接同向的

## 对本研究的意义

- **强支持 `H4`**：没有 validation 层时，AI 可能先放大问题。
- **强支持 `H6`**：这里的主贡献项不是 durable context，而是 review / governance。
- 对 Phase 2 很重要，因为它说明失败和成功的分水岭，有时根本不在知识层。

## 不能过度解读的边界

- 这是 vendor-hosted customer story。
- 不能把它直接当成 durable context 正向案例。
- 它更适合做“validation-first”反例或对照样本。

但即便如此，它仍然不该被丢掉，因为它对我们后续写“哪些收益并不来自知识层”非常关键。
