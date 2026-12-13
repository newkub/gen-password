# gen-password

A single-screen password generator built with SolidJS, TypeScript, Vite, and UnoCSS. Every password is produced in the browser with `crypto.getRandomValues()` and unbiased rejection sampling — nothing is sent to a server, stored, or logged.

Live at [gen-password.newkubise.workers.dev](https://gen-password.newkubise.workers.dev).

## Introduction

What this section covers: what gen-password is and who it is for.

`gen-password` generates strong random passwords entirely client-side. It exists for anyone who needs a trustworthy password on demand without installing a password manager — with zero network calls, analytics, or persistence.

## Features

What this section covers: the headline capabilities, each mapped to the concept it exercises and the design principle it follows.

| Feature | Description | Concept | Principle |
|---|---|---|---|
| Secure randomness | `crypto.getRandomValues()` with rejection sampling instead of `Math.random()` | CSPRNG + unbiased sampling | Never predictable output |
| 20-character default | Lowercase, uppercase, digits, and symbols, one of each guaranteed | Charset composition | Strong by default |
| Click to copy | Password row copies on click, `Enter`, or `Space` | Clipboard API + textarea fallback | One-action copy |
| Copied feedback | Button reads Copied for two seconds with a per-character wave | Transient UI state | Confirm without a toast |
| Hide and reveal | Eye toggle masks every character with bullets | Visibility state | Safe to show in public |
| Keyboard shortcut | `Ctrl`/`Cmd` + `Enter` regenerates | Global keybinding | Fast repeat generation |
| Offline by design | No network calls, analytics, persistence, or third-party scripts | Zero-egress architecture | Nothing leaves the browser |
| Motion with a brake | Card-flip reveal stops under `prefers-reduced-motion` | Reduced-motion respect | Delightful but calm |

## How It Works

What this section covers: the generation pipeline from options to clipboard.

Charset options feed a CSPRNG sampler that guarantees one character per enabled set, fills the rest from the full pool, Fisher–Yates shuffles the result, and renders it for copy or reveal.

```text
options → crypto.getRandomValues() → guarantee + fill → shuffle → render → clipboard
```

## Get Started

What this section covers: install and run the project.

```bash
# prerequisites — Bun; verify with `bun --version`
bun install
bun run dev        # Vite dev server
```

A fresh password is generated on load. Verify changes with `bun run check` (typecheck) and `bun run test` (vitest).

## Usage

What this section covers: the single screen and its controls.

### Web app

Open the app — a fresh password is generated on load.

1. Press **Copy** to write the password to the clipboard; the button reads **Copied** for two seconds.
2. Press **Random** or `Ctrl`/`Cmd` + `Enter` for a new password; the characters flip in one after another.
3. Click the password row, or focus it and press `Enter`/`Space`, to copy it.
4. Press the eye button to mask the password with bullets.
5. If the browser blocks the Clipboard API, an inline hint asks you to copy manually.

## Configuration

What this section covers: environment variables, config files, and deployment settings.

| Variable / file | Required | Purpose |
|---|---|---|
| `wrangler.jsonc` | yes | Worker name `gen-password`, static assets from `dist/` with SPA fallback |
| `.env` / `.env.*` | no | local secrets — gitignored, never committed (none required today) |
| `vite.config.ts` | yes | Vite + Solid + UnoCSS build config |
| `vitest.config.ts` | no | Test runner config (happy-dom) |

## For Agents

What this section covers: agent-facing contracts and state shipped with the repo.

- [AGENTS.md](AGENTS.md) — agent/router contract

## Resources

What this section covers: where to find deeper documentation and project context.

- [AGENTS.md](AGENTS.md) — agent contract and conventions

## Development

What this section covers: how to hack on the codebase.

```bash
bun install
bun run dev
```

```bash
bun run dev        # Vite dev server
bun run build      # tsrs --noEmit + vite build → dist/
bun run preview    # vite preview
bun run check      # tsrs --noEmit (typecheck)
bun run test       # vitest run
bun run deploy     # build + wrangler deploy
```

| Task | Command |
|---|---|
| Tests | `bun run test` |
| Lint/format | `bun run check` (typecheck; no separate linter) |
| Watch mode | `bun run dev` |
| Deploy | `bun run deploy` (or `bunx wrangler deploy`) |

The Worker publishes `dist/` as static assets with a single-page-application fallback — no bindings, no secrets; Wrangler uses the local OAuth session. For continuous deployment, connect the GitHub repo under Workers & Pages → gen-password → Settings → Builds & deployments.

## License

What this section covers: the license terms for this project.

Private — no `LICENSE` file.
