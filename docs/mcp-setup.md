# ClipVault MCP 接入

ClipVault 提供远程 MCP（Model Context Protocol）服务，让 AI 助手直接解析你自己的公开视频链接，返回元数据与可保存的媒体直链。无需本地安装解析器。

- MCP 服务地址：`https://clipvaultsave.com/mcp`
- 说明页：https://clipvaultsave.com/api （含 MCP 段落）
- 官网：https://clipvaultsave.com

> 仅解析你有权保存的公开内容。VIP / 付费 / DRM 内容不绕过；微信视频号（WeChat Channels）不支持；直链会过期，过期后请重新解析，不要长期缓存直链。

## 通用配置（远程 MCP / HTTP）

在支持远程 MCP 的客户端（例如 Claude、Cursor、Codex 等，具体字段以各客户端最新文档为准）中添加一个远程服务器：

```json
{
  "mcpServers": {
    "clipvault": {
      "url": "https://clipvaultsave.com/mcp"
    }
  }
}
```

如果你的客户端要求显式声明传输类型，可写成：

```json
{
  "mcpServers": {
    "clipvault": {
      "type": "http",
      "url": "https://clipvaultsave.com/mcp"
    }
  }
}
```

部分客户端使用 `serverUrl` 或在设置界面里填写「远程 MCP 服务器 URL」，填入同一个地址 `https://clipvaultsave.com/mcp` 即可。

## 使用方式

接入后，在对话里把公开链接交给助手，例如：

> 帮我解析这个我自己的公开视频链接，列出可保存的清晰度和直链：<粘贴链接>

助手会调用 ClipVault MCP 工具，返回标题、作者、封面以及视频/图片/音频直链（如该平台提供）。直链通常数小时内过期，需要时重新解析。

## 额度与 Key

- 免费层可直接试用；额度规则与 API 相同口径，见 https://clipvaultsave.com/api 。
- 如需更高额度，在官网领取以 `cv_` 开头的 API Key，并按客户端支持的方式以 Bearer 方式携带（`Authorization: Bearer cv_…`）。请勿把 Key 提交到公开仓库。
- 具体工具名、参数与额度以服务实时返回和官网说明为准；本文只做接入概览。

## 故障排查

- 连接失败：确认地址为 `https://clipvaultsave.com/mcp`（不要多加路径），并确认客户端支持远程/HTTP MCP。
- 解析失败：链接可能是私密、已删除、需登录、地区限制，或平台暂时风控；可先看实测状态 https://clipvaultsave.com/status 。
- 微信视频号链接会明确失败：该平台不支持。
- 直链打不开：多半已过期，重新解析原链接。

## 相关入口

- API 快速上手：[api-quickstart.md](api-quickstart.md)
- 平台支持：[platform-support.md](platform-support.md)
- 平台状态：https://clipvaultsave.com/status
- Telegram 机器人：[@clipvaultsave_bot](https://t.me/clipvaultsave_bot)
