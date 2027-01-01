# Stage 8: Scalability

Build so you can add servers, not rewrite code. Stateless servers, queues for slow work and safe retries keep the app steady as traffic grows.

Steps in order:

### 54. Stateless servers

- **Stage:** 8. Scalability
- **Priority:** Soon after launch
- **Applies to:** a backend server
- **Problem:** Cart or session data lives in one server's memory.

Prompt:

```text
Task: Keep my servers stateless.
Requirements:
- Find state kept in memory or on local disk.
- Move sessions and carts to Redis or the database.
- Move uploads to object storage.
- Confirm any server can handle any request.
Done when: Any instance can serve any user with no lost data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 55. Horizontal scaling

- **Stage:** 8. Scalability
- **Priority:** When you grow
- **Applies to:** a backend that may need more than one instance
- **Problem:** One server takes all the traffic and falls over.
- **Needs first:** Stateless servers (#54)

Prompt:

```text
Task: Implement horizontal scaling so my app can run on multiple servers.
Requirements:
- List what prevents running more than one instance.
- Containerize the app with health checks.
- Configure autoscaling on CPU or request load.
- Explain the cost and setup on my current hosting.
Done when: More servers can be added when traffic grows.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 56. Load balancing

- **Stage:** 8. Scalability
- **Priority:** When you grow
- **Applies to:** a backend that runs, or will run, more than one instance
- **Problem:** Traffic cannot be spread across servers.
- **Needs first:** Stateless servers (#54), Health checks (#64)

Prompt:

```text
Task: Set up load balancing across my app servers.
Requirements:
- Put a load balancer in front of the app instances.
- Use health checks to remove bad instances.
- Avoid sticky sessions (servers are stateless).
- Enable HTTPS at the load balancer.
Done when: Traffic spreads evenly and a failed server is skipped automatically.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 57. Background queues

- **Stage:** 8. Scalability
- **Priority:** Soon after launch
- **Applies to:** a backend with slow work (emails, files, AI calls, reports) inside requests
- **Problem:** Slow work like emails or image processing blocks requests.
- **Needs first:** Redis caching (a common queue backend) (#35)

Prompt:

```text
Task: Move slow work into background queues.
Requirements:
- Find work that does not need to finish inside the request.
- Add a job queue with workers.
- Add retries with backoff and a dead-letter queue.
- Show job status to the user where it matters.
Done when: Requests return fast while heavy work runs in the background.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 58. API timeouts

- **Stage:** 8. Scalability
- **Priority:** Before launch
- **Applies to:** an app that calls APIs or databases
- **Problem:** Calls hang forever when a service is slow.

Prompt:

```text
Task: Add timeouts to every outgoing API and database call.
Requirements:
- Set sensible connect and read timeouts on every client.
- Add limited retries with backoff for safe requests only.
- Return a clear error when a timeout happens.
- List the timeout chosen for each call.
Done when: No request hangs indefinitely.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 59. Circuit breakers

- **Stage:** 8. Scalability
- **Priority:** When you grow
- **Applies to:** a backend that calls external services
- **Problem:** One failing service drags the whole app down.

Prompt:

```text
Task: Implement circuit breakers around calls to external services.
Requirements:
- Wrap each external dependency in a circuit breaker.
- Open the circuit after repeated failures and retry later.
- Return a fallback or friendly error while it is open.
- Log every state change.
Done when: A failing dependency no longer takes down the rest of the app.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 60. Idempotency keys

- **Stage:** 8. Scalability
- **Priority:** Before launch (if you take payments)
- **Applies to:** an app with payments, orders or other writes that must not happen twice
- **Problem:** Retries or double-clicks can charge a user twice.

Prompt:

```text
Task: Use idempotency keys so no one pays twice.
Requirements:
- Accept an Idempotency-Key header on payment and create endpoints.
- Store the key with the result and return the same result on repeats.
- Generate the key on the client per action.
- Expire keys after a set time.
Done when: Repeating the same request never creates a duplicate order or charge.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
