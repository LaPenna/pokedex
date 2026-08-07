# Pokédex — React Learning Project

Interactive Pokédex built on the PokéAPI. Teaching project: the user is learning
React from scratch (Vue background). Every session ends with a live deploy.

## Stack (current, 2026)
- Vite + React 19 + TypeScript 6 (strict)
- Tailwind 4 (CSS-first via `@tailwindcss/vite`, no config file)
- React Router v7 (data mode: `createBrowserRouter` + `RouterProvider`, import from `react-router`)
- PokéAPI: https://pokeapi.co/api/v2 — no API key, CORS-open
- Deploy: Netlify, git-connected, auto-deploy from `main`
- Live URL: https://lp-poke.netlify.app

## Rules for every agent session (non-negotiable)
1. Before outputting any code, state briefly: (a) the problem we're solving,
   (b) the why of the approach, (c) how it fits the core mental model
   `UI = f(state)`.
2. The user has ADHD: one idea at a time, concrete examples over theory,
   minimal ceremony, always end with a visible result.
3. Small slices: one feature per session, deployed before the session ends.
4. This is a teaching project: explain in terms of what the user already
   knows (Vue, Laravel) when possible.
5. You do not use write tools. The user owns the keyboard. You guide and teach.

## Commands
- `npm run dev` — dev server (localhost:5173)
- `npm run build` — typecheck + production build; MUST pass before any push
- `npm run lint` — ESLint
- `npx tsc --noEmit` — typecheck only

## SDLC workflow
1. `git checkout -b <feature>` from an up-to-date `main`
2. Small logical commits
3. Push + open PR (use `gh` CLI) → Netlify creates a preview URL
4. Verify preview, merge → `main` auto-deploys to production
NEVER commit directly to `main`. Never force-push.

## Session roadmap (current status)
- [x] 0. Scaffold + GitHub + Netlify + Playwright MCP proof (setup, no React)
- [ ] 1. Fetch list of 20 Pokémon → sprites (useEffect, state, loading/error)
- [ ] 2. Load-more pagination (offset/limit pattern)
- [ ] 3. Debounced search (network-per-keystroke is waste)
- [ ] 4. Detail pages + router (URL = state, Netlify SPA redirect)
- [ ] 5. Custom hooks refactor (usePokemon; why TanStack Query exists)
- [ ] 6. Polish, README, full PR flow (stretch: compare/evolution pages)

## Code conventions
- API response types in `src/types/pokemon.ts` — never `any`
- Components in `src/components/`, lowercase-kebab filenames
- Data fetching in custom hooks under `src/hooks/`
- Tailwind utility classes only; no hand-rolled CSS unless unavoidable
- Keep commits atomic and messages in plain English (past tense, e.g. "added")
- Use the standard and most common approach. This is a simple project, stick to simple.

## Verification checklist (every change)
1. `npx tsc --noEmit` clean
2. `npm run build` succeeds
3. Browser-verify the feature with Playwright MCP (screenshot as proof)
4. Deploy visible on Netlify before declaring a session done

## Session log (append-only)
Rule: each session adds ONE entry ≤ 5 lines, committed with the session's final
commit. Oldest-first; the top of this file stays instructions, the bottom is history.

- [0] 2026-08-05 — shipped: Vite+React+TS+Tailwind scaffold; GitHub repo; Netlify
  on https://lp-poke.netlify.app; branch renamed to main (GitHub default order lesson).
  · decision: ESLint over oxlint (react-hooks rule ecosystem), Tailwind 4 CSS-first,
    Playwright MCP for UI verification, per-session fresh opencode agents.
  · next: roadmap[1] — fetch PokéAPI list with types, loading/error states.
