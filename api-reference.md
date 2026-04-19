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

## GET /markers

查询健康指标记录，支持筛选和趋势分析。

**参数：**

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `marker_id` | string | null | 指标 ID（见下方枚举表） |
| `category` | string | null | 分类（见下方枚举表） |
| `start_date` | datetime | null | 起始日期（ISO 格式） |
| `end_date` | datetime | null | 结束日期 |
| `include_trend` | bool | false | 是否计算趋势 |
| `limit` | int | 50 | 返回条数（1-200） |

### marker_id 枚举

| ID | 中文名 | 分类 |
|----|--------|------|
| `crp` | C反应蛋白 | inflammation |
| `fasting_glucose` | 空腹血糖 | glucose |
| `hba1c` | 糖化血红蛋白 | glucose |
| `insulin` | 胰岛素 | glucose |
| `cholesterol_total` | 总胆固醇 | lipids |
| `ldl` | 低密度脂蛋白 | lipids |
| `hdl` | 高密度脂蛋白 | lipids |
| `triglycerides` | 甘油三酯 | lipids |
| `alt` | 谷丙转氨酶 | liver |
| `ast` | 谷草转氨酶 | liver |
| `uric_acid` | 尿酸 | kidney |
| `homocysteine` | 同型半胱氨酸 | cardiovascular |
| `vitamin_d` | 维生素D | nutrition |
| `ferritin` | 铁蛋白 | nutrition |
| `tsh` | 促甲状腺激素 | thyroid |
| `cortisol` | 皮质醇 | hormone |
| `testosterone` | 睾酮 | hormone |
| `estradiol` | 雌二醇 | hormone |
| `blood_pressure_systolic` | 收缩压 | cardiovascular |
| `blood_pressure_diastolic` | 舒张压 | cardiovascular |
| `heart_rate` | 心率 | cardiovascular |
| `weight` | 体重 | body_composition |
| `bmi` | BMI | body_composition |
| `body_fat` | 体脂率 | body_composition |
| `waist_circumference` | 腰围 | body_composition |

### category 枚举

| 分类 | 中文名 | 包含指标 |
|------|--------|---------|
| `inflammation` | 炎症 | crp |
| `glucose` | 血糖 | fasting_glucose, hba1c, insulin |
| `lipids` | 血脂 | cholesterol_total, ldl, hdl, triglycerides |
| `liver` | 肝功能 | alt, ast |
| `kidney` | 肾功能 | uric_acid |
| `thyroid` | 甲状腺 | tsh |
| `hormone` | 内分泌 | cortisol, testosterone, estradiol |
| `cardiovascular` | 心血管 | homocysteine, blood_pressure_systolic, blood_pressure_diastolic, heart_rate |
| `body_composition` | 身体成分 | weight, bmi, body_fat, waist_circumference |
| `nutrition` | 营养 | vitamin_d, ferritin |

**响应结构：**

```json
{
  "records": [
    {
      "marker_id": "crp",
      "marker_name": "C反应蛋白",
      "category": "inflammation",
      "value": 1.2,
      "qualitative_result": null,
      "unit": "mg/L",
      "recorded_at": "2025-04-01",
      "source": "report",
      "status": "normal",
      "normal_range": {"min": 0, "max": 3},
      "optimal_range": {"min": 0, "max": 1},
      "notes": null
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
  "total_count": 5,
  "reference_info": {
    "marker_id": "crp",
    "name": "C反应蛋白",
    "description": "...",
    "interpretation": "...",
    "recommended_check_days": 90
  }
}
```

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
    "inflammation_breakdown": {...},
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
