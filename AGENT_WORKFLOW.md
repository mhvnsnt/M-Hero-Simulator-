# AGENT WORKFLOW — how agents work in M-Hero-Simulator-

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** the working method for any agent doing a job in this repo. It pulls this repo's own laws together in one place — it does not replace them. The binding texts are `AGENTS.md`, `HANDOFF.md`, `WORKING-METHOD.md`, and `docs/NO-DATA-LOSS-RULES.md`. · **Set up:** 2026-12-04

---

## 1. Before you touch anything

1. Read `HANDOFF.md` first — then check its date against the newest commits on `main`. As of 2026-12-04 it **lags** `main` (it predates PRs #11/#12); queue item 2 in `WORK_QUEUE.md` fixes it. Until then, trust the commit list over the handoff where they disagree, and say so in your report.
2. Read `AGENTS.md` and `WORKING-METHOD.md`.
3. Read `WORKSHOP.md` and claim your work on `BOARD.md` — one row, before your first edit.
4. Take the job from `WORK_QUEUE.md` (top unblocked item) or the job the boss named. Resume from the stated next step — never restart, never re-derive finished work.
5. Check the tree you are standing on: recent commits on your area, open PRs that touch it, and that your checkout is complete.
6. **Patch-pile rule:** before touching game code, read the `patch_*.cjs` scripts for that area. Do not add a new patch blind, and do not re-run an old one blind — nobody yet knows which are already applied (queue item 5).

## 2. The shape of every job

**Feature branch + PR for everything.** Never push to `main` directly. The repo's own rule (`HANDOFF.md` §4): "Branch → PR → merge, always. Never push to main directly. Add-only, zero-conflict PRs, no force pushes."

1. **Branch** from current `main`. Name it for the job.
2. **Build in small, finished steps.** Land work in the repo as it completes — no temp storage, nothing left only in a scratch folder (the no-temp-storage law, `HANDOFF.md` §4).
3. **Fix in the real code.** A change lands in `src/` / `server.ts` where it belongs. A `patch_*.cjs` script is a last resort, and the PR must say why (see `PIPELINES.md` §3).
4. **Run the gates that exist** (see `PIPELINES.md` §2): `npm run lint` (type check) and `npm run build`, then boot the game and look at it. There is no test script and no build CI today — do not claim either one ran.
5. **Open the PR** with: what changed, what was searched/used that already existed (the PULL-IN-FIRST LAW — the PR must say what was searched), the gate results, and proof for anything visual (screenshots you actually looked at).
6. **Merge it yourself when — and only when — all of these are true:** GitHub says the PR merges cleanly, CI is green (today: the no-deletion guard), the deletion list is empty (or the boss added the `approved-deletion` label), and the local build passes. A red, conflicting, or lossy PR stays open with a comment naming the blocker.
7. **After merge:** close your `BOARD.md` claim with the state you left, and update `HANDOFF.md` in the same PR if the state of the game changed.

## 3. Secrets and safety checks before every push

- **Run gitleaks before every push** where you can. Note honestly: there is no gitleaks config or workflow in this repo today — the scan is a local step the agent runs and reports, not a CI gate. If you cannot run it, say so in the PR instead of claiming it was run.
- **Credentials never get committed.** `.env` is not committed; only `.env.example` (placeholders) is. An agent never writes a secret value into a file, a doc, a PR, or a chat report. Names of keys may be written; values may not. This repo is **public** — anything committed is world-readable, forever. That makes the check here stricter, not looser.
- **Deletion check before every commit and every merge.** Read `git status` and the diff stat. Every deleted file must be one your task meant to delete. A deletion you cannot explain is a hard stop: do not commit, do not push, report what you found. (Anti-Clobber Laws, `AGENTS.md` — written after a 54,456-file wipe in a sister repo. The `no-deletion-guard` workflow enforces the same rule on PRs.)
- **Never delete game files.** Game files and archives come off local disk only after 100% hash/size-verified storage on GitHub OR TeraBox, retrievability proven, and the deletion logged (`HANDOFF.md` §4).

## 4. Tree and history discipline

- **Own the tree.** Never commit from a working tree you did not fully populate or verify. Before committing, check the file count against the branch you started from (your own changes aside). A tree missing files you did not delete is damaged — do not sweep it into history.
- **No sparse-commit.** Never commit or push from a sparse or partial checkout.
- **No history rewriting.** No force-push, no rebase/amend of pushed work, no branch or asset deletion without a backup and the boss's approval (`docs/NO-DATA-LOSS-RULES.md`).
- **Conflicts: keep both sides.** If keeping both sides is impossible, stop and name the conflict — do not pick a winner silently.
- **Checkpoint-and-save law:** the repo is the save; resume, never restart (`HANDOFF.md` §4).

## 5. How to report to the boss

- **Plain, simple words.** The boss is an artist and a creative, not a developer. Lead with what he can see: what changed in the game, what to open, what happens next.
- **Proof, not process.** "Done" means there is evidence: a PR link, gate output, a screenshot actually viewed. Never claim a visual result you did not look at — the boss's standard is proof on screen.
- **Failures first and honestly.** Name the exact blocker, the exact error, and the one step that unblocks it.
- **Log your workflow.** What you did, the tools and settings, and the file paths — in your PR. The next agent resumes from your log, not from zero.
