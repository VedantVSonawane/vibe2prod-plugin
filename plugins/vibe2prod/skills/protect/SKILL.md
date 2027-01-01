---
name: protect
description: "Stage 5, Protect from cloning. Audit this repo for anti-cloning: valuable logic on the server, no public source maps, bot and scraping defense, mobile app attestation, trademarks, then work through the 5 steps one at a time in dependency order."
argument-hint: "[step name or number] [--plan] [--before-launch]"
disable-model-invocation: true
---
# Stage 5: Protect from cloning

Nothing makes an app uncopyable: anyone can copy what they can see, including the design. What you can do is keep the valuable parts, your logic, your data and your brand, out of reach, so copying is slower, costlier and easier to stop.

Run this stage of the Vibe2Prod guide on this repository.

## Before you start

1. Read [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) and follow them for the whole session.
2. Read the codebase as [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) says. Give the user a short stack summary.
3. If `PRODUCTION_READINESS.md` exists at the repo root, read it.
4. Read [steps.md](${CLAUDE_SKILL_DIR}/steps.md). It lists this stage's 5 steps in the order to do them:

   1. Server-side business logic (#28, Before launch)
   2. No source maps in production (#29, Before launch)
   3. Bot and abuse defense (#30, Soon after launch)
   4. App attestation (#31, Soon after launch)
   5. Trademark the brand (#32, Soon after launch)

Say plainly at the start that nothing makes an app uncopyable: people can always copy what they see, including the design. The goal is to keep the logic, data and brand out of reach and make copying slower and costlier. Work only on the user's own app. For the trademark step, give general guidance and say it isn't legal advice; filing is the user's to do, ideally with a trademark attorney or agent.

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
