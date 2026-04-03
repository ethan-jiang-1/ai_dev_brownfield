# PyPI — openspec-mcp（OpenSpec 官方 MCP 服务器）

- **原始 URL**：https://pypi.org/project/openspec-mcp/  
- **包名**：`openspec-mcp`（截至摘录时 **v0.2.0**，Status: Alpha）  
- **上游仓库**：https://github.com/Fission-AI/OpenSpec（`openspec-mcp` 子目录）  
- **与 OpenSpec 协同**：把 **变更列表、读 spec、改 task 状态、校验 change 格式** 暴露为 MCP tools，供 Cursor / Claude Desktop 等调用；与 **Repomix** 类「读代码切片」工具 **互补**（一个管 openspec 目录，一个管源码包）。

## 安装（README 摘录）

```bash
uvx openspec-mcp
# 或
pip install openspec-mcp
```

## 环境变量（README）

- `OPENSPEC_WORKING_DIR` — 工作目录（默认当前目录）  
- `OPENSPEC_DEBUG` — 调试日志  
- `OPENSPEC_LOG_LEVEL` — DEBUG / INFO / WARNING / ERROR  
- `OPENSPEC_STRICT` — 严格校验（默认 true）

## MCP Tools 一览（README）

**Project**：`init_openspec`、`list_changes`、`list_specs`  
**Change**：`create_proposal`、`show_change`、`archive_change`  
**Spec / tasks**：`read_spec`、`read_tasks`、`update_task_status`  
**Validation**：`validate_change`

## Cursor 配置示例（README）

文档示例使用 `.kiro/settings/mcp.json` 或 `~/.kiro/settings/mcp.json`：

```json
{
  "mcpServers": {
    "openspec": {
      "command": "uvx",
      "args": ["openspec-mcp"],
      "env": { "OPENSPEC_DEBUG": "false" },
      "disabled": false,
      "autoApprove": [
        "list_changes",
        "list_specs",
        "show_change",
        "read_spec",
        "read_tasks"
      ]
    }
  }
}
```

**落地提示**：`autoApprove` 只给 **只读** 工具可降低误触风险；`create_proposal`、`archive_change`、`update_task_status` 是否 autoApprove 由团队风控决定。

## 调试

```bash
npx @modelcontextprotocol/inspector uvx openspec-mcp
```

## 交叉引用

- 深挖正文：[01-上下文与切片层-MCP-Repomix-图谱.md](../digested/01-上下文与切片层-MCP-Repomix-图谱.md)  
