# TOOLCHAIN — the tools M-Hero-Simulator- is built with

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** every tool in the chain, with the version the repo itself declares. Versions come from `package.json` (read 2026-12-04) — if a version is not listed there, this file says so instead of guessing. · **Set up:** 2026-12-04

---

## 1. Core build chain

| Tool | Version (per `package.json`) | Used for |
|---|---|---|
| Vite | `^6.2.3` (dependency; also in devDependencies) | The web build and preview (`vite.config.ts`) |
| TypeScript | `~5.8.2` (devDependency) | All game code; `npm run lint` = `tsc --noEmit`. Config: `tsconfig.json` |
| tsx | `^4.21.0` (devDependency) | Runs `server.ts` and the ingest script directly (`dev`, `ingest`) |
| esbuild | `^0.25.0` (devDependency) | Bundles `server.ts` → `dist/server.cjs` in `build` |
| Node.js | version not pinned (no `engines` field) | Runs the built server and the root `.cjs` patch/test scripts |
| Bun | not declared in `package.json` | `bun.lock` is committed alongside `package-lock.json` — **which package manager is canonical is undecided** (queue item 4). Do not regenerate the other lockfile by accident |

## 2. Code quality

| Tool | Version | Used for |
|---|---|---|
| TypeScript compiler | `~5.8.2` | The repo's only automated check: `npm run lint` = `tsc --noEmit` |
| ESLint / Prettier | — | **Not present.** No ESLint or Prettier config or dependency was found in `package.json` or the root tree |
| Test runner | — | **None wired.** Root `test.js`, `test_rapier.cjs`, `test_rapier.js` are hand-run files |
| Playwright | `^1.62.1` (dependency) | Browser automation — declared; what it drives in this repo is not documented in `package.json` |

## 3. The game stack (key dependencies, per `package.json`)

| Tool | Version | Used for |
|---|---|---|
| React / React DOM | `^19.0.1` | UI |
| Three.js | `^0.184.0`, `@types/three` `^0.184.1` | 3D rendering |
| three-mesh-bvh | `^0.9.14` | Collision / geometry queries (BVH) |
| Rapier | `@dimforge/rapier3d-compat` `^0.19.3` | Physics — the compat (WASM-inlined) build |
| Firebase | `^12.18.0` | Backend; config in `firebase-applet-config.json`, `firebase-blueprint.json`, rules in `firestore.rules` |
| Express | `^4.22.2`, `@types/express` `^4.17.25` | `server.ts` — serves the game and API |
| Tailwind CSS | `^4.1.14` via `@tailwindcss/vite` `^4.1.14`, `autoprefixer` `^10.4.21` | Styling (`src/index.css`) |
| `@vitejs/plugin-react` | `^5.0.4` | React in Vite |
| motion | `^12.23.24` | UI animation |
| lucide-react | `^0.546.0` | Icons |
| nipplejs | `^1.0.4` | On-screen joystick |
| `@google/genai` | `^2.18.0` | Google AI features (key via env — name only, never the value) |
| `@octokit/rest` | `^22.0.1` | GitHub API from the app/backend |
| crawlee | `^3.18.1` | Crawling/ingest lane (`src/backend/auto_ingest.ts` is the `ingest` script) |
| dotenv | `^17.2.3` | Env loading. `.env.example` is the only committed env file — placeholders only |

## 4. Repo scripts and lanes

- `server.ts` — the live server. `temp_server.ts` sits next to it at nearly the same size; **which one is canonical is undocumented** — queue item 5 decides. Do not edit the wrong one.
- `src/game.ts` (~129 KB) — the game monolith. `src/App.tsx` (~45 KB) — the UI monolith. Treat both as high-risk edit zones: small, named changes only, with the type check and build run after.
- `src/customization/` + `src/CustomizerPanel.tsx` — the Phase B character-customization suite (PR #2, 2026-10-10).
- `src/physics/`, `src/facs.ts`, `src/vfx.ts`, `src/ProceduralAudio.ts` — physics, facial action coding, effects, procedural audio lanes.
- Root `patch_*.cjs` / `fix_*.cjs` (~46 scripts) — the legacy patch lane. See `PIPELINES.md` §3 before touching any of them.
- `src/asset_registry.json`, `src/asset-base.ts` — the asset registry: the closest thing to an asset manifest in the repo today, and it is a registry, not a checksum manifest.

## 5. Agent tooling and env

| Piece | What it is |
|---|---|
| `AGENTS.md` | The binding agent law for this repo (Anti-Clobber, No-Data-Loss, Pull-In-First, sale status) |
| `.env.example` | The only committed env file (445 bytes). Real values live in `.env` (git-ignored) or GitHub secrets — never in a file, doc, PR, or chat report |
| GitHub connector | How Muse reads and lands work in this repo: branch → push → PR, add-only |
