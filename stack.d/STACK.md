# Stack: talking-head-widget

Written by /stack:survey of talking-head.dev on 2026-12-16, for the member talking-head-widget at d278465: its own branches and release.
What runs is the workspace's stack.d/STACK.md.

## What it is

The embeddable widget of talking-head.dev, npm `@talking-head/widget`: a 3D talking head in a corner of any website
playing studio clips. Also home of the head modules the web app imports (`link:../talking-head-widget`), the clip
format and the head's web export (`scripts/web-head.mjs`, run by the server).

## Project type

A member of the `talking-head.dev` workspace (a git submodule), with no members of its own. Nothing of it listens in
the workspace's stack (`multi-repo-workers`): the web app compiles its TypeScript sources, and the server runs
`web-head.mjs` as a subprocess.

## Branches

Features merge into `development`, and `main` is released (`stack.d/stack.conf`): read from the repo, not asked.
Origin has both branches, `main` its default; the workspace's CLAUDE.md gives every member `development` → `main`.
Hotfixes: `hotfix/<name>` is cut from the production branch and its pull request goes into it; the merge is a patch
release, merged back into the base. The workspace's own `release.yml` tags this repo's commit that a workspace release pins.

## Notes

- Its own `.github/workflows/publish.yml` publishes the package to npm (trusted publishing); that is separate from
  the workspace's release.

## Changes

- 2026-12-16 /stack:survey of talking-head.dev: written (the short document).
