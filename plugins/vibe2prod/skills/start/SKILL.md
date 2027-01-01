---
name: start
description: "Work through the 10 most important production-readiness steps first (env vars and config, hide api keys, staging first, automatic backups, choose auth approach, input validation, stop sql injection, rate limiting, error tracking, ci pipeline), one at a time."
argument-hint: "[step name or number] [--plan]"
disable-model-invocation: true
---
# Start here

Work through the 10 steps that matter most before anything else.

## Before you start

1. Read [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) and follow them for the whole session.
2. Read the codebase as [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) says. Give the user a short stack summary.
3. If `PRODUCTION_READINESS.md` exists at the repo root, read it.
4. Read [steps.md](${CLAUDE_SKILL_DIR}/steps.md). Do the steps in this order unless one is N/A:

   1. Env vars and config (#2): Keeps secrets out of code from day one.
   2. Hide API keys (#3): A leaked key can be abused at once.
   3. Staging first (#9): Every later change gets tested safely.
   4. Automatic backups (#14): Without them, one mistake can lose everything.
   5. Choose auth approach (#15): Home-made login is the most common serious hole.
   6. Input validation (#22): Stops most bad data and many attacks at the door.
   7. Stop SQL injection (#23): One bad query can leak the whole database.
   8. Rate limiting (#24): Blocks brute-force logins and abuse.
   9. Error tracking (#63): You learn about bugs before users do.
   10. CI pipeline (#70): Catches broken changes before they ship.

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
