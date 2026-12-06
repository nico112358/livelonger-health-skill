# 可选：通过 MCP 连接活更久

当次报告整理不需要 MCP。本页仅供用户希望查询或保存 App 数据时使用。需要有效会员、开启云端同步，并创建 API Key；只读分析默认使用只读 Key。入口与隐私说明见 [README.md](README.md)。

## Claude Code 配置

先在启动 Claude Code 的环境中安全设置 `LIVELONGER_API_KEY`。不要将真实 Key 贴进对话或共享仓库。已有可用连接无需重复添加。

在终端运行（单引号保留变量占位符，实际凭据由 Claude Code 从环境读取）：

```bash
claude mcp add-json --scope user livelonger '{"type":"http","url":"https://longevia.cn/mcp/","headers":{"Authorization":"Bearer ${LIVELONGER_API_KEY}"}}'
```

用户范围配置由 CLI 写入 `~/.claude.json`。项目范围使用 `.mcp.json`；**不要把 `mcpServers` 当作 `~/.claude/settings.json` 的普通配置添加**。参考 [Claude Code 官方 MCP 文档](https://code.claude.com/docs/en/mcp)。

项目级 JSON 的结构如下；占位符不是 Key，无需改成真实值：

```json
{
  "mcpServers": {
    "livelonger": {
      "type": "http",
      "url": "https://longevia.cn/mcp/",
      "headers": { "Authorization": "Bearer ${LIVELONGER_API_KEY}" }
    }
  }
}
```

配置后在能读取该环境变量的新会话中用 `/mcp` 检查连接；先调用 `get_usage` 验证状态，不自动读取健康概览。变量缺失时回到本机配置，不输出 Key 值排错。

其他客户端：在其 MCP 连接器中选择远程 Streamable HTTP、URL `https://longevia.cn/mcp/`、Bearer 认证。配置字段和环境变量展开方式因客户端而异，不能直接假定上述 JSON 可跨平台复制；按该客户端官方说明配置并验证。只支持 OAuth、不能配置 Bearer 的客户端不能按本方案直连。

## 工具与最少查询

仅在用户明确需要本人云端资料时，优先调用只读 `query_health`。与 App、小久共享查询服务。MCP 的工具参数用 `request` 包装，REST 的 `POST /open/health/query` 和 `POST /open/health/expand`（相对 `/api/v1`）直接发送内层对象。以下是 MCP 的 `arguments` 示例。

| 场景 | 工具 | 参数 |
|---|---|---|
| 血脂趋势与后续进展 | `query_health` | `{"request":{"topics":["血脂"],"include":["trend","followup"]}}` |
| 盘点本人资料 | `query_health` | `{"request":{"view":"overview"}}` |
| 找体检报告 | `query_health` | `{"request":{"view":"search","types":["reports"],"text":"体检"}}` |
| 看综合分 | `query_health` | `{"request":{"view":"snapshot","sections":["score"]}}` |
| 原文或下一页 | `expand_health` | `{"request":{"handles":["<返回的 handle>"]}}` |

先核对 `topics` 中的覆盖范围与记录，再从同一响应的 `sources` 核对原文行、日期和单位。短编号仅限当前结果，不能跨页引用或作为写入 ID。需要展开时，从一次结果的 `expand` 选 1–4 个 `handle` 原样替换占位符。仅限同一账号，签发后 15 分钟内有效。失效时重新查询，不展示凭据。随访状态与医生要求、用户自述分别核对，完整日历用 `list_followups` 和 `get_followup`。

旧服未列出对应工具或新 REST 路由返回 404 时，按需用 `read_health_evidence`、`get_health_evidence_overview` 或现有领域查询，说明范围。不得因权限拒绝、结果为空或来源不可见而改用其他入口。工具参数以服务端 schema 为准。详见 [API 参考](api-reference.md)。

| 工具 | 类型 | 功能 |
|------|------|------|
| `query_health` | 只读 | 按主题查本人证据，或用总览、检索、快照视图 |
| `expand_health` | 只读 | 展开原文、读取更多资料或下一页 |
| `get_health_evidence_overview` | 只读 | 小久同范围的本人健康数据总览。 |
| `read_health_evidence` | 只读 | 与小久共享的本人档案查询，可按来源和日期查询历史证据、对话自述并翻页。 |
| `get_overview` | 只读 | 兼容的跨域快照，含异常指标、生活方式汇总、近期报告、洞察数量和综合分 |
| `get_usage` | 只读 | 当前 Key 状态/过期、会员信息、数据/搜索两类限流配额与当前窗口剩余（不消耗配额） |
| `get_health_profile` | 只读 | 获取用户健康画像 |
| `get_marker_catalog` | 只读 | marker 目录（权威 id + 中文名 + 别名 + 分类），不确定 marker_id 时先调 |
| `query_markers` | 只读 | 查询健康指标记录（view：summary/compact/full；`report_client_id` 可只看某报告的指标） |
| `query_diet` | 只读 | 查询饮食记录（view：summary 仅 stats / compact / full 营养明细） |
| `query_lifestyle` | 只读 | 查询运动/睡眠/日记（view：summary 聚合 / compact / full） |
| `get_reports` | 只读 | 查询体检报告（列表摘要，不含原文；支持 report_type/report_category/body_part/q 过滤） |
| `get_report_detail` | 只读 | 单份报告详情：raw_text 报告原文 + 结构化字段 + 原件下载链接 |
| `get_weekly_summaries` | 只读 | 查询每周健康总结 |
| `get_panel_catalog` | 只读 | 化验面板模板目录（OGTT 等多结果测试）+ 成员时间点 |
| `query_panels` | 只读 | 用户的面板实例（一次 OGTT 多时间点成组为曲线） |
| `query_glucose` | 只读 | 动态血糖 CGM 读数（daily 聚合 / raw 原始） |
| `get_glucose_insight` | 只读 | 餐后血糖洞察（尖峰食物 / 餐后步行 / 生活方式×血糖） |
| `get_insights` | 只读 | 个人洞察库（个性化观察）+ 了解度 |
| `get_phenoage` | 只读 | PhenoAge 生物年龄（Levine 2018）+ 年龄加速 |
| `get_meal_responses` | 只读 | 每餐血糖反应（view：summary 食物档案（默认）/ compact 逐餐 / full 全字段） |
| `get_diet_profile` | 只读 | 饮食模式画像（加工度/碳水质量/蛋白脂肪/食物组平衡/进食行为 + 趋势，`days` 默认 30） |
| `get_composite_score` | 只读 | 综合健康大分（临床指标 + 生活方式融合评分） |
| `get_followed_markers` | 只读 | 用户星标关注的指标集合 |
| `get_report_download_urls` | 只读 | 体检报告原件（图片/PDF）临时下载链接 |
| `search_health_data` | 只读 | 跨数据类型搜索（reports 命中带 client_id + 片段，可直接下钻详情） |
| `list_followups` | 只读 | 按联系日期、状态或关键词查询本人随访日历，含日期待定及已结束的事项 |
| `get_followup` | 只读 | 读取事项、提问、依据、处理结果及变更历史 |
| `write_followup` | **写入** | 用 request_id 和当前版本创建或修改随访事项、改期、记录结果、忽略或重开 |
| `write_diary` | **写入** | 把当前对话总结作为一条日记写入活更久 |
| `write_markers` | **写入** | 回写指标记录（手动补录血压/体重/血糖等） |
| `write_diet` | **写入** | 回写一餐饮食记录 |
| `write_activity` | **写入** | 回写一条运动 / 睡眠记录 |
| `write_report` | **写入** | 上传体检报告（Agent 读图提取 → 结构化字段+原文+指标；**不收二进制**，原件走 REST） |

## 写入、错误与回退

遵循 [SKILL.md](SKILL.md) 的授权规则。写入要求用户明确授权和 `write` 权限，新提取或估算的内容先核对。MCP 和 REST 复用同一套写入服务，选择一个入口提交。新建记录前为每条生成并保留独立 UUID 作为 `client_id`，幂等重试复用原 ID 和原内容。编辑先核准记录和来源，沿用原 ID。遇到 `client_id_conflict` 或已有删除标记时停止，不更换 ID、不恢复记录。随访每次操作使用独立 `request_id`，修改需带最新 `expected_version`，重试复用原 Key 和原请求。

- `write_diary`：来源前缀使用实际助手名称，未知时用“AI 助手”。
- `write_report`：由 Agent 提取结构化字段与原文；图片/PDF 原件不能经该 MCP 工具上传，需要用户同意后走 REST。
- 工具返回 `error` 或 `code` 不当作成功；按 `membership_required`、`cloud_sync_disabled`、`scope_required` 等分别处理，不能统称 Key 失效。

只读 MCP 连接不可用时，若已有本机 Key 和授权，可退回 REST 的相同最小查询；没有凭据则提供配置指引，或继续使用用户当次材料。不要从其他配置文件擅自搜取密钥，也不声称 REST 永远可用。

**写入超时禁止自动切到 REST 重发。** 先报告状态未知并回读核对；无法确认时停止自动重试。用户明确要求重试时才复用同一 ID 和已确认内容，最多补发一次。

健康资料、报告原件链接和 Key 不用于推广统计。无论通过 MCP 还是 REST，查询结果都会进入用户所选 AI 助手的处理流程。
