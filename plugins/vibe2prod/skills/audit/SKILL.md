---
name: audit
description: "Read-only production-readiness audit of this repo: detect the stack, judge all 86 steps of the guide as Done, Partial, Missing, N/A or Unknown with evidence, score each stage, and list the next 10 actions in order. Changes nothing."
argument-hint: "[stage name] [--save]"
disable-model-invocation: true
---
# Production-readiness audit

This command only reads. Don't edit any file, install anything or run anything that changes state. Running the existing test suite or linter is fine if the user agrees.

Arguments: `$ARGUMENTS` (optional: a stage name such as `secure` to audit one stage, and `--save` to offer saving the report)

## Steps

1. Read [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) and detect the stack. Give a short stack summary.
2. Read [checklist.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/checklist.md). For every step (or every step in the named stage), judge its status with one line of evidence. To keep context small, you may hand one or two stages at a time to the `vibe2prod:readiness-auditor` agent and combine its tables.
3. Report:
   - **Score per stage:** Done out of the steps that apply (N/A steps don't count).
   - **Before launch gaps:** steps with priority Before launch that apply and aren't Done.
   - **Table per stage:** number, step, priority, status, evidence.
   - **Next 10 actions:** Missing or Partial steps, ordered by Start here first, then Before launch, then Soon after launch, then When you grow, keeping each step after what it needs first. For each, name the command that does it (for example `/vibe2prod:step rate limiting`).
   - **Unknown:** what the user must check outside the repo (hosting backups, provider dashboards, DNS, email records, secrets in CI).
   - **Preflight:** say that `/vibe2prod:preflight` runs the load, speed and secrets tests, which this audit doesn't run.
4. If `--save` was given, offer to write the report to `PRODUCTION_READINESS.md`. Ask before overwriting an existing file.
