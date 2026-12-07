---
state_version: 1
updated_utc: "2026-12-07"
project: "Project Name"
phase: "P0 Foundation"
mode: "PLANNING_ONLY"
active_role: "lead"
audit_protocol: "AUDIT_BY_EXCEPTION"
verification_protocol: "BUILDER_SELF_VERIFY_FIRST"
active_task: null
task_packet: null
branch: "main"
base_ref: "main"
base_commit: "HEAD"
allowed_paths: []
gate_status:
  GATE-ARCH: "IN_PROGRESS"
  GATE-MVP: "QUEUED"
  GATE-SECURITY: "QUEUED"
  GATE-RELEASE: "QUEUED"
next_action: "Define project invariants in invariant-cheatsheet.md, finalize ADR-001, and author TASK-001 before enabling builder writes."
---

# Agent State

## 1. What This Is
Living state file for agentic orchestration. `active_task: null` means the repository is in **read-only / planning / research mode** — no production code edits are permitted.

## 2. Read Map
- `docs/project/invariant-cheatsheet.md` -> non-negotiable numeric, security, and architectural limits
- `docs/project/agent-contract.md` -> hard constraints, traceability, and output envelope
- `docs/project/AUTONOMOUS_BUILDER.md` -> builder execution protocol
- `.handoff/tasks/TASK-INDEX.md` -> index of all task packets
- `.handoff/plans/PLAN-REGISTER.md` -> architectural plans and decisions

## 3. Boot Sequence
1. Read `AGENTS.md` and this file.
2. If `active_task` is not `null`, read `task_packet`.
3. Read `docs/project/invariant-cheatsheet.md`.
4. Do NOT read the entire repo; use the Read Map above.
5. Verify `git merge-base --is-ancestor <base_commit> HEAD`; if it fails, report `BLOCKED`.
6. Touch ONLY `allowed_paths`; run acceptance commands; output standard envelope; stop after PR/report-back.

## 4. Guardrails
- Never commit secrets, tokens, or `.env` files.
- Never run `gh pr merge` or `git merge` autonomously.
- Never fabricate test results, benchmarks, or citations.

## 5. Stop Conditions
- `active_task` is `null`: do NOT write code.
- `allowed_paths` is empty: read-only audit/research only.
- `base_commit` is not an ancestor of `HEAD`: report `BLOCKED`.
- Required file is outside `allowed_paths`: stop and report `NEEDS_DECISION`.
- Required gate is not `PASSED`: report `BLOCKED`.
- Conflicting docs or unverifiable claims: report `NEEDS_DECISION`.
