# Theme Workflow Manager for Claude Code

Connects Claude Code to the Theme Workflow Manager MCP server and adds the `theme-workflow` skill.

```sh
/plugin marketplace add eyyMinda/twm-agent-kit
/plugin install theme-workflow-manager@twm-agent-kit
```

The first tool call opens your browser: pick your store and approve the connection in your Shopify admin. Theme Workflow Manager must be installed on the store.

Without the plugin, add only the MCP server:

```sh
claude mcp add --transport http theme-workflow-manager https://theme-workflow-manager-mcp-server.vercel.app/mcp
```
