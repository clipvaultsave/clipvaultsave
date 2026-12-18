# ClipVault API 快速上手

ClipVault API 把一个公开视频链接解析成结构化元数据和可直接保存的媒体直链，覆盖 36 个平台。完整说明以官网为准：https://clipvaultsave.com/api

> 仅解析你有权保存的公开内容。VIP / 付费 / DRM 内容不绕过；微信视频号（WeChat Channels）不支持；直链会过期，过期后重新解析。

## 免费匿名层（无需 Key）

匿名调用即可试用：约 10 次/天/IP。

```bash
curl -s -X POST https://clipvaultsave.com/api/parse \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://www.tiktok.com/@user/video/123"}'
```

把 `url` 换成你自己的公开链接（也支持粘贴包含链接的整段分享文案，服务端会提取链接）。

## 返回示例（节选）

```json
{
  "ok": true,
  "title": "…",
  "author": "…",
  "platform": "tiktok",
  "cover": "https://…",
  "videos": [
    { "url": "https://…", "quality": "1080p", "format": "mp4" }
  ],
  "images": [],
  "audios": []
}
```

字段随平台而异：图文帖可能只有 `images`，音频平台可能只有 `audios`。请先判断 `ok`，再读取数组；不要假设某个字段一定存在。

## 更高额度：Bearer Key

在 https://clipvaultsave.com/api 免费领取 API Key（以 `cv_` 开头），调用时加上请求头：

```bash
curl -s -X POST https://clipvaultsave.com/api/parse \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer cv_xxxxxxxxxxxxxxxxxxxx' \
  -d '{"url":"https://www.douyin.com/video/123"}'
```

- 免费 Key：约 100 次/天。
- 请勿把 Key 写进公开仓库或前端代码；泄露后到官网重新领取/轮换。
- 额度与价格以官网页面实时说明为准。

## 错误处理建议

- 解析失败时返回结构化错误（包含原因提示）。常见原因：链接为私密/已删除、需要登录、地区限制、平台风控暂时拦截、或平台不受支持（如微信视频号）。
- 遇到限流（429 类响应）时降低频率或使用 Key，不要高频重试。
- 直链通常数小时内过期：不要长期缓存直链，保存文件本身，或过期后重新调用 `/api/parse`。

## 平台健康

各平台近 7 天真实解析成功率见 https://clipvaultsave.com/status 。接入前可先看目标平台状态，失败时给用户明确提示。

## 相关入口

- 官网：https://clipvaultsave.com
- API 文档：https://clipvaultsave.com/api
- MCP 接入：[mcp-setup.md](mcp-setup.md)（服务地址 https://clipvaultsave.com/mcp）
- 平台支持：[platform-support.md](platform-support.md)
- Telegram 机器人：[@clipvaultsave_bot](https://t.me/clipvaultsave_bot)
