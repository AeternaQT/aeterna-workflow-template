# Claude Code Entry

This file is a pointer. The authoritative project contract is `AGENTS.md`.

Before doing any work, read in this order:

1. `AGENTS.md`
2. `docs/project/agent-state.md`
3. `docs/project/invariant-cheatsheet.md`
4. `docs/project/REPO_BOUNDARY.md`
5. `docs/project/AUTONOMOUS_BUILDER.md`
6. The task packet named in `agent-state.md`, if `active_task` is not `null`

If `active_task` is `null`, do not write code. Perform read-only audit or stop.

For builder tasks, follow `docs/project/AUTONOMOUS_BUILDER.md` and the canonical `task-protocol`. If the skill system is supported, load the available project skills; otherwise read the fallback docs and report `fallback_docs_read` plus `builder_harness: claude-code`.

Hard rules: respect `allowed_paths`, run all acceptance commands, attach raw output, never call `gh pr merge`, never write secrets, and stop after creating the PR.
