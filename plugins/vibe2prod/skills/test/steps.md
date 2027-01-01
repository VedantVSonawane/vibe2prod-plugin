# Stage 10: Testing and CI

Tests and an automatic pipeline catch broken changes before they ship, so you can move fast without breaking things.

Steps in order:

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
