# LiveLonger Open API Reference

## Base URL

```
https://longevia.cn/api/v1/open
```

## 本人健康查询与展开

在 `/api/v1` 下调用 `POST /open/health/query` 和 `POST /open/health/expand`。下文简写路径相对上方已含 `/open` 的 Base URL。两个 POST 均只读，使用有效会员、已开启云同步的本人账号和只读或读写 Key，成功返回 200。与 App、小久共用应用层查询服务。第三方使用开放接口，不能拿 Key 调用 App 内部路由。

### POST /health/query

请求体是一个 JSON 对象。MCP 工具 `query_health` 将同一个对象放在 `request` 中，例如 `{"request":{"topics":["血脂"],"include":["trend","followup"]}}`。不传账号 ID。按任务选一个视图，列表项不可重复。

| 视图 | REST 请求体示例 | 使用范围 |
|---|---|---|
| 主题（默认 `topic`） | `{"topics":["血脂"],"include":["trend","followup"]}` | 1–3 个主题，可请求趋势、后续记录或关联。后续自述或日记仍需核对日期和所指事项，不证明已完成复查 |
| 餐次关联 | `{"topics":["饮食","餐后血糖"],"days":14,"include":["relationship"]}` | 核对餐次、已有分析和读数覆盖，不能由同时出现推断因果 |
| 时段对比 | `{"topics":["睡眠"],"periods":[["2026-11-09","2026-11-22"],["2026-11-23","2026-12-06"]]}` | 仅主题查询支持 `periods`，恰好两个起止日对 |
| 总览 | `{"view":"overview","coverage":"audit"}` | 跨域盘点，可省略 `coverage`。按返回的覆盖详情说明缺口 |
| 检索 | `{"view":"search","types":["reports"],"text":"体检","from_date":"2026-01-01"}` | 1–4 种来源和一个关键词，限定相关范围 |
| 快照 | `{"view":"snapshot","sections":["score","phenoage"]}` | 按需取 1–4 项，可选 `score`、`phenoage`、`markers`、`insights` |

主题和关键词各为 1–80 字符。主题可选 `include` 中的 `trend`、`followup`、`relationship`。检索的 `types` 可选 `reports`、`markers`、`diary`、`statements`、`actions`、`glucose`、`summaries`、`observations`、`profile`、`meal_responses`。只在当前任务需要时查用户发给小久的历史自述。日期按北京时间自然日，含首尾。主题和检索可传 `from_date` 或 `to_date`（可同时传），也可用 `days`（1–3660 的整数，含今天）。绝对日期、相对天数和双时段互斥。查询个人资料 `profile` 时不加日期。

按日统计血糖用 `{"topics":["血糖"],"include":["trend"],"days":14}`。日统计最多 31 天，超过时仅提供原始读数分页并标为 `partial`。如需逐段核对，分成不超过 31 天的窗口。旧版可用专用证据工具 `glucose_daily`，不要放入新检索的 `types`。主题查询的 `followup` 在 `topics[].summary.followups` 中列出与已展示来源明确关联的近期日历状态及日期。用 `refs` 对照本页来源，分别解读 `contact_date`、`medical_date` 和 `appointment_at`。这只是摘要，完整安排另查随访日历。

响应包含 `as_of`、`timezone`、`topics`、`sources` 和 `expand`。在每个主题的 `records`、`series` 中找到短编号，回到同一响应的 `sources` 读取 `kind`、`date`、`lines`，并检查冲突值、单位和报告关联。短编号如 `S1` 仅限当前结果，展开后按新页映射，不用作持久 ID、下载参数或写入授权。按每类 `coverage` 解读，`complete` 限于本次条件，`partial` 仅覆盖一部分，`no_match` 表示范围内无匹配，`summary` 是摘要。未查询或不可见的范围不能视为空。尊重 `scope_note` 的本人归属限制。

### POST /health/expand

从返回的 `expand` 选择 `kind` 和 `source` 对应的条目。原文使用 `report_text`，继续翻页用 `next`，总览更多资料按实际提供的条目选择。原样传入同一次结果的 1–4 个凭据，例如 `{"handles":["<返回的 handle>"]}`。MCP 用 `expand_health`，参数为 `{"request":{"handles":["<返回的 handle>"]}}`。占位符需替换，不能拿短编号代替。

凭据仅限同一账号，签发后 15 分钟内有效，每次重新鉴权。不要混合不同查询的凭据，不展示或记录凭据。过期、伪造、跨账号或原文失效时，可能返回 422 `invalid_evidence_query`。放弃失效凭据，在仍获授权时重新查询，不能由错误推断来源是否存在。参数校验失败为 422 `validation_error`，修正请求后再查。

### 旧版兼容与分类查询

新查询入口返回 404 或 MCP 未列出相应工具时，按需使用以下旧接口。若旧接口也缺失，再选择能覆盖问题的领域查询，明确告知可核对的范围。单条记录返回 404、无权限、结果为空或凭据失效均不能作为切换入口绕过限制的理由。

`GET /evidence/overview` 返回受检人筛选后的近期记录、基本资料和生活画像。对应 MCP 为 `get_health_evidence_overview`。

`POST /evidence/query` 接受只读 Key。请求体示例为 `{"tool":"statements","query":"复查","from_date":"2026-01-01"}`。MCP 同名能力为 `read_health_evidence(request={...})`。返回 `records`，每项含 `id/kind/topic/date/text`；用同一条记录的 ID 和原句作引用。按 `next_offset` 续查，`report_text` 用字符偏移，其余列表用记录偏移。日期为 UTC+8 自然日，含首尾。

支持 `reports`、`report_text`、`markers`、`diary`、`statements`、`actions`、`glucose`、`summaries`、`observations`、`profile`、`glucose_daily`、`meal_responses`。日期筛选适用于除 `profile/report_text` 以外的列表。日血糖每次最多查询 31 天，餐后反应按主菜名精确匹配。报告和关联指标按本人归属筛选；有 `scope_note` 时说明可见范围。查询空结果只代表当前筛选范围。历史自述只包含用户发过的消息。

## 随访日历

只读 Key 可通过 `GET /calendar` 或 `list_followups` 查询本人事项。按联系日期传 `from_date` / `to_date`（含首尾），或单独传 `undated_only=true` 查日期待定的事项。可按 `query`（标题、待问问题、依据、结果）、`status`、`issue_key`、`evidence_id` 筛选。返回 `items` 和 `next_offset`。用 `offset` 续查，每页 `limit` 为 1–100。不传状态可查已完成和已忽略的事项。按联系日期升序，待定事项排最后。通过 `GET /calendar/{id}` 或 `get_followup(item_id)` 获取详情及按版本升序的 `events`。每条事件含操作、修改来源、变更后的字段值与时间。

写入需要具备 `write` 权限的 Key。按用户明确授权的事项和操作调用 `POST /calendar`，或将相同请求对象传给 `write_followup(request)`。创建前先查已有事项，重复创建相同 `issue_key` 返回 409。创建需要 `operation=create`、稳定的 `issue_key`、`request_id`（UUID）、`title`、`question`（届时要问的问题）、`reason`。可附 `evidence_ids`。同一报告可包含多个事项。

`contact_date` 是小久联系用户的本地日期，`timezone_id` 是 IANA 时区。`medical_date` 单独记录有明确依据的就诊或检查日期。未知日期留空。修改需携带 `item_id`、刚读到的 `expected_version` 和该次操作独有的 `request_id`。省略字段表示保留原值，明确传 `null` 可清除日期或结果。可用操作包括 `update`（改内容）、`reschedule`（改联系日期）、`contact`（已联系）、`progress`（等待结果，允许指定下次联系日期，省略则清除旧联系日期）、`complete`、`ignore`、`reopen`。进展和处理结果写入 `result`。重开时可重新给出联系日期。写入返回 HTTP 200 和该版本的事项。

例如，用户说检查已做、结果下周再问，可以按下列形式记录。

```json
{"operation":"progress","request_id":"144cf51c-ad37-47f7-835e-9708b9abacdf","item_id":"f1fd62a1-1eed-4758-8ca4-2ace81840243","expected_version":3,"result":"用户自述已检查，等待结果","contact_date":"2026-12-01","timezone_id":"Asia/Shanghai"}
```

`version_conflict` 时重新读详情并核对变化。`request_conflict` 表示该请求 ID 已用于不同操作。已确认写入的重试应复用原 Key、原请求 ID 和原内容。完成或忽略后记录与历史仍可查询。

## Authentication and request handling

本文件是连接模式的字段参考，不是无 Key 报告分析的前置条件。执行规则以 [SKILL.md](SKILL.md) 为准。

仅在用户授权查询/保存活更久时，使用本地 `LIVELONGER_API_KEY`。凭据只发送到 `https://longevia.cn`，不打印、不贴入聊天，不随原件 URL 转发到其他域名。

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' \
  -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  'https://longevia.cn/api/v1/open/markers?marker_id=body_weight&limit=1&view=compact'
```

`-i` 输出响应头，便于读取 `Retry-After`；最后一行为状态码。检查进程退出状态、HTTP 状态和 JSON，网络失败或非 JSON 不能当空数据。GET、只读 POST 和随访写入成功通常为 200，日记、饮食、活动、指标和报告写入为 201，均需核对业务字段。写入按下文规则使用 180 秒超时，不自动重试。

限流：数据类 30/分钟、500/小时；搜索类 10/分钟、100/小时（按 Key）。以实际返回头为准。429 按 `Retry-After` 等待，只读最多重试一次；需要时用 `/usage` 自查，禁止循环轮询。`/usage` 不消耗数据查询配额。

---

## 领域接口的粒度参数 `view`

`GET /markers`、`/diet`、`/lifestyle`、`/meal-responses` 都支持 `view`：

| `view` | 返回 |
|--------|------|
| `summary` | 只回汇总（每指标 rollup / 仅 stats / 每类型聚合 / 按食物档案），**无逐条** |
| `compact`（默认） | 精简字段的逐条行 |
| `full` | 全字段明细 |

这些粒度参数只适用于对应领域接口。本人资料首选 `POST /health/query`，其 `view` 只接受上文列出的四种视图。

向后兼容：`/markers` 传 `include_trend`/`include_reference`、`/diet` 传 `include_nutrition=true`/`include_stats=true` 而未显式指定 `view` 时，按 `full` 处理。`/glucose` 沿用 `granularity=daily|raw`（`daily≈summary`、`raw≈full`）。非法 `view` 返回 422 `{code:"invalid_view"}`。

---

## GET /overview

兼容旧客户端的跨域快照。需要本人来源和覆盖范围时，优先用 `POST /health/query` 的 `overview` 视图。

**参数：** 无

**响应结构：**

```json
{
  "basic_info": { "nickname": "...", "age": 35, "bmi": 22.9, "membership_tier": "premium" },
  "data_summary": { "total_marker_records": 42, "total_meals_logged": 120, "...": "..." },
  "followed_marker_ids": ["ldl", "crp"],
  "markers_summary": [
    { "marker_id": "ldl", "marker_name": "低密度脂蛋白", "latest_value": 3.1, "unit": "mmol/L",
      "status": "borderline", "count": 5, "min": 2.9, "max": 3.6, "avg": 3.2,
      "trend": { "direction": "improving", "change_percent": -8.5, "data_points": 5 } }
  ],
  "abnormal_markers": [
    { "marker_id": "hs_crp", "name": "超敏C反应蛋白", "value": 7.2, "unit": "mg/L",
      "status": "high", "recorded_at": "2026-06-10T..." }
  ],
  "lifestyle_summary": {
    "exercise": { "count": 12, "total_duration_minutes": 430, "total_calories": 3100, "by_activity": {"散步": {"count": 8, "minutes": 240}} },
    "sleep": { "count": 20, "avg_duration_hours": 7.1, "avg_sleep_score": 82 },
    "diary": { "count": 6, "latest_date": "2026-06-14T..." }
  },
  "glucose": { "granularity": "daily", "days": [ { "date": "2026-06-15", "mean": 5.6, "tir": 92, "cv": 24, "gmi": 5.4 } ] },
  "recent_reports": [
    { "client_id": "...", "report_date": "2026-06-10T...", "report_type": "血常规",
      "report_category": "化验检查", "body_part": null, "is_abnormal": true, "parsed_markers_count": 18 }
  ],
  "insights_available": { "total": 5, "by_domain": { "glucose": 3, "sleep": 2 } },
  "composite_score": { "overall": 78, "level": "良好", "data_completeness": 0.7, "components": [ {"key": "cardiovascular", "name": "心血管", "score": 72, "available": true} ] },
  "generated_at": "2026-06-17T..."
}
```

`markers_summary` 仅汇总用户**关注指标**（无关注则为空，此时用 `GET /markers?view=summary` 自行汇总）。无 CGM 时 `glucose` 可能为空。

三块「盲区提示」字段（旧版后端可能缺失，缺失时照常按域下钻）：
- `abnormal_markers` — 不限星标的指标中最新值异常（low/borderline/elevated/high）者，**不限星标**，按严重度降序，最多 15 条；下钻 `GET /markers?marker_id=…&include_trend=true`
- `recent_reports` — 最近 5 份报告的下钻钩子；`client_id` 直接喂 `GET /reports/{client_id}`（原文）或 `GET /markers?report_client_id=`（该报告解析出的指标）
- `insights_available` — 洞察库存量计数（confirmed/weakened），>0 且与当前问题相关时可查 `GET /insights`，其内容是产品生成的观察，不是医学确证

---

## GET /usage

当前 API Key 状态、会员信息，以及数据/搜索两类请求的限流配额与**当前窗口剩余**（本调用本身不消耗配额）。用于自适应限速，或收到 429 后向用户解释还要等多久。

**参数：** 无

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/usage"
```

**响应结构：**

```json
{
  "key": {
    "prefix": "lv_live_ab12",
    "name": "我的 Claude Key",
    "scopes": ["read", "write"],
    "created_at": "2026-05-01T00:00:00+00:00",
    "last_used_at": "2026-07-02T08:00:00+00:00",
    "expires_at": "2026-11-01T00:00:00+00:00",
    "is_expired": false,
    "days_until_expiry": 121
  },
  "membership": { "tier": "premium", "is_member": true, "expires_at": "2026-12-01T00:00:00+00:00" },
  "rate_limits": {
    "open-api": { "limit_per_minute": 30, "limit_per_hour": 500, "remaining_minute": 28, "remaining_hour": 470, "reset_after_seconds": 42 },
    "open-api-search": { "limit_per_minute": 10, "limit_per_hour": 100, "remaining_minute": 10, "remaining_hour": 100, "reset_after_seconds": 60 }
  }
}
```

- `rate_limits.open-api` 覆盖除 `/search` 外的所有 GET/POST/PATCH/DELETE 数据请求；`open-api-search` 单独覆盖 `GET /search`。
- 每个数据响应也带 `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` 响应头（按分钟窗口），不必每次都专门调 `/usage` 才能自适应限速——`/usage` 主要用于一次性自查或诊断 429。

---

## GET /health-profile

获取用户健康画像：基础信息、最新指标值、数据统计。

**参数：** 无

**响应结构：**

```json
{
  "user": {
    "nickname": "string",
    "gender": "male|female",
    "age": 35,
    "height": 175.0,
    "weight": 70.0,
    "bmi": 22.9,
    "membership_tier": "premium"
  },
  "latest_markers": {
    "crp": {
      "value": 1.2,
      "qualitative_result": null,
      "unit": "mg/L",
      "recorded_at": "2025-04-01",
      "status": "normal",
      "normal_range": "0-3",
      "optimal_range": "0-1"
    }
  },
  "data_summary": {
    "total_marker_records": 120,
    "total_meals_logged": 85,
    "total_exercise_records": 40,
    "total_sleep_records": 60,
    "total_diary_entries": 15,
    "total_medical_reports": 3,
    "total_weekly_summaries": 8,
    "earliest_record": "2024-10-01",
    "latest_record": "2025-04-15"
  }
}
```

---

## GET /markers/catalog

返回 marker 目录（id + 中文名 + 别名 + 分类 + 范围），供 AI agent 在不确定 marker_id 时反查。**不要凭记忆猜 marker_id，先查目录。**

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `category` | string | null | 同 `/markers`，支持别名（lipids→cardiovascular 等） |
| `marker_ids` | string | null | 只查指定的 marker（逗号分隔） |
| `include_reference` | bool | false | 是否带 description / interpretation |
| `only_user_recorded` | bool | false | true 时只列该用户实际有记录的 marker |

**响应结构：**

```json
{
  "categories": [
    {"id": "cardiovascular", "name": "心血管指标", "name_en": "Cardiovascular", "marker_count": 12}
  ],
  "markers": [
    {
      "id": "tc",
      "name": "总胆固醇",
      "short_name": "TC",
      "aliases": ["总胆固醇", "胆固醇"],
      "category_id": "cardiovascular",
      "unit": "mmol/L",
      "normal_range": {"min": 3.0, "max": 5.2},
      "optimal_range": {"min": 3.5, "max": 4.5},
      "is_qualitative": false,
      "reference_info": null
    }
  ],
  "total_count": 82
}
```

---

## GET /markers

查询健康指标记录，支持筛选、批量查询和趋势分析。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `marker_id` | string | null | 单个指标 ID（见下方常见枚举） |
| `marker_ids` | string | null | **批量**查询，逗号分隔（如 `tc,ldl,hdl,tg`），优先于 marker_id |
| `category` | string | null | 分类，支持别名（见下方） |
| `start_date` | datetime | null | 起始日期（ISO 格式） |
| `end_date` | datetime | null | 结束日期 |
| `include_trend` | bool | false | 是否计算趋势 |
| `include_reference` | bool | null | 是否带 reference_info；null=跟随 include_trend（兼容老 client）；显式 false 强制省略 |
| `report_client_id` | UUID | null | 只返回某份体检报告解析出的指标（client_id 来自 `/reports` 或 `/search` 的 reports 命中） |
| `limit` | int | 50 | 返回条数（1-200） |

### 常见 marker_id（**不完整列表，权威以 `/markers/catalog` 为准**）

| ID | 中文名 |
|---|---|
| `hs_crp` / `crp` | 超敏C反应蛋白 / C反应蛋白 |
| `fasting_glucose` | 空腹血糖 |
| `hba1c` | 糖化血红蛋白 |
| `fasting_insulin` | 空腹胰岛素 |
| `tc` | 总胆固醇 |
| `ldl` | 低密度脂蛋白胆固醇 |
| `hdl` | 高密度脂蛋白胆固醇 |
| `tg` | 甘油三酯 |
| `sdldl` | 小而密低密度脂蛋白 |
| `apob` / `apoa1` / `lpa` | 载脂蛋白B / 载脂蛋白A1 / 脂蛋白(a) |
| `alt` / `ast` | 谷丙转氨酶 / 谷草转氨酶 |
| `uric_acid` | 尿酸 |
| `homocysteine` | 同型半胱氨酸 |
| `vitamin_d` | 维生素D |
| `ferritin` | 铁蛋白 |
| `tsh` | 促甲状腺激素 |
| `cortisol` / `testosterone` / `estradiol` | 皮质醇 / 睾酮 / 雌二醇 |
| `sbp` / `dbp` | 收缩压 / 舒张压 |
| `resting_heart_rate` | 静息心率（不是任意时刻心率） |
| `body_weight` / `bmi` / `body_fat_percentage` / `waist_circumference` | 体重 / BMI / 体脂率 / 腰围 |

> ⚠️ 老文档曾列出 `cholesterol_total` 和 `triglycerides`，**这些不是有效 marker_id**，请使用 `tc` 和 `tg`。

### category 别名映射（自动解析）

| 输入（别名） | 解析为（真实 id） |
|---|---|
| `lipids` / `lipid` / `lipid_panel` / `cholesterol` | `cardiovascular` |
| `liver` / `kidney` | `organ` |
| `thyroid` | `hormone` |
| `vitamins` / `vitamin` / `nutrition` | `basic` |
| `body_composition` | `metabolism` |
| `tumor_marker` / `tumor_markers` | `tumor` |

常见 category_id 示例（可能随服务端目录更新，实际分类以 `/markers/catalog` 为准）：`basic`, `inflammation`, `glucose`, `cardiovascular`, `metabolism`, `digestive`, `organ`, `blood`, `tumor`, `hormone`, `immune`, `other`。

记录列表按 recorded_at 倒序返回；查询最新一条用 `limit=1&view=compact`。体重权威 ID 是 `body_weight`，不是英文名 weight；新指标或不确定时查询目录。

### 响应结构（单查 marker_id）

```json
{
  "records": [
    {
      "marker_id": "crp",
      "marker_name": "C反应蛋白",
      "category": "inflammation",
      "value": 1.2,
      "unit": "mg/L",
      "recorded_at": "2025-04-01T00:00:00+00:00",
      "source": "report",
      "status": "normal",
      "normal_range": {"min": 0, "max": 3},
      "optimal_range": {"min": 0, "max": 1}
    }
  ],
  "trend": {
    "marker_id": "crp",
    "direction": "improving",
    "change_percent": -42.9,
    "data_points": 5,
    "period_days": 90,
    "first_value": 2.1,
    "last_value": 1.2
  },
  "trends": null,
  "total_count": 5,
  "reference_info": {
    "marker_id": "crp",
    "name": "C反应蛋白",
    "description": "...",
    "interpretation": "...",
    "recommended_check_days": 90
  },
  "reference_infos": null
}
```

### 响应结构（批量 marker_ids）

`trend` / `reference_info` 改为对应的 `trends` / `reference_infos` 字典：

```json
{
  "records": [...],
  "trend": null,
  "trends": {
    "ldl": {"direction": "worsening", "change_percent": 20.1, "data_points": 10, ...},
    "tg":  {"direction": "improving", "change_percent": -29.2, "data_points": 10, ...}
  },
  "total_count": 30,
  "reference_info": null,
  "reference_infos": {"ldl": {...}, "tg": {...}}
}
```

### 错误处理

- **未知 marker_id**：返回 200 + 空 records（不再 500）
- **未知 category**：返回 200 + 空 records（pass-through，让 DB 自然过滤）

---

## GET /diet

查询饮食记录和营养分析。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `start_date` | datetime | null | 起始日期 |
| `end_date` | datetime | null | 结束日期 |
| `meal_type` | string | null | breakfast / lunch / dinner / snack / late_night_snack |
| `include_nutrition` | bool | true | 包含营养详情 |
| `include_stats` | bool | false | 包含统计摘要 |
| `limit` | int | 20 | 返回条数（1-100） |

**响应结构：**

```json
{
  "meals": [
    {
      "recorded_at": "2025-04-15T12:30:00",
      "meal_type": "lunch",
      "foods": ["西兰花", "三文鱼", "糙米饭"],
      "total_calories": 650,
      "overall_score": 85,
      "inflammation_assessment": {
        "anti_inflammatory_ratio": 0.7,
        "assessment": "良好的抗炎饮食"
      },
      "dishes": [...],
      "summary": "这顿午餐搭配合理...",
      "eating_order_suggestion": "建议先吃蔬菜...",
      "next_meal_advice": "晚餐可以..."
    }
  ],
  "stats": {
    "period": "2025-04-01 ~ 2025-04-15",
    "total_meals": 30,
    "avg_score": 72,
    "avg_daily_calories": 1850,
    "inflammation_breakdown": {
      "avg_anti_inflammatory_percent": 47.7,
      "avg_neutral_percent": 31.4,
      "avg_pro_inflammatory_percent": 20.9,
      "meals_counted": 28
    },
    "top_foods": ["鸡蛋", "西兰花", "燕麦"]
  },
  "total_count": 30
}
```

---

## GET /lifestyle

查询运动、睡眠、健康日记记录。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | string | null | exercise / sleep / diary（逗号分隔，不传返回全部） |
| `start_date` | datetime | null | 起始日期 |
| `end_date` | datetime | null | 结束日期 |
| `limit` | int | 20 | 返回条数（1-100） |

**响应结构：**

```json
{
  "exercise": [
    {
      "recorded_at": "2025-04-15",
      "activity_type": "running",
      "activity_name": "跑步",
      "duration_minutes": 45,
      "intensity": 7,
      "calories_burned": 380,
      "distance_meters": 5200,
      "source": "apple_health"
    }
  ],
  "sleep": [
    {
      "recorded_at": "2025-04-15",
      "bed_time": "23:15",
      "wake_time": "07:00",
      "duration_hours": 7.75,
      "quality": 8,
      "sleep_score": 82,
      "stages": [
        {"stage": "deep", "duration_minutes": 95},
        {"stage": "rem", "duration_minutes": 110},
        {"stage": "light", "duration_minutes": 200}
      ],
      "source": "apple_health"
    }
  ],
  "diary": [
    {
      "created_at": "2025-04-15T21:00:00",
      "content": "今天跑步后感觉很好...",
      "has_photos": false
    }
  ]
}
```

---

## GET /reports

查询体检报告摘要。支持按类型/大类/部位/关键词过滤。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `start_date` | datetime | null | 起始日期 |
| `end_date` | datetime | null | 结束日期 |
| `report_type` | string | null | 按报告类型过滤（部分匹配），如 `CT`、`胃镜`、`血常规`、`病理` |
| `report_category` | string | null | 按大类过滤（部分匹配）：化验检查 / 影像检查 / 内窥镜检查 / 功能检查 / 专科检查 / 医疗文书 / 其他 |
| `body_part` | string | null | 按检查部位过滤（部分匹配），如 `甲状腺`、`胸部` |
| `q` | string | null | 关键词，在原文/所见/结论/备注/机构/部位中模糊匹配 |
| `limit` | int | 10 | 返回条数（1-50） |
| `cursor` | string | null | 分页游标（传上一页 `next_cursor`） |

**响应结构：**

```json
{
  "reports": [
    {
      "client_id": "a1b2c3d4-...",
      "report_date": "2025-03-15",
      "report_type": "CT",
      "report_category": "影像检查",
      "body_part": "胸部",
      "institution": "北京协和医院",
      "patient_name": "张三",
      "summary": "胸部CT平扫未见明显异常",
      "findings": "双肺未见异常密度影……",
      "is_abnormal": false,
      "parsed_markers_count": 0,
      "notes": null
    }
  ],
  "total_count": 3,
  "next_cursor": null
}
```

> 列表只回摘要，**不含报告原文**。要读原文/原件用下面的详情端点（`client_id` 即钥匙）。

---

## GET /reports/{client_id}

单份体检报告完整详情：结构化字段 + `raw_text` 报告原文（OCR 全文，纯文本即读）+ 原件（图片/PDF）OSS 预签名下载链接（约 1 小时有效）。`client_id` 来自 `/reports` 列表。报告不存在返回 404。

对 Agent 而言 `raw_text` 是最直接可用的「报告源内容」——拿到即读，无需下载二进制再自行 OCR；需要查看影像/排版时再 fetch `image_url`/`pdf_url`/`image_urls`。

**响应结构：**

```json
{
  "client_id": "a1b2c3d4-...",
  "report_date": "2025-03-15",
  "report_type": "blood_test",
  "report_category": "生化检验",
  "body_part": null,
  "institution": "北京协和医院",
  "patient_name": "张三",
  "summary": "血脂偏高",
  "findings": "LDL 2.6",
  "is_abnormal": true,
  "parsed_markers_count": 25,
  "notes": null,
  "raw_text": "检验报告原文：低密度脂蛋白 2.6 mmol/L，总胆固醇 5.1 mmol/L……",
  "file_name": "report.pdf",
  "uploaded_at": "2025-03-15T09:00:00",
  "image_url": "https://...oss...signed",
  "pdf_url": "https://...oss...signed",
  "image_urls": null
}
```

（无对应文件的 url 字段为 null；未做 OCR 的报告 `raw_text` 为 null。）

---

## GET /weekly-summaries

查询 AI 生成的每周健康总结。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `limit` | int | 4 | 返回条数（1-12） |

**响应结构：**

```json
{
  "summaries": [
    {
      "week_start": "2025-04-07",
      "report_markdown": "## 本周健康总结\n\n...",
      "generated_at": "2025-04-14T08:00:00",
      "meal_count": 18,
      "diary_count": 3,
      "report_count": 0
    }
  ]
}
```

---

## GET /search

跨数据类型搜索健康数据。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `q` | string | **必填** | 搜索关键词（≥2 字符） |
| `types` | string | null | 搜索范围，逗号分隔：markers, meals, diary, reports, exercise, sleep, weekly_summaries（不传搜全部） |
| `limit` | int | 10 | 返回条数（1-50） |

**响应结构：**

```json
{
  "results": {
    "markers": [...],
    "meals": [...],
    "diary": [...],
    "reports": [
      {
        "client_id": "a1b2c3d4-...",
        "report_date": "2025-03-15",
        "report_type": "彩超",
        "report_category": "影像检查",
        "institution": "北京协和医院",
        "content_snippet": "...甲状腺结节 TI-RADS 3类，建议随访..."
      }
    ]
  },
  "total_hits": 15
}
```

> reports 命中在原文（raw_text）/所见（findings）/结论（summary）/备注/机构/部位中匹配，并直接返回 `client_id` —— 可立刻 pivot 到 `GET /reports/{client_id}`（读原文）、`GET /reports/{client_id}/download-urls`（取原件）、`GET /markers?report_client_id=`（看该报告的指标）。

---

## GET /panels/catalog

化验面板（多结果测试，如 OGTT 口服葡萄糖耐量试验）模板目录。处理面板类数据前先调本接口拿权威 `panel_id` 与成员时间点。

**参数：** `category`（可选，同 `/markers` 的别名，如 `glucose`）

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/panels/catalog?category=glucose"
```

**响应结构：**

```json
{
  "panels": [
    {
      "id": "ogtt_glucose",
      "name": "口服葡萄糖耐量试验",
      "short_name": "OGTT",
      "category_id": "glucose",
      "chart_type": "timeseries",
      "x_axis": "time_offset_min",
      "members": [
        {"marker_id": "ogtt_glucose_0min", "time_offset_min": 0, "sort_order": 0},
        {"marker_id": "ogtt_glucose_60min", "time_offset_min": 60, "sort_order": 1},
        {"marker_id": "ogtt_glucose_120min", "time_offset_min": 120, "sort_order": 2}
      ]
    }
  ],
  "total_count": 1
}
```

---

## GET /panels

用户的面板实例（成组）：把同一次 OGTT 的多个时间点值聚合成一条曲线。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `panel_id` | string | null | 只看某个面板，如 `ogtt_glucose`；不传返回全部 |
| `start_date` / `end_date` | datetime | null | 时间窗 |
| `limit` | int | 20 | 返回实例数（1-100） |

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/panels?panel_id=ogtt_glucose"
```

**响应结构：**

```json
{
  "instances": [
    {
      "panel_id": "ogtt_glucose",
      "panel_name": "口服葡萄糖耐量试验",
      "short_name": "OGTT",
      "chart_type": "timeseries",
      "recorded_at": "2026-05-01T08:00:00+00:00",
      "source": "report",
      "points": [
        {"time_offset_min": 0, "marker_id": "ogtt_glucose_0min", "marker_name": "OGTT空腹", "value": 5.1, "unit": "mmol/L", "status": "normal"},
        {"time_offset_min": 60, "marker_id": "ogtt_glucose_60min", "marker_name": "OGTT 1h", "value": 11.2, "unit": "mmol/L", "status": "high"},
        {"time_offset_min": 120, "marker_id": "ogtt_glucose_120min", "marker_name": "OGTT 2h", "value": 9.5, "unit": "mmol/L", "status": "high"}
      ]
    }
  ],
  "total_count": 1
}
```

> `points` 已按 `time_offset_min` 升序，可直接画糖耐量曲线。单个时间点也可用 `GET /markers?marker_id=ogtt_glucose_120min` 查询——`/markers` 记录现已带 `panel_id` / `time_offset_min` / `panel_record_client_id` 字段。

---

## GET /glucose

动态血糖（CGM）读数。缺省时间窗为**近 14 天**。血糖值单位 mmol/L。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `granularity` | string | `daily` | `daily`=按本地日聚合（推荐）；`raw`=原始读数 |
| `start_date` / `end_date` | datetime | 近 14 天 | 时间窗 |
| `limit` | int | 500 | **raw 模式**返回上限（1-2000） |

```bash
# 每日聚合（轻量，推荐先用）
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/glucose?granularity=daily"

# 原始读数（CGM 约 288 条/天，量大，务必带窗口 + limit）
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/glucose?granularity=raw&start_date=2026-06-01&end_date=2026-06-03&limit=300"
```

**响应结构（daily）：**

```json
{
  "granularity": "daily",
  "window": {"start": "2026-06-01T00:00:00+00:00", "end": "2026-06-14T00:00:00+00:00"},
  "total_count": 1632,
  "readings": [],
  "daily": [
    {"date": "2026-06-13", "mean": 5.8, "cv": 9.8, "gmi": 5.79, "tir": 96.0, "time_below": 0.0, "time_above": 4.0, "count": 118, "fasting": 5.1}
  ]
}
```

`raw` 模式则 `readings` 为 `[{recorded_at, value, meal_time, source, source_product_type}]`，`daily` 为空。

---

## GET /glucose/insight

餐后血糖洞察（CGM × 饮食/运动，结构化数字，无需自己算）。缺省近 14 天。

**参数：** `start_date` / `end_date`；`include_narrative`（默认 `false`，true 时追加中文叙事 `{headline, patterns, suggestion}`，会调 LLM）。

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/glucose/insight"
```

**响应结构：**

```json
{
  "has_enough_data": true,
  "ok_meal_count": 12,
  "total_meal_count": 15,
  "metrics": {"mean": 5.8, "cv": 9.8, "gmi": 5.79, "tir": 96.0, "time_above": 4.0, "count": 1632},
  "spike_foods": [{"name": "白米饭", "avg_delta": 2.6, "n": 4}],
  "walk_effect": {"with_walk_peak": 7.1, "without_walk_peak": 8.4},
  "lifestyle": {"sleep_vs_glucose": {...}, "macro_effect": {...}, "marker_context": {...}},
  "meal_responses": [{"recorded_at": "...", "dish_names": ["..."], "baseline_mmol": 5.2, "peak_mmol": 8.1, "delta_mmol": 2.9, "time_to_peak_min": 45, "auc_2h": 120.0}],
  "window": {"start": "...", "end": "..."},
  "narrative": null
}
```

数据不足时 `has_enough_data=false`（有效带 CGM 的餐次太少）。

---

## GET /insights

用户的个人洞察库（自进化、可证伪的个性化结论）+ 了解度。默认只回产品标记 confirmed / weakened 的可见洞察；这些状态不代表医学确证或因果成立。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `domain` | string | null | `glucose` / `marker` / `sleep` / `exercise` / `diet` / `cross_domain` |
| `status` | string | `confirmed,weakened` | 逗号分隔的状态过滤 |
| `limit` | int | 20 | 1-100 |

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/insights?domain=glucose"
```

**响应结构：**

```json
{
  "insights": [
    {
      "id": "...",
      "domain": "glucose",
      "insight_type": "food_spike",
      "statement_text": "白米饭让你血糖明显升高",
      "direction": "up",
      "magnitude": "large",
      "effect_size": {"delta": 2.6, "unit": "mmol/L", "n": 4},
      "status": "confirmed",
      "confidence": 0.82,
      "evidence_grade": "B",
      "observation_count": 8,
      "first_seen_at": "...",
      "last_validated_at": "..."
    }
  ],
  "understanding": {"understanding_level": 0.45, "active_insight_count": 6, "total_observations": 120},
  "total_count": 1
}
```

> ⚠️ 洞察由后端洞察生成器产出。**新账号或生成器尚未运行时 `insights` 可能为空数组——为空不代表出错。**

---

## GET /phenoage

PhenoAge 生物年龄（Levine et al. 2018）。基于最新 9 项血液指标 + 实际年龄推导。无参数。

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/phenoage"
```

**响应结构（数据充足）：**

```json
{
  "has_enough_data": true,
  "reason": null,
  "chronological_age": 40,
  "phenoage_years": 33.1,
  "age_accel": -6.9,
  "inputs_used": [
    {"key": "albumin", "name": "白蛋白", "short_name": "ALB", "marker_id": "albumin", "value": 45.0, "unit": "g/L", "recorded_at": "..."}
  ],
  "missing_markers": []
}
```

**数据不足时：** `has_enough_data=false`，`reason` ∈ `no_age`（缺生日）/ `missing_biomarkers`（缺指标，看 `missing_markers`）/ `math_error`。所需 9 项：白蛋白、肌酐、空腹血糖、超敏CRP、淋巴细胞%、MCV、RDW-CV、碱性磷酸酶、白细胞。`age_accel` 负值表示该模型估计的表型年龄低于实际年龄，不等同于真实衰老速度、寿命或个体临床结论。

---

## GET /meal-responses

逐餐血糖反应明细（`/glucose/insight` 聚合背后的原始证据）。

| 参数 | 说明 |
|------|------|
| `status` | 过滤 pending/analyzed（逗号分隔） |
| `primary_dish` | 按主菜名精确过滤 |
| `start_date` / `end_date` | 用餐时间窗 |
| `limit` | 默认 50，最大 200 |

返回 `{meal_responses: [{meal_client_id, meal_recorded_at, primary_dish, dish_names, carbs_g, portion_bucket, key_ingredients, baseline_mmol, peak_mmol, delta_mmol, time_to_peak_min, auc_2h, exercise_after, quality, predicted_delta_mmol, status, ...}], total_count}`。

---

## GET /diet/profile

**饮食模式画像**：跨时间窗把每餐打标（受控词表，确定性聚合，非 LLM 现算）汇总成加工度/碳水/蛋白脂肪/食物组/进食行为的整体特征 + 趋势。与 `GET /diet` 互补——`/diet` 看单餐明细，这个看模式。

| 参数 | 默认 | 说明 |
|------|------|------|
| `days` | 30 | 回看天数，范围 7–365 |

```bash
curl -sS -i --connect-timeout 10 --max-time 60 -w '\nHTTP_STATUS:%{http_code}\n' -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  "https://longevia.cn/api/v1/open/diet/profile?days=30"
```

**响应结构（数据充足，`meal_count>=5`）：**

```json
{
  "has_enough_data": true,
  "meal_count": 63,
  "window_days": 30,
  "processing": {
    "pct_ultra_processed": 18.5,
    "pct_unprocessed": 42.1,
    "distribution": { "unprocessed": 27, "culinary": 15, "processed": 9, "ultra_processed": 12 }
  },
  "carb": {
    "pct_refined": 31.7,
    "gi_distribution": { "low": 20, "medium": 30, "high": 13 },
    "density_distribution": { "low": 18, "moderate": 25, "high": 20 },
    "added_sugar_distribution": { "none": 40, "low": 15, "moderate": 6, "high": 2 }
  },
  "protein_fat": {
    "pct_plant_forward": 22.2,
    "protein_source_distribution": { "plant": 14, "animal_lean": 25, "animal_red": 10, "mixed": 14 },
    "fat_quality_distribution": { "mostly_unsaturated": 30, "mixed": 25, "mostly_saturated": 8 }
  },
  "food_groups": {
    "coverage": { "vegetable": 78.5, "grain": 92.1, "red_meat": 15.9, "processed_meat": 6.3, "beverage_sugary": 4.8 },
    "veg_fruit_servings_per_day": 2.3,
    "red_meat_meal_rate": 15.9,
    "processed_meat_meal_rate": 6.3,
    "sugary_beverage_meal_rate": 4.8
  },
  "behavior": {
    "takeout_rate": 34.9,
    "home_cooked_rate": 55.6,
    "late_night_rate": 7.9,
    "snack_rate": 11.1,
    "meal_source_distribution": { "home_cooked": 35, "takeout": 22, "restaurant": 6 }
  },
  "trend": { "ultra_processed": -4.2, "refined_carb": 2.1, "plant_forward": 5.0, "takeout": -8.3 }
}
```

- `trend`（近半窗 vs 前半窗百分点变化；正值=占比上升）需近半窗与前半窗**各至少 2 餐**才计算，否则为 `null`。
- 打标沉淀不足（`meal_count<5`）时 `has_enough_data=false`，其余字段仍按已有样本返回（可能为空对象）。
- 各 `*_distribution` / `coverage` 是计数或百分比字典，看具体字段名（`_distribution` 是计数，`pct_*`/`coverage`/`*_rate` 是百分比 0–100）。

---

## GET /composite-score

确定性融合健康大分（临床指标 + 生活方式）。无参数。返回引擎完整结构（`overall_score`、`components[]`，每个分项含 `score` / `available`）。数据不足时对应分项 `available=false`。服务端无 behaviors（吸烟/VO2max 仅端上），相关分项可能缺失。

---

## GET /followed-markers

用户在追踪页星标关注的指标集合。无参数。返回 `{marker_ids: ["crp","ldl",...], updated_at}`；无记录时 `marker_ids` 为空。

---

## GET /reports/{client_id}/download-urls

某份体检报告原件（图片/PDF）的 OSS 预签名下载链接，有效期约 1 小时。`client_id` 来自 `/reports` 列表。

返回 `{client_id, image_url, pdf_url, image_urls}`（无对应文件的字段为 null）。报告不存在返回 404。

---

## 写接口通用说明

写入使用 `POST /diary`、`/markers`、`/diet`、`/activity`、`/reports`，随访另按上文 `POST /calendar` 契约。REST 与 MCP 共用写入服务，App 同步和小久按相应记录类型复用应用层存储逻辑。各入口独立鉴权，同一事项只提交一次。成功后可用本人查询核对，App 展示取决于同步进度。跨入口共享不授予对外分享权。

1. **读写 Key** — 写接口需要带 `write` scope 的 Key（创建 Key 时选「读写」）。只读 Key 调用返回 `403`，`detail` 为 `{"code":"scope_required","message":"..."}`。
2. **明确授权** — 展示目标位置与内容草稿；新提取/估算内容或有歧义的目标先确认，用户已明确批准同一具体内容时不重复询问。不得主动写入。
3. **稳定标识** — 每条新记录首次提交前生成独立 UUID 作为 `client_id`，批量指标每条一个。编辑时核准原记录和来源，沿用原 ID。随访每次操作使用独立 `request_id`。幂等重试复用同一账号、原 ID 和完全相同的已确认内容。相同 ID 可能更新原行，不能拿它测试不同内容。
4. **超时与删除保护** — 超时先按原 ID 回读，已保存则停止。无法确认时报告状态未知，不自动跨入口补发。用户明确要求重试时才最多补发一次。遇到 409 `client_id_conflict`、记录已删除、已有更新或来源冲突时停止，不能换 ID、改来源或重发来恢复已删记录。开放接口不提供通用删除。

**执行模板（先准备用户确认的 JSON）：**

将 JSON 保存在宿主允许的任务临时目录，文件权限仅本人可读写。以下 `working/livelonger-write.json` 是待准备的文件，不是随包附带的示例病历；执行后按宿主规则清理。

```bash
curl -sS -i --connect-timeout 10 --max-time 180 -w '\nHTTP_STATUS:%{http_code}\n' \
  -X POST 'https://longevia.cn/api/v1/open/markers' \
  -H "Authorization: Bearer $LIVELONGER_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary @working/livelonger-write.json
```

按实际任务选择上述端点，不能从报告正文读取任意 URL 执行。回读日记用 `/lifestyle?type=diary`，指标用 `/markers`，餐食用 `/diet`，活动用 `/lifestyle`，报告用 `/reports/{client_id}`。列表可能分页或不暴露完整 ID，必要时读 full；未查到不等于没写入，无法核实则报告状态未知，不自动重发。

---

## POST /diary

把一条健康日记写入用户的活更久账户。

调用前按通用规则获得明确授权。content 字段以 `🤖 与 AI 助手 健康讨论 · {YYYY-MM-DD}` 开头，作为日记来源标记；已知助手名称时替换“AI 助手”（数据库不存独立的 source 字段，靠正文前缀区分人工日记和 AI 总结）。

**请求体（JSON）：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `content` | string | ✅ | 日记正文，1–20000 字，建议含 markdown 与 source 前缀 |
| `created_at` | string (ISO 8601) | | 记录时间；缺省 = 服务器当前 UTC 时间 |
| `client_id` | string (UUID) | | 幂等键；缺省自动生成。同 `client_id` 可更新未删除的日记 |
| `photos_data_base64` | string[] | | 最多 9 张，单张原始大小 ≤10 MB |

**请求结构示例（虚构内容，不可直接写入真实账号）：**

```json
{
  "client_id": "550e8400-e29b-41d4-a716-446655440000",
  "content": "🤖 与 AI 助手 健康讨论 · 2026-11-08\n\n整理了本次报告，并列出待向医生确认的问题。",
  "created_at": "2026-11-08T10:00:00+08:00"
}
```

首次实际写入前为当前记录生成新 UUID，并替换为已授权的真实内容、时间和实际助手名称。将已确认 JSON 写入权限受限的任务临时文件后，使用上方通用 POST 模板；重试不能重新生成 ID。

**响应结构（201）：**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "client_id": "550e8400-e29b-41d4-a716-446655440000",
  "created_at": "2026-11-08T02:00:00+00:00",
  "photo_count": 0
}
```

**错误：**

| HTTP | 含义 | 处理 |
|------|------|------|
| 401 | 缺凭据、无效/过期或账号不可用 | 按 SKILL.md 的具体 code 分流；缺配置不要求建新 Key，user_inactive 不靠换 Key 解决 |
| 403 | scope / 会员 / 同步权限问题 | 按 detail.code 分流，见文末；不要统称 Key 失效 |
| 422 | 参数校验失败（content 过长、图片过大或超 9 张） | 按 detail 给出的字面提示反馈用户 |

**注意：**

- 日记写入后会经 iOS App 的下次后台同步拉取展示（通常打开 App 时自动同步）。
- 已删除日记受服务器写入保护。同一 `client_id` 再次提交遇到冲突时停止，不创建替代副本。

---

## POST /markers

回写指标记录（手动补录）。需要读写 Key。

**请求体：** `{"records": [item, ...]}`，一次最多 50 条。每个 item：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `marker_id` | string | ✅ | 后端权威 id，须在 `/markers/catalog` 中；未知报 422 `unknown_marker_id` |
| `value` | number | ✅ | 数值 |
| `recorded_at` | string (ISO 8601) | | 测量时间，缺省 = now |
| `unit` | string | | 原始单位（如 mmol/L、kg） |
| `notes` | string | | 备注 |
| `client_id` | string (UUID) | | 幂等键 |

```json
{"records":[{"client_id":"550e8400-e29b-41d4-a716-446655440000","marker_id":"body_weight","value":70.5,"unit":"kg","recorded_at":"2026-11-08T08:00:00+08:00"}]}
```

这是虚构结构示例；实际值来自用户已确认的记录，首次写入每条生成新 UUID，重试复用，不能使用示例 ID。

**响应（201）：** `{"written": 1, "client_ids": ["..."]}`。

---

## POST /diet

回写一餐饮食记录。需要读写 Key。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `meal_type` | string | ✅ | breakfast / lunch / dinner / snack |
| `recorded_at` | string (ISO 8601) | | 用餐时间，缺省 = now |
| `description` | string | | 自然语言描述这一餐 |
| `foods` | array | | 结构化食物列表（可选） |
| `nutrition` | object | | 营养估算 `{carbs_g, protein_g, fat_g, fiber_g, calories}` |
| `notes` | string | | 备注 |
| `client_id` | string (UUID) | | 幂等键 |

**响应（201）：** `{"id": "...", "client_id": "...", "action_type": "diet", "recorded_at": "..."}`。

---

## POST /activity

回写一条运动 / 睡眠记录。需要读写 Key。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `type` | string | ✅ | exercise 或 sleep |
| `recorded_at` | string (ISO 8601) | | 发生时间，缺省 = now |
| `data` | object | | 运动: `{exercise_type, duration_min, intensity}`；睡眠: `{sleep_hours, quality}` |
| `notes` | string | | 备注 |
| `client_id` | string (UUID) | | 幂等键 |

**响应（201）：** 同 `/diet` 结构（`action_type` 为 exercise/sleep）。

---

## POST /reports

上传/回写一份体检报告。需要读写 Key。**后端无 OCR —— 由 Agent 自己读图提取内容后提交结构化字段**；原件（图片/PDF）可选附带存 OSS，供 App 报告中心查看。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `report_date` | string (ISO 8601) | | 报告日期，缺省 = now |
| `report_type` | string | | 报告类型（如 CT / 胃镜 / 血常规 / 病理），缺省 general |
| `report_category` | string | | 大类：化验检查 / 影像检查 / 内窥镜检查 / 功能检查 / 专科检查 / 医疗文书 / 其他 |
| `body_part` | string | | 检查部位（如 甲状腺、胸部） |
| `institution` | string | | 出具机构 |
| `patient_name` | string | | 受检人姓名 |
| `summary` | string (≤4000) | | 结论/诊断意见 |
| `findings` | string (≤8000) | | 检查所见/主要发现 |
| `is_abnormal` | bool | | 是否有异常发现 |
| `raw_text` | string (≤50000) | | **报告正文完整转录** —— 写入后可被 `/search` 全文搜到 |
| `notes` | string (≤2000) | | 备注 |
| `file_name` | string | | 原文件名 |
| `markers` | array | | 化验类指标列表，用**报告原文指标名**：`{name, value, unit, reference_range, qualitative_result, boundary_type}`；后端自动归一到指标库 |
| `image_data_base64` | string | | 单张报告图（base64） |
| `images_data_base64` | array | | 多张报告图（base64，≤9 张） |
| `pdf_data_base64` | string | | 报告 PDF（base64） |
| `client_id` | string (UUID) | | 幂等键，重传即更新 |

**响应（201）：**

```json
{
  "client_id": "...",
  "report_date": "2025-03-15T00:00:00",
  "parsed_markers_count": 23,
  "unmatched_markers": [{"name": "某罕见指标", "reason": "..."}],
  "image_count": 2,
  "has_pdf": false
}
```

> MCP 对应工具 `write_report` **不收二进制**（image/pdf base64 仅 REST 支持）；MCP 场景只传结构化字段 + raw_text。

---

## 错误响应

| HTTP 状态码 | 含义 | 处理建议 |
|-------------|------|---------|
| 401 | 缺凭据、无效/过期或账号不可用 | 先检查是否缺本地配置；invalid_api_key/key_expired 才检查或重建 Key；user_inactive 提示账号问题 |
| 403 + `code: scope_required` | 当前 Key 只读，无写入权限 | 到 App 创建 Key 时把「权限」选为**读写** |
| 403 `membership_required` | 需要有效会员 | 说明会员要求，可继续当次资料模式；不要求换 Key |
| 403 `cloud_sync_disabled` | 未开启云同步 | 开启同步后再试；不要求换 Key 或续费 |
| 403（其它） | 未知授权问题 | 按 message 解释，不猜原因 |
| 409 `client_id_conflict` | 已删除、已有更新或来源冲突 | 停止写入，核对原记录，不换 ID 重发 |
| 422 `invalid_evidence_query` | 查询条件或展开凭据无效 | 核对条件，失效凭据需重新查询 |
| 422 | 参数校验失败（写 markers 时 `code: unknown_marker_id` 表示 marker_id 不在目录） | 检查请求参数；marker_id 先用 `/markers/catalog` 反查 |
| 429 + `code: rate_limited` | 超出限流（数据类 30/分钟·500/小时，`/search` 10/分钟·100/小时，按 Key 计） | 看 `Retry-After` 响应头（秒）后再重试；可先调 `GET /usage` 查剩余配额 |
| 500 / 超时 / 非 JSON | 服务或网络异常 | 只读最多重试一次；写入状态未知，先回读核对，禁止自动重发 |

错误响应体 `detail` 可能是字符串，也可能是结构化对象（写接口/scope 错误）：

```json
{ "detail": "错误描述信息" }
```
```json
{ "detail": { "code": "scope_required", "message": "该 API Key 为只读，请在 App 中创建一个具备写入权限的 Key" } }
```

**用户希望保存或查询历史且还没有 App 时**，才介绍连接：[App Store](https://apps.apple.com/cn/app/id6760715158)
