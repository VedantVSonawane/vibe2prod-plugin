# Guardrails for every step

These rules come from the prompts themselves and apply to every command in this plugin.

1. **Read first, report first.** Before changing anything, read the relevant code and say what you found: what already exists, what is partial, what is missing. Quote file paths as evidence.
2. **One step at a time.** Work on one checklist step, in small changes. Finish and verify it before starting the next.
3. **Ask before big changes.** Get the user's yes before: adding infrastructure (Redis, a queue, a CDN, a tracing backend), changing the database schema or writing a migration, changing auth, sessions or password storage, changing deploy or CI config, deleting files, or touching more than a handful of files.
4. **List new dependencies first.** Name every new package or service, why it is needed and the lighter alternative if there is one, and wait for a yes before installing. Prefer what the project already uses.
5. **Show the diff.** After each change, show the diff (or summarize it file by file if it is large) and explain how to test it.
6. **Don't touch unrelated code.** No drive-by refactors, renames or formatting changes. Keep existing behaviour unless the step is meant to change it.
7. **Verify.** Run the project's existing tests, type checker and linter after each change when they exist. Then check the step's "Done when" line and say plainly whether it is met.
8. **Secrets stay secret.** Never print, log, commit or move real secrets. Use environment variables and an `.env.example` with placeholder values. If a secret is already committed, say so and tell the user to rotate it; rewriting git history is their decision.
9. **Nothing destructive without a yes.** Never drop or reset a database, force-push, delete branches, or run a command against production. Do not commit, push or deploy unless the user asks.
10. **Fit the stack.** Use the idioms, libraries and file layout the project already has. If a step doesn't apply to this stack, mark it N/A with the reason instead of forcing it.

The short version, which each prompt ends with:

> Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
