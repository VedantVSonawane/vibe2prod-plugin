---
name: production-readiness
description: "The 86-step Vibe2Prod guide for any web, mobile or API app, in 13 stages from project setup to after launch, with a ready prompt, priority, dependencies and a Done when test for each step. Use when the user asks whether an app is production ready or ready to launch, how to harden, speed up, scale, test, deploy or monitor it, or is working on one of the steps (env vars and secrets, migrations, backups, auth, password hashing, CSRF, RBAC, input validation, SQL injection, rate limiting, security headers, webhooks, caching, pagination, N+1 queries, images, accessibility, SEO, queues, timeouts, idempotency, logging, tracing, error tracking, health checks, uptime, tests, CI, deploys, rollbacks, feature flags, load tests, Lighthouse, secret scanning, protecting an app from cloning, source maps, scraping, app attestation, trademarks, legal pages, email deliverability)."
---

# Production readiness

This skill holds the 86 steps of the Vibe2Prod guide, which take an app from "it works" to "it's ready for real users and stays that way". It applies to any stack: pick the steps that fit the app and mark the rest N/A.

## Files

- [references/checklist.md](references/checklist.md): every step with its priority, prompt, requirements, "Needs first" and "Done when". Read the part you need rather than the whole file.
- [references/launch-checklist.md](references/launch-checklist.md): the one-page launch checklist.
- [references/guardrails.md](references/guardrails.md): how to make changes safely. Follow it for every step.
- [references/reading-the-codebase.md](references/reading-the-codebase.md): how to detect the stack and judge each step as Done, Partial, Missing, N/A or Unknown.

## Stages

1. **Project setup:** Repo and structure, Env vars and config, Hide API keys, Linting and formatting, Git workflow
2. **Environments and hosting:** Local dev environment, Containerize the app, Choose hosting, Staging first
3. **Data:** Choose database and schema, Database migrations, Database indexes, Connection pooling, Automatic backups
4. **Auth and security:** Choose auth approach, Argon2id hashing, Secure cookies, CSRF protection, Add RBAC (roles), Row level security, Input validation, Stop SQL injection, Rate limiting, Two-factor login, Security headers, Verify webhooks, Update packages
5. **Protect from cloning:** Server-side business logic, No source maps in production, Bot and abuse defense, App attestation, Trademark the brand
6. **Performance:** Paginate results, Fix N+1 queries, Redis caching, Debounce search, Lazy-load images, Brotli compression, Use a CDN, Images to WebP, Code splitting
7. **UX polish:** Responsive layouts, Toast messages, Clear form errors, Skeleton loaders, Empty states, Stop layout shifts, Optimistic UI, Undo button, Page transitions, Dark mode, Accessibility, Basic SEO
8. **Scalability:** Stateless servers, Horizontal scaling, Load balancing, Background queues, API timeouts, Circuit breakers, Idempotency keys
9. **Observability and reliability:** Structured logs, Trace requests, Error tracking, Health checks, Uptime monitoring, Watch p95 latency
10. **Testing and CI:** Unit tests, Integration tests, End-to-end tests, CI pipeline, Load test
11. **Deployment:** Domain and HTTPS, Automated deploys, Feature flags, Auto rollbacks
12. **Launch:** Quick load test, Mobile speed test, Secrets scan, Legal and privacy pages, Email deliverability, Product analytics
13. **After launch:** Incident runbook, Restore drill, Cost monitoring, Update routine, User feedback loop

## Start here

1. Env vars and config: Keeps secrets out of code from day one.
2. Hide API keys: A leaked key can be abused at once.
3. Staging first: Every later change gets tested safely.
4. Automatic backups: Without them, one mistake can lose everything.
5. Choose auth approach: Home-made login is the most common serious hole.
6. Input validation: Stops most bad data and many attacks at the door.
7. Stop SQL injection: One bad query can leak the whole database.
8. Rate limiting: Blocks brute-force logins and abuse.
9. Error tracking: You learn about bugs before users do.
10. CI pipeline: Catches broken changes before they ship.

## How to use it

1. Read the codebase first, as reading-the-codebase.md says, and tell the user what you found.
2. For any step you work on, check its "Needs first" line. If a needed step isn't done, say so and offer to do it first.
3. Use the step's prompt as the task, follow guardrails.md, and finish only when its "Done when" line is true.
4. When the user wants a full pass, suggest the commands below instead of doing everything at once.

## Commands in this plugin

| Command | What it does |
| :- | :- |
| `/vibe2prod:audit` | Read-only audit of all 86 steps with a status for each and the next 10 actions |
| `/vibe2prod:start` | Work through the Start here 10, in order |
| `/vibe2prod:setup` | Stage 1, project setup (5 steps) |
| `/vibe2prod:environments` | Stage 2, environments and hosting (4 steps) |
| `/vibe2prod:data` | Stage 3, data (5 steps) |
| `/vibe2prod:secure` | Stage 4, auth and security (13 steps) |
| `/vibe2prod:protect` | Stage 5, protect from cloning (5 steps) |
| `/vibe2prod:fast` | Stage 6, performance (9 steps) |
| `/vibe2prod:polish` | Stage 7, ux polish (12 steps) |
| `/vibe2prod:scale` | Stage 8, scalability (7 steps) |
| `/vibe2prod:reliable` | Stage 9, observability and reliability (6 steps) |
| `/vibe2prod:test` | Stage 10, testing and ci (5 steps) |
| `/vibe2prod:deploy` | Stage 11, deployment (4 steps) |
| `/vibe2prod:launch` | Stage 12, launch (6 steps) |
| `/vibe2prod:maintain` | Stage 13, after launch (5 steps) |
| `/vibe2prod:step <name or #>` | Do one step from any stage |
| `/vibe2prod:preflight` | Run the three pre-launch tests: load test (autocannon), mobile speed test (Lighthouse), secrets scan (gitleaks) |
| `/vibe2prod:launch-check` | Go or no-go check before launch, with the preflight tests if you agree |
