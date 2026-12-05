---
name: cloudhal-site-upgrade
description: Upgrade this Cloudhal site project to a newer Cloudhal release with cloudhal upgrade, moving @cloudhal/* together with astro, @astrojs/cloudflare and wrangler, then its platform files with cloudhal upgrade --files, after showing the owner each plan. Use when the owner asks to update or upgrade Cloudhal.
license: Apache-2.0
compatibility: A Cloudhal site project (cloudhal init, npm create cloudhal) on Node 24 with its dependencies installed. Uses npx cloudhal info, npx cloudhal upgrade, npx cloudhal doctor and npm view (the npm registry).
metadata:
  cloudhal.schemaVersion: "1"
  cloudhal.audience: "coding-agent"
  cloudhal.managed: "true"
---

# Site upgrade

`cloudhal upgrade` moves the platform dependencies together and never rewrites the owner's files. Platform files keep working unedited; an edited one is the owner's to merge.

## Steps

1. Run `npx cloudhal info --json`: `cli.version` is the installed CLI, `starter.version` the release the project comes from, `editedPlatform` the platform files edited since. Tell the owner which those are: the upgrade leaves them as they are.
2. Pick the target: the version the owner names, else the latest (`npm view @cloudhal/cli version`). Read its release notes (https://github.com/cloudhal-dev/cloudhal/releases); in 0.x a minor release may break.
3. Run `npx cloudhal upgrade --to <target> --dry-run` and show the owner the plan: the `package.json` changes (only the platform set; every other entry is kept) and the files it would write. It refuses a target older than `starter.version`; add `--allow-downgrade` only when the owner asks to move back.
4. On the owner's approval run `npx cloudhal upgrade --to <target>`, then the install command it prints (it never installs).
5. Move the platform files with the installed CLI: run `npx cloudhal upgrade --files --dry-run` and show the owner the plan. A project from before the thin layout (its own `src/pages/[...path].astro`, `src/layouts/Base.astro`, package stylesheets) moves to kit mode; a thin one has nothing to move. Edited platform files stay, with a `.cloudhal-new` copy and the hook to use instead; `src/theme.ts` and the owner's other files are never written. It refuses paths with uncommitted changes: commit first. On approval run `npx cloudhal upgrade --files`. Add the `defineTheme({ templates })` snippet it prints to `src/theme.ts` only when the owner asks.
6. Run `npx cloudhal doctor`: it must report no `toolchain_skew` error.
7. Check the site in `npx cloudhal dev`. Deploy only when the owner asks.

A CLI from before `upgrade` (Cloudhal 0.12 and older) answers `unknown command "upgrade"`: run `npx @cloudhal/cli@latest upgrade` (or `@<target>`) in its place, with the same flags but without `--to`.

## Never

- Copy newer platform files over the project's, edit them to match a release, or delete them by hand: `upgrade --files` moves them, and only whole.
- Run an install or a deploy the owner has not approved.
- Touch `.cloudhal/` (the site's content).
