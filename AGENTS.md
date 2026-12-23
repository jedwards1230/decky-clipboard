# AGENTS.md

@CONTRIBUTING.md

This file provides guidance to coding agents working in this repository.

## What this is

**decky-clipboard** is meant to become a clipboard manager plugin for
[Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) on the Steam
Deck. Today the code is still the example from
[decky-plugin-template](https://github.com/SteamDeckHomebrew/decky-plugin-template):
no clipboard code exists yet, and `README.md` is the template's own README.

A plugin has two halves: a React panel (`src/index.tsx`, bundled to
`dist/index.js`) and a Python backend (`main.py`, class `Plugin`) that Decky
Loader runs.

## Gotchas

- **A green build does not mean the types check.** Rollup reports TypeScript
  errors as warnings, still writes `dist/`, and exits 0. Read the build output.
- **The lockfile is out of step with `package.json`.** `pnpm-lock.yaml` lacks
  the `pnpm.overrides` block, so `pnpm i --frozen-lockfile` fails and a plain
  `pnpm i` rewrites the lockfile. Keep that rewrite out of unrelated commits.
- **Frontend and backend are joined by strings.** `callable("add")` finds the
  `Plugin` method named `add`, and `addEventListener("timer_event")` matches
  `decky.emit("timer_event")`. Renaming one side compiles and then fails on the
  device.
- **The backend asks for root.** `plugin.json` sets the `_root` flag, inherited
  from the template. Drop it unless a feature needs root.
- **The template's names live in several files.** `plugin.json`,
  `package.json`, `definePlugin` in `src/index.tsx`, `pluginname` in
  `.vscode/defsettings.json` and the `decky-template` paths in `main.py`'s
  `_migration` all still carry placeholders. Change them together.
- **`defaults/` is flattened when packaged.** Its contents land in the plugin's
  root folder, not in a `defaults/` folder.
- **`backend/` is only the template's C hello-world.** Nothing calls the binary
  it builds. The real backend is `main.py`.

## Architecture invariants (violations are bugs)

1. **Listeners are removed on unload.** Every `addEventListener` in
   `definePlugin` has a matching `removeEventListener` in `onDismount`.
2. **The template's copyright line stays in `LICENSE`.** BSD-3-Clause requires
   keeping the Steam Deck Homebrew notice.
3. **`.vscode/settings.json` is never committed.** It is gitignored because it
   holds the Deck's address and sudo password.

## Deploying to a Deck

The VS Code tasks in `.vscode/tasks.json` do this: `setup` downloads the Decky
CLI into `cli/`, `build` packages a zip into `out/` (needs Docker and sudo), and
`deploy` copies it to the Deck over SSH using `.vscode/settings.json`.
