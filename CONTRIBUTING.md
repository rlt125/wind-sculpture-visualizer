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

## Repository settings

These are configured once in the GitHub web UI (repo → **Settings**).
Recorded here so the setup is documented rather than tribal knowledge.

### Branch protection for `main` (Settings → Branches)

Rule targeting `main`:

- ✅ **Require a pull request before merging**
  - **Required approvals: 0.** GitHub won't let you approve your own PR,
    so requiring 1 would block a solo contributor from merging their own
    work when the other person is away. 0 still funnels every change
    through a reviewable PR without ever hard-blocking. Bump to 1 if you
    two are usually online together and want mandatory review.
- ✅ **Block force pushes** — protects `main`'s history.
- ✅ **Restrict deletions** — nobody can delete `main`.
- ✅ **Require conversation resolution before merging.**
- ❌ **Require status checks** — leave off until a PR-triggered CI
  workflow exists. The current `pages.yml` runs *after* merge to deploy,
  so it isn't a merge gate.
- ❌ **Require branches to be up to date** — needless rebasing churn for
  a small team.
- ❌ **Include administrators / do not allow bypassing** — leave off so
  the owner can push an emergency hotfix if the site breaks.

### Pull requests (Settings → General → Pull Requests)

- ✅ **Automatically delete head branches** — merged feature branches are
  removed automatically, preventing the stale-branch buildup that
  otherwise accumulates.

### Deployment

GitHub Pages deploys via the **GitHub Actions** source, driven by
`.github/workflows/pages.yml`, which runs on pushes to `main` only.
`main` is the single source of truth for what's live.
