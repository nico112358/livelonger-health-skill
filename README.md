# 活更久健康助手 · LiveLonger Health

把体检报告整理成看得懂、可对比的健康记录。**先用你提供的报告完成分析，无需活更久账号或 API Key。** 想保存或调取历史数据时，再连接活更久 App。

Organize checkup reports, compare lab results across dates, and prepare questions for your clinician. No LiveLonger account or key is needed for reports you provide. Connect LiveLonger only when you want cloud history or write-back.

## 在 Claude 里先试一张空表

如果你只想整理一张表，可以从轻量版开始。它使用空表和虚构示例，无需提供个人报告或活更久账号。

**Claude Code**：在会话中依次运行

```text
/plugin marketplace add nico112358/livelonger-health-skill
/plugin install checkup-planner@livelonger-tools
```

在新会话里输入 `/checkup-planner:checkup-layout`，例如「给我一张适合打印的两年体检空表」。该插件由活更久的 GitHub 仓库分发。

**Claude 网页或桌面客户端**：在支持自定义技能上传的账号中，[下载技能 ZIP](https://github.com/nico112358/livelonger-health-skill/releases/download/claude-checkup-v1.0.0/checkup-layout.zip)，从个人技能管理页上传并启用。也可直接[下载空白模板](https://github.com/nico112358/livelonger-health-skill/releases/download/checkup-planner-v1.0.0/checkup-template.md)。

## 安装后，直接试一句

```text
请把这两次体检整理成对照表，保留日期、单位和各自参考范围，
列出变化及需要向医生确认的问题。暂时不保存到任何 App。
```

你可以粘贴报告文字，或在支持读图/PDF 的 AI 助手中提供文件。请先遮盖不必要的姓名、身份证和联系方式。

没有报告也可以用下面的**虚构数据**了解输出形式：

```text
请比较两次 LDL-C：2025-11-01 为 3.5 mmol/L，2026-11-01 为 3.2 mmol/L。
两份报告的参考范围都是 <3.4 mmol/L。只整理对照表，不要诊断，也不要保存。
```

预期结果：保留两次原始数值，计算下降 0.3 mmol/L（约 8.6%），说明前次高于报告上限、本次在参考范围内；不把两次变化说成长期趋势或治疗效果。

## 两种使用方式

| | 当次资料模式 | 连接活更久 |
|---|---|---|
| 可做什么 | 整理报告、对比同项指标、准备就医问题清单 | 查询云端报告/指标/饮食/运动/睡眠、历史分析、经授权保存记录 |
| 活更久账号 / Key | 不需要 | 需要 |
| 活更久会员 / 云同步 | 不需要 | 需要有效会员并开启云端同步 |
| 数据来源 | 你在当前对话提供的资料 | 你授权查询的 App 数据 |

Skill 文件按 MIT 开源；**AI 平台本身可能收费**。无需活更久会员不等于 AI 调用免费，也不代表处理完全离线。

## 安装

支持 Agent Skills 格式的助手可以加载本目录。通过公开仓库安装：

```bash
npx skills add nico112358/livelonger-health-skill
```

此命令安装公开仓库当前版本；本地候选版尚未发布时，应在宿主的 skills 目录安装本候选包并开启新会话。安装后可直接提供报告，不要先配置 Key。

兼容性：文本整理不依赖 Bash；图片/PDF 取决于宿主的读取能力。云端 REST 连接需要 shell、curl 和网络权限；没有 shell 的宿主需配置可用 MCP。各宿主应分别验收，不声称仅安装 skill 就自动获得所有工具。

## 可选：连接历史记录与保存

1. 安装 [活更久 App（iPhone/iPad）](https://apps.apple.com/cn/app/id6760715158)，注册账号。
2. 连接 API 需要有效会员与云端同步；请在 App 内了解费用和权限后自行决定。
3. **我的 → 设置区域 → 接入 AI 助手**，创建 Key。旧版本可在“个人数据管理”中查找该入口；找不到时更新 App。
4. 只做分析先选**只读**；需要写回数据才选**读写**。Key 可以撤销，最多 5 把，可设置有效期。
5. 选择 REST 环境变量或 [MCP 配置](mcp-setup.md)，不需要两种都配。

### REST 环境变量

在本机安全的终端/凭据配置中设置 `LIVELONGER_API_KEY`，不要把 Key 发到聊天中或提交到 Git。下面仅为占位格式，不能原样连接：

```bash
export LIVELONGER_API_KEY="lv_live_your_key_here"
```

变量需要在启动 AI 助手的进程中可见；只在另一个终端 export 不会自动影响已打开的桌面应用。优先使用宿主的凭据设置或本机私有配置，不要把真实 Key 写进项目共享的 `.claude/settings.json`。不要为了排错输出整个环境或开启 shell 请求跟踪。

已配置后的只读验证：

```text
请检查活更久连接是否正常，只检查连接状态，不展示 Key，也不要读取我的健康记录。
```

助手可使用 `GET /usage`（不消耗数据查询配额），只汇报连接状态，不展示 Key 前缀或无关会员细节。

连接之后再试：

```text
查我最近一次体重，只要数值、单位和日期。
对比我最近两次体检中的血脂指标。
把刚确认的这份报告保存到活更久；不上传原件。
```

写入会核对具体内容和权限；网络超时会报告状态未知，不把“请求发出”当成“保存成功”。用户明确批准过的同一内容无需反复确认。

## 数据与医学边界

- 当次资料模式不主动把材料上传到活更久，但资料会被所选 AI 助手及其服务方处理，适用其隐私政策。
- 连接后，查询结果会进入该 AI 对话；只查询当前任务需要的数据。保存到活更久需要明确授权，原件附件另行说明。
- 不收集健康内容作为营销遥测，不要求在对话中提交 Key。撤销连接可在 App 中撤销 Key，并删除本机凭据配置。
- 输出用于理解和整理资料，不能替代医生评估，不提供诊断或自行用药方案。报告参考范围、个体治疗目标、产品评分是不同概念。
- 不承诺跨会话记忆、自动随访或真实寿命预测。用户不想连接时仍可拿到当前整理结果。

## 文档

- [SKILL.md](SKILL.md)：助手工作流
- [api-reference.md](api-reference.md)：按需查询的 API 字段文档
- [mcp-setup.md](mcp-setup.md)：MCP 配置和工具映射
- [CHANGELOG.md](CHANGELOG.md)：版本变更

MIT License · [源码](https://github.com/nico112358/livelonger-health-skill)
