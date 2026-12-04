# WORK QUEUE — what gets done next in M-Hero-Simulator-, in order

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** the ordered queue. Stabilization first, new features after. Take the top unblocked item. · **Set up:** 2026-12-04

Every item says **why**, the **proof** that counts as done, and its **status**.

---

## 1. Boss's calls: is this game parked or live? And PRs #9 / #10?

- **Why:** `HANDOFF.md` §6 already asks this and it is still unanswered: no code since 2026-10-10, only law/docs merges since. PR #9 (sourcing rule, 2026-11-19) and PR #10 (pre-made parts first, 2026-11-20) are docs-only and add-only, but both are based on the old 2026-10-27 commit `6b6a4582…`, not current `main` — they need a freshness/conflict check before merge. Rules sitting in open PRs are not rules agents on `main` can see. Note: the sourcing rule in PR #9 and the licensing line in the PULL-IN-FIRST LAW already on `main` need to be read together before #9 merges, so the merged text does not contradict itself.
- **Proof:** The boss says parked or live, in the open. Each PR merged, refreshed-then-merged, or closed with a reason, deletion list clean.
- **Status:** Waiting on the boss. Everything below is agent work that can start without this answer, except new feature work.

## 2. Bring HANDOFF.md up to date

- **Why:** `HANDOFF.md` (2026-11-22) says the last commit was 2026-10-27 and "nothing has been committed since" — but PR #11 (HANDOFF itself) and PR #12 (PULL-IN-FIRST LAW, 2026-11-27) landed after that line was written, and its "open work" and "blocked" sections describe a repo that no longer matches `main` (head `19c3b61a…`). The pickup doc is the first thing a new agent reads; a stale one sends them to the wrong next step.
- **Proof:** `HANDOFF.md` on `main` states the real head, the real open PRs (#9, #10), and a next step that matches this queue. Add-only edit, in a normal PR.
- **Status:** Not started. Small, safe, do it early.

## 3. Full-tree inventory + committed checksum manifest

- **Why:** The boss's rule is that big files are tracked by checksum manifest. No checksum/manifest file was found in the root tree, `docs/` (only `NO-DATA-LOSS-RULES.md`), or `package.json` during the 2026-12-04 inventory. The root also carries a ~2 MB `output.txt` and ~46 patch/fix scripts whose status nobody can prove from the repo alone. Nobody can say right now exactly what is in here, how big it is, or whether a file on disk matches the file that was verified.
- **Proof:** A full clone counted (files + bytes, by folder), a SHA-256 manifest for the large files (assets in `public/`, any model/animation files, `output.txt` if it stays) committed, and the count recorded in `WORKSHOP.md`. `output.txt` is explained in writing — kept with a reason, or removed through a normal PR with the boss's `approved-deletion` label.
- **Status:** Not started. First because every other verification job depends on knowing what is actually here.

## 4. Prove the build locally, then give the repo a build CI

- **Why:** Today the only workflow is `no-deletion-guard.yml` — there is **no build CI at all**. `package.json` has no test script; its `lint` script is only `tsc --noEmit`. And there are **two lockfiles** (`bun.lock` ~155 KB and `package-lock.json` ~316 KB) with no doc saying which one is canonical, so even "install it the right way" is a guess. Nobody has proven, on the record, that current `main` installs, type-checks, and builds.
- **Proof:** On a clean clone: the chosen install command, `npm run lint` (type check), and `npm run build` (`vite build` + esbuild bundle of `server.ts` → `dist/server.cjs`) all run, with the results recorded — or the exact failure recorded with its unblock step. Then a build workflow (install → lint → build on push to `main` and on PRs) added in a normal PR, and one green run on `main` seen and linked.
- **Status:** Not started. CI state today is honestly **missing**, not red or green.

## 5. Index the patch pile — and decide `temp_server.ts`

- **Why:** The game was built by patching: about 40 `patch_*.cjs` and 6 `fix_*.cjs` scripts sit at the root (game, combat, logic, rig, vfx, kinematic, virtual, animation, camera, flight, foot, haptics, open world, powers, Rapier, server ×4, app presets, and more), plus `src/game_patch.cjs`. `HANDOFF.md` warns: do not add a new patch without reading the ones it touches, and a fix belongs in the real code. Without an index nobody knows which patches are already applied, which are superseded, and which would break the game if run again. Separately, `temp_server.ts` (8,809 bytes) sits next to `server.ts` (8,707 bytes) — two near-identical servers is an accident waiting for an agent to edit the wrong one. `src/game.ts` (~129 KB) and `src/App.tsx` (~45 KB) are monoliths for the same reason: the patch method never consolidated.
- **Proof:** A committed index (in `docs/` or root): every patch/fix script listed with — what it changes, applied / superseded / unknown, and safe-to-run-again or not. One server named live in `PIPELINES.md`; the other marked legacy in writing (removal only via a normal PR with named deletions). No new patch scripts are added after this item starts except as a documented last resort.
- **Status:** Not started. Blocked on nothing except an owner (see `BOARD.md`).

## 6. Root README.md that points to the workshop

- **Why:** There is no root `README.md`. A new agent — or the boss himself, cold — has no front door except `HANDOFF.md` and `AGENTS.md`. This set fixes the inside; a short README fixes the front door.
- **Proof:** `README.md` on `main`: what the game is, how to run it (`npm run dev` = `tsx server.ts`), how to build and type-check, and links to `HANDOFF.md`, `WORKSHOP.md`, and `AGENTS.md`. Nothing in it the linked files contradict.
- **Status:** Not started.

## 7. Feature work — only after 1–6 are moving

- **Why:** The goal in `HANDOFF.md` §3: a playable hero sim — RPG progression, fighter combat, open-world sandbox, flight, powers, haptics. The customization suite (PR #2) is the newest working piece. But feature work on top of an unproven build, an unindexed patch pile, and a stale handoff is how this repo got its pile in the first place.
- **Proof:** Per feature: filed as an issue with acceptance terms first, then shown working — for anything visual, proof the checker actually looked at (the boss's proof-on-screen standard).
- **Status:** Parked behind stabilization, per the boss's rule. Also needs item 1's parked-or-live answer.

## 8. Land this workshop set

- **Why:** These seven documents only help if they are in the repo, on `main`, where agents actually read.
- **Proof:** `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` present at repo root on `main`, via branch → PR, no deletions.
- **Status:** In progress (drafted 2026-12-04; the `BOARD.md` claim row is already written).
