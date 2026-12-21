@AGENTS.md

# Krrish's fork: local notes

`AGENTS.md` above is upstream's guide and stays untouched so syncing with upstream stays clean. These notes cover only what is specific to this fork. Shared rules for all of Krrish's repos: `~/Code/CLAUDE.md`.

## What this is

Krrish's fork of [pingdotgg/t3code](https://github.com/pingdotgg/t3code), the T3 Code agent GUI (Node WebSocket server plus web, Electron desktop and React Native mobile clients). Krrish runs the released T3 Code desktop app day to day; this checkout is for contributing changes upstream.

## Remotes

- `origin`: `KrrishKapoor/t3code` (the fork). Push branches here and open PRs here with `gh pr create -R KrrishKapoor/t3code`. `gh` defaults to the upstream parent for forks, so always pass `-R`.
- `upstream`: `pingdotgg/t3code`. Never push to it. Open an upstream PR only when Krrish asks.
- Sync: `git fetch upstream && git switch main && git merge --ff-only upstream/main`, then push `main` to `origin` only with Krrish's yes.

## Commands

The toolchain is Vite+ (`vp`) with pnpm 12 and Node 26 (`package.json` pins `node` 26.12.1). From `AGENTS.md`:

```sh
vp i                      # install
vp run dev                # server + web; state goes to this checkout's gitignored .t3
vp run check:changed      # CI's fast checks for changed files; run before pushing
vp test run <files>       # tests while iterating
vp run typecheck          # cached per package
vp run build              # builds apps/*
```

Do not run repo-wide checks (`vp check`, `vp run -r test`, `vp run -r typecheck`) unless Krrish asks; CI owns those. There is no Cloudflare preview for this repo; say so in PRs.

## Status

_Updated 2026-12-21._

- Local `main` matches `origin/main` and is 10 commits behind `upstream/main`. Working tree clean.
- `feat/async-run-completion-webhooks` (signed run-completion webhooks, 2 commits on top of an older upstream `main`) is pushed to the fork. Its upstream PR, pingdotgg/t3code#36038, is closed.
- Next: nothing in flight. Sync `main` with upstream before starting new work.
