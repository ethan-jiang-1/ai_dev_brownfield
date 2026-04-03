# spec-gen — OpenSpec 规范逆向生成工具

- **URL**: https://github.com/clay-good/spec-gen
- **作者**: clay-good
- **日期**: 2026
- **类型**: 开源工具
- **GitHub Stars**: 71

## 核心功能

spec-gen 自动化将现有代码库逆向为结构化 OpenSpec 规范：

1. **静态分析**：使用依赖图构建器，支持 TypeScript、JavaScript、Python、Go、Rust、Ruby、Java、C++、Swift 等多语言
2. **LLM 驱动生成**：提取业务逻辑并创建结构化 OpenSpec specs
3. **Drift 检测**：保持 specs 与代码演化同步
4. **MCP 服务器**：供 AI 代理通过语义搜索导航代码库

## 与棕地工程的关联

spec-gen 是目前最接近「OpenSpec 棕地冷启动自动化」的第三方工具。它部分回答了 OpenSpec GitHub Issue #724（逆向生成 specs）的需求，但作为社区工具，其生成质量和大规模遗留系统适用性尚缺乏公开验证数据。intent-driven.dev 的博文警告 AI 生成的 specs「often inaccurate」，spec-gen 的实际可靠性有待更多棕地团队的实证反馈。
