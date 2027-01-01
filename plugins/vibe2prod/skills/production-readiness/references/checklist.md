# Production-ready app checklist

86 steps in 13 stages, the same numbers as the Vibe2Prod guide PDF. Each step has a priority, who it applies to, the problem it solves, what it needs first, and a ready prompt with requirements and a "Done when" line.

Priorities: **Before launch** (do it before real users arrive), **Soon after launch** (within the first weeks), **When you grow** (when traffic or the team grows).

## Start here: the 10 to do first

1. **Env vars and config** (#2): Keeps secrets out of code from day one.
2. **Hide API keys** (#3): A leaked key can be abused at once.
3. **Staging first** (#9): Every later change gets tested safely.
4. **Automatic backups** (#14): Without them, one mistake can lose everything.
5. **Choose auth approach** (#15): Home-made login is the most common serious hole.
6. **Input validation** (#22): Stops most bad data and many attacks at the door.
7. **Stop SQL injection** (#23): One bad query can leak the whole database.
8. **Rate limiting** (#24): Blocks brute-force logins and abuse.
9. **Error tracking** (#63): You learn about bugs before users do.
10. **CI pipeline** (#70): Catches broken changes before they ship.

## Stages

1. **Project setup** (`/vibe2prod:setup`): Repo and structure (#1), Env vars and config (#2), Hide API keys (#3), Linting and formatting (#4), Git workflow (#5)
2. **Environments and hosting** (`/vibe2prod:environments`): Local dev environment (#6), Containerize the app (#7), Choose hosting (#8), Staging first (#9)
3. **Data** (`/vibe2prod:data`): Choose database and schema (#10), Database migrations (#11), Database indexes (#12), Connection pooling (#13), Automatic backups (#14)
4. **Auth and security** (`/vibe2prod:secure`): Choose auth approach (#15), Argon2id hashing (#16), Secure cookies (#17), CSRF protection (#18), Add RBAC (roles) (#20), Row level security (#21), Input validation (#22), Stop SQL injection (#23), Rate limiting (#24), Two-factor login (#19), Security headers (#25), Verify webhooks (#26), Update packages (#27)
5. **Protect from cloning** (`/vibe2prod:protect`): Server-side business logic (#28), No source maps in production (#29), Bot and abuse defense (#30), App attestation (#31), Trademark the brand (#32)
6. **Performance** (`/vibe2prod:fast`): Paginate results (#33), Fix N+1 queries (#34), Redis caching (#35), Debounce search (#36), Lazy-load images (#37), Brotli compression (#39), Use a CDN (#40), Images to WebP (#38), Code splitting (#41)
7. **UX polish** (`/vibe2prod:polish`): Responsive layouts (#42), Toast messages (#43), Clear form errors (#44), Skeleton loaders (#45), Empty states (#46), Stop layout shifts (#47), Optimistic UI (#48), Undo button (#49), Page transitions (#50), Dark mode (#51), Accessibility (#52), Basic SEO (#53)
8. **Scalability** (`/vibe2prod:scale`): Stateless servers (#54), Horizontal scaling (#55), Load balancing (#56), Background queues (#57), API timeouts (#58), Circuit breakers (#59), Idempotency keys (#60)
9. **Observability and reliability** (`/vibe2prod:reliable`): Structured logs (#61), Trace requests (#62), Error tracking (#63), Health checks (#64), Uptime monitoring (#65), Watch p95 latency (#66)
10. **Testing and CI** (`/vibe2prod:test`): Unit tests (#67), Integration tests (#68), End-to-end tests (#69), CI pipeline (#70), Load test (#71)
11. **Deployment** (`/vibe2prod:deploy`): Domain and HTTPS (#72), Automated deploys (#73), Feature flags (#74), Auto rollbacks (#75)
12. **Launch** (`/vibe2prod:launch`): Quick load test (#76), Mobile speed test (#77), Secrets scan (#78), Legal and privacy pages (#79), Email deliverability (#80), Product analytics (#81)
13. **After launch** (`/vibe2prod:maintain`): Incident runbook (#82), Restore drill (#83), Cost monitoring (#84), Update routine (#85), User feedback loop (#86)

## Dependencies

- **Env vars and config** (#2) needs: Repo and structure (#1)
- **Hide API keys** (#3) needs: Env vars and config (#2)
- **Linting and formatting** (#4) needs: Repo and structure (#1)
- **Git workflow** (#5) needs: Repo and structure (#1)
- **Local dev environment** (#6) needs: Env vars and config (#2)
- **Containerize the app** (#7) needs: Local dev environment (#6)
- **Staging first** (#9) needs: Choose hosting (#8)
- **Database migrations** (#11) needs: Choose database and schema (#10)
- **Database indexes** (#12) needs: Database migrations (#11)
- **Connection pooling** (#13) needs: Choose database and schema (#10)
- **Argon2id hashing** (#16) needs: Choose auth approach (only if you store passwords yourself) (#15)
- **Secure cookies** (#17) needs: Choose auth approach (#15)
- **CSRF protection** (#18) needs: Secure cookies (#17)
- **Two-factor login** (#19) needs: Argon2id hashing (#16), Rate limiting (#24)
- **Row level security** (#21) needs: Add RBAC (roles) (#20)
- **Rate limiting** (#24) needs: Redis caching (as a shared counter store) once you run more than one server (#35)
- **Verify webhooks** (#26) needs: Idempotency keys (#60)
- **Server-side business logic** (#28) needs: Add RBAC (roles) (#20)
- **No source maps in production** (#29) needs: Hide API keys (#3)
- **Bot and abuse defense** (#30) needs: Rate limiting (#24)
- **App attestation** (#31) needs: Bot and abuse defense (#30)
- **Fix N+1 queries** (#34) needs: Database indexes (#12)
- **Lazy-load images** (#37) needs: Stop layout shifts (reserve image space first) (#47)
- **Images to WebP** (#38) needs: Use a CDN (#40)
- **Optimistic UI** (#48) needs: Toast messages (#43)
- **Undo button** (#49) needs: Toast messages (#43)
- **Horizontal scaling** (#55) needs: Stateless servers (#54)
- **Load balancing** (#56) needs: Stateless servers (#54), Health checks (#64)
- **Background queues** (#57) needs: Redis caching (a common queue backend) (#35)
- **Trace requests** (#62) needs: Structured logs (#61)
- **Uptime monitoring** (#65) needs: Health checks (#64)
- **Watch p95 latency** (#66) needs: Structured logs (#61)
- **Unit tests** (#67) needs: Linting and formatting (#4)
- **Integration tests** (#68) needs: Staging first (#9)
- **End-to-end tests** (#69) needs: Staging first (#9)
- **CI pipeline** (#70) needs: Linting and formatting (#4), Unit tests (#67)
- **Load test** (#71) needs: Staging first (#9), Watch p95 latency (#66)
- **Domain and HTTPS** (#72) needs: Choose hosting (#8)
- **Automated deploys** (#73) needs: CI pipeline (#70), Staging first (#9)
- **Feature flags** (#74) needs: Staging first (#9)
- **Auto rollbacks** (#75) needs: Health checks (#64), Automated deploys (#73)
- **Email deliverability** (#80) needs: Domain and HTTPS (#72)
- **Product analytics** (#81) needs: Legal and privacy pages (for consent) (#79)
- **Incident runbook** (#82) needs: Error tracking (#63), Uptime monitoring (#65)
- **Restore drill** (#83) needs: Automatic backups (#14)
- **Cost monitoring** (#84) needs: Choose hosting (#8)
- **Update routine** (#85) needs: Update packages (#27)

## Stage 1: Project setup

Good foundations make every later step faster. A clear structure, configuration in environment variables, automatic formatting and a safe git flow stop small messes from turning into big ones.

### 1. Repo and structure

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** The code is one messy folder and nobody knows where things go.

Prompt:

```text
Task: Set up my repository with a clear, conventional structure.
Requirements:
- Propose a folder layout for frontend, backend, shared code, tests and scripts that fits my stack.
- Add a README with what the app does, how to run it and how to deploy it.
- Add a .gitignore that keeps build output, logs and .env files out of git.
- Pin the runtime version (for example .nvmrc or .python-version) and commit the lockfile.
Done when: A new developer can clone the repo and find any file in seconds.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 2. Env vars and config

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Settings and secrets are hard-coded and differ by machine.
- **Needs first:** Repo and structure (#1)
- **Start here:** yes. Keeps secrets out of code from day one.

Prompt:

```text
Task: Move all configuration into environment variables, validated at startup.
Requirements:
- List every setting and secret the app uses today.
- Load them from environment variables, with a committed .env.example that has no real values.
- Validate required variables at startup and fail fast with a clear message if one is missing.
- Recommend where to keep production secrets (the host's secret store or a secrets manager).
Done when: The app runs in any environment by changing variables only, and no secret is in the code.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 3. Hide API keys

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Secret keys are visible in frontend code.
- **Needs first:** Env vars and config (#2)
- **Start here:** yes. A leaked key can be abused at once.

Prompt:

```text
Task: Keep API keys out of the frontend and out of the repo.
Requirements:
- Find every secret in client code and git history.
- Move them to server-side environment variables.
- Proxy third-party calls through my backend.
- Tell me which keys to rotate because they were exposed.
Done when: No secret is shipped to the browser or committed to git.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 4. Linting and formatting

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Every file looks different and simple bugs slip through.
- **Needs first:** Repo and structure (#1)

Prompt:

```text
Task: Add a linter, a formatter and type checks to my project.
Requirements:
- Pick the standard tools for my stack (for example ESLint + Prettier, or Ruff) and configure them.
- Turn on strict type checking where my language supports it.
- Add a pre-commit hook that formats and lints changed files.
- Fix or list the existing errors, without changing behaviour.
Done when: One command lints, formats and type-checks the whole project with no errors.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 5. Git workflow

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app in a git repository
- **Problem:** Changes go straight to main and nobody reviews them.
- **Needs first:** Repo and structure (#1)

Prompt:

```text
Task: Set up a simple, safe git workflow for my project.
Requirements:
- Use short-lived feature branches and pull requests into main.
- Protect main: no direct pushes, checks must pass before merging.
- Add a pull request template with what changed and how it was tested.
- Agree a commit message style and a way to tag releases.
Done when: Every change reaches main through a reviewed pull request.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 2: Environments and hosting

You need a place to build (local), a place to test safely (staging) and a place for real users (production). Keeping them alike but separate is what lets you ship without fear.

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

## Stage 3: Data

Your data is the one thing you can't redeploy. A clean schema, versioned migrations, the right indexes and tested backups protect it.

### 10. Choose database and schema

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** an app that stores data
- **Problem:** The data model grew by accident and is hard to change.

Prompt:

```text
Task: Review my data model and design a clean database schema.
Requirements:
- Recommend the database type for my needs (usually a relational one such as Postgres).
- List the tables, columns, keys and relationships, with an ER diagram in text.
- Add constraints: primary keys, foreign keys, NOT NULL, unique and sensible defaults.
- Point out data I should not store at all, or should encrypt.
Done when: The schema is documented, constrained and matches how the app uses data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 11. Database migrations

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** any app with a database schema
- **Problem:** Schema changes are made by hand and differ between environments.
- **Needs first:** Choose database and schema (#10)

Prompt:

```text
Task: Manage my database schema with versioned migrations.
Requirements:
- Capture the current schema as the first migration.
- Make every future change a migration file in git.
- Run migrations automatically on deploy, staging first.
- Write changes so old and new code both work during a deploy.
Done when: Every environment's schema matches, and changes are repeatable.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 12. Database indexes

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** any app with a database
- **Problem:** Lookups scan the whole table and take seconds.
- **Needs first:** Database migrations (#11)

Prompt:

```text
Task: Add database indexes for my slowest queries.
Requirements:
- Find the slowest and most frequent queries.
- Use EXPLAIN to see which ones scan full tables.
- Add indexes on the columns used in WHERE, JOIN and ORDER BY.
- Show the query time before and after, and avoid unused indexes.
Done when: Key queries use an index and return in milliseconds.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 13. Connection pooling

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** a backend that talks to a SQL database
- **Problem:** Each request opens a new database connection, and the database runs out.
- **Needs first:** Choose database and schema (#10)

Prompt:

```text
Task: Add database connection pooling.
Requirements:
- Use a pool with a sensible maximum size for my hosting.
- Reuse one pool per process, not per request.
- Use a serverless-friendly pooler if I run on serverless.
- Handle pool timeouts with a clear error.
Done when: The app handles many users without exhausting database connections.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 14. Automatic backups

- **Stage:** 3. Data
- **Priority:** Before launch
- **Applies to:** any app with a database or user files
- **Problem:** One bad deploy or mistake could lose all data.
- **Start here:** yes. Without them, one mistake can lose everything.

Prompt:

```text
Task: Set up automatic database backups.
Requirements:
- Schedule daily backups with point-in-time recovery if available.
- Store backups in a separate location.
- Set a retention period.
- Write and test a restore procedure.
Done when: Data can be restored to a recent point, and the restore has been tested.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 4: Auth and security

One security hole can end a product. Use proven auth, store passwords properly, check every input and permission, and keep dependencies patched.

### 15. Choose auth approach

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app with user accounts
- **Problem:** Login is home-made and missing pieces like reset and verification.
- **Start here:** yes. Home-made login is the most common serious hole.

Prompt:

```text
Task: Set up sign-up, login and account recovery the safe way.
Requirements:
- Prefer a proven auth provider or library over writing my own.
- Include email verification, password reset with expiring single-use links, and logout everywhere.
- Use server-side sessions or short-lived tokens with refresh, and explain which and why.
- Give the same message whether or not an email exists, so accounts can't be guessed.
Done when: Users can sign up, verify, log in, reset and log out, and every flow is tested.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 16. Argon2id hashing

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app that stores its own passwords (skip if auth is fully delegated, e.g. Auth0, Clerk, Supabase Auth, Firebase Auth)
- **Problem:** Passwords stored in plain text or with weak hashes.
- **Needs first:** Choose auth approach (only if you store passwords yourself) (#15)

Prompt:

```text
Task: Hash passwords with Argon2id.
Requirements:
- Use a maintained Argon2id library; at least OWASP's minimum (19 MiB memory, 2 iterations, 1 thread), tuned up if the server allows.
- Rehash old hashes on the user's next successful login.
- Never log or return passwords.
- Use constant-time comparison.
Done when: All stored passwords are Argon2id hashes.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 17. Secure cookies

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app that uses cookies for sessions or auth
- **Problem:** Login cookies can be stolen or read by scripts.
- **Needs first:** Choose auth approach (#15)

Prompt:

```text
Task: Configure secure session cookies.
Requirements:
- Set HttpOnly, Secure and SameSite on session cookies.
- Set a sensible expiry and rotate the session on login.
- Add CSRF protection where needed.
- Clear the cookie fully on logout.
Done when: Session cookies cannot be read by JavaScript or sent cross-site.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 18. CSRF protection

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app with cookie-based sessions and a browser frontend
- **Problem:** A malicious site could submit forms as a logged-in user.
- **Needs first:** Secure cookies (#17)

Prompt:

```text
Task: Protect my app against cross-site request forgery.
Requirements:
- Use SameSite cookies plus CSRF tokens (or the framework's built-in protection) on state-changing requests.
- Make sure GET requests never change data.
- Check the Origin header on sensitive endpoints.
- Add a test that a forged cross-site request is rejected.
Done when: State-changing requests from other sites are rejected.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 20. Add RBAC (roles)

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app with more than one kind of user or admin actions
- **Problem:** Every logged-in user can do everything.

Prompt:

```text
Task: Add role-based access control with roles like admin, editor and viewer.
Requirements:
- Define roles and what each can do.
- Check permissions on the server for every protected route.
- Hide actions in the UI that a role cannot use.
- Add tests that a viewer cannot perform admin actions.
Done when: Each user can only do what their role allows, enforced on the server.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 21. Row level security

- **Stage:** 4. Auth and security
- **Priority:** Soon after launch (must before launch if users share a database (multi-tenant))
- **Applies to:** a multi-user app whose database supports it (Postgres, Supabase) or any app where users must only see their own rows
- **Problem:** Users might see other users' data.
- **Needs first:** Add RBAC (roles) (#20)

Prompt:

```text
Task: Turn on row level security so users see only their own data.
Requirements:
- Enable RLS on every table with user data.
- Write policies that tie rows to the signed-in user.
- Check that the server or admin role still works.
- Add tests showing one user can't read another's rows.
Done when: Each user can only read and change their own rows.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 22. Input validation

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** any app with an API, forms or other input
- **Problem:** The API trusts whatever the client sends.
- **Start here:** yes. Stops most bad data and many attacks at the door.

Prompt:

```text
Task: Validate all input at the API boundary.
Requirements:
- Define a schema for every request body, query and param (for example Zod or Pydantic).
- Reject bad input with a clear 400 error.
- Limit string lengths, file sizes and file types.
- Escape or sanitize anything rendered back as HTML.
Done when: Every endpoint rejects malformed or oversized input before it reaches the logic.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 23. Stop SQL injection

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app that queries a SQL database
- **Problem:** Queries built by joining strings with user input.
- **Start here:** yes. One bad query can leak the whole database.

Prompt:

```text
Task: Find and fix every possible SQL injection in my app.
Requirements:
- Find queries built with string concatenation or templates.
- Replace them with parameterized queries or the ORM's safe methods.
- Validate input types at the API boundary.
- Add a test that tries ' OR 1=1 -- and fails safely.
Done when: No query can be changed by user input.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 24. Rate limiting

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** any app with a public API or login
- **Problem:** Login and APIs can be hammered by bots.
- **Needs first:** Redis caching (as a shared counter store) once you run more than one server (#35)
- **Start here:** yes. Blocks brute-force logins and abuse.

Prompt:

```text
Task: Add rate limiting to my API, with stricter limits on login and signup.
Requirements:
- Limit requests per IP and per user.
- Use tighter limits on auth and expensive endpoints.
- Return 429 with a Retry-After header.
- Store counters in Redis so it works across servers.
Done when: Abuse and brute-force attempts are slowed or blocked.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 19. Two-factor login

- **Stage:** 4. Auth and security
- **Priority:** Soon after launch (must before launch for admin accounts)
- **Applies to:** an app with user accounts (or an auth provider that can enable it)
- **Problem:** A stolen password is enough to get into an account.
- **Needs first:** Argon2id hashing (#16), Rate limiting (#24)

Prompt:

```text
Task: Add two-factor login so a stolen password isn't enough.
Requirements:
- Support authenticator-app codes (TOTP), with SMS or email only as a fallback.
- Give users backup codes when they turn it on.
- Rate-limit code attempts.
- Let users manage 2FA in settings.
Done when: Accounts with 2FA need a second factor to sign in.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 25. Security headers

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** an app that serves HTTP to browsers
- **Problem:** Browsers get no rules about what scripts and sites the app trusts.

Prompt:

```text
Task: Add security headers and a strict CORS policy to my app.
Requirements:
- Add Content-Security-Policy, HSTS, X-Content-Type-Options, Referrer-Policy and frame-ancestors.
- Start CSP in report-only mode, then enforce it once nothing breaks.
- Allow only my own frontend origins in CORS.
- Check the result with a header scanner.
Done when: All key security headers are set and CORS allows only trusted origins.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 26. Verify webhooks

- **Stage:** 4. Auth and security
- **Priority:** Before launch (if you take payments or webhooks)
- **Applies to:** an app that receives webhooks (payments, GitHub, Slack, etc.)
- **Problem:** Anyone could send fake payment events to the webhook.
- **Needs first:** Idempotency keys (#60)

Prompt:

```text
Task: Verify webhook signatures so fake payments stay out.
Requirements:
- Check the provider's signature on every webhook using the raw request body.
- Reject old timestamps to stop replays.
- Keep the webhook secret in server environment variables.
- Make the handler idempotent so repeated events are safe.
Done when: Only genuine, signed events from the provider are accepted.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 27. Update packages

- **Stage:** 4. Auth and security
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Old dependencies carry known security holes.

Prompt:

```text
Task: Update my packages and fix known vulnerabilities.
Requirements:
- Run an audit and list the vulnerable packages by severity.
- Update them safely, one group at a time, running tests after each.
- Flag any breaking changes before applying them.
- Set up automated update pull requests, for example Dependabot.
Done when: No known high or critical vulnerabilities remain, and updates keep coming automatically.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 5: Protect from cloning

Nothing makes an app uncopyable: anyone can copy what they can see, including the design. What you can do is keep the valuable parts, your logic, your data and your brand, out of reach, so copying is slower, costlier and easier to stop.

### 28. Server-side business logic

- **Stage:** 5. Protect from cloning
- **Priority:** Before launch
- **Applies to:** an app with pricing, business rules, calculations, prompts or data queries worth protecting
- **Problem:** Pricing, rules and calculations live in the frontend, so anyone can read and copy them.
- **Needs first:** Add RBAC (roles) (#20)

Prompt:

```text
Task: Move my app's valuable logic to the server so the client ships only the UI.
Requirements:
- List the business rules, pricing, scoring, calculations, prompts and data queries that run in client code today.
- Move each one behind an API endpoint that checks the user and their permissions on the server.
- Return only the results the screen needs, never the raw rules, full datasets or internal fields.
- Keep the client working the same way for the user, and tell me what is still visible in the browser.
Done when: Reading the shipped frontend code reveals no pricing, rules or data beyond what the user is allowed to see.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 29. No source maps in production

- **Stage:** 5. Protect from cloning
- **Priority:** Before launch
- **Applies to:** an app that ships a web or mobile client build
- **Problem:** Production builds ship source maps and readable code, so the original source is one click away.
- **Needs first:** Hide API keys (#3)

Prompt:

```text
Task: Stop my production builds from exposing readable source code.
Requirements:
- Turn off public source maps in the production build; if error tracking needs them, upload them privately to it instead.
- Make sure production builds are minified and strip comments, debug logs and dev-only code.
- For mobile apps, turn on code shrinking and obfuscation (for example R8 on Android) and strip debug symbols from release builds.
- Check the deployed site serves no .map files and the bundle holds no secrets or internal URLs.
Done when: No .map files or readable source are served in production, and error tracking still shows useful stack traces.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 30. Bot and abuse defense

- **Stage:** 5. Protect from cloning
- **Priority:** Soon after launch
- **Applies to:** an app whose data or API is worth scraping or abusing
- **Problem:** Scripts can scrape your data or call your API directly, outside your real app.
- **Needs first:** Rate limiting (#24)

Prompt:

```text
Task: Make sure requests come from real users of my app and slow down bots and scrapers.
Requirements:
- Require a signed-in user or a valid app token on every endpoint that returns valuable data.
- Add per-user and per-IP limits on data and expensive endpoints, with caps on page size and on how far lists can be paged.
- Add a ladder for bot-like traffic: log it, then throttle it, then show a challenge (such as a CAPTCHA) before blocking.
- Log and alert on scraping patterns such as one account reading far more than normal.
Done when: A script can't pull my data in bulk, and unusual traffic is logged, slowed or challenged.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 31. App attestation

- **Stage:** 5. Protect from cloning
- **Priority:** Soon after launch (for mobile apps with valuable APIs)
- **Applies to:** a native or cross-platform mobile app that calls its own API (skip for web-only apps)
- **Problem:** On mobile, anyone can call your API with a modified app or a script pretending to be your app.
- **Needs first:** Bot and abuse defense (#30)

Prompt:

```text
Task: Check on the server that API calls come from my genuine, unmodified mobile app.
Requirements:
- Use the platform's attestation: Play Integrity API on Android and App Attest on iOS.
- Verify every attestation token on the server, not in the app, and reject or challenge calls that fail.
- Add certificate pinning with a backup pin and a plan to rotate pins without breaking old app versions.
- Roll it out in log-only mode first, then enforce once real users pass.
Done when: The server can tell my real app from a fake client, and enforcing it breaks no real users.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 32. Trademark the brand

- **Stage:** 5. Protect from cloning
- **Priority:** Soon after launch
- **Applies to:** an app with a public name or logo
- **Problem:** Someone can launch a copy under your name and logo.

Prompt:

```text
Task: Help me protect my app's name and logo as a trademark.
Requirements:
- Check that the name and logo aren't already taken in my country's trademark registry and the app stores.
- Explain how to file a trademark for the name and logo in my country, the classes to choose and the rough cost.
- Add a clear copyright notice and terms that forbid copying the app, its content and its code.
- Tell me what to do if a copy appears (app store takedown and copyright complaint routes).
Done when: The name and logo are filed as trademarks, and I know how to take down a copy.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 6: Performance

Slow apps lose users. Fix the biggest costs first: database reads, huge payloads and heavy assets. Measure before and after each change.

### 33. Paginate results

- **Stage:** 6. Performance
- **Priority:** Before launch
- **Applies to:** an API or page that lists rows that can grow
- **Problem:** An endpoint returns every row at once.

Prompt:

```text
Task: Paginate the API results so lists load in pages instead of all at once.
Requirements:
- Add limit and cursor (or page) parameters to list endpoints.
- Return the next cursor and a has-more flag.
- Cap the maximum page size on the server.
- Update the frontend to load more on scroll or with a button.
Done when: Lists load quickly no matter how many rows exist.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 34. Fix N+1 queries

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** an app that reads related rows from a database (ORM or hand-written SQL)
- **Problem:** A list page runs one query per item.
- **Needs first:** Database indexes (#12)

Prompt:

```text
Task: Find and fix N+1 queries in my app.
Requirements:
- Log or profile queries on the heaviest pages.
- Replace per-item queries with joins, eager loading or batching.
- Add the indexes those queries need.
- Show the query count before and after.
Done when: Each page runs a small, fixed number of queries.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 35. Redis caching

- **Stage:** 6. Performance
- **Priority:** When you grow
- **Applies to:** a backend that reads from a database or slow API
- **Problem:** Slow pages that hit the database on every request.

Prompt:

```text
Task: Add Redis caching to my app so repeated reads are fast.
Requirements:
- Find the 3 to 5 slowest or most-called database reads.
- Cache them in Redis with a sensible TTL for each.
- Invalidate or update the cache whenever that data is written.
- Fall back to the database cleanly if Redis is down.
Done when: Cached endpoints respond in milliseconds and never serve stale data after a write.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 36. Debounce search

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a frontend with a search or filter box that queries as you type
- **Problem:** Search fires a request on every keystroke.

Prompt:

```text
Task: Debounce my search input so it only queries after the user stops typing.
Requirements:
- Wait about 300 ms after the last keystroke before searching.
- Cancel or ignore responses from older, outdated requests.
- Skip the search for empty or very short input.
- Show a small loading indicator while a search runs.
Done when: Typing a word sends one request, and results never flicker back to an older query.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 37. Lazy-load images

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a web or mobile frontend that shows images
- **Problem:** Pages load every image up front and take seconds to appear.
- **Needs first:** Stop layout shifts (reserve image space first) (#47)

Prompt:

```text
Task: Lazy-load the images in my app so only visible ones download.
Requirements:
- Use native loading="lazy" or an IntersectionObserver for below-the-fold images.
- Keep the first visible (hero) image eager so it is not delayed.
- Set width and height so the layout does not jump.
- Add a light placeholder while each image loads.
Done when: Initial page weight drops and images appear as the user scrolls.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 39. Brotli compression

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** an app that serves HTTP responses or static assets
- **Problem:** Large JavaScript and CSS bundles travel uncompressed.

Prompt:

```text
Task: Enable Brotli compression for my app's responses and static files.
Requirements:
- Turn on Brotli (with gzip fallback) at the server, CDN or build step.
- Pre-compress static assets at build time where possible.
- Skip already-compressed files like images and video.
- Verify with the Content-Encoding header.
Done when: Bundle transfer sizes shrink sharply, for example 900 KB down to a fraction.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 40. Use a CDN

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a web app with static assets served to users in more than one place
- **Problem:** Users far from the server wait seconds for the app to load.

Prompt:

```text
Task: Put my app's static files behind a CDN so it loads fast everywhere.
Requirements:
- Serve JS, CSS, images and fonts from a CDN.
- Set long cache headers on hashed file names and short ones on HTML.
- Purge or version assets on every deploy.
- Tell me which CDN fits my current hosting and what it costs.
Done when: Static files load from a nearby location for every user.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 38. Images to WebP

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a web frontend that serves its own JPG/PNG images
- **Problem:** Large JPG and PNG files slow every page.
- **Needs first:** Use a CDN (#40)

Prompt:

```text
Task: Convert my images to WebP and serve them in the right sizes.
Requirements:
- Convert existing images to WebP (keep originals as fallback).
- Generate a few responsive sizes and use srcset.
- Serve WebP with a fallback for browsers that lack it.
- Report the size saved per image.
Done when: Images are noticeably smaller with no visible loss in quality.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 41. Code splitting

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a JavaScript/TypeScript frontend with several pages or routes
- **Problem:** One huge bundle makes the first page slow.

Prompt:

```text
Task: Split my code by page so the first page loads light.
Requirements:
- Lazy-load each route and heavy components like chat or admin.
- Keep shared code in a common chunk.
- Show a small fallback while a chunk loads.
- Report the bundle size of the first page before and after.
Done when: The first page downloads only what it needs, for example around 200 KB.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 7: UX polish

Users judge quality by how the app feels: clear feedback, no jumping layouts, helpful errors, and screens that work on every device and for every person.

### 42. Responsive layouts

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** a web frontend used on phones and desktops
- **Problem:** The app breaks on phones or large screens.

Prompt:

```text
Task: Make my layouts fully responsive from phone to desktop.
Requirements:
- Use a mobile-first approach with flexible grids.
- Fix overflowing text, tables and images.
- Make tap targets at least 44 px.
- Check key screens at 360, 768 and 1280 px widths.
Done when: Every main screen works cleanly on any screen size.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 43. Toast messages

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** a frontend where actions succeed or fail
- **Problem:** Users can't tell whether an action worked.

Prompt:

```text
Task: Add toast messages for success and error feedback.
Requirements:
- Show a short toast after save, delete and other key actions.
- Use distinct styles for success, error and info.
- Auto-dismiss after a few seconds, with a close button.
- Make toasts readable by screen readers.
Done when: Every important action gives clear, brief feedback.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 44. Clear form errors

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** a frontend with forms
- **Problem:** Forms show a vague "Error!" and users don't know what to fix.

Prompt:

```text
Task: Show clear form errors.
Requirements:
- Validate each field and show the message next to it.
- Say exactly what's wrong and how to fix it.
- Validate on blur and on submit, not on every keystroke.
- Keep what the user typed when there's an error, and match server and client rules.
Done when: Users can see and fix every form mistake without guessing.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 45. Skeleton loaders

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend with screens that wait on data
- **Problem:** Blank screens or spinners while data loads.

Prompt:

```text
Task: Add skeleton loaders to screens that wait on data.
Requirements:
- Create skeletons that match the real layout of each card or list.
- Show them only while data is loading.
- Add a gentle shimmer that respects reduced-motion settings.
- Swap to real content without layout jumps.
Done when: Screens feel fast and keep their shape while loading.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 46. Empty states

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend with lists or pages that can be empty
- **Problem:** Empty pages leave users lost.

Prompt:

```text
Task: Create proper empty states for every list and page that can be empty.
Requirements:
- Find every place that can show zero items.
- Add a short message that explains why it is empty.
- Add one clear next action, like a button to create the first item.
- Use a simple illustration or icon.
Done when: Users always know what to do next, even with no data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 47. Stop layout shifts

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a web frontend
- **Problem:** Content jumps as ads, images or fonts load, causing mis-taps.

Prompt:

```text
Task: Prevent layout shifts across my app.
Requirements:
- Reserve space for images, embeds and ads with fixed sizes or aspect-ratio.
- Load fonts without reflow (font-display and matching fallbacks).
- Avoid inserting content above what the user is reading.
- Measure CLS before and after.
Done when: Nothing moves under the user's finger; CLS is under 0.1.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 48. Optimistic UI

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend where users create, edit or delete things
- **Problem:** Likes, toggles and edits feel laggy.
- **Needs first:** Toast messages (#43)

Prompt:

```text
Task: Add optimistic UI updates so actions feel instant.
Requirements:
- Update the UI immediately when the user acts.
- Send the request in the background.
- Roll back and show a clear message if it fails.
- Apply this to the most common small actions first.
Done when: Actions feel instant, and failures are handled gracefully.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 49. Undo button

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend with deletes or other destructive actions
- **Problem:** Deleting something by mistake can't be reversed.
- **Needs first:** Toast messages (#43)

Prompt:

```text
Task: Add an undo option for deletes and other destructive actions.
Requirements:
- Soft-delete first, then delete for real after a short delay.
- Show an Undo action in a toast for a few seconds.
- Restore the item exactly as it was when Undo is pressed.
- Apply it to the most common destructive actions first.
Done when: An accidental delete can be undone in one tap.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 50. Page transitions

- **Stage:** 7. UX polish
- **Priority:** When you grow
- **Applies to:** a frontend with several pages or routes
- **Problem:** Screens change abruptly.

Prompt:

```text
Task: Add smooth page transitions to my app.
Requirements:
- Add short fade or slide transitions between routes (150 to 250 ms).
- Keep them subtle and consistent.
- Respect prefers-reduced-motion.
- Make sure transitions never block input.
Done when: Navigation feels smooth and polished without slowing anything down.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 51. Dark mode

- **Stage:** 7. UX polish
- **Priority:** When you grow
- **Applies to:** a user-facing frontend
- **Problem:** The app is hard on the eyes at night.

Prompt:

```text
Task: Add dark mode to my app.
Requirements:
- Use CSS variables or theme tokens for all colours.
- Follow the system setting by default, with a manual toggle.
- Remember the user's choice.
- Check contrast in both themes and avoid a flash of the wrong theme on load.
Done when: Every screen looks right in both light and dark.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 52. Accessibility

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** any user-facing frontend
- **Problem:** Keyboard and screen-reader users can't use parts of the app.

Prompt:

```text
Task: Make my app accessible.
Requirements:
- Give every button, input and image a label or alt text.
- Make everything usable with the keyboard, with a visible focus ring.
- Fix colour contrast and other issues to WCAG 2.2 level AA.
- Run an automated audit (for example axe or Lighthouse) and fix what it finds.
Done when: Key flows work by keyboard and screen reader, and the audit shows no serious issues.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 53. Basic SEO

- **Stage:** 7. UX polish
- **Priority:** Before launch (if you have public pages)
- **Applies to:** a web app with public pages that should show up in search
- **Problem:** Public pages are hard to find and share.

Prompt:

```text
Task: Add basic SEO to my app's public pages.
Requirements:
- Give each page a unique title and meta description.
- Add Open Graph tags so links preview well.
- Add a sitemap and robots.txt.
- Render public pages on the server or pre-render them.
Done when: Public pages have titles, previews and a sitemap, and search engines can read them.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 8: Scalability

Build so you can add servers, not rewrite code. Stateless servers, queues for slow work and safe retries keep the app steady as traffic grows.

### 54. Stateless servers

- **Stage:** 8. Scalability
- **Priority:** Soon after launch
- **Applies to:** a backend server
- **Problem:** Cart or session data lives in one server's memory.

Prompt:

```text
Task: Keep my servers stateless.
Requirements:
- Find state kept in memory or on local disk.
- Move sessions and carts to Redis or the database.
- Move uploads to object storage.
- Confirm any server can handle any request.
Done when: Any instance can serve any user with no lost data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 55. Horizontal scaling

- **Stage:** 8. Scalability
- **Priority:** When you grow
- **Applies to:** a backend that may need more than one instance
- **Problem:** One server takes all the traffic and falls over.
- **Needs first:** Stateless servers (#54)

Prompt:

```text
Task: Implement horizontal scaling so my app can run on multiple servers.
Requirements:
- List what prevents running more than one instance.
- Containerize the app with health checks.
- Configure autoscaling on CPU or request load.
- Explain the cost and setup on my current hosting.
Done when: More servers can be added when traffic grows.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 56. Load balancing

- **Stage:** 8. Scalability
- **Priority:** When you grow
- **Applies to:** a backend that runs, or will run, more than one instance
- **Problem:** Traffic cannot be spread across servers.
- **Needs first:** Stateless servers (#54), Health checks (#64)

Prompt:

```text
Task: Set up load balancing across my app servers.
Requirements:
- Put a load balancer in front of the app instances.
- Use health checks to remove bad instances.
- Avoid sticky sessions (servers are stateless).
- Enable HTTPS at the load balancer.
Done when: Traffic spreads evenly and a failed server is skipped automatically.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 57. Background queues

- **Stage:** 8. Scalability
- **Priority:** Soon after launch
- **Applies to:** a backend with slow work (emails, files, AI calls, reports) inside requests
- **Problem:** Slow work like emails or image processing blocks requests.
- **Needs first:** Redis caching (a common queue backend) (#35)

Prompt:

```text
Task: Move slow work into background queues.
Requirements:
- Find work that does not need to finish inside the request.
- Add a job queue with workers.
- Add retries with backoff and a dead-letter queue.
- Show job status to the user where it matters.
Done when: Requests return fast while heavy work runs in the background.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 58. API timeouts

- **Stage:** 8. Scalability
- **Priority:** Before launch
- **Applies to:** an app that calls APIs or databases
- **Problem:** Calls hang forever when a service is slow.

Prompt:

```text
Task: Add timeouts to every outgoing API and database call.
Requirements:
- Set sensible connect and read timeouts on every client.
- Add limited retries with backoff for safe requests only.
- Return a clear error when a timeout happens.
- List the timeout chosen for each call.
Done when: No request hangs indefinitely.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 59. Circuit breakers

- **Stage:** 8. Scalability
- **Priority:** When you grow
- **Applies to:** a backend that calls external services
- **Problem:** One failing service drags the whole app down.

Prompt:

```text
Task: Implement circuit breakers around calls to external services.
Requirements:
- Wrap each external dependency in a circuit breaker.
- Open the circuit after repeated failures and retry later.
- Return a fallback or friendly error while it is open.
- Log every state change.
Done when: A failing dependency no longer takes down the rest of the app.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 60. Idempotency keys

- **Stage:** 8. Scalability
- **Priority:** Before launch (if you take payments)
- **Applies to:** an app with payments, orders or other writes that must not happen twice
- **Problem:** Retries or double-clicks can charge a user twice.

Prompt:

```text
Task: Use idempotency keys so no one pays twice.
Requirements:
- Accept an Idempotency-Key header on payment and create endpoints.
- Store the key with the result and return the same result on repeats.
- Generate the key on the client per action.
- Expire keys after a set time.
Done when: Repeating the same request never creates a duplicate order or charge.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 9: Observability and reliability

You can't fix what you can't see. Logs, traces, error tracking and alerts tell you what broke and where, before users do.

### 61. Structured logs

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** any backend
- **Problem:** Logs are messy text no one can search.

Prompt:

```text
Task: Implement structured JSON logging.
Requirements:
- Log in JSON with timestamp, level, message and request id.
- Add user or context ids where safe.
- Never log passwords, tokens or personal data.
- Send logs somewhere searchable.
Done when: When something breaks, the cause can be found by searching the logs.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 62. Trace requests

- **Stage:** 9. Observability and reliability
- **Priority:** Soon after launch
- **Applies to:** a backend with several services or slow requests to explain
- **Problem:** No way to see which step of a request is slow.
- **Needs first:** Structured logs (#61)

Prompt:

```text
Task: Add OpenTelemetry tracing so I can see a request's path.
Requirements:
- Instrument HTTP handlers, database calls and external calls.
- Propagate trace ids across services.
- Export traces to a viewer.
- Show me the slowest span on a key endpoint.
Done when: You can see exactly which part of a request is slow, for example the database.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 63. Error tracking

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** every app in production
- **Problem:** Users find bugs before you do.
- **Start here:** yes. You learn about bugs before users do.

Prompt:

```text
Task: Add error tracking so I know before users do.
Requirements:
- Capture frontend and backend errors with a tool like Sentry.
- Include the stack trace, release and page, but no personal data.
- Alert me on new or spiking errors.
- Upload source maps so errors point to the right line.
Done when: New errors show up with their exact location, and you're alerted first.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 64. Health checks

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** any backend or service that is deployed
- **Problem:** No one knows when the app or database is down.

Prompt:

```text
Task: Add health check endpoints to my app.
Requirements:
- Add a liveness endpoint that shows the process is up.
- Add a readiness endpoint that checks the database and key services.
- Keep them fast and free of secrets.
- Hook them into my hosting and uptime monitoring.
Done when: The platform can tell when the app is unhealthy and route around it.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 65. Uptime monitoring

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** every deployed app
- **Problem:** The app can be down for hours before anyone notices.
- **Needs first:** Health checks (#64)

Prompt:

```text
Task: Set up uptime monitoring and alerts for my app.
Requirements:
- Ping the health check endpoint from outside every minute or so.
- Alert me by email or chat when it fails twice in a row.
- Also alert on error-rate spikes and expiring domains or TLS certificates.
- Add a simple public status page if users need one.
Done when: I hear about downtime within minutes, before users tell me.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 66. Watch p95 latency

- **Stage:** 9. Observability and reliability
- **Priority:** Soon after launch
- **Applies to:** a backend or API in production
- **Problem:** Average speed looks fine while some users wait seconds.
- **Needs first:** Structured logs (#61)

Prompt:

```text
Task: Monitor p95 API latency so I see slow users too.
Requirements:
- Record latency for every endpoint.
- Build a dashboard with p50, p95 and p99.
- Alert when p95 crosses a threshold.
- Tell me the current slowest endpoints.
Done when: Slow experiences are visible and alerted on, not hidden by averages.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 10: Testing and CI

Tests and an automatic pipeline catch broken changes before they ship, so you can move fast without breaking things.

### 67. Unit tests

- **Stage:** 10. Testing and CI
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Nothing checks that core logic still works after a change.
- **Needs first:** Linting and formatting (#4)

Prompt:

```text
Task: Add unit tests for the most important logic in my app.
Requirements:
- Pick the standard test runner for my stack.
- Cover the riskiest code first: money, permissions, data changes.
- Test edge cases and failures, not just the happy path.
- Make tests run in one command and in CI.
Done when: Core logic has fast tests that fail when it breaks.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 68. Integration tests

- **Stage:** 10. Testing and CI
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Features work alone but break together.
- **Needs first:** Staging first (#9)

Prompt:

```text
Task: Add integration tests so it all works together.
Requirements:
- Cover the main flows end to end, like login, cart and pay.
- Run them against a test database.
- Run them in CI on every pull request.
- Keep them fast and reliable.
Done when: The key user flows are tested together on every change.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 69. End-to-end tests

- **Stage:** 10. Testing and CI
- **Priority:** Soon after launch
- **Applies to:** an app with a user interface
- **Problem:** Pages load, but the key user journeys break unnoticed.
- **Needs first:** Staging first (#9)

Prompt:

```text
Task: Add end-to-end tests for my main user journeys.
Requirements:
- Use a browser test tool (for example Playwright).
- Cover sign-up, login, the main action and payment (if any).
- Run them against staging after each deploy.
- Keep them few and stable, with test data that resets.
Done when: The top user journeys are tested in a real browser on every deploy.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 70. CI pipeline

- **Stage:** 10. Testing and CI
- **Priority:** Before launch
- **Applies to:** every app in a git repository
- **Problem:** Nothing checks a change before it ships.
- **Needs first:** Linting and formatting (#4), Unit tests (#67)
- **Start here:** yes. Catches broken changes before they ship.

Prompt:

```text
Task: Set up a CI pipeline that checks every pull request.
Requirements:
- Run lint, type checks and tests on every pull request.
- Block merging when checks fail.
- Cache dependencies so it stays fast.
- Deploy to staging automatically when main passes.
Done when: No change reaches main without passing lint, types and tests.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 71. Load test

- **Stage:** 10. Testing and CI
- **Priority:** Soon after launch
- **Applies to:** a backend or API that expects real traffic
- **Problem:** Nobody knows how many users the app can handle.
- **Needs first:** Staging first (#9), Watch p95 latency (#66)

Prompt:

```text
Task: Load test my app to find its limits before real traffic does.
Requirements:
- Script the most common user actions with a load tool (for example k6).
- Run against staging, ramping up to 2 to 5 times the expected peak.
- Record p95 latency, error rate and database load at each step.
- Tell me the first bottleneck and how to fix it.
Done when: I know the traffic the app can handle and what breaks first.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 11: Deployment

Deploys should be boring: automatic, repeatable and easy to undo. Flags and rollbacks limit the damage of a bad release.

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

## Stage 12: Launch

Launch is more than flipping a switch. Three quick tests show how the app holds up with 100 users, how fast it is on a cheap phone and whether any key leaked into git. Users need legal basics, emails that arrive, and you need a way to see if the launch worked. Use the one-page launch checklist.

### 76. Quick load test

- **Stage:** 12. Launch
- **Priority:** Before launch
- **Applies to:** an app with an HTTP server or API that can run locally or on staging
- **Problem:** Nobody has checked what happens when 100 people use the app at once.
- **Run it with:** `/vibe2prod:preflight`, which has the exact commands and targets

Prompt:

```text
Task: Run a quick load test on my app with autocannon before launch and explain the results.
Requirements:
- Run a production build locally or on staging, never against live production without my yes.
- Run npx autocannon -c 100 -d 10 against the home page and the busiest API endpoint.
- Report requests per second, median and 99th percentile latency, errors, timeouts and non-2xx responses.
- Point to the likely bottleneck (slow query, missing cache or index, blocking work) and the prompt that fixes it.
Done when: At 100 connections there are no errors or timeouts and the 99th percentile latency is acceptable, or I know what to fix first.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 77. Mobile speed test

- **Stage:** 12. Launch
- **Priority:** Before launch
- **Applies to:** an app with web pages (skip for API-only backends and native-only apps)
- **Problem:** The app feels fine on a fast laptop but is slow on a cheap phone on mobile data.
- **Run it with:** `/vibe2prod:preflight`, which has the exact commands and targets

Prompt:

```text
Task: Run a Lighthouse speed test on my app under mobile throttling and explain the results.
Requirements:
- Test a production build, not the dev server, with npx lighthouse and its default mobile settings (slow 4G, 4x slower CPU).
- Test the landing page and the most-used page after sign-in.
- Report the performance score, LCP, CLS and Total Blocking Time against the targets (LCP under 2.5 s, CLS under 0.1, TBT under 200 ms, score 90 or more).
- List the top three fixes Lighthouse suggests and the prompt in this guide that does each.
Done when: Key pages score 90 or more on mobile with LCP under 2.5 s, or I have a ranked list of fixes.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 78. Secrets scan

- **Stage:** 12. Launch
- **Priority:** Before launch
- **Applies to:** every app in a git repository
- **Problem:** An old commit may still hold a live key, even if the file was deleted later.
- **Run it with:** `/vibe2prod:preflight`, which has the exact commands and targets

Prompt:

```text
Task: Scan my whole git history for leaked secrets with gitleaks.
Requirements:
- Run gitleaks git --redact -v over the repository so the full history is checked and no secret is printed.
- For each finding, say the file, commit and kind of secret, and whether it still looks live.
- For a real leak: revoke and rotate the key with its provider first, then move it to an environment variable; deleting the file does not remove it from history.
- Only if I agree, clean the history (for example with git filter-repo) and add gitleaks to CI or a pre-commit hook.
Done when: gitleaks finds no live secret, and every leaked key has been rotated.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 79. Legal and privacy pages

- **Stage:** 12. Launch
- **Priority:** Before launch
- **Applies to:** an app with real users or personal data
- **Problem:** There is no privacy policy, terms or consent for cookies and tracking.

Prompt:

```text
Task: Prepare the legal and privacy basics for my app's launch.
Requirements:
- List what personal data the app collects, why, where it is stored and who it is shared with.
- Draft a privacy policy and terms of service from that list, for me to review.
- Add cookie or tracking consent where the law in my users' countries needs it.
- Add a way for users to download and delete their data.
Done when: Privacy policy and terms are live, and users can export and delete their data. Have them reviewed before launch.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 80. Email deliverability

- **Stage:** 12. Launch
- **Priority:** Before launch
- **Applies to:** an app that sends email (verification, resets, notifications)
- **Problem:** Sign-up and reset emails land in spam or never arrive.
- **Needs first:** Domain and HTTPS (#72)

Prompt:

```text
Task: Set up reliable transactional email for my app.
Requirements:
- Use a transactional email service instead of sending from the app server.
- Add SPF, DKIM and DMARC records for my domain.
- Send from a real address on my domain and handle bounces.
- Test verification and reset emails in several inboxes.
Done when: Transactional emails reach the inbox and pass SPF, DKIM and DMARC checks.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 81. Product analytics

- **Stage:** 12. Launch
- **Priority:** Soon after launch
- **Applies to:** an app whose usage you want to measure
- **Problem:** There is no way to tell what users actually do.
- **Needs first:** Legal and privacy pages (for consent) (#79)

Prompt:

```text
Task: Add privacy-friendly product analytics to my app.
Requirements:
- Choose a tool and track a small set of key events (sign-up, main action, payment).
- Define one activation metric and one retention metric.
- Respect consent and never send passwords or sensitive data.
- Build a simple dashboard for these events.
Done when: I can see sign-ups, activation and retention on one dashboard.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

## Stage 13: After launch

Production is a habit, not a finish line. Practise incidents and restores, watch costs, keep updating, and listen to users.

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
