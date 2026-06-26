# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

Marketing website for **Linea Capital**, a private capital advisor (capital
advisory + private investment sponsorship). Built with the Next.js App Router.

## Stack

- **Next.js 15.5** (App Router) with **Turbopack** for dev and build
- **React 19**
- **TypeScript 5** (strict mode)
- **Tailwind CSS v4** (via `@tailwindcss/postcss`)
- **Airtable** (`airtable` SDK) as the data source for the team page
- ESLint 9 with `next/core-web-vitals` + `next/typescript`

## Commands

```bash
npm run dev     # start dev server (Turbopack) at http://localhost:3000
npm run build   # production build (Turbopack)
npm run start   # serve the production build
npm run lint    # run ESLint
```

There is no test suite.

## Structure

```
src/app/
  layout.tsx          # root layout; loads Geist fonts, global metadata
  page.tsx            # home page (static marketing landing)
  globals.css         # Tailwind + global styles
  team/page.tsx       # team page — async server component, fetches from Airtable
  coming-soon/page.tsx# standalone "coming soon" placeholder
public/                # logos (logo-full.png, logo-icon.png) and SVG assets
```

Import alias: `@/*` maps to `./src/*` (see `tsconfig.json`).

## Airtable integration

`src/app/team/page.tsx` fetches team members at request time (server-side).
It expects these environment variables (set them in `.env.local`, which is
gitignored):

- `AIRTABLE_TOKEN` — Airtable API key / personal access token
- `AIRTABLE_BASE_ID` — base ID
- `AIRTABLE_TABLE_ID` — table ID

Expected Airtable fields: `Name`, `Title`, `Bio`, `Email`, `LinkedIn`,
`Photo` (attachment), and `Order` (used for sorting ascending).

## Conventions & gotchas

- **Brand colors** are applied via inline `style` props, not Tailwind theme
  tokens. Keep these consistent:
  - Navy `#1a1f4d` (headings, primary brand)
  - Green `#4a7c71` (accents, links, hover — `hover:text-[#4a7c71]`)
  - Light backgrounds `#f8f9fa`, `#e8f4f0`, `#e8eef4`
- **Font:** pages set `fontFamily: 'Candara, sans-serif'` inline at the page
  wrapper. The Geist fonts loaded in `layout.tsx` are wired up as CSS
  variables but not currently the active page font.
- **Images:** the team page renders external Airtable-hosted photo URLs via
  `next/image`. If those fail to load in production, add the Airtable host to
  `images.remotePatterns` in `next.config.ts` (currently empty).
- Root `metadata` in `layout.tsx` is still the create-next-app default
  ("Create Next App") — update title/description when polishing SEO.

## Deployment

Configured for Vercel (`.vercel` is gitignored). Remember to set the Airtable
environment variables in the Vercel project settings.
