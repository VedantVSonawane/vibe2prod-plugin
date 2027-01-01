# Launch check reference

## Before launch steps

These are the guide's Before launch steps. A step counts as a blocker when it applies to the app and isn't Done. Full prompts are in checklist.md.

### Stage 1: Project setup

- **#1 Repo and structure**. Applies to: every app. Done when: A new developer can clone the repo and find any file in seconds.
- **#2 Env vars and config**. Applies to: every app. Done when: The app runs in any environment by changing variables only, and no secret is in the code.
- **#3 Hide API keys**. Applies to: every app. Done when: No secret is shipped to the browser or committed to git.
- **#4 Linting and formatting**. Applies to: every app. Done when: One command lints, formats and type-checks the whole project with no errors.
- **#5 Git workflow**. Applies to: every app in a git repository. Done when: Every change reaches main through a reviewed pull request.

### Stage 2: Environments and hosting

- **#6 Local dev environment**. Applies to: every app. Done when: A fresh clone runs locally with one command and seeded data.
- **#8 Choose hosting**. Applies to: every app that will be deployed. Done when: Production hosting is chosen, set up and its cost is known.
- **#9 Staging first**. Applies to: an app with live users. Done when: Every change is tried on staging before real users see it.

### Stage 3: Data

- **#10 Choose database and schema**. Applies to: an app that stores data. Done when: The schema is documented, constrained and matches how the app uses data.
- **#11 Database migrations**. Applies to: any app with a database schema. Done when: Every environment's schema matches, and changes are repeatable.
- **#12 Database indexes**. Applies to: any app with a database. Done when: Key queries use an index and return in milliseconds.
- **#13 Connection pooling**. Applies to: a backend that talks to a SQL database. Done when: The app handles many users without exhausting database connections.
- **#14 Automatic backups**. Applies to: any app with a database or user files. Done when: Data can be restored to a recent point, and the restore has been tested.

### Stage 4: Auth and security

- **#15 Choose auth approach**. Applies to: an app with user accounts. Done when: Users can sign up, verify, log in, reset and log out, and every flow is tested.
- **#16 Argon2id hashing**. Applies to: an app that stores its own passwords (skip if auth is fully delegated, e.g. Auth0, Clerk, Supabase Auth, Firebase Auth). Done when: All stored passwords are Argon2id hashes.
- **#17 Secure cookies**. Applies to: an app that uses cookies for sessions or auth. Done when: Session cookies cannot be read by JavaScript or sent cross-site.
- **#18 CSRF protection**. Applies to: an app with cookie-based sessions and a browser frontend. Done when: State-changing requests from other sites are rejected.
- **#20 Add RBAC (roles)**. Applies to: an app with more than one kind of user or admin actions. Done when: Each user can only do what their role allows, enforced on the server.
- **#22 Input validation**. Applies to: any app with an API, forms or other input. Done when: Every endpoint rejects malformed or oversized input before it reaches the logic.
- **#23 Stop SQL injection**. Applies to: an app that queries a SQL database. Done when: No query can be changed by user input.
- **#24 Rate limiting**. Applies to: any app with a public API or login. Done when: Abuse and brute-force attempts are slowed or blocked.
- **#25 Security headers**. Applies to: an app that serves HTTP to browsers. Done when: All key security headers are set and CORS allows only trusted origins.
- **#26 Verify webhooks** (if you take payments or webhooks). Applies to: an app that receives webhooks (payments, GitHub, Slack, etc.). Done when: Only genuine, signed events from the provider are accepted.
- **#27 Update packages**. Applies to: every app. Done when: No known high or critical vulnerabilities remain, and updates keep coming automatically.

### Stage 5: Protect from cloning

- **#28 Server-side business logic**. Applies to: an app with pricing, business rules, calculations, prompts or data queries worth protecting. Done when: Reading the shipped frontend code reveals no pricing, rules or data beyond what the user is allowed to see.
- **#29 No source maps in production**. Applies to: an app that ships a web or mobile client build. Done when: No .map files or readable source are served in production, and error tracking still shows useful stack traces.

### Stage 6: Performance

- **#33 Paginate results**. Applies to: an API or page that lists rows that can grow. Done when: Lists load quickly no matter how many rows exist.

### Stage 7: UX polish

- **#42 Responsive layouts**. Applies to: a web frontend used on phones and desktops. Done when: Every main screen works cleanly on any screen size.
- **#43 Toast messages**. Applies to: a frontend where actions succeed or fail. Done when: Every important action gives clear, brief feedback.
- **#44 Clear form errors**. Applies to: a frontend with forms. Done when: Users can see and fix every form mistake without guessing.
- **#52 Accessibility**. Applies to: any user-facing frontend. Done when: Key flows work by keyboard and screen reader, and the audit shows no serious issues.
- **#53 Basic SEO** (if you have public pages). Applies to: a web app with public pages that should show up in search. Done when: Public pages have titles, previews and a sitemap, and search engines can read them.

### Stage 8: Scalability

- **#58 API timeouts**. Applies to: an app that calls APIs or databases. Done when: No request hangs indefinitely.
- **#60 Idempotency keys** (if you take payments). Applies to: an app with payments, orders or other writes that must not happen twice. Done when: Repeating the same request never creates a duplicate order or charge.

### Stage 9: Observability and reliability

- **#61 Structured logs**. Applies to: any backend. Done when: When something breaks, the cause can be found by searching the logs.
- **#63 Error tracking**. Applies to: every app in production. Done when: New errors show up with their exact location, and you're alerted first.
- **#64 Health checks**. Applies to: any backend or service that is deployed. Done when: The platform can tell when the app is unhealthy and route around it.
- **#65 Uptime monitoring**. Applies to: every deployed app. Done when: I hear about downtime within minutes, before users tell me.

### Stage 10: Testing and CI

- **#67 Unit tests**. Applies to: every app. Done when: Core logic has fast tests that fail when it breaks.
- **#68 Integration tests**. Applies to: every app. Done when: The key user flows are tested together on every change.
- **#70 CI pipeline**. Applies to: every app in a git repository. Done when: No change reaches main without passing lint, types and tests.

### Stage 11: Deployment

- **#72 Domain and HTTPS**. Applies to: every public app. Done when: The app loads only over HTTPS on its own domain, and certificates renew themselves.
- **#73 Automated deploys**. Applies to: every deployed app. Done when: Deploys need no manual steps, and the same build goes to staging then production.

### Stage 12: Launch

- **#76 Quick load test**. Applies to: an app with an HTTP server or API that can run locally or on staging. Done when: At 100 connections there are no errors or timeouts and the 99th percentile latency is acceptable, or I know what to fix first.
- **#77 Mobile speed test**. Applies to: an app with web pages (skip for API-only backends and native-only apps). Done when: Key pages score 90 or more on mobile with LCP under 2.5 s, or I have a ranked list of fixes.
- **#78 Secrets scan**. Applies to: every app in a git repository. Done when: gitleaks finds no live secret, and every leaked key has been rotated.
- **#79 Legal and privacy pages**. Applies to: an app with real users or personal data. Done when: Privacy policy and terms are live, and users can export and delete their data. Have them reviewed before launch.
- **#80 Email deliverability**. Applies to: an app that sends email (verification, resets, notifications). Done when: Transactional emails reach the inbox and pass SPF, DKIM and DMARC checks.

### Stage 13: After launch

- **#82 Incident runbook**. Applies to: every app in production. Done when: Anyone on the team can follow the runbook during an outage.

### Before launch in some cases

- **#21 Row level security**: must before launch if users share a database (multi-tenant)
- **#19 Two-factor login**: must before launch for admin accounts
- **#31 App attestation**: for mobile apps with valuable APIs


# One-page launch checklist

Tick every line before real users arrive.

## Security

- [ ] No secrets in code, git history or the frontend
- [ ] Passwords hashed with Argon2id, or a proven auth provider
- [ ] Every endpoint validates input and checks permissions
- [ ] Rate limiting on login, sign-up and public APIs
- [ ] Security headers set; HTTPS only, with HSTS
- [ ] No high or critical dependency vulnerabilities
- [ ] Business rules run on the server, and production ships no source maps

## Data

- [ ] Schema changes only through migrations
- [ ] Automatic backups on, and one restore tested
- [ ] Production data is never used in local or staging

## Reliability

- [ ] Error tracking and structured logs in production
- [ ] Health check plus uptime alerts to your phone or email
- [ ] Timeouts on every outside call
- [ ] Rollback tested: you can return to the last release in minutes

## Quality

- [ ] CI passes lint, types and tests on main
- [ ] Key journeys tested end to end on staging
- [ ] Works on phone and desktop, by keyboard, with readable contrast
- [ ] Clear errors, empty states and success messages

## Legal and comms

- [ ] Privacy policy and terms live and reviewed
- [ ] Cookie or tracking consent where the law needs it
- [ ] Verification and reset emails reach the inbox (SPF, DKIM, DMARC)
- [ ] Support contact or feedback link in the app

## Preflight tests

- [ ] Quick load test at 100 connections: no errors or timeouts
- [ ] Lighthouse on mobile: LCP under 2.5 s, score 90 or more on key pages
- [ ] gitleaks over the full git history: no live secret, leaked keys rotated

## Go-live day

- [ ] Domain, DNS and certificates checked
- [ ] Billing alerts set on every provider
- [ ] Analytics shows the key events
- [ ] Runbook open and someone on call
- [ ] Launch from staging-tested build only
