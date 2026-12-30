# Instructions for AI agents (AGENTS.md: the same as CLAUDE.md)

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing anything, and follow its **Rules** in every task. The ones
agents most often miss:

- **Show what changed.** Every change a player can see or feel needs BEFORE / AFTER screenshots or a short video
  (captions burned into the images, BEFORE left or top), hosted in the wiki repository's `images/<issue>/` and
  embedded in the issue, the pull request and the wiki entry. The required `evidence` check fails a pull request
  that changes code unless its description embeds them, or says `No visible change: <why>` when nothing a player can
  see or feel changes (use the pull request template's "Before / after" section).
- **Test runs never touch a player's own files:** scratch `HOME` and `XDG_*` folders (or `GTASA_USER_DIR`), input
  devices hidden. Keep `XDG_RUNTIME_DIR` short if you set it (Unix socket paths stop at 108 characters).
- **Sources:** only the Android decompilation and its IDA database for code; SilentPatch SA for fixes, credited. No
  other GTA decompilation, reimplementation or mod.
- **Every platform builds** (`gates`), each piece of work adds a `docs/journal/` entry, and fixes go on the wiki's
  Fixes / Port fixes pages.

## Adaptive working agreement (latest user direction, persistent)

- **Iterative / adaptive development.** After every probe, campaign or failure, inspect the real evidence, fix the root cause, and turn repeated patterns into reusable toolkit commands, helpers, campaigns or docs. Do not repeat the same manual thinking; keep a running log of fixes, learnings, suspects and timeboxes.
- **Never start hours-long or unbounded jobs.** Every command, probe and background job must have a short bounded timeout and cleanup. No stale game, server or background process may remain. If a problem resists focused attempts or its timebox expires, log it clearly, switch to another task and revisit later.
- **No single-job blocking.** Decompose work into independent tasks and run multiple lanes/instances in parallel (up to the user's current instance allowance, currently 12 while the user is not playing), diversifying areas/tasks. A lane failure must not halt other lanes; collect per-lane evidence and timeouts.
- **Push to Git early and often.** Commit and push each verified slice before context grows or compaction can happen; never rely on conversation memory. Use the required attribution sentence on every commit and PR, and run the required builds/checks before each commit.
- **Keep docs and logs current during work.** Record evidence paths, root causes, fixes, remaining gaps and next adaptive steps in project docs/logs so a fresh session can resume without repeating work.
- **Verify with real runs.** Quote actual check output; mark anything not directly observed as unverified and name what would prove it. Never touch the user's original game folder or saves; tests use isolated test directories and restore configs.
- **Protect and clean the environment.** Kill launched processes in `finally`; after a batch, `tasklist` must match only the still-active tasks (normally zero), respecting the user's instance limit and memory.
- **Keep a living adaptive roadmap.** Update priorities when new failures or discoveries appear instead of sticking to a stale linear plan.
- **Timeout units and hard cap (incident 2026-12-31).** Tool/bash timeouts are in **seconds** in this environment; a number like `180000` means ~50 hours. Never pass large raw numbers. Cap ordinary commands at 120 s (maximum 180 s), streamed/parallel jobs at <=5 minutes with per-lane timeouts, and verify no child processes remain. An accidental hours-long timeout is an incident: kill/verify children, log it, and fix the helper.
- **Successor-goal survival rule.** When the current objective list is complete, do not stop: run a fresh inventory for overlooked GTA SA/sa_modern/SA:COOP mechanics and create a new successor goal before closure so work survives chat compaction and continues beyond one list. Keep evidence/roadmap continuously in persistent docs/logs.

