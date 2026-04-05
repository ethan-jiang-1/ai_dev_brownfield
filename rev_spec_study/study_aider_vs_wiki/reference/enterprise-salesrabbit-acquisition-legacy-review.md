# SalesRabbit — 并购后遗留代码库的 AI Review 样本

- **原始 URL**：https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition
- **作者 / 机构**：CodeRabbit 客户案例 / SalesRabbit
- **发布日期**：2025-06-05
- **与本研究的关联**：这是一个很有价值的反因果样本。它说明很多“AI 成功”其实主要由 review / validation 驱动，而不是知识层本身。

## 场景

- 公司通过并购接手多套遗留代码库
- 语言覆盖 `PHP / C# / Elixir / Python / C`
- 团队面对 inherited codebase 质量评估困难、review 慢、缺陷率高

## 关键转折

- 团队原本也在使用 Copilot 等 AI coding tools
- 但这些工具让 junior engineers 引入了更多 bug
- 真正带来改善的，不是“让 AI 多写”，而是“让 AI 在 PR 阶段多审”

## 可见结果

- defect escape rate 至少下降 `30%`
- 部署速度提升 `25%`
- 团队更快判断 inherited codebase 的质量

## 对本研究的意义

- **强支持 `H4`**：没有 validation 层时，AI 可能先放大问题。
- **强支持 `H6`**：这里的主贡献项不是 durable context，而是 review / governance。
- 对 Phase 2 很重要，因为它说明失败和成功的分水岭，有时根本不在知识层。

## 不能过度解读的边界

- 这是 vendor-hosted customer story。
- 不能把它直接当成 durable context 正向案例。
- 它更适合做“validation-first”反例或对照样本。
