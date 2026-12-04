# Rainfrog

Rainfrog is a visual studio for image and video campaigns. This plugin teaches your agent how to use a signed-in Rainfrog account, and it connects the agent to the remote server at `https://mcp.rainfrog.ai/mcp`.

Sign in with Rainfrog when the agent asks. The server uses OAuth. The agent then calls Rainfrog tools on that account. Reads return projects, workspaces, library items, and credit quotes. Writes create characters and products from photos you attach, edit the canvas, and run image or video generation. Generation spends credits already on the account. The plugin does not sell credits and does not open a checkout.

Finished pictures and clips come back as download links. Open those links to save the files. The project link opens the same canvas in the Rainfrog studio.

The five skills cover the workspace, the canvas, building a workflow, art direction, and generation. Call a skill when the task matches it, then use the Rainfrog tools it names.

## Install

### Claude Code

Add the marketplace and install the Rainfrog plugin:

```text
/plugin marketplace add Mesh-Flow-AI/rainfrog-plugin
/plugin install rainfrog@rainfrog
```

The official plugin is coming soon to the Claude directory. On claude.ai, Claude desktop, or mobile, add a custom connector at `https://mcp.rainfrog.ai/mcp` until it is listed.

See the [Claude setup guide](https://www.rainfrog.ai/claude).

### Grok Bot

Install Rainfrog from the Grok Bot marketplace once it is listed. Until then, open any Bot chat and ask Grok Bot to add a custom MCP server named Rainfrog at `https://mcp.rainfrog.ai/mcp`. Approve the card, then finish the Rainfrog sign-in.

### Other clients

Add a custom connector at `https://mcp.rainfrog.ai/mcp`. The server uses Streamable HTTP and OAuth. There is no API key.

See the [Rainfrog MCP page](https://www.rainfrog.ai/mcp).

[![Rainfrog MCP connector](https://glama.ai/mcp/connectors/ai.rainfrog/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.rainfrog/mcp)
