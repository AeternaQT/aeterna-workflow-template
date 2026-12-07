# TASK-000: Example Scope-Locked Task Packet

metadata:
  task_id: TASK-000
  protocol: task-protocol
  protocol_version: "2.0.0"
  tier: B
  target_milestone: M1
  target_branch: feat/m1-example
  base_commit: <commit_hash>
  status: TEMPLATE

---

## 1. Scope (`allowed_paths`)
- `src/core/example.py`
- `tests/core/test_example.py`

## 2. Forbidden Scope
- Any file outside Section 1.
- `.env`, secrets, `git merge`, `gh pr merge`.

## 3. Requirements
1. Implement pure, deterministic helper function with explicit type hints.
2. Add unit + edge-case tests in `tests/core/test_example.py`.

## 4. Acceptance Commands
```powershell
git merge-base --is-ancestor <commit_hash> HEAD
git diff --check
git status --porcelain=v1
```

## 5. Report-Back
Attach modified files, `skills_loaded` / `fallback_docs_read`, verbatim raw command outputs, and STOP without merging.
