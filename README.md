# TermiNow MCP for Claude

Connect Claude to your explicitly shared TermiNow sessions using the existing TermiNow MCP relay. This repository is a configuration-only Claude Code plugin marketplace; it does not run a server, ship a binary, or store credentials.

## Claude Code: install from GitHub

```sh
claude plugin marketplace add dynaz/terminow_claude_mcp
claude plugin install terminow-mcp@terminow
```

Start or restart Claude Code, enter `/mcp`, select the TermiNow plugin MCP server and complete OAuth. Review tool permissions. Alternatively, instead of installing the plugin, register the same remote server directly:

```sh
claude mcp add --transport http terminow https://mcp.terminow.online/mcp
```

Do not configure both routes unless you intentionally want duplicate connections.

## Claude web, Desktop, Cowork and mobile

Where custom web connectors are supported, use Customize > Connectors > Add > Custom > Web. Enter name `TermiNow MCP` and URL `https://mcp.terminow.online/mcp`. Select OAuth/sign-in; use automatic client registration (DCR) if the relay supports it and the default published identity does not work. Complete the TermiNow pairing and consent flow. Workspace policy may require an owner to add the connector. The GitHub marketplace is for compatible Claude plugin clients, not a substitute for a web connector URL.

## TermiNow setup and safe smoke test

1. In TermiNow, connect to the MCP relay and explicitly share the intended session with minimum permissions; keep the device online and approval enabled.
2. Complete OAuth with your own account/pairing code. Never put credentials in this public repository, prompts or shell commands.
3. Ask Claude to list shared sessions only (`sessions_list`). Check host identity and executor mode before any task; do not execute if the routing is unclear. A task requires its own applicable owner authorization.
4. Review task status/output via the tools exposed by the relay. Revoke sharing or disconnect the connector when finished.

The relay and app enforce actual authorization, task approval and session routing. Installing this plugin does not grant access, bypass approval, or fix any server/device routing issue. End-to-end OAuth and device acceptance are required before declaring production readiness. No authenticated live validation is included in this initial configuration.

## Validate / uninstall

With a current Claude Code CLI installed, clone this repository and run `claude plugin validate .` and `claude plugin validate ./plugins/terminow-mcp`. Then follow the smoke test above. Remove the plugin with `claude plugin uninstall terminow-mcp@terminow` or remove a separately added server with `claude mcp remove terminow`; revoke remote authorization in TermiNow as needed.

## References

- [TermiNow](https://github.com/dynaz/terminow)
- [TermiNow MCP relay](https://github.com/dynaz/terminow/tree/main/relay)
- [Claude Code marketplace documentation](https://code.claude.com/docs/en/plugins/create-marketplace)
- [Claude remote connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
