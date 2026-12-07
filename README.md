# Agentic Engineering Workflow Template

A harness-neutral, contract-driven project template for **Research → Architecture → Taskification → Autonomous Build → Independent Verification → Human Merge**.

## Architecture Overview

```text
[1. Research] ──► [2. Plan & ADR] ──► [3. Task Packet] ──► [4. Builder] ──► [5. Verifier] ──► [6. Human Merge]
   (Evidence)        (Design)          (Scope Lock)        (Code+Test)       (Raw Proof)       (Final Gate)
```

## Directory Layout

- `AGENTS.md` / `CLAUDE.md` / `opencode.json` — Harness-neutral entrypoints & permissions.
- `VERIFY.md` — Pinned toolchain, exact verification commands, and Milestone Gate map.
- `docs/project/` — Governance contracts, `agent-state.md`, `invariant-cheatsheet.md`, `clean-code-rules.md`, `task-packet-template.md`, and ownership/requirements registries.
- `.opencode/agents/` — Role definitions (`lead`, `architect`, `research`, `verifier`, `security`).
- `.opencode/commands/` — Slash command workflows (`/plan`, `/task`, `/research`, `/verify`, `/handoff`, `/refactor`).
- `.opencode/skills/` — Reusable protocol skills (`task-protocol`, `invariants`, `milestone-gate`, `verify`, `handoff`).
- `.handoff/` — Active plans, labelled research briefs, isolated task packets, and session handoff logs.

## Quick Start

1. Customize `docs/project/invariant-cheatsheet.md` with your project's non-negotiable constraints.
2. Customize `VERIFY.md` with your language/stack test & lint commands.
3. Update `docs/project/agent-state.md` (`base_commit`, `project`, `phase`).
4. Run `/research` before designing anything involving external claims, `/plan` to create ADRs, `/task` to generate a scope-locked task packet, and `/verify` before merging.
