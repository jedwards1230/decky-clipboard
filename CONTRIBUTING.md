# Contributing to decky-clipboard

A Decky Loader plugin for the Steam Deck: a TypeScript/React frontend with a Python backend. All changes go through the workflow below.

## Prerequisites

- Node.js 16.14 or newer
- `pnpm` 9 (`npm i -g pnpm@9`)
- Docker, only to package the plugin with the Decky CLI

## Build, test & lint

```bash
pnpm i
pnpm run build    # bundles src/ into dist/
pnpm run watch    # rebuilds on change
```

There is no test suite, linter or CI workflow. `pnpm run test` is a placeholder that always fails. Try behavior changes on a Steam Deck with Decky Loader installed.

## Documentation

Keep documentation current as part of the change, not as a follow-up. Update the README and any affected docs in the same PR.

## Before you open a PR

- Run `pnpm run build` and check its output for new TypeScript warnings. The command exits 0 even when there are type errors.
- Commit `pnpm-lock.yaml` changes only when the PR changes dependencies.

## Branching & commits

- Branch off `main`; never commit directly to `main`.
- Use [Conventional Commits](https://www.conventionalcommits.org/) prefixes (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, …).
- Sign your commits where possible (`git commit -S`).
- Keep each PR focused; delete dead code rather than commenting it out.

## Pull requests

- Open the PR against `main`.
- Resolve **all** review threads before the PR is merged.

## Releases

There is no release process yet. Merging to `main` publishes nothing.
