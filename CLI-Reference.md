# CLI Reference

| Command | What it does |
| --- | --- |
| `workspace-hub [serve]` | Run the hub for the workspace (nearest parent with `.state/hub`, else the current folder) |
| `workspace-hub init [dir]` | Create the workspace layout; never overwrites files |
| `workspace-hub mcp` | MCP stdio server for agents; `init` adds it to `.mcp.json` |
| `workspace-hub --version` | Print the version |

## Options

| Option | What it does |
| --- | --- |
| `--port <n>` | Port to serve on (default 7700) |
| `--strict-port` | Fail instead of moving to a free port when the port is taken |
| `--root <dir>` | Workspace root |
