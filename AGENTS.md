# Agent Entrypoint

This document is the harness-neutral entrypoint for any agentic CLI (Claude Code, Codex CLI, OpenCode, Antigravity CLI, or generic).

## Mandatory Reading Order

1. `docs/project/agent-state.md`
2. `docs/project/invariant-cheatsheet.md`
3. `docs/project/REPO_BOUNDARY.md`
4. `docs/project/AUTONOMOUS_BUILDER.md`
5. The `task_packet` referenced in `agent-state.md`, if `active_task` is not `null`

Do NOT read the entire repository upfront. Do NOT invent context not present in the sources above. Read `docs/project/agent-contract.md` before final envelope output or gate/security work.

## Working Rules

- If `active_task` is `null`, do NOT write or edit production code; perform read-only audit, research, or stop.
- Before starting any implementation, verify `base_commit` is an ancestor of `HEAD` (`git merge-base --is-ancestor <base_commit> HEAD`); if it fails, report `BLOCKED`.
- Touch ONLY `allowed_paths` declared in the active task packet.
- Run all `acceptance_commands` from the task packet and attach verbatim raw output.
- For builder tasks, follow `docs/project/AUTONOMOUS_BUILDER.md` and the canonical `task-protocol`. If your harness supports a skill system, load the available skills; otherwise read the fallback docs and declare `fallback_docs_read` + `builder_harness`.
- Output MUST use the standard envelope in `docs/project/agent-contract.md §7`.
- Strictly FORBIDDEN: `gh pr merge`, `git merge`, auto-merge APIs, committing secrets, or touching production credentials.
- Stop after creating the PR / report-back. Merging is performed ONLY by the human operator.
- If context conflicts or required gates are not `PASSED`, report `NEEDS_DECISION` or `BLOCKED`—never guess.
