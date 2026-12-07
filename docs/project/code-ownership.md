# Code Ownership Registry

Every new source file MUST be registered here with a single responsible owner and Safety Tier (`A` = High/Critical, `B` = Medium, `C` = Low/Utility). Orphan files are forbidden.

| Path / Module | Responsibility | Owner | Tier |
| :--- | :--- | :--- | :---: |
| `AGENTS.md` | Harness-neutral agent entrypoint | `lead` | A |
| `docs/project/agent-state.md` | Live orchestration state | `lead` | A |
| `docs/project/invariant-cheatsheet.md` | Non-negotiable system invariants | `architect` | A |
| `VERIFY.md` | Verification commands & gate map | `verifier` | A |
