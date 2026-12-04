# Installing Nero Work Business Calendar (remote MCP server, no install needed)

Nero Work Business Calendar is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

Add this to the MCP settings file (in Cline: MCP Servers, Configure, then cline_mcp_settings.json):

```json
{
  "mcpServers": {
    "nero-work-business-calendar": {
      "type": "streamableHttp",
      "url": "https://nero-work-business-calendar.nerolabs.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. The server's tools appear straight away. To check it works, ask the assistant to list the server's tools.

Docs: https://nero-work-business-calendar.nerolabs.workers.dev/docs
