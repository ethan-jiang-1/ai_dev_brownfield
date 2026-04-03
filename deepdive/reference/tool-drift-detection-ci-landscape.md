# 规范-代码漂移检测工具全景（CI 集成）

- **调研日期**：2026-04
- **与棕地工程的关联**：棕地 SDD 最大风险之一是规范腐化（spec rot），这些工具提供了在 CI 中自动检测代码-规范偏移的开源方案，是"规范腐化自愈"研究问题的直接回答。

## 工具清单

### 1. Drift（Fiberplane）

- **URL**：https://github.com/fiberplane/drift
- **博客**：https://fiberplane.com/blog/drift-documentation-linter/
- **语言**：Zig
- **机制**：使用 tree-sitter + git 的 AST 指纹（XxHash3 哈希）绑定 Markdown 规范到源代码
- **支持语言**：TypeScript, Python, Rust, Go, Zig, Java
- **工作流**：
  - `drift link`：在 spec frontmatter 中添加锚点和内容签名
  - `drift check`：比对锚定代码的 AST 哈希——若不同则标记为 STALE
  - CI 中 `drift check` 返回状态码 1 → 阻断合并
- **关键特性**：
  - 锚定到文件路径或代码符号（函数/类/类型）
  - 使用 AST 指纹而非 LLM 检测，高效且确定性
  - 支持跨仓库引用（origin 声明）
  - 可与 Claude Code / Codex 等编码代理集成自动更新规范

### 2. DriftLint

- **URL**：https://github.com/driftlint/driftlint
- **机制**：GitHub Actions 工具，静态分析比对代码与 OpenAPI 3.0+ 规范
- **支持语言**：Python (Flask/FastAPI), TypeScript/JS (Express/NestJS/Fastify), PHP (Laravel/Symfony)
- **检测内容**：
  - 缺失路由（代码中有但规范无）
  - 僵尸路由（规范中有但代码已删）
  - 查询参数/请求体/HTTP 方法不匹配
- **特性**：AI 驱动的自动修复建议，隐私优先（本地执行）

### 3. SpecSync

- **URL**：https://crates.io/crates/specsync
- **语言**：Rust
- **机制**：双向规范-代码验证
- **支持语言**：TypeScript/JS, Rust, Go, Python, Swift, Kotlin, Java, C#, Dart（9 种）
- **检测内容**：
  - 代码导出未在规范中文档化
  - 规范文档化了不存在的代码
  - 已删除源文件
  - 缺失必需的 Markdown 节
- **部署**：GitHub Action / CLI / Crates.io 包

### 4. spec-kit-sync

- **URL**：https://github.com/bgervin/spec-kit-sync
- **机制**：Spec Kit 扩展，通过分析-提议-应用三阶段检测和修复漂移
- **特性**：AI 驱动的修复建议、回填缺失规范

## 棕地适用性分析

| 工具 | 棕地适用度 | 原因 |
|------|-----------|------|
| Drift | ★★★★ | 渐进式锚定（只锚定你关心的符号），AST 感知不受格式化干扰 |
| DriftLint | ★★★ | 限于 OpenAPI 规范，适合有 API 契约的棕地 |
| SpecSync | ★★★★ | 双向验证 + 9 种语言，可检测"规范存在但代码已删"的僵尸规范 |
| spec-kit-sync | ★★★ | Spec Kit 生态专用，适合已采用 Spec Kit 的团队 |

## 关键洞见

**对棕地团队的建议**：
- 不必全库锚定——优先锚定**核心模块**的关键符号
- `drift check` 可作为 CI 门禁的**非阻断警告**起步，逐步提升到阻断
- 与 `drift link --auto` 配合编码代理，实现"代理改代码 → 自动更新规范锚点"
