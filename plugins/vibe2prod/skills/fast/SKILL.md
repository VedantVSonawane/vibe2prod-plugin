---
name: fast
description: "Stage 6, Performance. Audit this repo for speed: pagination, N+1 queries, caching, search debounce, images, compression, CDN, code splitting, then work through the 9 steps one at a time in dependency order."
argument-hint: "[step name or number] [--plan] [--before-launch]"
disable-model-invocation: true
---
# Stage 6: Performance

Slow apps lose users. Fix the biggest costs first: database reads, huge payloads and heavy assets. Measure before and after each change.

Run this stage of the Vibe2Prod guide on this repository.

## Before you start

1. Read [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) and follow them for the whole session.
2. Read the codebase as [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) says. Give the user a short stack summary.
3. If `PRODUCTION_READINESS.md` exists at the repo root, read it.
4. Read [steps.md](${CLAUDE_SKILL_DIR}/steps.md). It lists this stage's 9 steps in the order to do them:

   1. Paginate results (#33, Before launch)
   2. Fix N+1 queries (#34, Soon after launch)
   3. Redis caching (#35, When you grow)
   4. Debounce search (#36, Soon after launch)
   5. Lazy-load images (#37, Soon after launch)
   6. Brotli compression (#39, Soon after launch)
   7. Use a CDN (#40, Soon after launch)
   8. Images to WebP (#38, Soon after launch)
   9. Code splitting (#41, Soon after launch)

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
