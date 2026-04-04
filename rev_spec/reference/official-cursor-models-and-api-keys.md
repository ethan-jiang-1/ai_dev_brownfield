# Cursor 模型与 API Keys 官方资料摘录

- 原始链接：
  - https://docs.cursor.com/en/guides/selecting-models
  - https://docs.cursor.com/advanced/models
  - https://docs.cursor.com/advanced/api-keys
- 来源类型：official
- 作者或机构：Cursor
- 发布时间：页面为官方文档；搜索摘要抓取时间 2026-04-04
- 适用主轴：07-智能体编排；10-工具画像与输入输出速览

## 核心摘录

> "Cursor supports all top-tier models."

> "Cursor supports all frontier coding models from all major model providers."

> "Enabling Auto allows Cursor to select the premium model best fit for the immediate task..."

> "Bring your own LLM provider"

## 这份材料说明了什么

- Cursor 是 **LLM 依赖型 IDE agent**，但不是只绑定单一模型。
- 官方材料明确说明：Cursor 支持主流顶级模型，并支持 Auto 自动选模。
- 官方 API Keys 文档还说明可以自带 provider，至少公开提到了 OpenAI、Anthropic、Google、Azure OpenAI、AWS Bedrock。
- 这意味着 Cursor 在模型灵活度上高于“只绑定自家模型”的产品，但仍然是在 Cursor 支持列表和产品能力边界之内，不是完全开放的底层路由器。

## 为什么可信

- 信息来自 Cursor 官方 docs 域名下的文档页面。
- 由于直接抓取文档页可能命中安全校验，本摘录基于官方页面搜索摘要整理，但仍属于官方一手来源。

## 对 `rev_spec` 的帮助

- 可支撑 `10` 中对 Cursor “闭源、LLM 依赖、支持多模型与 Auto / BYO provider”的判断。
- 也能帮助 `07` 区分 Cursor 与 Claude Code 的一个关键差异：前者模型选择面更广，后者更偏单一产品栈。

## 需要继续核实的点

- 不同套餐下可用模型是否有差异。
- BYO API keys 在哪些功能上可用，哪些功能仍需 Cursor 内建模型。
