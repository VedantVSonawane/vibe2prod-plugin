# Vibe2Prod: take any app from vibe-coded to production-ready

Vibe2Prod is a plugin for Claude Code, in the terminal and in VS Code. It checks any codebase against the 86 steps of the Vibe2Prod guide and then helps you fix what's missing, one step at a time. It works on any stack (web, mobile backend, API, full stack) and marks steps that don't fit your app as N/A instead of forcing them.

The steps follow the guide's 13 stages, from project setup to after launch, with the same numbers as the [guide PDF](https://github.com/VedantVSonawane/vibe2prod-plugin/blob/main/docs/vibe2prod-guide.pdf). Each step has a priority (Before launch, Soon after launch, When you grow), a ready prompt with requirements, what it needs first, and a "Done when" test. Before launch, `preflight` runs three real tests: a load test, a mobile speed test and a scan of your git history for leaked keys.

## Commands

Plugin commands carry the plugin's name, so you type `/vibe2prod:audit`, not `/audit`.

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

The stage commands and `start` accept `--plan` to see the status table and order without changing anything, `--before-launch` to do only Before launch steps, or a step name or number to do just that step, for example `/vibe2prod:secure rate limiting`.

Claude also loads the `production-readiness` skill on its own when you ask things like "is this app production ready?" or "add rate limiting".

## Install in Claude Code (terminal)

**Install it for every project:**

```bash
claude plugin marketplace add VedantVSonawane/vibe2prod-plugin
claude plugin install vibe2prod@vibe2prod-tools
```

Or, inside a session:

```text
/plugin marketplace add VedantVSonawane/vibe2prod-plugin
/plugin install vibe2prod@vibe2prod-tools
```

**Try it for one session, without installing:**

```bash
git clone https://github.com/VedantVSonawane/vibe2prod-plugin.git
claude --plugin-dir ./vibe2prod-plugin/plugins/vibe2prod
```

Add `--scope project` to the install command to turn it on for everyone who works in one repository.

## Install in VS Code

The VS Code extension reads the same settings as the terminal, so if you installed it at user scope above, it's already there. Otherwise:

1. Open the Claude Code panel and type `/plugins` to open **Manage plugins**.
2. On the **Marketplaces** tab, enter `VedantVSonawane/vibe2prod-plugin` and add it.
3. On the **Plugins** tab, find `vibe2prod`, click **Install** and choose a scope.
4. Type `/vibe2prod:` in the prompt box to see the commands.

## Using it

1. Open your project and run `/vibe2prod:audit`. It changes nothing and gives you a status for every step, a score per stage and the next 10 actions.
2. Run `/vibe2prod:start` to work through the 10 most important steps, or a stage command such as `/vibe2prod:secure`.
3. Before launching, run `/vibe2prod:launch-check` for a go or no-go verdict. It offers to run `/vibe2prod:preflight` too.
4. To make your app harder to clone, run `/vibe2prod:protect`. Nothing makes an app uncopyable, since anyone can copy what they see, but it keeps your logic, data and brand out of reach.

Every command reads the code first and tells you what it found, works on one step at a time, lists new dependencies and waits for your yes before big changes (new infrastructure, schema changes, auth, deploy config), shows the diff, runs your existing tests, and never commits, pushes or deploys unless you ask. If you agree, it keeps progress in `PRODUCTION_READINESS.md` at your repo root.

## What preflight needs

- **Node.js** (22 or later for Lighthouse) with `npx`. The first run fetches the `autocannon` and `lighthouse` packages from npm; the command asks before it does.
- **Google Chrome or Chromium** for Lighthouse.
- **gitleaks** for the secrets scan: `brew install gitleaks` on macOS, a binary from the gitleaks GitHub releases page, or its Docker image. The command never installs it for you.
- Your app running in production mode on `localhost` or your own staging site. It never load-tests production or anyone else's site.

If the scan finds a real key, the command tells you to rotate it with the provider first. Deleting the file doesn't remove the key from git history.

## What's inside

```text
vibe2prod-plugin/
  .claude-plugin/marketplace.json      local marketplace (vibe2prod-tools)
  plugins/vibe2prod/
    .claude-plugin/plugin.json         plugin manifest
    skills/production-readiness/       the checklist, launch checklist, guardrails and stack guide
    skills/audit, start, step, preflight, launch-check
    skills/setup, environments, data, secure, protect, fast, polish, scale, reliable, test, deploy, launch, maintain
    agents/readiness-auditor.md        read-only helper for audits
```

## License

[MIT](https://github.com/VedantVSonawane/vibe2prod-plugin/blob/main/LICENSE)
