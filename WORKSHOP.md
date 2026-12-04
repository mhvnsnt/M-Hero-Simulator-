# WORKSHOP — the control room for M-Hero-Simulator-

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** the front door and control room. Every job in this repo starts here. · **Set up:** 2026-12-04

---

## 1. What this game is

**M Hero Simulator — a hero-sim RPG / fighter / open-world sandbox** (the repo's own description). Vite + React 19 + TypeScript + Three.js, with Rapier physics (`@dimforge/rapier3d-compat`), a Firebase backend, and an Express server (`server.ts`). Features named by the code and the patch history: combat, flight, powers, haptics, open world, character customization (Phase B suite, merged PR #2, 2026-10-10), FACS (`src/facs.ts`), procedural audio.

State verified 2026-12-04:

- Default branch `main`, head `19c3b61adfd7d18e98428566d6f52366442fd4f1` (2026-11-27, merge of PR #12, PULL-IN-FIRST LAW).
- Last code work: 2026-10-10 (Phase B customization). After that, only law/docs merges: PR #6 no-data-loss (2026-10-14), PR #7 anti-clobber (2026-10-17), working-method statement (2026-10-27), PR #11 HANDOFF (2026-11-22), PR #12 pull-in-first (2026-11-27).
- **0 open issues. 2 open PRs** — #9 (sourcing rule, 2026-11-19) and #10 (pre-made parts first, 2026-11-20), both docs, both based on the old 2026-10-27 commit `6b6a4582…`, so both need a freshness check before merge.
- **No root `README.md`** — only `README_GITHUB_SYNC.md` (sync notes). This file is the front door until a README lands (queue item 6).
- **`HANDOFF.md` is out of date.** It says the last commit was 2026-10-27 and nothing has been committed since; PRs #11 and #12 landed after it was written. Fixing it is queue item 2.
- The root carries **about 40 `patch_*.cjs` scripts and 6 `fix_*.cjs` scripts**, a ~2 MB `output.txt`, and a near-duplicate `temp_server.ts` next to `server.ts`. That pile is this repo's biggest risk — see queue items 3 and 5.

## 2. Where everything lives

| Thing | Place |
|---|---|
| Pickup doc (read first, but see the staleness note above) | `HANDOFF.md` |
| Agent law (binding) | `AGENTS.md` — Anti-Clobber Laws, No-Data-Loss rules, PULL-IN-FIRST LAW, sale-status rule |
| Working method | `WORKING-METHOD.md` |
| Game source | `src/` — `game.ts` (~129 KB, the monolith), `App.tsx` (~45 KB), `CustomizerPanel.tsx`, `Editor.tsx`, `EngineViewport.tsx`, `facs.ts`, `vfx.ts`, `ProceduralAudio.ts`, plus `backend/`, `customization/`, `physics/`, `lib/` |
| Server | `server.ts` (live); `temp_server.ts` (near-duplicate — do not edit until queue item 5 decides which is real) |
| Entry / build config | `index.html`, `vite.config.ts`, `tsconfig.json`, `package.json` |
| Firebase backend | `firebase-applet-config.json`, `firebase-blueprint.json`, `firestore.rules` |
| Physics (Rapier) | `src/physics/`, `test_rapier.cjs`, `test_rapier.js`, `patch_rapier.cjs` |
| Patch pile (read before patching — do not add blind) | root `patch_*.cjs`, `fix_*.cjs`, `update_server.cjs`, `src/game_patch.cjs` |
| Assets | `public/`, `src/asset_registry.json`, `src/asset-base.ts` |
| Docs | `docs/` — today only `docs/NO-DATA-LOSS-RULES.md` |
| CI | `.github/workflows/` — today only `no-deletion-guard.yml`; see `PIPELINES.md` |
| This workshop set | `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` (repo root) |

## 3. Reading order for any new job

1. `HANDOFF.md` — then check its date against the newest commits; it lags `main` right now.
2. `AGENTS.md` — the law: Anti-Clobber, No-Data-Loss, Pull-In-First.
3. This file, then `BOARD.md` (claim your work), `WORK_QUEUE.md` (what is next), `PIPELINES.md`, `TOOLCHAIN.md`.
4. The patch scripts for your exact area before you touch that area (HANDOFF §4's rule).

## 4. The boss's rules (every job here)

- **The boss is the boss.** Direct, plain words, work and results first. Proof, not promises.
- **Stabilization before new features.** The queue is ordered that way on purpose.
- **Branch → PR → merge, always.** Never push to `main` directly. Add-only, no force pushes.
- **Pull in first.** Never hand-build what already exists; search and pull in complete existing work first, and say in the PR what was searched (PULL-IN-FIRST LAW, `AGENTS.md`).
- **No new patch scripts blind.** A fix lands in the real code where it belongs; a `patch_*.cjs` is a last resort, and only after reading the patches it touches.
- **Big files are tracked by checksum manifest, not by faith.** No committed checksum manifest exists today — queue item 3.
- **Credentials never get committed.** Only `.env.example` (placeholders) is committed. Names of keys may be written; values never.
- **No deletions without the check.** Read the deletion list before every commit and merge; the no-deletion-guard workflow enforces it on PRs.

## 5. How a job starts and ends

**Start:** read in the order above → check `BOARD.md` → add your claim row → take the top unblocked item from `WORK_QUEUE.md` (or the job the boss named) → cut a feature branch.

**End:** checks run and reported honestly (see `PIPELINES.md` — today that means `npm run lint` and `npm run build` locally; there is no build CI and no test script) → PR opened with proof → merged only when it merges cleanly, any CI present is green, and the deletion list is empty → claim row on `BOARD.md` closed with the state left behind → `HANDOFF.md` updated in the same PR if the state of the game changed.

If a step cannot be done, say which one, why, and what would unblock it.
