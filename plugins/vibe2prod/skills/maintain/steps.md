# Stage 13: After launch

Production is a habit, not a finish line. Practise incidents and restores, watch costs, keep updating, and listen to users.

Steps in order:

### 82. Incident runbook

- **Stage:** 13. After launch
- **Priority:** Before launch
- **Applies to:** every app in production
- **Problem:** When something breaks, nobody knows what to do first.
- **Needs first:** Error tracking (#63), Uptime monitoring (#65)

Prompt:

```text
Task: Write an incident runbook for my app.
Requirements:
- List the likely failures: app down, database down, bad deploy, leaked secret, data mistake.
- For each, give the first checks, the fix or rollback steps and who to tell.
- Include where logs, dashboards, backups and hosting controls are.
- Add a short template for a blameless post-incident review.
Done when: Anyone on the team can follow the runbook during an outage.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 83. Restore drill

- **Stage:** 13. After launch
- **Priority:** Soon after launch
- **Applies to:** any app with backups
- **Problem:** Backups exist, but nobody has ever restored one.
- **Needs first:** Automatic backups (#14)

Prompt:

```text
Task: Run and script a backup restore drill.
Requirements:
- Restore the latest backup into a separate database.
- Check that row counts and key records match.
- Time the restore and write down each step.
- Schedule the drill every few months.
Done when: A restore has been done end to end, with its time and steps written down.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 84. Cost monitoring

- **Stage:** 13. After launch
- **Priority:** Soon after launch
- **Applies to:** an app on paid hosting or paid APIs
- **Problem:** The hosting bill grows without anyone noticing.
- **Needs first:** Choose hosting (#8)

Prompt:

```text
Task: Set up cost monitoring and budgets for my app.
Requirements:
- Turn on billing alerts at set monthly amounts on every provider.
- List the biggest costs and what drives each one.
- Suggest savings such as right-sizing, caching or removing unused resources.
- Put hard limits on anything that can run away, like AI or API usage.
Done when: I get an alert before spending passes my budget, and I know the main costs.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 85. Update routine

- **Stage:** 13. After launch
- **Priority:** Soon after launch
- **Applies to:** every app
- **Problem:** Updates pile up until one big risky upgrade.
- **Needs first:** Update packages (#27)

Prompt:

```text
Task: Set up a regular maintenance routine for my app.
Requirements:
- Review and merge automated dependency updates every week.
- Plan runtime and framework upgrades before they reach end of life.
- Rotate secrets and review access to hosting and services on a schedule.
- Keep a short changelog of what shipped.
Done when: Updates land in small, regular steps, and nothing runs past end of life.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 86. User feedback loop

- **Stage:** 13. After launch
- **Priority:** Soon after launch
- **Applies to:** an app with users
- **Problem:** User problems and ideas get lost.

Prompt:

```text
Task: Add a simple way to collect and act on user feedback.
Requirements:
- Add a feedback link or widget in the app.
- Send feedback and error reports to one place.
- Tag each item as bug, request or question.
- Review it weekly and close the loop with users where you can.
Done when: Feedback reaches one list that is reviewed every week.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
