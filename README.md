# Soundless Beatbox

A playful rhythm composer where users build "silent beats" by toggling steps on a 16-step grid across multiple tracks (kick, snare, hat, clap), with instant playback using the Web Audio API and a visual metronome. Include preset patterns, swing/tempo controls, and a simple "share" feature that encodes the pattern into a URL plus optional localStorage saving for personal libraries. The UI is split into clear components (transport controls, track grid, preset manager, and pattern export/import) and stays fully client-side.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
