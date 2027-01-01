# Stage 9: Observability and reliability

You can't fix what you can't see. Logs, traces, error tracking and alerts tell you what broke and where, before users do.

Steps in order:

### 61. Structured logs

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** any backend
- **Problem:** Logs are messy text no one can search.

Prompt:

```text
Task: Implement structured JSON logging.
Requirements:
- Log in JSON with timestamp, level, message and request id.
- Add user or context ids where safe.
- Never log passwords, tokens or personal data.
- Send logs somewhere searchable.
Done when: When something breaks, the cause can be found by searching the logs.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 62. Trace requests

- **Stage:** 9. Observability and reliability
- **Priority:** Soon after launch
- **Applies to:** a backend with several services or slow requests to explain
- **Problem:** No way to see which step of a request is slow.
- **Needs first:** Structured logs (#61)

Prompt:

```text
Task: Add OpenTelemetry tracing so I can see a request's path.
Requirements:
- Instrument HTTP handlers, database calls and external calls.
- Propagate trace ids across services.
- Export traces to a viewer.
- Show me the slowest span on a key endpoint.
Done when: You can see exactly which part of a request is slow, for example the database.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 63. Error tracking

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** every app in production
- **Problem:** Users find bugs before you do.
- **Start here:** yes. You learn about bugs before users do.

Prompt:

```text
Task: Add error tracking so I know before users do.
Requirements:
- Capture frontend and backend errors with a tool like Sentry.
- Include the stack trace, release and page, but no personal data.
- Alert me on new or spiking errors.
- Upload source maps so errors point to the right line.
Done when: New errors show up with their exact location, and you're alerted first.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 64. Health checks

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** any backend or service that is deployed
- **Problem:** No one knows when the app or database is down.

Prompt:

```text
Task: Add health check endpoints to my app.
Requirements:
- Add a liveness endpoint that shows the process is up.
- Add a readiness endpoint that checks the database and key services.
- Keep them fast and free of secrets.
- Hook them into my hosting and uptime monitoring.
Done when: The platform can tell when the app is unhealthy and route around it.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 65. Uptime monitoring

- **Stage:** 9. Observability and reliability
- **Priority:** Before launch
- **Applies to:** every deployed app
- **Problem:** The app can be down for hours before anyone notices.
- **Needs first:** Health checks (#64)

Prompt:

```text
Task: Set up uptime monitoring and alerts for my app.
Requirements:
- Ping the health check endpoint from outside every minute or so.
- Alert me by email or chat when it fails twice in a row.
- Also alert on error-rate spikes and expiring domains or TLS certificates.
- Add a simple public status page if users need one.
Done when: I hear about downtime within minutes, before users tell me.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 66. Watch p95 latency

- **Stage:** 9. Observability and reliability
- **Priority:** Soon after launch
- **Applies to:** a backend or API in production
- **Problem:** Average speed looks fine while some users wait seconds.
- **Needs first:** Structured logs (#61)

Prompt:

```text
Task: Monitor p95 API latency so I see slow users too.
Requirements:
- Record latency for every endpoint.
- Build a dashboard with p50, p95 and p99.
- Alert when p95 crosses a threshold.
- Tell me the current slowest endpoints.
Done when: Slow experiences are visible and alerted on, not hidden by averages.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
