---
name: opencode-delegate
description: Delegate work to the OpenCode CLI (`opencode run`) and verify the result. Use this skill whenever the user asks to "use opencode to...", "have opencode do...", "สั่ง opencode", "ใช้ opencode ทำ...", "ให้ opencode ช่วย...", "ฝาก opencode", or wants an agent to hand a coding/task prompt to OpenCode CLI, run it, inspect what changed, run checks, and report back. Also use when the user asks to monitor/review/fix based on OpenCode CLI output, even if they don't say "delegate" explicitly.
---

# OpenCode Delegate

Delegate a task to the local OpenCode CLI, then verify the outcome before reporting it as done.

This skill is for driving `opencode` from the terminal (not for answering OpenCode product questions; use the `opencode` skill for that).

## Defaults (use unless the user overrides)

- Scope: general work in the current repo (edit/create files, refactor, run commands as needed for the task).
- Execution: one-shot `opencode run` per task.
- Verification: summarize OpenCode's result + inspect changed files / `git diff` + run user-specified checks.
- Fix loop: if checks fail, send a follow-up fix request to OpenCode, max **2** fix rounds.
- Done when: requested work is completed and the specified checks pass (or the user confirms there are no checks).
- Safety: do **not** pass `--auto` automatically. Only use `--auto` if the user explicitly approves it for this run.

## Step 1 — Collect requirements (one message)

Ask one message that gathers everything missing. Do not drip-feed questions. If the user already provided some items, only ask for the gaps.

Ask for:
- **Goal**: what OpenCode should do (clear deliverable).
- **Scope / files**: where to work, which files/areas are in scope; what must NOT be touched.
- **Constraints**: tech/style constraints, time/risk limits, anything to avoid.
- **Acceptance criteria**: how we know it's done.
- **Checks to run**: exact commands (test/lint/build/typecheck/etc.). If none, say "no checks".
- **OpenCode options** (optional): `--model provider/model[#variant]`, `--agent`, `--file <path>` attachments, session to continue. Only use if the user specifies.
- **Permission mode**: confirm whether `--auto` is allowed for this run (default: no).

If the user says "use defaults" / "ใช้ค่าเริ่มต้น", apply the defaults above and ask only for the missing goal/scope/checks.

## Step 2 — Summarize plan, then run

Before running, post a short plan (bullets):
- task you will send to OpenCode
- working directory
- checks you will run
- fix-round limit (2)
- whether `--auto` is allowed

Then run unless the user asked to review the plan first.

## Step 3 — Run OpenCode CLI

Use the shell. Prefer a one-shot run from the target working directory:

```bash
opencode run --format json " <TASK PROMPT> "
```

Rules:
- Run in the correct directory (set shell `workdir`; do not `cd && ...` chains unless necessary).
- Build a clear task prompt that includes: goal, scope, constraints, acceptance criteria, and "do not touch out-of-scope files".
- Add `--model ...` / `--agent ...` / `--file ...` only when the user asked for them.
- Add `--auto` only with explicit user approval for this run.
- Prefer `--format json` so the result is machine-readable; if JSON is noisy, also capture a plain-text run (`--format default`) for the summary.
- Keep the prompt faithful to the user's request; do not add unrelated work.

Session/fix-loop handling:
- First run is one-shot.
- If a fix round is needed, continue the same OpenCode session when possible (`opencode run --format json --session <sessionID> "..."` or `--continue` if it is clearly the same session). If you cannot determine the session ID, start a new `opencode run` that includes the failure output and the original goal.

Capture the command you ran and the exit code.

## Step 4 — Verify the result

Do verification after every OpenCode run (including fix rounds):

1. **Summarize**: what OpenCode reported it did, and whether the command succeeded.
2. **Inspect changes**:
   - `git status --short`
   - `git diff --stat`
   - `git diff` (or targeted file reads) for relevant files; note any out-of-scope/unexpected changes.
3. **Run checks** the user specified (tests/lint/build/etc.). Run them exactly as requested. Capture pass/fail and the key error output.
4. **Evaluate acceptance criteria** against the goal.

If there are no user-specified checks, say so explicitly and rely on diff/inspection + acceptance criteria.

## Step 5 — Fix loop (max 2 rounds)

If verification fails (check failure, missing acceptance criteria, or wrong/out-of-scope changes):

- Do not declare done.
- Prepare a focused follow-up prompt containing: what failed, the key error/output, what must be fixed, and what must not be changed.
- Re-run OpenCode (prefer same session). Max **2** fix rounds total.
- Re-run verification after each fix round.

Stop early and report to the user if:
- fixes are not converging after 2 rounds;
- the failure needs a user decision (missing secret, ambiguous requirement, risky change);
- OpenCode requires permissions/interactive auth that cannot be completed safely from here.

## Step 6 — Report

Report clearly and compactly:
- **Status**: done / blocked / needs user decision.
- **What was done**: bullet summary.
- **OpenCode runs**: commands used (redact secrets), session used/continued, fix rounds used.
- **Changes**: files changed + brief diff summary; flag any out-of-scope changes.
- **Checks**: each command, pass/fail, key output if failed.
- **Remaining risks / next step** (if any).

## Safety / boundaries

- Never use `--auto` without explicit user approval.
- Never expose secrets/tokens in commands or reports; redact if they appear in output.
- Do not widen scope beyond the user's request. If you notice out-of-scope changes from OpenCode, call them out and ask before reverting/keeping.
- Do not invent test results. If a check was not run, say it was not run.
- For destructive actions (deleting files, resetting git, force operations), ask before running unless the user explicitly requested that exact action.
