# Connect NXTL eSIM to your AI app

Server address:

```
https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp
```

The server uses Streamable HTTP and OAuth 2.1 with dynamic client registration. You don't need an API key: when the app opens your browser, sign in to NXTL, tick what the assistant may see, and approve. Public tools (rates, trip estimates, device checks, help) work before you sign in.

## Claude (web, desktop, mobile)

Open [NXTL eSIM in Claude's connector directory](https://claude.ai/directory/nxtl-esim) and click **Connect**.

## ChatGPT

Open the [NXTL eSIM app in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b08972c6c348191b7232ea49292755f) and connect it. In ChatGPT, NXTL reads information only.

## Claude Code

```
claude mcp add --transport http nxtl https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp
```

## Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "nxtl": {
      "url": "https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp"
    }
  }
}
```

## VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "nxtl": {
      "type": "http",
      "url": "https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp"
    }
  }
}
```

## Windsurf

```json
{
  "mcpServers": {
    "nxtl": {
      "serverUrl": "https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp"
    }
  }
}
```

## Cline

MCP Servers → Remote Servers → Edit Configuration:

```json
{
  "mcpServers": {
    "nxtl": {
      "url": "https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp",
      "type": "streamableHttp"
    }
  }
}
```

## Apps without remote server support

Use the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "nxtl": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp"]
    }
  }
}
```

## Disconnect

In your AI app's connector settings, or on nxtlsim.com in [My Account → Connected assistants](https://nxtlsim.com/my-account/nxtl-ai-connections/).
