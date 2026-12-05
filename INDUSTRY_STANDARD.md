# INDUSTRY STANDARD — 2026 commercial-studio practice vs M-Hero-Simulator-'s real state

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** an honest map. Each row takes one practice a commercial studio would expect in 2026 and labels this repo **Verified present**, **Partial**, **Missing**, or **Unknown** — based only on what was actually read in the repo on 2026-12-04. · **Set up:** 2026-12-04

---

| # | Studio practice (2026) | State | Evidence |
|---|---|---|---|
| 1 | Trunk-based git: short-lived branches, everything lands through PRs to one main line | **Partial** | The rule is written and binding ("Branch → PR → merge, always", `HANDOFF.md` §4) and history follows it (PRs #2, #6, #7, #11, #12). But PRs #9 and #10 have sat open since 2026-11-19/20 on a stale base — not short-lived |
| 2 | CI checks on every push and PR | **Missing** (build) / **Verified present** (deletion guard only) | `.github/workflows/` contains exactly one file: `no-deletion-guard.yml` (997 bytes). No workflow builds, type-checks, or tests the game |
| 3 | Deletion / data-loss guard in CI | **Verified present** | `no-deletion-guard.yml`, backed by the Anti-Clobber Laws in `AGENTS.md` and `docs/NO-DATA-LOSS-RULES.md` |
| 4 | Green-build discipline: main is known-good | **Unknown** | No build CI exists to be green, and no local build result for current `main` (head `19c3b61a…`) is recorded in the repo. Queue item 4 turns this into a Verified |
| 5 | Automated verification: tests, type check, lint | **Partial** | A type check exists — `npm run lint` = `tsc --noEmit`. There is **no test script** (root `test.js` / `test_rapier.*` are hand-run files), no ESLint/Prettier, and the type check does not run in CI |
| 6 | Build pipeline produces the shippable artifact | **Partial** | The build command is real and complete on paper: `vite build` + esbuild bundle of `server.ts` → `dist/server.cjs`, `npm run start` runs it. But it is unproven on current `main` (row 4) and produces no versioned artifact |
| 7 | Release pipeline: versioned, repeatable releases | **Missing** | No release workflow, no tagging convention, no changelog, and no release found in the 2026-12-04 inventory. `package.json` is still the template identity: name `react-example`, version `0.0.0` |
| 8 | Architecture decision records (ADRs) | **Missing** | No `docs/adr/` and no ADR-style files; `docs/` holds exactly one file (`NO-DATA-LOSS-RULES.md`). The law files in `AGENTS.md` are decision-*like* records, but they are not numbered, dated ADRs with context/alternatives/consequences. Studios would either adopt ADRs or formally name the law-file system as the equivalent |
| 9 | Asset provenance by checksum manifest | **Missing** | No checksum/manifest file was found in the root tree, `docs/`, or `package.json`. `src/asset_registry.json` (230 bytes) is a registry, not a hash manifest. Queue item 3 is the fix path |
| 10 | Performance budgets (bundle size, frame time, asset size caps, enforced in CI) | **Missing** | No budget config was found in `package.json`, the root tree, or the one workflow. Nothing measures the built game against a budget |
| 11 | Secret scanning | **Missing** (in-repo) / **Partial** (as a rule) | The agent standard for this repo's family is "run gitleaks before every push", and only `.env.example` (placeholders) is committed. But there is no gitleaks config or scanning workflow — the scan is an agent habit, not a machine gate. This repo is **public**, so a leaked secret is a public leak |
| 12 | Branch protection on main | **Unknown** | Nothing inside the repo states whether `main` requires reviews, status checks, or blocks direct pushes. The *rules* say PR-only; whether GitHub *enforces* it cannot be read from the repo's files |
| 13 | Dependency management: lockfiles, one package manager | **Partial** | Two lockfiles are committed — `bun.lock` (~155 KB) and `package-lock.json` (~316 KB) — with no doc saying which is canonical, and Vite appears in both dependencies and devDependencies. No Dependabot/renovate config was found in `.github/` |
| 14 | Handoff / pickup documentation | **Partial** | `HANDOFF.md` exists and is well-structured — ahead of many repos — but it is **stale**: it predates PRs #11/#12 and states a last-commit date (2026-10-27) that `main` has moved past. There is no root `README.md` and no running work log (WORKLOG) in the root tree. Queue items 2 and 6 |
| 15 | Issue tracking with acceptance terms | **Missing** (in use) | 0 open issues were found on 2026-12-04, and the queue in `HANDOFF.md` lives in prose, not issues. Nothing is tracked with acceptance terms today — `WORK_QUEUE.md` is the interim tracker until features get filed as issues (queue item 7) |
| 16 | Consolidated codebase: changes land in source, not in patch scripts | **Missing** | About 40 `patch_*.cjs` + 6 `fix_*.cjs` at the root, a near-duplicate `temp_server.ts`, a ~2 MB `output.txt`, and monoliths `src/game.ts` (~129 KB) / `src/App.tsx` (~45 KB). The repo's own rule already says fixes belong in the real code; the pile predates the rule's enforcement. Queue item 5 |

## How to read this table

- **Verified present** means the thing was read in the repo during the 2026-12-04 inventory — a file, a workflow, a script. Not a promise, not a plan.
- **Partial** means the pieces exist but a link in the chain is missing (usually: exists locally, not enforced in CI; or the rule is written, the backlog says otherwise).
- **Missing** means the inventory looked in the places it would live and did not find it. The inventory was read through the GitHub connector under rate limits, so a Missing label means "not found in the tree listings, configs, and files actually read" — if a file exists somewhere unusual, correct this table in the PR that points at it.
- **Unknown** means the fact lives outside the repo's files (CI check runs, GitHub branch settings, hosting setup).

## The short version for the boss

What is genuinely strong here: the no-deletion guard, the law docs (anti-clobber, no-data-loss, pull-in-first), and a real, complete-on-paper build command. What a studio would fix first, in this order: decide if the game is parked or live and clear PRs #9/#10, refresh the stale handoff, inventory + checksum the big files, prove the build and give it a CI, and index the patch pile so nobody patches blind again. That is exactly the order `WORK_QUEUE.md` is written in.
