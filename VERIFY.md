# Verification Guide

## Purpose

This document defines reproducible engineering verification commands, expected outputs, and milestone gates. No task or milestone may be claimed complete without raw terminal output from these checks.

## Pinned Toolchain

Customize this section for your project stack:
- Runtime / Package Manager: e.g. Python `>=3.12` (`uv`), Node `>=20` (`pnpm`), Go `1.22+`, Rust stable
- Test Runner: e.g. `pytest`, `vitest`, `go test`, `cargo test`
- Linter & Typecheck: e.g. `ruff`, `pyright`, `eslint`, `tsc`, `go vet`, `clippy`

## Exact Commands

```powershell
# Replace/extend with your project's actual verification commands:
git diff --check
# uv run pytest tests/ -q
# uv run ruff check .
# uv run ruff format --check .
# uv run pyright
```

## Expected Outputs

| Check | Expected |
| :--- | :--- |
| Git hygiene | `git diff --check` exits 0 |
| Unit & integration tests | 100% passing, 0 skipped assertions |
| Linter & formatter | 0 errors, 0 warnings |
| Typecheck | 0 errors |

## Gate Map

| Gate | Status | Evidence Required |
| :--- | :--- | :--- |
| `GATE-ARCH` | `IN_PROGRESS` | Approved ADR + module boundaries |
| `GATE-MVP` | `QUEUED` | Core tests + clean code checks passing |
| `GATE-SECURITY` | `QUEUED` | Secrets scan + boundary validation audit |
| `GATE-RELEASE` | `QUEUED` | Full verification ladder + human sign-off |

## Determinism & Evidence Rules

- Golden/regression tests must be deterministic (fixed seeds, no flaky external network calls).
- Raw command outputs must be attached verbatim to PRs or report-backs.
