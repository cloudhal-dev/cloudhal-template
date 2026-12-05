---
name: cloudhal-theme-block
description: Add or change a block type in this Cloudhal theme - declare it in src/blocks.ts, write its Astro component, map it in src/theme.ts and style it in src/styles/site.css - without editing platform files. Use when the owner wants a new kind of block (a testimonial, a pricing table, a team grid) or a different look for one.
license: Apache-2.0
compatibility: A Cloudhal site project (cloudhal init, npm create cloudhal) on Node 24 with its dependencies installed. Uses npx cloudhal info, npx cloudhal doctor, npx cloudhal dev and the Cloudhal MCP tools list_block_types and render_page.
metadata:
  cloudhal.schemaVersion: "1"
  cloudhal.audience: "coding-agent"
  cloudhal.managed: "true"
---

# Theme block

A block type is data (its name, fields and example) plus this theme's component for it. Content that uses it lives in the site graph, not in files.

## Steps

1. Run `npx cloudhal info --json`. Note `starter.version`, `blockTypes.names` (the types this theme already declares) and `editedPlatform`. If `blockTypes.problem` is set, `src/blocks.ts` does not load: fix that first.
2. Pick the name: plain English, lower-case words joined by `-` (`testimonial`, `pricing-table`), the same in every theme. Never prefix it with the theme's name or `ch-`. The built-ins (`callout`, `button`, `embed`, `faq`) are reserved: to restyle one, map your component to its name in step 4 and declare nothing.
3. Declare the type in `src/blocks.ts` (`blockTypes`): `name`; `title` and `description` per language; `icon`; `category`; `where` (`section`, `body`); `content` (`markdown`, or leave it out); `props`, a JSON Schema object with `additionalProperties: false`; and an `example`. Keep the file data only, with type imports only: the CLI loads it on its own.
4. Write the component in `src/components/blocks/<Name>.astro`. It receives `{ props, content, contentHtml, media }` (and `section` on pages); `contentHtml` is already safe HTML. Map it in `src/theme.ts`: add `<name>: <Name>` to `blocks`.
5. Put its CSS in `src/styles/site.css` (`src/styles/global.css` imports it last), scoped to the block's own class.
6. Check it. Run `npx cloudhal dev`. With the MCP tools (`npx cloudhal mcp`), `list_block_types` lists the type with your fields; add the block to a draft page through the MCP tools and `render_page` that page. Run `npx cloudhal doctor`: it lists no edited platform file (`platform_edited`) and no error.

## Never

- Edit a platform file (`src/styles/global.css`, `astro.config.mjs`, `src/env.d.ts`, …; in a project from an older release also its own `src/pages/[...path].astro`, `src/layouts/Base.astro` and the package stylesheets in `src/styles/features/`). The managed block in `AGENTS.md` lists them with the hook to use instead.
- Write pages, entries, menus or settings as files: they are site data, changed through the MCP tools.
- Touch `.cloudhal/` (the site's content).

When the hooks cannot do what the owner wants, stop and write the owner a feature request (what the block needs, which hook is missing) instead of a patch to a platform file.
