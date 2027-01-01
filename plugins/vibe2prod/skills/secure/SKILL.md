---
name: secure
description: "Stage 4, Auth and security. Audit this repo for security: auth approach, password hashing, cookies, CSRF, 2FA, roles, row security, validation, SQL injection, rate limits, headers, webhooks, packages, then work through the 13 steps one at a time in dependency order."
argument-hint: "[step name or number] [--plan] [--before-launch]"
disable-model-invocation: true
---
# Stage 4: Auth and security

One security hole can end a product. Use proven auth, store passwords properly, check every input and permission, and keep dependencies patched.

Run this stage of the Vibe2Prod guide on this repository.

## Before you start

1. Read [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) and follow them for the whole session.
2. Read the codebase as [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) says. Give the user a short stack summary.
3. If `PRODUCTION_READINESS.md` exists at the repo root, read it.
4. Read [steps.md](${CLAUDE_SKILL_DIR}/steps.md). It lists this stage's 13 steps in the order to do them:

   1. Choose auth approach (#15, Before launch)
   2. Argon2id hashing (#16, Before launch)
   3. Secure cookies (#17, Before launch)
   4. CSRF protection (#18, Before launch)
   5. Add RBAC (roles) (#20, Before launch)
   6. Row level security (#21, Soon after launch)
   7. Input validation (#22, Before launch)
   8. Stop SQL injection (#23, Before launch)
   9. Rate limiting (#24, Before launch)
   10. Two-factor login (#19, Soon after launch)
   11. Security headers (#25, Before launch)
   12. Verify webhooks (#26, Before launch)
   13. Update packages (#27, Before launch)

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
