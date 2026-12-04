# PIPELINES — how M-Hero-Simulator- builds, checks, and ships

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** the build/release pipeline **as it actually is** today. Anything proposed but not yet real is labelled **PROPOSED**. · **Set up:** 2026-12-04

---

## 1. Local pipeline (from `package.json`, name `react-example`, version `0.0.0`)

| Step | Command | What it does |
|---|---|---|
| Run it (dev) | `npm run dev` | `tsx server.ts` — the Express server serves the game in dev |
| Ingest | `npm run ingest` | `tsx src/backend/auto_ingest.ts` |
| Build | `npm run build` | `vite build` **and** esbuild bundles `server.ts` → `dist/server.cjs` (platform node, format cjs, sourcemap, packages external). Both halves must pass |
| Start (built) | `npm run start` | `node dist/server.cjs` |
| Preview | `npm run preview` | `vite preview` |
| Clean | `npm run clean` | `rm -rf dist server.js` |
| Type check ("lint") | `npm run lint` | `tsc --noEmit` — note: this is a **type check only**. There is no ESLint config and no separate lint step in this repo |
| Tests | — | **There is no test script.** `test.js`, `test_rapier.cjs`, and `test_rapier.js` at the root are hand-run files, not a test suite wired to a runner |

Package-manager note: **two lockfiles exist** — `bun.lock` and `package-lock.json` — and no doc says which is canonical. Until queue item 4 decides, state in your PR which one you installed with, and do not regenerate the other one by accident.

## 2. The full local gate before a PR

In order: install → `npm run lint` (type check) → `npm run build` → boot it (`npm run start` or `npm run dev`) and look at the game. If a gate is red, the work is not done. Say which gate, with the exact error, in the PR — do not write "checks pass" for checks that do not exist (there is no test suite to pass today).

## 3. The patch-script lane (legacy — read before use)

About 40 `patch_*.cjs` and 6 `fix_*.cjs` scripts at the root patch the game in place (combat, rig, vfx, kinematics, flight, foot, haptics, open world, powers, Rapier, server, app, presets, UI, and more). This was the building method; it is **not** the method going forward:

- A fix lands in the real code (`src/`, `server.ts`) where it belongs.
- A new patch script is a last resort, only after reading the existing patches it touches (`HANDOFF.md` §4), and the PR must say why a direct code change would not work.
- Queue item 5 builds the index that says which patches are already applied. Until it exists, treat every patch script as **unknown state — do not re-run one blind**.

## 4. CI (GitHub Actions — what exists today)

One workflow, in `.github/workflows/`:

### `no-deletion-guard.yml` — "no-deletion-guard"
- The only CI in the repo. It guards pull requests against file deletions (the machine form of the Anti-Clobber Laws in `AGENTS.md` and `docs/NO-DATA-LOSS-RULES.md`); a PR that deletes files needs the boss's `approved-deletion` label.
- Its exact triggers and runner were not re-read line-by-line for this document — read the file itself before relying on a detail beyond the above.

### What CI does not do today
- **No build, no type check, no tests run in CI.** Nothing proves `main` builds except a local run somebody records. Closing this is queue item 4.

## 5. Release pipeline

- There is **no release workflow, no tagging convention, and no deploy workflow** in the repo, and no release was found during the 2026-12-04 inventory.
- `package.json` version is `0.0.0` and its name is still the template name `react-example` — there is no versioning practice to describe yet. A studio would fix the name/version as part of the first real release; until then, "ship" here means: merge to `main`.
- Firebase config (`firebase-applet-config.json`, `firebase-blueprint.json`, `firestore.rules`) is committed; how the built game is hosted/deployed is **not documented in the repo** — that is an Unknown, recorded in `INDUSTRY_STANDARD.md`.

## 6. PROPOSED additions (not real yet — do not cite as gates)

1. **PROPOSED — build CI.** A workflow on push to `main` and on PRs: install (one canonical lockfile) → `npm run lint` → `npm run build`. Queue item 4.
2. **PROPOSED — a real test script.** Wire the Rapier checks (`test_rapier.*`) and future tests into an `npm test` runner step, locally first, then in CI.
3. **PROPOSED — secret scanning in CI.** Today secret safety is an agent habit (see `AGENT_WORKFLOW.md` §3), not a machine gate.
