# Stage 11: Deployment

Deploys should be boring: automatic, repeatable and easy to undo. Flags and rollbacks limit the damage of a bad release.

Steps in order:

### 72. Domain and HTTPS

- **Stage:** 11. Deployment
- **Priority:** Before launch
- **Applies to:** every public app
- **Problem:** The app runs on a temporary address without a proper domain.
- **Needs first:** Choose hosting (#8)

Prompt:

```text
Task: Connect my domain to the app with HTTPS everywhere.
Requirements:
- Set up DNS records for the app and www, with a sensible TTL.
- Turn on HTTPS with automatic certificate renewal.
- Redirect all HTTP to HTTPS and pick one canonical host.
- Turn on HSTS once HTTPS works on every subdomain.
Done when: The app loads only over HTTPS on its own domain, and certificates renew themselves.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 73. Automated deploys

- **Stage:** 11. Deployment
- **Priority:** Before launch
- **Applies to:** every deployed app
- **Problem:** Deploying is a manual list of steps that someone forgets.
- **Needs first:** CI pipeline (#70), Staging first (#9)

Prompt:

```text
Task: Automate deployment so main goes to production safely.
Requirements:
- Deploy to staging automatically when main passes CI.
- Promote the same build to production with one click or a tag.
- Run database migrations as a step of the deploy.
- Keep the last few builds so I can roll back quickly.
Done when: Deploys need no manual steps, and the same build goes to staging then production.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 74. Feature flags

- **Stage:** 11. Deployment
- **Priority:** Soon after launch
- **Applies to:** an app that ships changes to live users
- **Problem:** A bad new feature means a full redeploy to switch it off.
- **Needs first:** Staging first (#9)

Prompt:

```text
Task: Add feature flags so bad features turn off fast.
Requirements:
- Wrap new features, like a new cart, behind a flag.
- Let me turn a flag on or off without a deploy.
- Support rolling out to a percentage of users.
- Keep the old path working while the flag is off.
Done when: A broken feature can be switched off in one click.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 75. Auto rollbacks

- **Stage:** 11. Deployment
- **Priority:** Soon after launch
- **Applies to:** an app that is deployed somewhere
- **Problem:** A bad deploy stays live until someone notices.
- **Needs first:** Health checks (#64), Automated deploys (#73)

Prompt:

```text
Task: Set up automatic rollbacks for bad deploys.
Requirements:
- Add health checks that run right after each deploy.
- Roll back automatically if error rate or health checks fail.
- Notify me when a rollback happens.
- Keep the last good version ready.
Done when: A broken release is reverted without manual work.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
