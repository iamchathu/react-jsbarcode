# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`react-jsbarcode`, a published React component library (ESM only) that wraps [JsBarcode](https://github.com/lindell/JsBarcode). It exports one component, `ReactBarcode`, with its props type `ReactBarcodeProps`, and the `Renderer` enum (`svg`, `image`, `canvas`). The Storybook build is deployed to GitHub Pages as the public demo.

## Commands

```sh
pnpm install
pnpm build            # tsup: cleans lib/, then src/ -> lib/ (ESM, minified, code-split, with .d.ts); also runs on prepublishOnly
pnpm tsc              # type-check only (tsc -b ., noEmit)
pnpm lint             # eslint --fix on src/**/*.{ts,tsx}
pnpm storybook        # dev server on :6006
pnpm build-storybook  # static build to storybook-static/
```

There are no tests yet: `vitest` is installed, but there is no test script or spec file. With pnpm 12, pass extra arguments to a script without `--`.

## Architecture

- `src/core/react-barcode.tsx`: the component renders an empty `<svg>`, `<canvas>` or `<img>` (chosen by `renderer`, defaulting to SVG). `JsBarcode` draws into it from a `useEffect` through a ref, so nothing touches the DOM during render, which keeps it SSR safe. The effect re-runs when `value`, `options` or `renderer` changes. `options` is JsBarcode's own `Options` type and is passed through unchanged.
- `src/index.ts` is the public entry point. Anything consumers use must be exported there. Changing any export is a public API change.
- `tsup.config.ts` builds every file in `src` except `*.stories.tsx`. `react` and `react-dom` are external, and `package.json` `exports` points at `lib/index.js` and `lib/index.d.ts`. Only `lib/` is published (`files`).
- Source imports use `.js` extensions (for example `'../types/index.js'`), even though `tsconfig` uses `moduleResolution: bundler`.
- `react` is a peer dependency (`^18.0.0 || ^19.0.0`) and is also a dev dependency for local development. Keep code compatible with React 18. `jsbarcode` is the only runtime dependency.

## Toolchain and supply chain

- Node.js is pinned through Volta (`volta.node` in `package.json`, currently the Node 26 LTS), and CI uses the same major. Do **not** add a `packageManager` field or use corepack. CI sets pnpm through `pnpm/action-setup`'s `version` input (`12`).
- There is intentionally no `engines` field. It would apply to consumers of the published package, and most React component libraries don't declare one. The maintainer toolchain (Node 26, pnpm 12) is enforced through Volta, CI and `pnpm-workspace.yaml`. Adding `engines` restricts consumers, so treat it as a breaking change.
- TypeScript stays on `~6.0`, because typescript-eslint does not support TS 7 yet. `eslint-plugin-react` and `eslint-plugin-jsx-a11y` don't declare eslint 10 support yet. The resulting peer warnings are known, and lint works.
- `pnpm-workspace.yaml` holds the supply-chain policy:
  - `minimumReleaseAge: 1440` (strict)
  - `trustPolicy: no-downgrade`
  - `blockExoticSubdeps`
  - `trustLockfile: false`
  - `strictDepBuilds` with an explicit `allowBuilds` map

  pnpm 12 fails install on any dependency build script that isn't listed in `allowBuilds`. Review each one and add it as `false` unless the build is really needed; `esbuild` ships prebuilt binaries.

- Don't weaken these policies to get an install through. A `trustPolicy` failure on an old lockfile entry usually goes away when you upgrade the dependency. Otherwise ask before adding an exclude entry.
- pnpm 12 recreates `pnpm-lock.yaml` from `node_modules/.pnpm/lock.yaml`. For a truly fresh resolution, use `pnpm clean --lockfile && pnpm install`. Don't add `package.json` scripts named after pnpm built-ins such as `clean`, because a script overrides the built-in command.
- When upgrading dependencies, check `pnpm audit` and `pnpm dedupe --check`. Only fix audit findings that a lockfile update can fix. Then verify with `pnpm build`, `pnpm tsc`, `pnpm lint` and `pnpm build-storybook`.

## CI and releases

- Workflows in `.github/workflows`:
  - `ci.yml`: on PRs, runs a frozen-lockfile install (which enforces the pnpm supply-chain policy), `tsc`, eslint, the build and the Storybook build
  - `release.yml`: semantic-release on `master`
  - `deploy-gh-pages.yml`: Storybook to GitHub Pages through the bitovi action, which uses the Node and pnpm set up earlier in the job
  - `zizmor.yml`: audits the workflows
- Pin every action to a full commit SHA with the version in a comment (`uses: owner/action@<sha> # vX.Y.Z`), and use `persist-credentials: false` on checkout.
- Releases are fully automated by semantic-release (`.releaserc`, branches `master` and `next`). It reads the conventional commits and writes `CHANGELOG.md` and the `package.json` version in a `chore(release): x.y.z [skip ci]` commit. `package.json` keeps `0.0.0-development` in the repo, so don't bump versions or edit `CHANGELOG.md` by hand.
- npm publishing uses trusted publishing with provenance (`id-token: write`), with no npm token.
- Renovate (`renovate.json`) opens dependency and action update PRs. It uses the same 1 day minimum release age as `pnpm-workspace.yaml`, pins actions by digest, and keeps major releases in separate PRs. When resolving conflicts with a Renovate bump, keep whichever version is newer.
- `.coderabbit.yaml` configures CodeRabbit reviews. Update its path instructions when the conventions here change.
- Codacy analyzes PRs, and `.codacy.yml` excludes generated files from it. Tool rules such as markdownlint are managed in Codacy's UI, because they aren't project tooling: don't add their config files to the repo. Don't exclude `pnpm-lock.yaml`, because Trivy scans it.

## Conventions

- PRs are merged with merge commits, so semantic-release analyzes every individual commit. Each commit must be a conventional commit, which commitlint enforces in the `commit-msg` hook.
- Commit messages use gitmoji, for example `chore: :arrow_up: upgrade dependencies`, `fix: :bug: ...` or `ci: :construction_worker: ...`. Renovate commits (`chore(deps): ...`) have none.
- A breaking change to the public API needs `!` or `BREAKING CHANGE:`, because that is what triggers a major release.
- The husky `pre-commit` hook runs lint-staged: prettier and eslint on `src/**/*.{ts,tsx}`, and prettier on Markdown files. Hooks are installed by the `prepare` script.
- Prettier settings: 120 columns, single quotes, trailing commas.
