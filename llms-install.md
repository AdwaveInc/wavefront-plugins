# Installing Wavefront (for agents)

Wavefront is a remote MCP server. There is nothing to download, build or run locally.

1. Add a remote MCP server named `wavefront`:
   - URL: `https://getwavefront.com/mcp`
   - Transport: Streamable HTTP
   - Authentication: OAuth (the server advertises its authorization server; dynamic client
     registration is supported). Do not ask the user for an API key.
2. Connect. A browser window opens for the user to sign in to Wavefront and approve access.
3. Check the connection by calling `wavefront_whoami`.

If the client cannot do OAuth, a workspace owner can create an API key in the Wavefront web app
(Settings → API and MCP), and the server is added with the header
`Authorization: Bearer <key>`. Store the key in the client's secret store, never in a
repository.

For a client that runs only local (stdio) servers:

```json
{
  "mcpServers": {
    "wavefront": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://getwavefront.com/mcp"]
    }
  }
}
```

How to use the tools: `skills/wavefront/SKILL.md` in this repository.
