# GitHub access from agent sessions

`gh` runs as the bot account `hahn-kev-bot` by default (`gh api user --jq .login`). Git pushes go through Git Credential Manager as Kevin, not through `gh`.

`gh as-kevin <args>` runs any `gh` command as Kevin (`hahn-kev`) instead, e.g. `gh as-kevin pr edit 12 --body-file body.md`. It is a gh alias that sets `GH_TOKEN` from Kevin's stored login for that one call and works from Git Bash and PowerShell. Use it only for a row marked "no" below, and only when Kevin's request calls for that action; keep everything else on the bot so it stays attributed to the bot.

| Operation | Bot | Notes |
|---|---|---|
| Read runs, logs, artifacts, PRs, issues | yes | |
| Push a branch, open a PR, comment, review, reply on threads | yes | push goes as Kevin via GCM; a 403 push means the bot identity leaked in, so stop and ask |
| Edit a PR body or title it did not author (`gh pr edit`, `UpdatePullRequest`) | no | `gh as-kevin pr edit` |
| Enable auto-merge (`EnablePullRequestAutoMerge`, the app's auto-merge tool) | no | `gh as-kevin pr merge --auto`, only when Kevin asked for it ("merge once CI is green") |
| Merge a PR | no | `gh as-kevin pr merge`, only when Kevin explicitly asked to merge |
| Close, edit or label issues (`CloseIssue`, `UpdateIssue`, `AddLabelsToLabelable`) | no | `gh as-kevin issue close/edit` |
| `gh workflow run`, `gh run rerun` | no | `gh as-kevin run rerun` |
| GHCR packages API | no | neither login has `read:packages`; hand Kevin the command |
| PRs on sillsdev repos the bot isn't a collaborator on (e.g. chorus) | no | `gh as-kevin pr create` |

The T3 `pull_request_*` and `ci_rerun` tools run as the bot; when one of them hits a "no" row, fall back to `gh as-kevin`. If `gh as-kevin` itself fails on auth, hand Kevin the exact command instead of retrying.

A repo may add rows in its own `AGENTS.md` or `AGENTS.local.md`.
