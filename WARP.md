# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project overview
- Next.js (App Router) + React + TypeScript project created via `create-next-app`.
- Uses MongoDB (`mongodb` driver) with a small example query in `lib/db.ts`.

## Common commands (npm)
This repo has a `package-lock.json`, so `npm` is the assumed package manager.

Install dependencies:
- `npm install`

Run the app locally:
- `npm run dev` (starts Next dev server)
- `npm run build` (production build)
- `npm run start` (serve production build; run after `npm run build`)

Lint:
- `npm run lint -- .` (lint the whole repo)
- `npm run lint -- app/page.tsx` (lint a single file)
- `npm run lint -- . --fix` (auto-fix where possible)

Typecheck:
- `npx tsc -p tsconfig.json --noEmit`

Tests:
- No test runner/scripts are currently configured in `package.json`.

## Code structure (big picture)
### Routing & UI (Next App Router)
- `app/layout.tsx`: root layout and global metadata; imports `app/globals.css`.
- `app/page.tsx`: home route (`/`).

### Styling
- Tailwind is installed and wired via PostCSS (`postcss.config.mjs`).
- Global CSS entrypoint is `app/globals.css`.

### Data / MongoDB
- `lib/db.ts` contains an example MongoDB query using `process.env.MONGO_URI`.
  - Note: `lib/db.ts` currently executes `runGetStarted()` at module load time (it calls it at the bottom of the file). Importing this module will trigger that DB call.

### TypeScript & module resolution
- Path alias `@/*` maps to the repo root (`tsconfig.json` `compilerOptions.paths`).
  - Example usage: `import runGetStarted from "@/lib/db"`.

## Repository-specific conventions
- ESLint uses the “flat config” (`eslint.config.mjs`) and extends Next’s `core-web-vitals` and TypeScript presets.
- `next.config.ts` exists but is currently the default empty config stub.
