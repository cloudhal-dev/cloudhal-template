<!-- BEGIN:cloudhal-agent-rules v=1 -->
# Cloudhal site project

This is an Astro theme for a Cloudhal site. Pages, entries, menus and design are data in the
site graph: change them with the MCP tools (`cloudhal mcp`), never by editing files.

- Yours (releases never write these):
  - `src/{blocks.ts,theme.ts,settings.ts,strings.ts,fonts.ts,icons.ts,DESIGN.md}`, `src/components/{Archive,Article,Breadcrumbs,EntryList,LatestPosts,NotFound,PostTerms,RelatedPosts,Search}.astro`, `src/styles/{fonts,site}.css`, `src/styles/features/{prose,article,search}.css`, `README.md`
  - the trees `src/components/blocks/`, `public/` (not `public/_headers`), `skills/`
  - every file you add, such as a page under `src/pages/` or a stylesheet under `src/styles/`
- Platform, do not edit (use instead):
  - `src/env.d.ts` → type declarations of your own in a new .d.ts file under src/
  - `src/styles/global.css` → src/styles/site.css (global.css imports it last)
  - `src/styles/font-fallbacks.css` → src/fonts.ts and src/styles/fonts.css (this file is generated)
  - `public/_headers`, `tsconfig.json`, `.yarnrc.yml` → no hook yet: write a feature request instead of a patch
  - `astro.config.mjs` → cloudhal.json (media, analytics, comments); otherwise no hook yet: write a feature request instead of a patch
  - a project made by an older release may also have its own routes, layout and package
    stylesheets (`src/pages/[...path].astro` and its endpoints, `src/layouts/Base.astro`,
    `src/middleware.ts`, `src/styles/features/{chrome,surfaces,…}.css`): platform files too;
    `npx cloudhal doctor` names each with its hook
- Shared:
  - `AGENTS.md`: tools own the block between the cloudhal-agent-rules markers; the rest is yours
  - `CLAUDE.md`: tools own the `@AGENTS.md` line; the rest is yours
  - `package.json`: tools own the platform dependency set (`@cloudhal/*`, `astro`, `@astrojs/cloudflare`, `wrangler`, Tailwind, `better-sqlite3`); the rest is yours
  - `pnpm-workspace.yaml`: tools own `allowBuilds` and `minimumReleaseAgeExclude`; the rest is yours
  - `.gitignore`: tools own the lines the starter ships; the rest is yours
  - `cloudhal.json`: tools own `siteId` and `domains`; the rest is yours
  - `wrangler.jsonc`: tools own all of it but the names in a Deploy-button project (`cloudhal deploy` rewrites it); the rest is yours
- Generated, never edit: `cloudhal.ownership.json`, `.agents/skills/cloudhal-*/`, `.claude/skills/cloudhal-*/`
- Never touch: `.cloudhal/` (the site's content)
- Skills: `.agents/skills/cloudhal-theme-block`, `.agents/skills/cloudhal-site-upgrade`.
  `skills/` (if present) replaces the MCP skills content agents get; it is not for you.
- `deploy --release` deploys the stock theme only; a customized theme deploys with `cloudhal deploy`.
- Before you finish: run `npx cloudhal doctor` (it lists edited platform files with their hooks;
  it should list none), then check the page in `npx cloudhal dev`.
- Stability: Cloudhal is 0.x. Across 0.x releases the files you own keep working (`src/blocks.ts`,
  `src/settings.ts`, `src/strings.ts`, the exports of `src/theme.ts`, and every `@cloudhal/*`
  export a released starter imports; a change that would break them ships with a deprecated
  fallback). Platform files keep working unedited; if you edit one, merging later changes into it
  is yours (`npx cloudhal doctor` lists them, with the hook to use instead). Shared and generated
  files are refreshed by tools, only in their tool-owned parts. Anything else may change in a
  minor release, with a changelog entry: CLI flags, `cloudhal.json` keys, MCP tools. To upgrade,
  run `npx @cloudhal/cli@latest upgrade` (the cloudhal-site-upgrade skill walks through it). It
  moves `astro`, `@astrojs/cloudflare` and `wrangler` together with `@cloudhal/*`.
<!-- END:cloudhal-agent-rules -->
