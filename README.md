# ClipVault

ClipVault 是一个免费工具，帮助你保存自己在 **43 个平台**上的公开短视频/片段，无需登录、无需安装（网页版）。粘贴公开链接，即可解析并保存你有权保存的内容；有字幕轨时可一键组装 **素材包（视频 + .srt 字幕 + Markdown 文字稿）**。

- 🌐 官网：https://clipvaultsave.com
- 🔌 API：https://clipvaultsave.com/api （免费 50 次/天）
- 🤖 MCP：https://clipvaultsave.com/mcp （免登录 20 次/天/IP，官方 Registry `com.clipvaultsave/clipvault`）
- 🧩 Chrome 扩展：见官网
- Telegram 机器人：@clipvaultsave_bot
- 📊 平台健康状态（实测）：https://clipvaultsave.com/status
- DOI：10.5281/zenodo.25453373

## 快速开始

1. 打开 https://clipvaultsave.com
2. 粘贴你自己的公开视频链接（或包含链接的分享文案）
3. 解析后选择清晰度/格式并保存；有字幕时可下载素材包

也可以通过 Chrome 扩展在浏览时一键保存，或把链接发给 Telegram 机器人 @clipvaultsave_bot。

## 开发者文档

本仓库仅包含文档与 plugin 清单，不包含解析器源码。

- [API 快速上手](docs/api-quickstart.md) — 免费匿名层与 Bearer key
- [MCP 接入](docs/mcp-setup.md) — 远程 MCP 服务 `https://clipvaultsave.com/mcp`，含 Claude/Codex/Cursor/Cline 安装命令
- [平台支持概览](docs/platform-support.md) — 43 个平台与状态页说明

### AI agent 一行接入

```bash
claude mcp add --transport http clipvault https://clipvaultsave.com/mcp   # Claude Code
codex mcp add clipvault --url https://clipvaultsave.com/mcp               # Codex
```

或以 plugin 形式安装本仓库（内含 MCP 配置 + 素材包 skill）：

```bash
claude plugin marketplace add clipvaultsave/clipvaultsave
claude plugin install clipvault@clipvault
codex plugin marketplace add clipvaultsave/clipvaultsave   # 然后 /plugins 安装
```

## 平台与实测健康

支持 TikTok、抖音、Instagram、YouTube、Bilibili、小红书、快手、X (Twitter)、Facebook、Pinterest、Reddit、Vimeo、微博、Threads、Snapchat、红果/黄果等短剧应用、Kling AI、Hailuo AI、CapCut 等 43 个平台（完整名单见 docs/platform-support.md）。

平台可用性以实测数据为准：状态页 https://clipvaultsave.com/status 汇总近 7 天真实解析尝试的成功率与样本量。

## 诚实的限制

- **微信视频号（WeChat Channels）不支持**；爱奇艺/优酷实测不可用，不宣传。
- **VIP / 付费 / DRM 内容不绕过**：只处理公开可访问的内容。
- **直链会过期**：通常数小时失效，过期后重新解析。
- **仅限你有权保存的内容**，并遵守各平台条款与当地法律。
- 私密、已删除、地区限制或需要登录的内容可能无法解析。

## 链接汇总

| 入口 | 地址 |
| --- | --- |
| 官网 | https://clipvaultsave.com |
| API 文档 | https://clipvaultsave.com/api |
| MCP 服务 | https://clipvaultsave.com/mcp |
| MCP 安装说明 | https://clipvaultsave.com/api#mcp |
| Telegram 机器人 | https://t.me/clipvaultsave_bot |
| 平台状态 | https://clipvaultsave.com/status |
