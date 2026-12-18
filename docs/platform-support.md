# 平台支持概览

ClipVault 支持保存你自己在 36 个平台上的公开片段/帖子，无需登录。入口：https://clipvaultsave.com

> 本页是概览汇总。实时可用性以实测状态页为准：https://clipvaultsave.com/status （近 7 天真实解析尝试的成功率与样本量）。平台风控变化时，个别平台可能暂时失败。

## 支持的平台（36）

| 类别 | 平台 |
| --- | --- |
| 短视频 / 社交 | TikTok、抖音 (Douyin)、Instagram、YouTube、X (Twitter)、Facebook、Threads、Snapchat、Pinterest、Reddit、Vimeo、LinkedIn、Tumblr、微博 (Weibo)、小红书 (Xiaohongshu)、快手 (Kuaishou)、Bilibili、AcFun、皮皮虾 (Pipix)、西瓜视频 (Xigua) |
| 图文 / 社区 | 知乎 (Zhihu)、即刻 (Jike)、Mastodon、Bluesky、Telegram、VK、Twitch、Dailymotion、Lemon8、Likee |
| 音乐 / 音频 | SoundCloud、网易云音乐、QQ 音乐、汽水音乐、喜马拉雅、荔枝 (Lizhi) |

合计 36 个平台。具体每个平台可返回的字段（视频清晰度、图片、音频、封面等）随内容类型而异，图文帖可能只有图片，音频平台可能只有音频。

## 实测健康状态

- 状态页：https://clipvaultsave.com/status
- 口径：近 7 天真实用户解析尝试的成功率与样本量，不是自报的「全部正常」。
- 状态标注包括「数据积累中 / 正常 / 不稳定 / 异常」；样本不足的平台会显示数据积累中。
- 接入 API/MCP 前，建议先看目标平台状态；失败时给用户明确提示，不要无限重试。

## 诚实的限制

| 情形 | 说明 |
| --- | --- |
| 微信视频号 (WeChat Channels) | **不支持**，无法解析 |
| VIP / 付费 / DRM 内容 | **不绕过**付费墙、DRM 或登录墙，只处理公开可访问内容 |
| 私密 / 已删除 / 地区限制 | 可能无法解析 |
| 直链过期 | 解析直链通常数小时内失效，过期后重新粘贴原链接重新解析；不要长期缓存直链 |
| 权利范围 | 仅保存你自己的公开作品，或你已获授权的内容；遵守各平台条款与当地法律 |

## 相关入口

- 官网：https://clipvaultsave.com
- API：https://clipvaultsave.com/api （见 [api-quickstart.md](api-quickstart.md)）
- MCP：https://clipvaultsave.com/mcp （见 [mcp-setup.md](mcp-setup.md)）
- Chrome 扩展：https://chromewebstore.google.com/detail/clipvault-%E2%80%94-%E4%B8%80%E9%94%AE%E4%BF%9D%E5%AD%98%E8%A7%86%E9%A2%91%E8%A7%A3%E6%9E%90%E4%B8%8B%E8%BD%BD/njilfbkibepfpfifhobddfjdkkblapoe
- Telegram 机器人：[@clipvaultsave_bot](https://t.me/clipvaultsave_bot)
- 平台状态：https://clipvaultsave.com/status
