---
name: launch
description: "Stage 12, Launch. Audit this repo for launch: quick load, speed and secrets tests, legal and privacy pages, email deliverability, analytics, then work through the 6 steps one at a time in dependency order."
argument-hint: "[step name or number] [--plan] [--before-launch]"
disable-model-invocation: true
---
# Stage 12: Launch

Launch is more than flipping a switch. Three quick tests show how the app holds up with 100 users, how fast it is on a cheap phone and whether any key leaked into git. Users need legal basics, emails that arrive, and you need a way to see if the launch worked. Use the one-page launch checklist.

Run this stage of the Vibe2Prod guide on this repository.

## Before you start

1. Read [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) and follow them for the whole session.
2. Read the codebase as [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) says. Give the user a short stack summary.
3. If `PRODUCTION_READINESS.md` exists at the repo root, read it.
4. Read [steps.md](${CLAUDE_SKILL_DIR}/steps.md). It lists this stage's 6 steps in the order to do them:

   1. Quick load test (#76, Before launch)
   2. Mobile speed test (#77, Before launch)
   3. Secrets scan (#78, Before launch)
   4. Legal and privacy pages (#79, Before launch)
   5. Email deliverability (#80, Before launch)
   6. Product analytics (#81, Soon after launch)

The first three steps are tests. Run them as `/vibe2prod:preflight` says: read [its instructions](${CLAUDE_SKILL_DIR}/../preflight/SKILL.md) and follow them for those steps.

## Work through the steps

Arguments: `$ARGUMENTS`

- If the arguments name a step (by name or number), do only that step.
- If the arguments include `--plan`, stop after the status table and the proposed order. Change nothing.
- If the arguments include `--before-launch`, work only on steps whose priority is Before launch.

Otherwise:

1. **Status table.** For each step in steps.md, in the order listed, give: number, step, priority, status (Done, Partial, Missing, N/A, Unknown) and one line of evidence with a file path. Change nothing yet.
2. **Cross-stage needs.** If a step's "Needs first" names a step from another stage that isn't Done, say so. Offer to do that one first, or to skip the step for now.
3. **Propose.** Say which Missing or Partial step you'd do first and why (Before launch steps come first), and ask the user to confirm before editing.
4. **Do one step.** Use its prompt and requirements as the task. Before editing: say the plan in a few lines, list every new dependency or service, and say if the change is big (see guardrails). Wait for a yes on big changes and new dependencies. Then make small changes, show the diff, run the existing tests, linter and type checker, and explain how to test it by hand.
5. **Check "Done when".** Say plainly whether it is met. If not, say what is left.
6. **Next.** Ask before starting the next step. Don't chain steps without a yes.
7. **Progress.** At the end, offer to record the statuses in `PRODUCTION_READINESS.md`. Write it only if the user says yes.

Some steps are decisions or outside the repo (choosing hosting, a database or an auth provider, DNS, provider backups, legal text). For those, give a short recommendation that fits the stack and what the user needs, with the trade-offs, and let the user decide. Legal and security text you write is a draft for the user to review.

Never commit, push or deploy unless the user asks.
