---
name: step
description: "Do one production-readiness step from any stage, by name or number, for example \"rate limiting\" or 24. Checks what it needs first, then makes the change safely."
argument-hint: "<step name or number>"
disable-model-invocation: true
---
# One step

Step asked for: `$ARGUMENTS`

## Before you start

1. Read [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) and follow them for the whole session.
2. Read the codebase as [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) says. Give the user a short stack summary.
3. If `PRODUCTION_READINESS.md` exists at the repo root, read it.
4. Find the step in [checklist.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/checklist.md) by number or by closest name. If nothing was given or it matches more than one step, show the matching step names and ask which one.

## Do the step

1. Check whether it applies (its "Applies to" line). If it's N/A for this app, say why and stop.
2. Check its "Needs first" steps. If any isn't done, say so and ask whether to do that first or go ahead anyway.
3. Report what already exists for this step, with file paths: Done, Partial or Missing.
4. If it isn't Done: say the plan, list new dependencies and any big change, and wait for a yes where the guardrails ask for one. Then make small changes, show the diff, run the existing tests, linter and type checker, and explain how to test it.
5. If the step is one of the preflight tests (Quick load test, Mobile speed test, Secrets scan), run it as [the preflight instructions](${CLAUDE_SKILL_DIR}/../preflight/SKILL.md) say instead.
6. Say plainly whether its "Done when" line is now true.
7. Offer to record it in `PRODUCTION_READINESS.md`, and write that only on a yes.

Never commit, push or deploy unless the user asks.
