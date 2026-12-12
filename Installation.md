# Installation

Workspace Hub runs on Linux and macOS, on x64 and arm64.

## With Node.js (npx)

You need Node.js 18 or newer.

```bash
npx workspace-hub init my-workspace
cd my-workspace
npx workspace-hub
```

See [[Getting Started]] for what these commands do.

## Release archive

Without Node.js, download the archive for your platform from [Releases](https://github.com/vdailyapp/workspace-hub/releases). Archives are named
`workspace-hub-<target>.tar.gz`. Check the download against `SHA256SUMS`, which is published with each release.

## Install script

```bash
curl -fsSL https://github.com/vdailyapp/workspace-hub/releases/latest/download/install.sh | sh
```

## Requirements

- **Required:** `git`.
- **Optional:** some pages also use these tools when they are installed: `tmux`, `rg` (ripgrep), `docker`,
  `ssh`, `rclone` / `rsync`, `glab`, `claude`, `bun`.

## Check the installed version

```bash
workspace-hub --version
```
