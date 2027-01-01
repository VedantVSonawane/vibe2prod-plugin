# Stage 12: Launch

Launch is more than flipping a switch. Three quick tests show how the app holds up with 100 users, how fast it is on a cheap phone and whether any key leaked into git. Users need legal basics, emails that arrive, and you need a way to see if the launch worked. Use the one-page launch checklist.

Steps in order:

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
