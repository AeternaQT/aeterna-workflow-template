# Universal Agent Contract

This document defines mandatory hard constraints for all AI agents and subagents. Any output violating this contract is automatically `BLOCKED`.

---

## 1. Context Gate

1. Before producing analysis or decisions, agents MUST read:
   - `AGENTS.md`
   - `docs/project/agent-state.md`
   - `docs/project/invariant-cheatsheet.md`
   - Module-specific `REQUIRED CONTEXT`
2. Every final response MUST begin with `context_manifest` listing files/sections read and why.
3. If required documents are missing or anomalous, do NOT guess—set `status: BLOCKED` and list questions in `open_questions`.

### 1.1 Universal Capability & Skill Binding (Harness-Agnostic)
1. Applies to any agentic CLI: Claude Code, Codex CLI, DeepSeek harness, Antigravity CLI, OpenCode, or generic.
2. Canonical task protocol is `task-protocol`.
3. If your harness supports skills, load required skills on Turn 1 (`task-protocol`, `invariants`, `milestone-gate`, `verify`, `handoff`).
4. If your harness does NOT support skills, read the equivalent `.opencode/skills/*/SKILL.md` and `docs/project/` files as plain text.
5. Every builder report MUST declare:
   ```yaml
   skills_loaded: [...]
   fallback_docs_read: [...]
   builder_harness: claude-code | codex-cli | deepseek-harness | antigravity-cli | opencode | generic
   ```
6. Never claim to have loaded a skill unavailable in your harness. Omitting this declaration marks the output `BLOCKED`.

---

## 2. Evidence Rule & No-Guessing

1. Zero unsubstantiated claims.
2. Every technical finding or recommendation MUST cite:
   - `file_path:line_number`, OR
   - Document section (`architecture.md §3.3`), OR
   - Verbatim terminal command output.
3. If two documents contradict each other, do NOT pick one silently—record in `contradictions` and set `status: NEEDS_DECISION`.

---

## 3. Completeness Sweep & Traceability

1. Every work item MUST carry traceability IDs:
   - `REQ-<DOMAIN>-<NUM>`
   - `TASK-<MILESTONE>-<NUM>`
   - `TEST-<MODULE>-<NUM>`
   - `GATE-<MILESTONE>`
   - `ADR-<NUM>`
2. Every requirement in scope must have a disposition: `COVERED`, `DEFERRED` (with rationale), or `REJECTED` (with rationale).

---

## 4. Code Ownership & Single Responsibility

1. Every file, function, and module must have a single clear responsibility.
2. No orphan code: register every new file in `docs/project/code-ownership.md`.
3. No dead code, unused imports, or premature abstractions.

---

## 5. Clean Code Gate & Numeric Limits

- **Max Function Length**: 50 lines.
- **File Length**: Typically 200–400 lines, hard max 800 lines.
- **Max Nesting Depth**: 4 levels.
- **Immutability**: Prefer immutable data structures by default.
- **Error Handling**: Zero silent error swallowing (`except: pass`, production `.unwrap()`, `_ = err`).
- **Linter/Typecheck**: 100% pass with zero warnings/errors.

---

## 6. Refactor Safety & Side-Effect Ban

1. **Behavior-Preserving**: Refactoring must not alter external behavior.
2. **Characterization Tests First**: Lock existing behavior with tests before refactoring.
3. **Commit Separation**: Never mix `refactor:` and `feat:` in the same commit.
4. **Side-Effect Ban**: Never alter public APIs, DB schemas, config formats, or log formats outside task scope without explicit declaration.

### 6.1 Absolute Merge Automation Ban
1. `gh pr merge`, `git merge`, or auto-merge APIs are **STRICTLY FORBIDDEN** for all agents and builders.
2. `verifier` only issues recommendations: `MERGE_READY` or `CHANGES_REQUESTED`.
3. Only the **human operator** may merge PRs.

### 6.2 Verification Ladder
1. **Builder Self-Verification**: Run all acceptance commands, lint, typecheck, and tests; attach `Verification Audit Report` + verbatim raw output.
2. **Lead Evidence Review**: Lead reviews completeness and consistency of self-verification.
3. **Independent Verifier by Exception**: Mandatory for Tier A / gates, security/financial/risk changes, contradictions, incomplete evidence, or operator request.
4. Human approval gate cannot be bypassed by any agent or skill.

---

## 7. Standard Output Envelope

All agents and subagents must structure final responses using this schema:

```yaml
envelope:
  status: READY | BLOCKED | NEEDS_DECISION
  role: <role>
  milestone: M<1-N>
  tier: A | B | C

context_manifest:
  - file: "docs/project/agent-state.md"
    sections: ["frontmatter", "§3"]
    reason: "Verify active task and base commit"

findings:
  - id: FIND-001
    severity: P0 | P1 | P2 | P3
    claim: "Technical finding description"
    evidence: "file:line or command output"
    impact: "Impact on system/security/correctness"

decisions:
  - id: ADR-00X
    decision: "Technical decision made"
    rationale: "First-principles rationale"
    alternatives: ["Alternative A (rejected because X)"]

contradictions: []
open_questions: []
coverage_sweep: []

side_effects:
  public_api: "UNCHANGED"
  database_schema: "UNCHANGED"
  runtime_config: "UNCHANGED"
  logging_format: "UNCHANGED"

next_action: "Concrete next step"
```
