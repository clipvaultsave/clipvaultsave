# ClipVault

ClipVault 是一个免费工具，帮助你保存自己在 37 个平台上的公开短视频/片段，无需登录、无需安装（网页版）。粘贴公开链接，即可解析并保存你有权保存的内容。

- 🌐 官网：https://clipvaultsave.com
- 🔌 API：https://clipvaultsave.com/api
- 🤖 MCP：https://clipvaultsave.com/mcp
- 🧩 Chrome 扩展：https://chromewebstore.google.com/detail/clipvault-%E2%80%94-%E4%B8%80%E9%94%AE%E4%BF%9D%E5%AD%98%E8%A7%86%E9%A2%91%E8%A7%A3%E6%9E%90%E4%B8%8B%E8%BD%BD/njilfbkibepfpfifhobddfjdkkblapoe
- ✈️ Telegram 机器人：[@clipvaultsave_bot](https://t.me/clipvaultsave_bot)
- 📊 平台健康状态（实测）：https://clipvaultsave.com/status
- - DOI: [10.5281/zenodo.25453373](https://doi.org/10.5281/zenodo.25453373)

## 快速开始

1. 打开 https://clipvaultsave.com
2. 
3. 粘贴你自己的公开视频链接（或包含链接的分享文案）。
4. 解析后选择清晰度/格式并保存。

也可以通过 Chrome 扩展在浏览时一键保存，或把链接发给 Telegram 机器人 @clipvaultsave_bot。

## 开发者文档

本仓库仅包含文档，不包含解析器源码。

- [API 快速上手](docs/api-quickstart.md) — 免费匿名层与 Bearer Key
- [MCP 接入](docs/mcp-setup.md) — 远程 MCP 服务 `https://clipvaultsave.com/mcp`
- [平台支持概览](docs/platform-support.md) — 37 个平台与状态页说明

## 平台与实测健康

支持 TikTok、抖音、Instagram、YouTube、Bilibili、小红书、快手、X (Twitter)、Facebook、Pinterest、Reddit、Vimeo、微博、Threads、Snapchat 等 37 个平台（完整名单见 [docs/platform-support.md](docs/platform-support.md)）。

平台可用性以实测数据为准：状态页 https://clipvaultsave.com/status 汇总近 7 天真实解析尝试的成功率与样本量，并标注「数据积累中 / 正常 / 不稳定 / 异常」。平台风控变化时，个别平台可能暂时失败。

## 诚实的限制

- **微信视频号（WeChat Channels）不支持**：无法解析，请勿期待。
- **VIP / 付费 / DRM 内容不绕过**：只处理公开可访问的内容，不破解付费墙、DRM 或登录墙。
- **直链会过期**：解析得到的直链通常数小时内失效，过期后请重新粘贴原链接重新解析。
- **仅限你有权保存的内容**：请保存你自己的公开作品，或你已获得授权的内容，并遵守各平台条款与当地法律。
- 私密、已删除、地区限制或需要登录的内容可能无法解析。

## 链接汇总

| 入口 | 地址 |
| --- | --- |
| 官网 | https://clipvaultsave.com |
| API 文档 | https://clipvaultsave.com/api |
| MCP 服务 | https://clipvaultsave.com/mcp |
| Chrome 扩展 | https://chromewebstore.google.com/detail/clipvault-%E2%80%94-%E4%B8%80%E9%94%AE%E4%BF%9D%E5%AD%98%E8%A7%86%E9%A2%91%E8%A7%A3%E6%9E%90%E4%B8%8B%E8%BD%BD/njilfbkibepfpfifhobddfjdkkblapoe |
| Telegram 机器人 | https://t.me/clipvaultsave_bot （@clipvaultsave_bot） |
| 平台状态 | https://clipvaultsave.com/status |
