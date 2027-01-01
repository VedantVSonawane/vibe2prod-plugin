---
name: preflight
description: "Run three tests before launch: a load test with autocannon (100 connections for 10 seconds), a mobile speed test with Lighthouse (slow 4G, slow CPU), and a secrets scan of the whole git history with gitleaks. Explains each result against targets and says what to fix. Changes no code."
argument-hint: "[load] [speed] [secrets] [url]"
disable-model-invocation: true
---
# Preflight: three tests before launch

Arguments: `$ARGUMENTS`. With `load`, `speed` or `secrets`, run only those tests. A URL in the arguments is the target for the load and speed tests.

These are steps #76 to #78 of the guide ([steps.md](${CLAUDE_SKILL_DIR}/steps.md)). This command runs tools and reads their output. It doesn't change the app's code; when a test finds a problem, it names the step that fixes it.

Follow [the guardrails](${CLAUDE_SKILL_DIR}/../production-readiness/references/guardrails.md) throughout.

## 1. Check the tools, and ask before fetching anything

Run these and note what's missing:

- `node --version` and `npx --version`. Lighthouse needs Node 22 or later. autocannon runs on any current Node LTS.
- A Chrome or Chromium install for Lighthouse: check `CHROME_PATH`, then `google-chrome --version`, `chromium --version` or `chromium-browser --version`, and on macOS `/Applications/Google Chrome.app`.
- `gitleaks version`.

Then tell the user, before running anything:

- `npx autocannon` and `npx lighthouse` download the `autocannon` and `lighthouse` packages from npm the first time, unless the project already has them in its dependencies. Name both and wait for a yes.
- If gitleaks is missing, don't install it yourself. Offer these, and go on only after the user has installed it or said which one to use: `brew install gitleaks` on macOS, a release binary from the gitleaks GitHub releases page, or Docker with `docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:latest git /repo --redact -v`.
- If Node or Chrome is missing, say which tests that skips and how to get them. Don't install Node or Chrome yourself.

Keep reports out of the repo: make a temporary folder and write every report there. The commands below call it `$REPORTS`, for example `REPORTS=$(mktemp -d)` on macOS and Linux, or a new folder under `$env:TEMP` in PowerShell.

## 2. Pick the target

- Find how the app runs in production mode: for example `npm run build` then `npm start`, `next build && next start`, `vite build && vite preview`, `gunicorn` or `uvicorn` without reload, `docker compose up`. Find its port.
- Ask the user to start it, or offer to start it in the background and stop it when the tests finish. Don't speed-test a dev server: dev builds are unminified and much slower, so the numbers would mislead.
- Test only `localhost` or a staging URL the user confirms is theirs. Never load-test production or someone else's site: it can look like an attack and break the host's terms. If the user gives a public URL, ask whether it's theirs and whether it's safe to send 100 connections at it.
- Pick the paths: the home page and the busiest read endpoint (such as a list API). Leave out endpoints that write data, send email or charge money. Test pages behind a login only with a test account the user sets up for it, never a real user's.

## 3. Load test (autocannon)

```bash
npx autocannon -c 100 -d 10 http://localhost:PORT/PATH
```

Add `--json > "$REPORTS/autocannon.json"` to keep the numbers, and `-H "Authorization=Bearer TEST_TOKEN"` only for a test token the user gives. If results are poor, also run it at `-c 10` to see where it breaks.

Explain in plain words:

- **Requests per second** (average): how much traffic one instance handles.
- **Latency:** the median (50%), the slow users (97.5% and 99%) and the worst (max).
- **Errors, timeouts and non-2xx responses:** any of these under load is a real problem.

Targets (rules of thumb for one instance on a developer machine; production hardware differs):

- Errors, timeouts and non-2xx: 0.
- Median latency under about 200 ms and 99% under about 1 s for a typical page or API.
- If the 99% figure is many times the median, requests are queuing behind something.

Then look in the code for the likely cause and name the step that fixes it: queries per request and N+1 queries (`Fix N+1 queries`), missing indexes (`Database indexes`), no pool (`Connection pooling`), repeated reads (`Redis caching`), slow work inside the request (`Background queues`), no pagination (`Paginate results`), no timeouts on outside calls (`API timeouts`).

## 4. Mobile speed test (Lighthouse)

```bash
npx lighthouse http://localhost:PORT/ --only-categories=performance,accessibility,best-practices,seo --output=json --output-path="$REPORTS/lighthouse.json" --chrome-flags="--headless"
```

Lighthouse's defaults are already a mobile test: a phone-sized screen, slow 4G and a CPU 4 times slower. Don't add `--preset=desktop`. Add `--output=html` with another output path if the user wants a report to open.

Read from the JSON (with `jq` or `node -e`):

- Performance score: `categories.performance.score` times 100.
- LCP: `audits["largest-contentful-paint"].numericValue` (ms).
- CLS: `audits["cumulative-layout-shift"].numericValue`.
- Total Blocking Time: `audits["total-blocking-time"].numericValue` (ms), the lab stand-in for responsiveness.
- The biggest opportunities: audits whose `details.type` is `opportunity`, largest savings first.

Targets:

- Performance score 90 or more is good, 50 to 89 needs work, under 50 is poor.
- LCP under 2.5 s, CLS under 0.1, Total Blocking Time under 200 ms.
- Scores move between runs. If a result is close to a target, run it three times and use the middle one.

Name the step for each top opportunity: large or old-format images (`Images to WebP`, `Lazy-load images`, `Use a CDN`), unused or heavy JavaScript (`Code splitting`), no text compression (`Brotli compression`), layout shift (`Stop layout shifts`), slow server response (`Redis caching`, `Database indexes`). Report the accessibility, best-practices and SEO scores too, with the steps `Accessibility` and `Basic SEO`.

Test the landing page and, if the user sets up a test account, the most-used page after sign-in.

## 5. Secrets scan (gitleaks)

```bash
gitleaks git --redact -v --log-opts="--all" --report-format json --report-path "$REPORTS/gitleaks.json" .
gitleaks dir --redact -v .
```

The first scans every commit on every branch. The second scans the files on disk, including ones not committed yet. `--redact` keeps secret values out of the output. Exit code 1 means leaks were found (or an error).

For each finding, report the file, the commit, the date and the kind of secret (the rule id). Never print, copy or paste a secret's value, even partly.

Sort the findings:

- **Test data, examples or placeholders:** say why you think so. Only if the user agrees, add each one's fingerprint to `.gitleaksignore`.
- **A real key, even in an old commit or a deleted file:** treat it as compromised, and tell the user plainly:
  1. **Rotate it first.** Revoke the key and create a new one in the provider's dashboard (payments, cloud, email, database, AI API and so on). That is what makes it safe. Suggest checking the provider's logs for use they don't recognise.
  2. **Move the new key** into an environment variable or the host's secret store, with `.env` in `.gitignore` and placeholders in `.env.example` (the `Env vars and config` and `Hide API keys` steps).
  3. **Deleting the file doesn't remove the key.** It stays in git history, in every clone and on any host or fork that has the repo. Cleaning history (for example `git filter-repo --replace-text`) rewrites every later commit, needs a force-push and has every collaborator re-clone. That is the user's decision and this command never does it. Rotation comes first either way.
  4. **Stop it happening again:** offer to add gitleaks to a pre-commit hook and to CI as a separate step, with a yes first.

Delete the gitleaks report when you're done, and say so.

## 6. Report

Give the verdict first, then one table:

| Test | Result | Target | Verdict |
| :- | :- | :- | :- |
| Load test, 100 connections for 10 s | for example 180 req/s, p99 2.4 s, 0 errors | 0 errors, p99 under about 1 s | Pass, Needs work, Fail or Skipped |
| Mobile speed, Lighthouse | for example score 41, LCP 5.9 s | score 90+, LCP under 2.5 s | |
| Secrets, gitleaks | for example 1 live key in an old commit | no live secrets | |

Then up to five fixes, most important first, each with the command that does it (for example `/vibe2prod:step images to webp`). A live secret is always first.

Finish by stopping any server you started, saying where the remaining reports are, and offering to record the results in `PRODUCTION_READINESS.md` (write it only on a yes).
