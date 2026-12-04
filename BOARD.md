# BOARD — who is working on what in M-Hero-Simulator- right now

**Repo:** `mhvnsnt/M-Hero-Simulator-` (public) · **Purpose:** the claim board. It stops two agents editing the same files at the same time without knowing it. · **Set up:** 2026-12-04

---

## The rules

1. **Look before you start.** Read Active Claims below, the recent commits on your area, and the open PR list.
2. **Claim before you edit.** One row: today's date, your agent/session name, the exact files or area, one plain sentence on what you are doing.
3. **Branch → PR → merge.** Never push work-in-progress to `main`.
4. **Close your claim when you stop**, finished or not, and say the state you left (checks green/red, PR number, what is still open). A stale claim older than a day with no commits is free for the next agent to take over — note the takeover in the row.
5. **Deletions are named, never silent.** The `no-deletion-guard` workflow fails any PR that deletes files unless the boss adds the `approved-deletion` label. Full text: Anti-Clobber Laws in `AGENTS.md`, `docs/NO-DATA-LOSS-RULES.md`.
6. **No sparse or partial checkouts for commits.** A commit from a tree that cannot see the whole repo silently deletes what it cannot see.
7. **Do not touch another lane's work.** If it blocks you, say so here and in your report.
8. **Patch-pile rule for this repo:** do not add a new `patch_*.cjs` without reading the ones it would touch, and do not edit `temp_server.ts` / `server.ts` until queue item 5 decides which one is live.

## Active claims

| Date | Agent | Files / area | Doing what | State left behind |
| --- | --- | --- | --- | --- |
| 2026-12-04 | Muse (boss's session, side chat) | Docs only: `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` (new, repo root) | Setting up the workshop/studio document set, matched to the repo's real state | Game files untouched; no deletions |

## Standing ownership (until triage says otherwise)

| Area | State | Note |
| --- | --- | --- |
| Docs PRs #9 (sourcing) and #10 (pre-made parts first) | **Unclaimed — boss's decision** | Both open since 2026-11-19/20, both based on the old 2026-10-27 commit, so both need a freshness/conflict check before any merge. See `WORK_QUEUE.md` item 1 |
| The patch pile (~40 `patch_*.cjs`, 6 `fix_*.cjs` at root) | Unclaimed — needs an indexing owner | Queue item 5. Nobody adds a new patch until the index exists |
| Issues | None | 0 open issues were found on 2026-12-04. Anything new gets filed as an issue with acceptance terms, not left in chat |

## Recently closed

| Date | Agent | What happened |
| --- | --- | --- |
| 2026-11-27 | mhvnsnt (PR #12) | PULL-IN-FIRST LAW added to agent docs — current `main` head `19c3b61a…` |
| 2026-11-22 | mhvnsnt (PR #11) | `HANDOFF.md` pickup doc landed |
| 2026-10-27 | mhvnsnt | Working-method statement added |
| 2026-10-10 | mhvnsnt / Muse lanes (PR #2) | Phase B: character-customization suite ported — the last code work on `main` |
