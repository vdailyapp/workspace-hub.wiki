# Getting Started

## 1. Create a workspace

```bash
npx workspace-hub init my-workspace
```

This creates the workspace layout: `apps/`, `docs/`, `api/`, `logs/` and `.state/hub`. `init` never overwrites
existing files, so it is safe to run in a folder that already has content. It also adds the hub's MCP server to
`.mcp.json`.

## 2. Run the hub

```bash
cd my-workspace
npx workspace-hub
```

The hub serves its UI at `http://127.0.0.1:7700`. If port 7700 is taken, it moves to a free port, unless you pass
`--strict-port`. See [[CLI Reference]] for all options.

The hub uses the nearest parent folder that has `.state/hub` as the workspace, or else the current folder. Use
`--root <dir>` to point it at a workspace explicitly.

## 3. Log in

Open the login link printed in the log. It looks like `/api/login?token=…`. Every page needs this login token, so
keep it private.
