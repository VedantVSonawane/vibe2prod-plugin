# Stage 4: Auth and security

One security hole can end a product. Use proven auth, store passwords properly, check every input and permission, and keep dependencies patched.

Steps in order:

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
