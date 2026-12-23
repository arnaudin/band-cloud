# AGENTS.md

If you have access to Ryan's private context repo (`arnaudin/context`, on his Mac at `~/Documents/Claude/context`), read these first:

1. `AGENTS.md` there: how to work on Ryan's projects (writing style, git, secrets).
2. `projects/band-cloud.md` there: this project's commands, rules, gotchas and current state.

## Essentials

- Never commit real data: `data/`, `assets/data.json`, `REVIEW.md` and `dist/` stay gitignored.
- Edit data in the separate private data repo, never through the `data/` symlinks.
- This repo can't deploy itself; the deploy runs in the private data repo.
- Every word must clear 4.5:1 contrast in both themes.
- Write in American English, plainly, with no em dashes.

## Before you finish

If you learned something the next agent needs, update `projects/band-cloud.md` in the context repo too. Commit it straight to `main` there and push; no branch or pull request needed.
