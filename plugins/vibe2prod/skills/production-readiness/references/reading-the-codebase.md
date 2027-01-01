# Reading the codebase

Do this once at the start of any command, and keep the result for the rest of the session.

## Find the stack

Look for these files (use Glob and Read, don't guess):

- **JavaScript/TypeScript:** `package.json` (dependencies tell you React, Next.js, Vue, Svelte, Express, Nest, Fastify, Prisma, Drizzle, etc.), lockfiles, `tsconfig.json`, `next.config.*`, `vite.config.*`
- **Python:** `pyproject.toml`, `requirements*.txt`, `Pipfile`, `manage.py` (Django), FastAPI or Flask imports, `alembic.ini`
- **Go:** `go.mod`. **Rust:** `Cargo.toml`. **Java/Kotlin:** `pom.xml`, `build.gradle*`. **Ruby:** `Gemfile`. **PHP:** `composer.json`. **.NET:** `*.csproj`. **Dart/Flutter:** `pubspec.yaml`
- **Database:** ORM config, `schema.prisma`, migration folders, `docker-compose.yml` services, connection strings read from env, Supabase or Firebase config
- **Hosting and deploy:** `Dockerfile`, `vercel.json`, `netlify.toml`, `fly.toml`, `render.yaml`, `railway.json`, `Procfile`, Kubernetes manifests, serverless config
- **CI:** `.github/workflows/`, `.gitlab-ci.yml`, `.circleci/`, `azure-pipelines.yml`
- **Existing tooling:** test runner, linter, formatter, type checker, logging library, error tracker (Sentry etc.), auth provider

## Summarize it

Tell the user in a few lines: frontend, backend, database, auth, hosting, CI, tests. Say what you could not tell.

## Judge each step

For each checklist step, give one status with evidence:

- **Done:** the "Done when" line is already true. Cite the file and line.
- **Partial:** some requirements are met. Say which are missing.
- **Missing:** the step applies and nothing covers it.
- **N/A:** the step doesn't apply to this app (see its "Applies to" line). Say why in a few words.
- **Unknown:** it depends on something outside the repo (hosting settings, a dashboard, backups on the provider). Say what the user should check.

Be honest. Don't mark a step Done from a dependency name alone: check that it is configured and used.

## Progress file

If `PRODUCTION_READINESS.md` exists at the repo root, read it first and trust it only as far as the code agrees. Offer to create or update it after an audit or a finished step; create it only after the user says yes.
