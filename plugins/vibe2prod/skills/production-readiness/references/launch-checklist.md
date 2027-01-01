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
