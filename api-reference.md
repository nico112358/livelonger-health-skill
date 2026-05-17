# LiveLonger Open API Reference

## Base URL

```
https://longevia.cn/api/v1/open
```

## Authentication

All requests require a Bearer token in the Authorization header:

```bash
curl -s -H "Authorization: Bearer $LIVELONGER_API_KEY" "https://longevia.cn/api/v1/open/<endpoint>"
```

---

## GET /health-profile

获取用户健康画像：基础信息、健康目标、最新指标值、数据统计。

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
  "active_goals": [
    {
      "theme_id": "string",
      "theme_name": "降低炎症",
      "primary_marker_id": "crp",
      "primary_marker_name": "C反应蛋白",
      "target_value": 0.5,
      "check_date": "2025-06-01",
      "days_remaining": 30
    }
  ],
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
| `limit` | int | 50 | 返回条数（1-200） |

### 常见 marker_id（**不完整列表，权威以 `/markers/catalog` 为准**）

| ID | 中文名 | 真实 category_id |
|----|--------|------|
| `hs_crp` / `crp` | 超敏C反应蛋白 / C反应蛋白 | inflammation |
| `fasting_glucose` | 空腹血糖 | glucose |
| `hba1c` | 糖化血红蛋白 | glucose |
| `insulin` | 胰岛素 | glucose |
| `tc` | 总胆固醇 | cardiovascular |
| `ldl` | 低密度脂蛋白胆固醇 | cardiovascular |
| `hdl` | 高密度脂蛋白胆固醇 | cardiovascular |
| `tg` | 甘油三酯 | cardiovascular |
| `sdldl` | 小而密低密度脂蛋白 | cardiovascular |
| `apob` | 载脂蛋白B | cardiovascular |
| `apoa1` | 载脂蛋白A1 | cardiovascular |
| `lpa` | 脂蛋白(a) | cardiovascular |
| `alt` | 谷丙转氨酶 | organ |
| `ast` | 谷草转氨酶 | organ |
| `uric_acid` | 尿酸 | organ |
| `homocysteine` | 同型半胱氨酸 | cardiovascular |
| `vitamin_d` | 维生素D | basic |
| `ferritin` | 铁蛋白 | blood |
| `tsh` | 促甲状腺激素 | hormone |
| `cortisol` / `testosterone` / `estradiol` | 皮质醇 / 睾酮 / 雌二醇 | hormone |
| `blood_pressure_systolic` / `blood_pressure_diastolic` / `heart_rate` | 血压 / 心率 | cardiovascular |
| `weight` / `bmi` / `body_fat` / `waist_circumference` | 体重 / BMI / 体脂 / 腰围 | metabolism |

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

真实 category_id 共 12 个：`basic`, `inflammation`, `glucose`, `cardiovascular`, `metabolism`, `digestive`, `organ`, `blood`, `tumor`, `hormone`, `immune`, `other`。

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
    "change_percent": -15.5,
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

查询体检报告摘要。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `start_date` | datetime | null | 起始日期 |
| `end_date` | datetime | null | 结束日期 |
| `limit` | int | 10 | 返回条数（1-50） |

**响应结构：**

```json
{
  "reports": [
    {
      "report_date": "2025-03-15",
      "report_type": "blood_test",
      "institution": "北京协和医院",
      "patient_name": "张三",
      "parsed_markers_count": 25,
      "notes": null
    }
  ],
  "total_count": 3
}
```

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
| `types` | string | null | 搜索范围，逗号分隔：markers, meals, diary, reports |
| `limit` | int | 10 | 返回条数（1-50） |

**响应结构：**

```json
{
  "results": {
    "markers": [...],
    "meals": [...],
    "diary": [...]
  },
  "total_hits": 15
}
```

---

## 错误响应

| HTTP 状态码 | 含义 | 处理建议 |
|-------------|------|---------|
| 401 | API Key 无效、过期或缺失 | 到活更久 App「我的 → 个人数据管理 → 接入 AI 助手」创建新 Key |
| 403 | 会员已过期或未开启云同步 | 到活更久 App 续费会员 / 开启云端同步 |
| 422 | 参数校验失败 | 检查请求参数格式 |
| 500 | 服务器内部错误 | 稍后重试 |

```json
{
  "detail": "错误描述信息"
}
```

**没有活更久 App？** 请先下载注册：[App Store](https://apps.apple.com/app/id6740261825)
