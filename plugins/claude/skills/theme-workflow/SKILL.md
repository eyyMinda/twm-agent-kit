---
name: theme-workflow
description: MANDATORY before any work in a Shopify theme managed by Theme Workflow Manager (an AGENTS.md mentioning Theme Workflow Manager, or the theme-workflow-manager MCP server is configured). Applies to any task that reads or changes theme files (Liquid, sections, snippets, blocks, templates, layout, assets, config, locales). Call the start_change tool of the theme-workflow-manager MCP server first and follow what it returns; never skip it.
---

# Theme Workflow Manager

This store's theme is managed by Theme Workflow Manager. The store's rules, branches and workflow come from its MCP server, `theme-workflow-manager`. Using it is **required, not optional**: the server is the only place the rules for this store are defined, and it checks every write.

## Every task, in this order

1. **Call `start_change`** on the `theme-workflow-manager` MCP server before you read or change any theme file for the task. Give it `kind` ("feature" or "fix") and a short `title`.
2. **Follow what it returns, exactly.** It gives you the branch to work on and a `howToWork` guide (rules, formats, how to finish). Work only on that branch.
3. **If it returns an error, stop** and tell the user what it says. Don't work around it.

## If the MCP server isn't available

If `theme-workflow-manager` isn't connected, or it asks for authentication: **stop.** Tell the user to connect it (`/mcp` in Claude Code, `/mcps` in the grok terminal app, the MCP settings in Grok Build's desktop app) and approve the agent in the Shopify admin. Don't edit files, create branches or push until it works.

## Always, even before connecting

- Never commit, push or force-push to the production, staging or backup branches.
- Merge a pull request only when the user asks: your work branch into staging for the final preview, then staging into production once it's tested and confirmed (staging off: your work branch into production once its preview is approved). Never merge into backup.
- Never publish a theme, push to a theme with Shopify CLI, or pick a theme ID.
- Never put tokens, passwords or Theme Access credentials in files, commits, PRs or output.
