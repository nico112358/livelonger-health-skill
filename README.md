# LiveLonger Health Skill

AI 健康管家 — 让 Claude Code、OpenClaw 等 AI 助手访问你的「活更久」App 健康数据。

Access your [LiveLonger (活更久)](https://longevia.cn) health data directly in AI assistant conversations (Claude Code, OpenClaw, etc.).

**还没有活更久 App？** 前往 [App Store 下载](https://apps.apple.com/app/id6740261825)，注册账号并开通会员即可使用。

## Features

- **健康指标查询** — 血糖、血脂、炎症指标、肝肾功能等，支持趋势分析
- **饮食分析** — AI 营养评估、抗炎饮食评分、餐次分布统计
- **生活方式** — 运动记录、睡眠质量、健康日记
- **体检报告** — 报告摘要与 AI 解读
- **每周总结** — AI 生成的健康趋势分析
- **跨维度搜索** — 关键词搜索所有健康数据

基于 Medicine 3.0（预防医学）理念，区分「正常范围」和「最佳范围」，优先趋势分析。

## Prerequisites

1. 安装 [活更久 App](https://apps.apple.com/app/id6740261825) 并注册账号
2. 开通会员订阅
3. 在 App 中开启「云端同步」
4. 在 App 设置中生成 API Key

## Installation

```bash
npx skills add nico112358/livelonger-health-skill
```

## Configuration

设置 API Key 环境变量：

```bash
# 添加到 ~/.zshrc 或 ~/.bashrc
export LIVELONGER_API_KEY="lv_live_your_key_here"
```

或者在 Claude Code 项目设置中配置（`.claude/settings.json`）：

```json
{
  "env": {
    "LIVELONGER_API_KEY": "lv_live_your_key_here"
  }
}
```

## Usage Examples

安装配置完成后，在 Claude Code 对话中直接提问：

```
帮我看看最近的健康数据概览

我的血糖指标趋势怎么样？

分析一下我最近一周的饮食，抗炎食物占比如何？

帮我解读最近的体检报告

我的睡眠质量有什么变化趋势？
```

**写入日记**：聊完一个健康话题后，可以让 Claude 把讨论总结存回 App：

```
你：我最近老半夜醒，帮我分析一下原因
Claude：（查询睡眠 + 饮食 + 运动数据，给出分析）
你：把这次讨论记到活更久里
Claude：[展示总结草稿] 这样写入活更久日记可以吗？需要调整哪里？
你：可以
Claude：✓ 已写入活更久日记。下次打开 App 进入「日记」时间线就能看到这条记录。
```

日记正文会以 `🤖 与 Claude 健康讨论 · {日期}` 开头，方便在 App 里和手写日记区分。

## API Key Management

- **生成 Key**：活更久 App → 设置 → API Key → 创建
- **查看 Key**：App 中可查看已创建的 Key 列表
- **撤销 Key**：App 中可随时撤销不再使用的 Key
- 每个用户最多 5 个 API Key
- 支持设置过期时间（1-365 天）

## Advanced: MCP Server

如果你希望使用 MCP 原生工具而非 curl 调用，请参考 [mcp-setup.md](mcp-setup.md)。

## License

MIT
