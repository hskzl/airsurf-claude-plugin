# Airsurf for Claude Code

This plugin connects Claude Code to an existing Airsurf Workspace. The configured MCP endpoint is
`https://airsurf.app/api/v1/eco/mcp`. It requires a reachable Workspace service and an authorized Airsurf account.

- **airsurf-context** reads the brief, decisions and related work for a project or issue you identify.
- **save-to-airsurf** saves the outcome you ask to share as a page, issues or a comment in the selected workspace.

## Install

    /plugin marketplace add hskzl/airsurf-claude-plugin
    /plugin install airsurf@airsurf

Open `/mcp`, select the Airsurf server, and follow its sign-in prompt if available. Check that
the service exposes tools for your account, then ask Claude to read an issue you already know.
If the server is unavailable, ask your Workspace administrator for the current service address.
Opening the product homepage does not verify the MCP connection.

To configure only the MCP server instead of installing the plugin:

    claude mcp add --transport http airsurf https://airsurf.app/api/v1/eco/mcp

## Saving work

Name the destination team or issue when asking Claude to save. Claude reports the records
the service confirms. Undo availability depends on the operation and the connected service.

Report plugin issues at https://github.com/hskzl/airsurf-claude-plugin/issues.
