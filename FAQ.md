# FAQ

## Which platforms are supported?

Linux and macOS, on x64 and arm64.

## Do I need Node.js?

Only for the `npx` install, which needs Node.js 18 or newer. Without Node.js, use a release archive or the install
script. See [[Installation]].

## Where is the source code? Can I send a pull request?

The source code is developed in a separate repository, so this repository does not take code pull requests. Fixes to
the README or this wiki are welcome.

## The hub started on a port other than 7700. Why?

Port 7700 was taken, so the hub moved to a free port. Pass `--strict-port` to make it fail instead, or `--port <n>`
to pick a port.

## Where do I find the login link?

In the log the hub prints when it starts. It looks like `/api/login?token=…`.

## A page says a tool is missing. What should I install?

`git` is required. Some pages also use `tmux`, `rg`, `docker`, `ssh`, `rclone` / `rsync`, `glab`,
`claude` or `bun` when they are installed.

## How do I get help?

Ask in [Discussions](https://github.com/vdailyapp/workspace-hub/discussions). Report bugs with the [bug report form](https://github.com/vdailyapp/workspace-hub/issues/new?template=bug_report.yml).
