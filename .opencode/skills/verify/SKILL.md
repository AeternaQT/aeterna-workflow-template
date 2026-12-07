---
name: verify
description: Runs deterministic test suites, linters, typecheckers, and scope audits per VERIFY.md.
compatibility: universal
---

# Verify Skill

## Procedure
1. Verify `git diff --stat` contains ONLY `allowed_paths`.
2. Run `git diff --check` (zero whitespace/conflict errors).
3. Execute all `acceptance_commands` in the active task packet and `VERIFY.md`.
4. Verify clean code rules (`docs/project/clean-code-rules.md`): `< 50` lines/fn, nesting `<= 4`, zero silent error swallowing.
5. Attach verbatim raw command output; never summarize or fabricate pass counts.
