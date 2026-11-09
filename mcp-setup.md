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

仅请求当前任务需要的数据。最近一次体重使用 `query_markers(marker_id="body_weight", limit=1, view="compact")`；健康概览才用 `get_overview`。空概览停止继续拉取，不影响整理用户当次提供的报告。

`query_markers` / `query_diet` / `query_lifestyle` / `get_goals` 支持精简与完整视图；具体可选 view 见工具 schema。`get_meal_responses` 默认 summary，CGM 默认 daily。参数以服务器实际暴露 schema 为准。

| 工具 | 类型 | 功能 |
|------|------|------|
| `get_overview` | 只读 | **跨域精简快照（综合概览时使用）**：基础+统计+指标汇总+**异常指标摘要**+生活方式汇总+血糖日聚+目标精简+**近期报告钩子**+**洞察库存量**+综合分 |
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
| `get_goals` | 只读 | 健康目标（view：compact 精简（默认）/ full 含 90 天计划/里程碑/风险评估） |
| `get_meal_responses` | 只读 | 每餐血糖反应（view：summary 食物档案（默认）/ compact 逐餐 / full 全字段） |
| `get_diet_profile` | 只读 | 饮食模式画像（加工度/碳水质量/蛋白脂肪/食物组平衡/进食行为 + 趋势，`days` 默认 30） |
| `get_composite_score` | 只读 | 综合健康大分（临床指标 + 生活方式融合评分） |
| `get_followed_markers` | 只读 | 用户星标关注的指标集合 |
| `get_report_download_urls` | 只读 | 体检报告原件（图片/PDF）临时下载链接 |
| `search_health_data` | 只读 | 跨数据类型搜索（reports 命中带 client_id + 片段，可直接下钻详情） |
| `write_diary` | **写入** | 把当前对话总结作为一条日记写入活更久 |
| `write_markers` | **写入** | 回写指标记录（手动补录血压/体重/血糖等） |
| `write_diet` | **写入** | 回写一餐饮食记录 |
| `write_activity` | **写入** | 回写一条运动 / 睡眠记录 |
| `write_goal` | **写入** | 创建健康目标（自动生成 90 天计划，较慢） |
| `update_goal` | **写入** | 编辑健康目标（轻量字段 / behaviors+milestones 成套替换 / status active↔abandoned） |
| `delete_goal` | **写入** | 删除（软删+放弃）健康目标 |
| `write_report` | **写入** | 上传体检报告（Agent 读图提取 → 结构化字段+原文+指标；**不收二进制**，原件走 REST） |

## 写入、错误与回退

遵循 [SKILL.md](SKILL.md) 的写入规则：仅执行明确授权的保存/修改/删除；新提取/估算内容先展示核对；首次 POST 前生成并保留稳定 UUID，批量指标每条一个。编辑或删除用已查询到的目标 client_id。不要每次重试都生成新 ID。

- `write_diary`：来源前缀使用实际助手名称，未知时用“AI 助手”。
- `write_report`：由 Agent 提取结构化字段与原文；图片/PDF 原件不能经该 MCP 工具上传，需要用户同意后走 REST。
- `write_goal`：会触发 AI 计划生成；超时先核对同 client_id，不并发重发，不承诺重复请求没有生成成本。
- `update_goal`：behaviors 与 milestones 成套替换；`delete_goal` 是软删除，需要明确对象与影响。
- 工具返回 `error` 或 `code` 不当作成功；按 `membership_required`、`cloud_sync_disabled`、`scope_required` 等分别处理，不能统称 Key 失效。

只读 MCP 请求失败时，若已有本机 Key 和授权，可退回 REST 的相同最小查询；没有凭据则提供配置指引，或继续使用用户当次材料。不要从其他配置文件擅自搜取密钥，也不声称 REST 永远可用。

**写入超时禁止自动切到 REST 重发。** 先报告状态未知并回读核对；无法确认时停止自动重试。用户明确要求重试时才复用同一 ID 和已确认内容，最多补发一次。

健康资料、报告原件链接和 Key 不用于推广统计。无论通过 MCP 还是 REST，查询结果都会进入用户所选 AI 助手的处理流程。
