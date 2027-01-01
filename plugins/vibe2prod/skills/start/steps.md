# Start here: the 10 to do first

1. **Env vars and config**: Keeps secrets out of code from day one.
2. **Hide API keys**: A leaked key can be abused at once.
3. **Staging first**: Every later change gets tested safely.
4. **Automatic backups**: Without them, one mistake can lose everything.
5. **Choose auth approach**: Home-made login is the most common serious hole.
6. **Input validation**: Stops most bad data and many attacks at the door.
7. **Stop SQL injection**: One bad query can leak the whole database.
8. **Rate limiting**: Blocks brute-force logins and abuse.
9. **Error tracking**: You learn about bugs before users do.
10. **CI pipeline**: Catches broken changes before they ship.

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
