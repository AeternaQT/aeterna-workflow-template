---
name: handoff
description: Captures session state, completed work, blockers, and next actions into .handoff/latest.md.
compatibility: universal
---

# Handoff Skill

## Procedure
1. Read `docs/project/agent-state.md` and `.handoff/latest.md`.
2. Summarize:
   - What changed (commits, PRs, closed tasks).
   - Current gate statuses.
   - Open blockers, `NEEDS_DECISION` items, and risks.
   - Exact `next_action` for the next session.
3. Write the updated summary to `.handoff/latest.md` without inventing unverified claims.
