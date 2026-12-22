---
name: clipvault
description: Save your own public video clips from 36 platforms (TikTok, YouTube Shorts, Instagram Reels, X and more) using the ClipVault MCP tools. Use when a user pastes a public clip URL and asks to download or save it.
---

# ClipVault

Use the `clipvault` MCP server (https://api.clipvaultsave.com/mcp, no login or API key).

1. Call `resolve_clip` with the public URL the user provided to get title, thumbnail and formats.
2. Call `create_download` with the chosen format to get a direct download link.
3. Only save content the user owns or has rights to; public links only.

Docs: https://github.com/clipvaultsave/clipvaultsave/blob/main/docs/mcp-setup.md
