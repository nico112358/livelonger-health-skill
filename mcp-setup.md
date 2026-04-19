# MCP Server 替代方案

除了 SKILL.md 中的 REST API (curl) 方式，你也可以通过 MCP (Model Context Protocol) Server 直接连接 LiveLonger 健康数据。

## MCP vs REST 对比

| | REST API (curl) | MCP Server |
|---|---|---|
| **优点** | 无需额外配置，skill 自包含 | 原生工具调用，无需 shell out |
| **缺点** | 每次通过 Bash 执行 curl | 需修改 settings.json |
| **适用场景** | 快速上手，通用性强 | 深度集成，频繁使用 |

## 配置方法

### 1. 编辑 Claude Code 设置

在 `~/.claude/settings.json` 中添加 MCP Server 配置：

```json
{
  "mcpServers": {
    "livelonger": {
      "type": "streamable-http",
      "url": "https://longevia.cn/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY_HERE"
      }
    }
  }
}
```

将 `YOUR_API_KEY_HERE` 替换为你的 API Key（`lv_live_xxxx` 格式）。

### 2. 验证连接

重启 Claude Code 后，MCP Server 会自动连接。你可以通过以下方式验证：

```
/mcp
```

如果连接成功，你会看到 `livelonger` 服务器及其可用工具列表。

## MCP 工具列表

配置成功后，以下工具将自动可用：

| 工具 | 功能 |
|------|------|
| `get_health_profile` | 获取用户健康画像 |
| `query_markers` | 查询健康指标记录 |
| `query_diet` | 查询饮食记录和营养分析 |
| `query_lifestyle` | 查询运动/睡眠/日记 |
| `get_reports` | 查询体检报告 |
| `get_weekly_summaries` | 查询每周健康总结 |
| `search_health_data` | 跨数据类型搜索 |

## 注意事项

- MCP Server 和 REST API 使用相同的 API Key 认证
- MCP Server 使用 Streamable HTTP 传输协议
- 需要有效的会员订阅和云同步功能已开启
- 如果同时配置了 MCP Server 和使用本 skill 的 curl 方式，Claude 会优先使用 MCP 原生工具
