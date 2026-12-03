# 05 IT · Integration Testing Rules

## Pre-Check

- Read `execution.json` → `it`:
  - If `readiness == "pending"`: mark `BLOCKED` and ask the user to supply `gaps`; never auto-skip.
  - If both `command` and `guide` are empty: auto-`SKIPPED` (keep task-creation zero-duration row); disclose in Review.
  - Otherwise: run `python3 .wally/scripts/sop_context.py --checkpoint it` and execute all IT cases planned in `02-plan.md`. Missing tools, environment, permissions, or failures stay `BLOCKED` until the user explicitly allows a skip; do not relabel that as unconfigured.
  - After an explicit user skip (for example "skip these two steps"), rewrite `BLOCKED` to `[SKIPPED: user authorized; not verified]`, check Progress, and record the authorization plus unverified scope. That is not a pass. Without that authorization, keep `BLOCKED`.

## Quality Gates

- Ensure data isolation, auth, and cleanup; verify per-case actual results, execution/env errors, console errors, and HTTP 5xx (not just exit code).
- Disclose skipped cases, uncovered boundaries, and residual risks.
- For configured bug/performance tasks, run post-fix verification B under equivalent conditions (multi-run stats for performance); cannot enter `06 Commit` without valid A and passing B.

## Knowledge Base

- Read IT guides and contract docs; write back runtime/API fact changes and re-evaluate Docs impact after any code fix.

## Custom Extensions

- Put project-level IT standards in `./standard.md`, extra rules in `./*.md`, and optional stage skills in `./skills/`.
