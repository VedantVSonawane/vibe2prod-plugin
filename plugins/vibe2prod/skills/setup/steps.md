# Stage 1: Project setup

Good foundations make every later step faster. A clear structure, configuration in environment variables, automatic formatting and a safe git flow stop small messes from turning into big ones.

Steps in order:

### 1. Repo and structure

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** The code is one messy folder and nobody knows where things go.

Prompt:

```text
Task: Set up my repository with a clear, conventional structure.
Requirements:
- Propose a folder layout for frontend, backend, shared code, tests and scripts that fits my stack.
- Add a README with what the app does, how to run it and how to deploy it.
- Add a .gitignore that keeps build output, logs and .env files out of git.
- Pin the runtime version (for example .nvmrc or .python-version) and commit the lockfile.
Done when: A new developer can clone the repo and find any file in seconds.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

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

### 4. Linting and formatting

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app
- **Problem:** Every file looks different and simple bugs slip through.
- **Needs first:** Repo and structure (#1)

Prompt:

```text
Task: Add a linter, a formatter and type checks to my project.
Requirements:
- Pick the standard tools for my stack (for example ESLint + Prettier, or Ruff) and configure them.
- Turn on strict type checking where my language supports it.
- Add a pre-commit hook that formats and lints changed files.
- Fix or list the existing errors, without changing behaviour.
Done when: One command lints, formats and type-checks the whole project with no errors.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 5. Git workflow

- **Stage:** 1. Project setup
- **Priority:** Before launch
- **Applies to:** every app in a git repository
- **Problem:** Changes go straight to main and nobody reviews them.
- **Needs first:** Repo and structure (#1)

Prompt:

```text
Task: Set up a simple, safe git workflow for my project.
Requirements:
- Use short-lived feature branches and pull requests into main.
- Protect main: no direct pushes, checks must pass before merging.
- Add a pull request template with what changed and how it was tested.
- Agree a commit message style and a way to tag releases.
Done when: Every change reaches main through a reviewed pull request.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
