# Contributing

## Branch convention

- `main` — always deployable. GitHub Pages serves from here.
- One feature branch per person per task: `<name>/<short-description>`
  (e.g. `mike/catalog-fixes`, `renee/export-polish`). Claude Code sessions
  typically name their own branch automatically (`claude/...`) — that's
  fine too, just don't share one branch across two people's sessions.

## Workflow

1. Branch off the latest `main`:
   ```
   git fetch origin main
   git checkout -b <name>/<short-description> origin/main
   ```
2. Make changes, commit as you go.
3. Push and open a PR into `main`:
   ```
   git push -u origin <name>/<short-description>
   ```
   Then open a pull request on GitHub (or ask Claude Code to do it —
   it can create a draft PR automatically after pushing).
4. Get a review (or self-review if solo) and merge. Squash or regular
   merge both fine for this repo's size.

## Avoiding push conflicts

If you and someone else are working on the **same** branch at the same
time (not recommended, but happens with quick fixes), a push can get
rejected because the remote moved. Standard fix:
```
git fetch origin <branch>
git rebase origin/<branch>
git push
```
Claude Code does this automatically when it hits a rejected push — no
need to intervene unless there's an actual merge conflict.

## Access

Collaborators need a GitHub account and to be added under
**Settings → Collaborators** on the repo. This is independent of which
Claude account someone uses — Claude Code just operates git commands
against whatever GitHub credentials the session has.
