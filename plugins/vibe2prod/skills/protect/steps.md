# Stage 5: Protect from cloning

Nothing makes an app uncopyable: anyone can copy what they can see, including the design. What you can do is keep the valuable parts, your logic, your data and your brand, out of reach, so copying is slower, costlier and easier to stop.

Steps in order:

### 28. Server-side business logic

- **Stage:** 5. Protect from cloning
- **Priority:** Before launch
- **Applies to:** an app with pricing, business rules, calculations, prompts or data queries worth protecting
- **Problem:** Pricing, rules and calculations live in the frontend, so anyone can read and copy them.
- **Needs first:** Add RBAC (roles) (#20)

Prompt:

```text
Task: Move my app's valuable logic to the server so the client ships only the UI.
Requirements:
- List the business rules, pricing, scoring, calculations, prompts and data queries that run in client code today.
- Move each one behind an API endpoint that checks the user and their permissions on the server.
- Return only the results the screen needs, never the raw rules, full datasets or internal fields.
- Keep the client working the same way for the user, and tell me what is still visible in the browser.
Done when: Reading the shipped frontend code reveals no pricing, rules or data beyond what the user is allowed to see.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 29. No source maps in production

- **Stage:** 5. Protect from cloning
- **Priority:** Before launch
- **Applies to:** an app that ships a web or mobile client build
- **Problem:** Production builds ship source maps and readable code, so the original source is one click away.
- **Needs first:** Hide API keys (#3)

Prompt:

```text
Task: Stop my production builds from exposing readable source code.
Requirements:
- Turn off public source maps in the production build; if error tracking needs them, upload them privately to it instead.
- Make sure production builds are minified and strip comments, debug logs and dev-only code.
- For mobile apps, turn on code shrinking and obfuscation (for example R8 on Android) and strip debug symbols from release builds.
- Check the deployed site serves no .map files and the bundle holds no secrets or internal URLs.
Done when: No .map files or readable source are served in production, and error tracking still shows useful stack traces.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 30. Bot and abuse defense

- **Stage:** 5. Protect from cloning
- **Priority:** Soon after launch
- **Applies to:** an app whose data or API is worth scraping or abusing
- **Problem:** Scripts can scrape your data or call your API directly, outside your real app.
- **Needs first:** Rate limiting (#24)

Prompt:

```text
Task: Make sure requests come from real users of my app and slow down bots and scrapers.
Requirements:
- Require a signed-in user or a valid app token on every endpoint that returns valuable data.
- Add per-user and per-IP limits on data and expensive endpoints, with caps on page size and on how far lists can be paged.
- Add a ladder for bot-like traffic: log it, then throttle it, then show a challenge (such as a CAPTCHA) before blocking.
- Log and alert on scraping patterns such as one account reading far more than normal.
Done when: A script can't pull my data in bulk, and unusual traffic is logged, slowed or challenged.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 31. App attestation

- **Stage:** 5. Protect from cloning
- **Priority:** Soon after launch (for mobile apps with valuable APIs)
- **Applies to:** a native or cross-platform mobile app that calls its own API (skip for web-only apps)
- **Problem:** On mobile, anyone can call your API with a modified app or a script pretending to be your app.
- **Needs first:** Bot and abuse defense (#30)

Prompt:

```text
Task: Check on the server that API calls come from my genuine, unmodified mobile app.
Requirements:
- Use the platform's attestation: Play Integrity API on Android and App Attest on iOS.
- Verify every attestation token on the server, not in the app, and reject or challenge calls that fail.
- Add certificate pinning with a backup pin and a plan to rotate pins without breaking old app versions.
- Roll it out in log-only mode first, then enforce once real users pass.
Done when: The server can tell my real app from a fake client, and enforcing it breaks no real users.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 32. Trademark the brand

- **Stage:** 5. Protect from cloning
- **Priority:** Soon after launch
- **Applies to:** an app with a public name or logo
- **Problem:** Someone can launch a copy under your name and logo.

Prompt:

```text
Task: Help me protect my app's name and logo as a trademark.
Requirements:
- Check that the name and logo aren't already taken in my country's trademark registry and the app stores.
- Explain how to file a trademark for the name and logo in my country, the classes to choose and the rough cost.
- Add a clear copyright notice and terms that forbid copying the app, its content and its code.
- Tell me what to do if a copy appears (app store takedown and copyright complaint routes).
Done when: The name and logo are filed as trademarks, and I know how to take down a copy.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
