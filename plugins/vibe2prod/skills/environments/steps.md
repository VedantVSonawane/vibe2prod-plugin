# Stage 2: Environments and hosting

You need a place to build (local), a place to test safely (staging) and a place for real users (production). Keeping them alike but separate is what lets you ship without fear.

Steps in order:

### 6. Local dev environment

- **Stage:** 2. Environments and hosting
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Setting up the app on a new machine takes a day.
- **Needs first:** Env vars and config (#2)

Prompt:

```text
Task: Make my app run locally with one command.
Requirements:
- Use Docker Compose (or similar) for the database, cache and other services.
- Add a seed script with realistic fake data, never real user data.
- Document the one command to start everything, and the one to reset it.
- Make local settings come from .env, matching .env.example.
Done when: A fresh clone runs locally with one command and seeded data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 7. Containerize the app

- **Stage:** 2. Environments and hosting
- **Priority:** Soon after launch
- **Applies to:** an app that runs on servers or containers (skip for static or fully serverless hosting)
- **Problem:** The app only works on the machine it was built on.
- **Needs first:** Local dev environment (#6)

Prompt:

```text
Task: Package my app in a small, secure container image.
Requirements:
- Write a multi-stage Dockerfile that builds, then copies only what runs.
- Run as a non-root user and pin the base image version.
- Add a .dockerignore so secrets and junk stay out of the image.
- Make the same image run in staging and production with different env vars.
Done when: One image builds reproducibly and runs the same everywhere.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 8. Choose hosting

- **Stage:** 2. Environments and hosting
- **Priority:** Before launch
- **Applies to:** every app that will be deployed
- **Problem:** It is unclear where the app should run or what it will cost.

Prompt:

```text
Task: Help me choose hosting for my app and set it up.
Requirements:
- Compare two or three options that fit my stack, traffic and budget (managed platform vs cloud).
- Prefer managed database, backups and HTTPS so I run less myself.
- Estimate the monthly cost at launch and at 10x the users.
- Set up the production project with separate access for staging.
Done when: Production hosting is chosen, set up and its cost is known.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 9. Staging first

- **Stage:** 2. Environments and hosting
- **Priority:** Before launch
- **Applies to:** an app with live users
- **Problem:** Changes are tested on live users.
- **Needs first:** Choose hosting (#8)
- **Start here:** yes. Every later change gets tested safely.

Prompt:

```text
Task: Set up a staging site so tests never hit live users.
Requirements:
- Create a staging environment that mirrors production.
- Use a separate database and test payment keys.
- Deploy every change to staging before production.
- Protect staging with a password or allowlist.
Done when: Every change is tried on staging before real users see it.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
