# Setup

Server URL for all clients: `https://zinnhub.com/mcp` (or `https://zinnhub.com/mcp/directory` for the cut-down profile). Transport: streamable HTTP. Auth: OAuth 2.0, handled by the client.

## Claude

Settings, Connectors, Add custom connector. Name: Zinn Hub. URL: `https://zinnhub.com/mcp`. Save, then Connect and approve the sign-in page.

## ChatGPT

Settings, Connectors (developer mode), Create. Name: Zinn Hub. MCP server URL: `https://zinnhub.com/mcp`. Authentication: OAuth. Create, then sign in when asked.

## Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "zinnhub": { "url": "https://zinnhub.com/mcp" }
  }
}
```

Cursor starts the OAuth sign-in the first time a tool is used.

## VS Code

Add to `.vscode/mcp.json` (or run "MCP: Add Server" and choose HTTP):

```json
{
  "servers": {
    "zinnhub": { "type": "http", "url": "https://zinnhub.com/mcp" }
  }
}
```

Start the server from the editor and approve the sign-in page.

## Gemini CLI

```
gemini extensions install https://github.com/Zinn-Digital/zinnhub-mcp
```

Check with `/mcp` that `zinnhub` is connected. To sign in, run `/mcp auth zinnhub` and approve the sign-in page.

## Antigravity

Add to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "zinnhub": { "serverUrl": "https://zinnhub.com/mcp" }
  }
}
```

This repository is also an Antigravity plugin (`plugin.json` and `mcp_config.json`), which connects to the directory profile.
