# Apollo.io MCP Server Setup

This project is configured to use the [Apollo.io](https://www.apollo.io) MCP server, which gives Claude access to Apollo's sales intelligence tools (people/company search, contact enrichment, etc.).

## Project-scoped configuration (already done)

The `.mcp.json` file at the repository root registers the server for everyone who opens this project in Claude Code:

```json
{
  "mcpServers": {
    "apollo": {
      "type": "http",
      "url": "https://mcp.apollo.io/mcp"
    }
  }
}
```

When you start Claude Code in this repository, it will detect the project-scoped server and ask you to approve it.

## Authentication

Apollo's MCP server uses OAuth — no API keys or secrets are stored in this
repository, and none are needed in `.mcp.json`. Claude Code discovers the
OAuth requirement automatically on first connect and walks you through the
browser login. After the server is loaded:

1. Run `/mcp` inside Claude Code.
2. Select **apollo** from the list.
3. Choose **Authenticate** — a browser window opens for you to log in to your Apollo.io account and grant access.

Once authenticated, Apollo's tools become available in your session.

## Alternative: user-scoped setup

If you prefer the server available in every project (not just this one), run:

```sh
claude mcp add --transport http --scope user apollo https://mcp.apollo.io/mcp
```

## Claude.ai / Claude Desktop

To use Apollo from the Claude apps instead of Claude Code, add it as a custom connector:

1. Go to **Settings → Connectors → Add custom connector**.
2. Name it `Apollo` and set the remote MCP server URL to `https://mcp.apollo.io/mcp`.
3. Connect and complete the OAuth login.
