# Theme Workflow Manager agent kit

Plugins and skills that connect AI coding agents to Theme Workflow Manager, a Shopify app that keeps AI changes to themes in a tracked Git workflow.

This repository is generated. Don't open pull requests here.

## Claude Code

Install the plugin (MCP server plus the `theme-workflow` skill):

```sh
/plugin marketplace add eyyMinda/twm-agent-kit
/plugin install theme-workflow-manager@twm-agent-kit
```

Or only the MCP server:

Run in your terminal:

```
claude mcp add --transport http theme-workflow-manager https://theme-workflow-manager-mcp-server.vercel.app/mcp
```

## Grok Build

Formerly Cursor. In the desktop app, add the server with one click, or paste the JSON into .cursor/mcp.json in your theme folder.

Add to Grok Build (open this link):

```
cursor://anysphere.cursor-deeplink/mcp/install?name=theme-workflow-manager&config=eyJ1cmwiOiJodHRwczovL3RoZW1lLXdvcmtmbG93LW1hbmFnZXItbWNwLXNlcnZlci52ZXJjZWwuYXBwL21jcCJ9
```

Or add to .cursor/mcp.json:

```
{"mcpServers":{"theme-workflow-manager":{"url":"https://theme-workflow-manager-mcp-server.vercel.app/mcp"}}}
```

In the grok terminal app, run:

```
grok mcp add --transport http theme-workflow-manager https://theme-workflow-manager-mcp-server.vercel.app/mcp
```

It reads the workflow rules from your theme's AGENTS.md and .cursor/rules, which the app adds to your repository.

## Grok Bot

In the Grok Bot app, open Connect apps → Add a custom connector. Name it Theme Workflow Manager, choose Remote HTTPS and paste this address. Leave the OAuth client ID empty.

Server URL:

```
https://theme-workflow-manager-mcp-server.vercel.app/mcp
```

> Grok Bot works on its own cloud computer. Making theme changes from it (cloning and pushing your theme) hasn't been tested yet.

## Other agents

MCP server URL (Streamable HTTP):

```
https://theme-workflow-manager-mcp-server.vercel.app/mcp
```

Any agent that supports remote MCP servers with sign-in can connect. Name the server theme-workflow-manager.

Signing in opens your Shopify admin to approve the agent. It then acts as the person who approved it.

## Access

The MCP server works only for stores with the Theme Workflow Manager app installed and an active plan. Each agent is approved by the store's staff in the Shopify admin, and every tool call is checked on the server. The workflow itself is served by the server to approved agents; it isn't part of this kit.

## License

Proprietary. See [LICENSE](LICENSE).
