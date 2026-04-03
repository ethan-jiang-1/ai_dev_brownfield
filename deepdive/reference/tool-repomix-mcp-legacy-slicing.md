# Repomix MCP — 遗留代码库切片与 AI 上下文打包

- **URL**: https://repomix.com/ | https://github.com/yamadashy/repomix
- **作者/机构**: yamadashy
- **日期**: 2024–2026（持续更新）
- **类型**: 开源工具
- **GitHub Stars**: 22.4K+

## 核心功能

Repomix 将代码仓库打包为单个 AI 友好文件（XML/Markdown/JSON），支持 MCP 协议直接供 AI 助手使用。

## MCP 服务器工具

### pack_codebase（核心）
- **directory**：必需，要打包的目录绝对路径
- **compress**：可选，启用 Tree-sitter 压缩（~70% Token 减少），提取代码签名和结构，移除实现细节
- **includePatterns**：指定包含文件的 fast-glob 模式（如 `"src/**/*.ts,**/*.md"`）
- **ignorePatterns**：指定排除文件的 fast-glob 模式（补充 .gitignore）
- **topFilesLength**：按大小排列的最大文件数量

### grep_repomix_output
- 在打包输出中搜索模式（JavaScript RegExp）
- 支持上下文行显示
- 支持大小写不敏感搜索

### read_repomix_output
- 读取已打包输出的内容
- 支持行范围指定（适合大文件增量读取）

## 切片策略（棕地适用）

### 按目录/模块切片
```json
{
  "directory": "/path/to/legacy-project",
  "includePatterns": "src/auth/**,src/payment/**",
  "ignorePatterns": "**/*.test.js,node_modules/,dist/"
}
```

### 压缩模式用于全局概览
```json
{
  "directory": "/path/to/legacy-project",
  "compress": true
}
```
压缩模式保留函数签名、类结构、接口定义，移除函数体实现——适合 AI 快速理解架构。

### 配置文件支持
- `repomix.config.json`：项目级配置
- `.repomixignore`：项目级忽略规则
- `input.maxFileSize`：跳过超大文件
- `--token-count-tree`：分析每个文件/目录的 Token 使用量

## 与 OpenSpec 的集成

intent-driven.dev 推荐在 `/opsx:explore` 阶段使用 Repomix MCP 传递遗留代码库上下文：

```
/opsx:explore I would like to modify the auth flow, use repomix mcp to understand existing code
```

Repomix 在 spec 编写前教育 AI 了解棕地代码库的真实状态。

## Context Rot 问题

MCP 本身面临「Context Rot」风险——工具定义、schema 等元数据注入模型上下文，在工具数量多时可消耗 100K+ Token。Repomix 通过压缩和选择性包含缓解此问题，但对超大规模遗留系统（百万行+）仍需分模块多次打包。

## 与棕地工程的关联

Repomix 是 OpenSpec 棕地工作流的关键配套工具——解决遗留代码库「AI 看不到」的问题。通过 glob 模式和 Tree-sitter 压缩的组合，实现对大型遗留系统的分模块、低 Token 消耗的上下文注入。核心挑战在于切片粒度的决策：太粗超出上下文窗口，太细切断关键依赖。
