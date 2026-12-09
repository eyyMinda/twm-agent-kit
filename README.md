# Theme Workflow Manager agent kit

Plugins and skills that connect AI coding agents to Theme Workflow Manager, a Shopify app that keeps AI changes to themes in a tracked Git workflow.

This repository is generated. Don't open pull requests here.

## Claude Code

```sh
/plugin marketplace add eyyMinda/twm-agent-kit
/plugin install theme-workflow-manager@twm-agent-kit
```

Or only the MCP server: `claude mcp add --transport http theme-workflow-manager https://theme-workflow-manager-mcp-server.vercel.app/mcp`

## Other agents

Point the agent at the MCP server (`https://theme-workflow-manager-mcp-server.vercel.app/mcp`, Streamable HTTP with OAuth) and give it the skills in `skills/`.

## Access

The MCP server works only for stores with the Theme Workflow Manager app installed and an active plan. Each agent is approved by the store's staff in the Shopify admin, and every tool call is checked on the server. The workflow itself is served by the server to approved agents; it isn't part of this kit.

## License

Proprietary. See [LICENSE](LICENSE).
