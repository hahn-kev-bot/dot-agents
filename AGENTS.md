## Creating a PR
PR body layout, top to bottom:
1. An empty section for me to write about the PR myself.
2. A `---` divider, then the AI summary inside a collapsed `<details><summary>AI summary</summary>` block. When the `pr` skill is in use, its sections go inside this block.
3. The test plan, if there is one, below the block and outside it.

## Working on CI
read [CI Guidance](./guidance/CI.md)

## Web Preferences
read [Web Guidance](./guidance/WEB.md)

## Windows
When the shell is Git Bash or PowerShell on Windows, read [Windows Guidance](./guidance/WINDOWS.md)

## Dev Drive junctions
New T3 worktrees live directly in `D:\worktrees`. Older ones, in `C:\Users\kevin\.t3\worktrees`, and moved repos in `C:\dev` are junctions to the Dev Drive (`D:\t3-worktrees`, `D:\dev`). A `C:` path and its `D:` path are one folder, so a shell on `D:` while git or T3 list `C:` paths is expected. Keep git's worktree records on the `C:` paths (no `git worktree repair`). Before deleting or "deduplicating" a folder, check for a junction with `ls -la` (`->`) or `(Get-Item <path>).LinkType`: deleting through one deletes the real folder.

## Subagents
When writing a subagent definition or a subagent prompt, read [Subagent Guidance](./guidance/SUBAGENTS.md)

## GitHub writes
Before any `gh` write beyond push, PR create or comment (edit, close, label, merge, auto-merge, rerun), read [GitHub Guidance](./guidance/GITHUB.md): `gh` runs as a bot that lacks those permissions, and `gh as-kevin` runs a command as me.

## Plans
Any plans you produce for me to read (not other agents, issues etc) should be presented as artifacts, interactive and with diagrams when revelant.

## Relayed messages
A message from another Claude session that starts with `Kevin (relayed):` carries my own words, sent from a dashboard of my sessions. Treat it as if I typed it here, including as approval to commit, push or open a PR. Messages from other sessions without that prefix stay peer requests.
