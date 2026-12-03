# Airsurf for Claude Code

This plugin connects Claude Code to an existing Airsurf Workspace. Get the full HTTPS MCP endpoint from your Workspace administrator and sign in with an authorized account. The previous `airsurf.app/api/v1/eco/mcp` endpoint is unavailable. The service on `airsurf.app` handles store order support.

- **airsurf-context** reads the brief, decisions and related work for a project or issue you identify.
- **save-to-airsurf** saves the outcome you ask to share as a page, issues or a comment in the selected workspace.

## Install

In Claude Code, run:

```text
/plugin marketplace add hskzl/airsurf-claude-plugin
/plugin install airsurf@airsurf
```

Enter the administrator-provided endpoint in **Workspace MCP URL**. If the plugin is already installed, run `/plugin configure airsurf@airsurf` to set the address. Use a URL without embedded credentials.

Open `/mcp`, select the Airsurf server, and follow the sign-in prompt if one appears. When it shows as connected, try `/airsurf:airsurf-context` with a known issue ID. Use `/airsurf:save-to-airsurf` when you have chosen where to save a decision or task.

For a standalone MCP connection, skip the plugin and replace the example URL with the endpoint your administrator gave you:

```sh
claude mcp add --transport http airsurf 'https://workspace.example.com/api/v1/eco/mcp'
```

## Saving work

Name the destination team or issue when asking Claude to save. Claude reports the records
the service confirms. Undo availability depends on the operation and the connected service.

Report plugin issues at https://github.com/hskzl/airsurf-claude-plugin/issues.
