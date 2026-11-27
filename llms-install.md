# Installing Flow Pack (remote MCP server, no install needed)

Flow Pack is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

Add this to the MCP settings file (in Cline: MCP Servers, Configure, then cline_mcp_settings.json):

```json
{
  "mcpServers": {
    "flow-pack": {
      "type": "streamableHttp",
      "url": "https://flow-pack.nerolabs.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. The server's tools appear straight away. To check it works, ask for the server's capabilities (the `list_capabilities` tool).

Docs: https://flow-pack.nerolabs.workers.dev/docs
