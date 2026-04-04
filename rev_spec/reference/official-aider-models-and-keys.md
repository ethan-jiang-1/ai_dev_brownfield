# Aider 模型与 API Keys 文档

- 原始链接：https://aider.chat/docs/troubleshooting/models-and-keys.html
- 来源类型：official
- 作者或机构：Aider
- 发布时间：页面未显式标注；采集时间 2026-04-04
- 适用主轴：01-上下文工程；07-智能体编排；10-工具画像与输入输出速览

## 核心摘录

> "Aider needs to know which LLM model you would like to work with and which keys you have provided..."

> "Based on the available keys, aider will select the best model to use."

## 这份材料说明了什么

- Aider 明确是 **LLM 依赖型工具**，不是“无模型前提”的本地解析器。
- 它的模型接入不是锁死单一供应商。官方导航页直接列出了 OpenAI、Anthropic、Gemini、Groq、LM Studio、xAI、Azure、Cohere、DeepSeek、Ollama、OpenAI-compatible APIs、OpenRouter、GitHub Copilot、Vertex AI、Amazon Bedrock 等入口。
- 这说明 Aider 在“是否依赖 LLM”这个问题上答案是“是”，但在“是否绑死单一模型”这个问题上答案是“否，模型灵活度较高”。

## 为什么可信

- Aider 官方文档，直接描述模型选择和 API key 配置逻辑。
- 对“是否多模型、是否可配 provider”这类机制问题，官方文档是一手来源。

## 对 `rev_spec` 的帮助

- 可以支撑 `10` 中对 Aider “依赖 LLM，但多模型可配”的判断。
- 也能让 `07` 在比较 Claude Code、Aider、Cursor 时，不只谈自主性，还能谈模型锁定程度。

## 需要继续核实的点

- 不同 provider 下的真实体验差异和最佳默认模型。
- 某些 provider 或模型是否只支持部分能力。
