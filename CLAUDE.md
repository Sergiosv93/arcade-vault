# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault: online gaming platform where players compete for the highest score. README is in Spanish.

Currently a bare `create-next-app` scaffold: `app/page.tsx` and metadata in `app/layout.tsx` are template placeholders.

## Workflow

Spec Driven Design: features go through the `/spec` skill, then `/spec-impl`, following https://github.com/Klerith/fernando-skills.

If those skills are missing, ask the user to install them: `npx skills@latest add Klerith/fernando-skills`

## Commands

```bash
npm run dev         # dev server, http://localhost:3000
npm run build       # production build
npm run start       # serve the production build
npm run lint        # ESLint (flat config, next core-web-vitals + typescript)
npx tsc --noEmit    # typecheck; no npm script for it
```

No test runner is configured.

`LayoutProps` (used in `app/layout.tsx`) and `PageProps` are global types generated into `.next/` by Next, not imported. If `tsc` can't find them, run `npx next typegen`.

## Architecture

- App Router lives in root `app/` (no `src/`). `@/*` maps to the repo root.
- `next.config.ts` enables `cacheComponents` and `partialPrefetching`, which change how routes must be written:
  - Data fetching is dynamic by default. Opt into caching with `"use cache"` plus `cacheLife` / `cacheTag`, not the older route segment configs. `runtime` exports are unsupported.
  - Next prerenders a static shell and streams dynamic content into it.
  - Routes navigated away from are kept hidden via React `<Activity>`, not unmounted: component state persists, while effects are cleaned up and re-run on return. This matters for game loops, timers, dialogs and forms.
  - Links prefetch only the route's shared App Shell; use `<Link prefetch={true}>` to also prefetch content that depends on `params` / `searchParams`.
  - Docs: `cacheComponents.md` and `partialPrefetching.md` in `node_modules/next/dist/docs/app/api-reference/config/next-config-js/`.
- Tailwind v4 runs through a Turbopack loader rule in `next.config.ts` (`@tailwindcss/turbopack`), not PostCSS. There is no `tailwind.config.*`; theme tokens are defined in `@theme inline` in `app/globals.css`, backed by CSS variables that switch with `prefers-color-scheme`.
