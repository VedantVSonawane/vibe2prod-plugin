# Preflight steps from the guide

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
