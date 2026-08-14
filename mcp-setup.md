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

> **粒度（view）**：`query_markers` / `query_diet` / `query_lifestyle` / `get_goals` 默认 `view="compact"`（精简省 token），`get_meal_responses` 默认 `view="summary"`（按食物聚合档案）。三档：`summary` 汇总 / `compact` 精简行 / `full` 全明细。**对话开场先用 `get_overview` 一口拿全局，再按需对具体域升 `view="full"` 下钻。**

| 工具 | 类型 | 功能 |
|------|------|------|
| `get_overview` | 只读 | **跨域精简快照（开场首选）**：基础+统计+指标汇总+**全量异常指标**+生活方式汇总+血糖日聚+目标精简+**近期报告钩子**+**洞察库存量**+综合分 |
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
| `get_insights` | 只读 | 个人洞察库（自进化结论）+ 了解度 |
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

**写入工具的通用规则（适用全部 `write_*`）**：

- 需要一把**读写**权限的 Key；只读 Key 调用返回 `{"error":"...","code":"scope_required"}` → 引导用户去 App 建读写 Key
- 仅在用户**明确**要求写入时调用，Claude **不主动写入**；调用前先在对话里展示草稿、由用户确认
- 都支持可选 `client_id`（UUID）做幂等：同 id 重复调用是 UPSERT

**`write_diary`**：content 须以 `🤖 与 Claude 健康讨论 · {YYYY-MM-DD}` 开头作来源前缀；参数 `content`（必填）、`created_at`、`client_id`。**图片附件**走 REST（`POST /api/v1/open/diary` 的 `photos_data_base64`），MCP 不支持图片。

**`write_markers`**：参数 `records`（list，每项 `{marker_id, value, recorded_at?, unit?, notes?, client_id?}`）；marker_id 未知报 `unknown_marker_id`，先用 `get_marker_catalog` 反查。

**`write_diet` / `write_activity`**：饮食 `meal_type`(breakfast/lunch/dinner/snack) + `description`/`nutrition`；运动睡眠 `type`(exercise/sleep) + `data`。

**`write_goal`**：`theme_id`（+ 可选 target_marker_id/target_value/goal_title/check_date）；后端调 AI 生成 90 天计划再落库，**较慢**，勿重试刷多个目标（用同一 client_id 防重）。

**`update_goal` / `delete_goal`**：按 `client_id`（来自 `get_goals`）操作。update 只改传了的字段，`behaviors`+`milestones` 须成套完整替换（恰好 3 个里程碑）；改标题或重生成计划改用 `write_goal` 传同一 client_id。delete 是软删+放弃，删前必须与用户确认。

**`write_report`**：Agent 自己读图提取后提交：`report_date`/`report_type`/`report_category`/`body_part`/`institution`/`summary`/`findings`/`is_abnormal`/`raw_text`（正文完整转录，之后可全文搜索）/`markers[]`（报告原文指标名，后端归一）。**原件图片/PDF 走 REST `POST /open/reports` 的 base64 字段**，MCP 不收二进制。

**新数据类型工具（OGTT / CGM / 洞察 / 生物年龄）：**

- `get_panel_catalog` → `query_panels`：处理 OGTT 等化验面板，先用 catalog 拿 `panel_id`（`ogtt_glucose`），再 query 取成组曲线
- `query_glucose`（先 `daily` 聚合）+ `get_glucose_insight`（尖峰食物/餐后步行/生活方式×血糖，已结构化）
- `get_insights`：个人洞察库；**新账号/生成器未运行时可能返回空，属正常**
- `get_phenoage`：一把拿生物年龄；缺指标时看返回的 `missing_markers`

### ⚠️ MCP 与 REST 的能力差异

MCP 现已覆盖全部只读端点与全部 8 个写接口（diary/markers/diet/activity/goal 创建/编辑/删除/report），能力基本对齐 REST。差异只在**二进制附件**：

- **写日记不带图**：`write_diary` 不支持图片附件；需要附图时改用 REST `POST /api/v1/open/diary` 的 `photos_data_base64`。
- **传报告不带原件**：`write_report` 不收 image/pdf base64；要把原件存进 App 报告中心时改用 REST `POST /api/v1/open/reports`。

不确定 marker_id 时用 `get_marker_catalog`（或 `search_health_data`），**切勿凭记忆硬猜**（例如总胆固醇是 `tc` 不是 `cholesterol_total`）。

## 故障回退（MCP 不可用时）

MCP Server 是远程 Streamable HTTP 服务，可能出现连接中断。处理顺序：

1. 若 `/mcp` 显示 `livelonger: Server disconnected` 或工具调用超时 → 先重启 Claude Code 让其重连。
2. 重连仍失败 → **直接退回 SKILL.md 的 curl（REST）方式**，功能等价（图片回写仅 REST 支持）。MCP 和 REST 用同一个 API Key，无需额外配置。
3. 不要因为 MCP 暂时不可用就告诉用户「拿不到数据」——REST 是稳定兜底。

## 注意事项

- MCP Server 和 REST API 使用相同的 API Key 认证
- MCP Server 使用 Streamable HTTP 传输协议
- 需要有效的会员订阅和云同步功能已开启
- 如果同时配置了 MCP Server 和使用本 skill 的 curl 方式，Claude 会优先使用 MCP 原生工具；MCP 不可用时按上方《故障回退》转 curl
