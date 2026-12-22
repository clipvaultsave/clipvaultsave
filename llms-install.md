# ClipVault MCP — Cline installation

ClipVault is a hosted remote MCP server. No local install, login, or API key is required.

Add this server to Cline's MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "clipvault": {
      "url": "https://api.clipvaultsave.com/mcp",
      "disabled": false,
      "autoApprove": ["resolve_clip"]
    }
  }
}
```

Tools: `resolve_clip` (title, thumbnail, formats for a public clip URL) and `create_download` (direct download link). Supports 36 platforms including TikTok, YouTube Shorts, Instagram Reels and X. Only save content you own or have rights to.

Docs: https://github.com/clipvaultsave/clipvaultsave/blob/main/docs/mcp-setup.md
