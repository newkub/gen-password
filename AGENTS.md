---
name: gen-password-agents
description: Working agreements for the gen-password repo
---

## Goal

Keep gen-password consistent — a single-screen, client-only password generator on Cloudflare Workers.

## Architecture

- `src/App.tsx` + `src/components` + `src/lib` — SolidJS UI; all generation in-browser via `crypto.getRandomValues()` with unbiased rejection sampling
- No server, no storage, no telemetry — passwords never leave the browser
- Vite + TypeScript + UnoCSS; deployed as static assets on Cloudflare Workers
- Live: https://gen-password.newkubize.workers.dev

## Commands

- Dev: `bun run dev`
- Build: `bun run build` (`tsrs --noEmit` + `vite build`)
- Check: `bun run check` (`tsrs --noEmit`)
- Test: `bun run test` (vitest)
- Deploy: `bun run deploy` (build + `wrangler deploy`)

## Rules

- Typecheck is `tsrs`, not `tsc`
- Never add server calls, analytics, or persistence — the no-telemetry guarantee is the product
- RNG changes must keep unbiased rejection sampling — no `Math.random()`, no modulo bias
- Styling: UnoCSS utilities only

## Verification

- `bun run check` + `bun run test` + `bun run build` before done
- Generated passwords must pass the vitest bias/regression tests
