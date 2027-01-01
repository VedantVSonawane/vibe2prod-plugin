---
name: launch-check
description: "Go or no-go check before launching or shipping to real users: checks every Before launch step of the guide and the one-page launch checklist against the code, offers to run the preflight load, speed and secrets tests, and lists what must be fixed first. Changes no code."
argument-hint: "[--no-preflight]"
disable-model-invocation: true
---
# Launch check

This command changes no code.

1. Read [reading-the-codebase.md](${CLAUDE_SKILL_DIR}/../production-readiness/references/reading-the-codebase.md) and detect the stack.
2. Read [blockers.md](${CLAUDE_SKILL_DIR}/blockers.md). For each Before launch step, decide Done, Partial, Missing, N/A or Unknown, with evidence. Steps marked "in some cases" are blockers only when their case applies. You may hand one or two stages at a time to the `vibe2prod:readiness-auditor` agent.
3. Go through the one-page launch checklist at the end of blockers.md the same way. For lines outside the repo (DNS, provider backups, billing alerts, email records, someone on call), mark them Unknown and say what to check.
4. **Preflight tests.** Unless the arguments include `--no-preflight`, offer to run the load, speed and secrets tests. They run tools and may download npm packages, so ask first. If the user agrees, follow [the preflight instructions](${CLAUDE_SKILL_DIR}/../preflight/SKILL.md) and use the results here. If they decline, mark those three lines Unknown.
5. Give the verdict first:
   - **GO:** every blocker that applies is Done, the preflight tests pass, and nothing Unknown is risky.
   - **NO-GO:** list each blocker that is Missing or Partial, and each failed preflight test, one line each, with the command that fixes it (for example `/vibe2prod:step input validation`). A live leaked secret always makes it NO-GO until the key is rotated.
   - **GO WITH CHECKS:** nothing is Missing, but some items are Unknown. List what the user must confirm outside the repo.
6. After the verdict, list up to five Soon after launch steps that would help most.
