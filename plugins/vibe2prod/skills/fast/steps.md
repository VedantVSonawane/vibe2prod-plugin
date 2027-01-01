# Stage 6: Performance

Slow apps lose users. Fix the biggest costs first: database reads, huge payloads and heavy assets. Measure before and after each change.

Steps in order:

### 33. Paginate results

- **Stage:** 6. Performance
- **Priority:** Before launch
- **Applies to:** an API or page that lists rows that can grow
- **Problem:** An endpoint returns every row at once.

Prompt:

```text
Task: Paginate the API results so lists load in pages instead of all at once.
Requirements:
- Add limit and cursor (or page) parameters to list endpoints.
- Return the next cursor and a has-more flag.
- Cap the maximum page size on the server.
- Update the frontend to load more on scroll or with a button.
Done when: Lists load quickly no matter how many rows exist.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 34. Fix N+1 queries

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** an app that reads related rows from a database (ORM or hand-written SQL)
- **Problem:** A list page runs one query per item.
- **Needs first:** Database indexes (#12)

Prompt:

```text
Task: Find and fix N+1 queries in my app.
Requirements:
- Log or profile queries on the heaviest pages.
- Replace per-item queries with joins, eager loading or batching.
- Add the indexes those queries need.
- Show the query count before and after.
Done when: Each page runs a small, fixed number of queries.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 35. Redis caching

- **Stage:** 6. Performance
- **Priority:** When you grow
- **Applies to:** a backend that reads from a database or slow API
- **Problem:** Slow pages that hit the database on every request.

Prompt:

```text
Task: Add Redis caching to my app so repeated reads are fast.
Requirements:
- Find the 3 to 5 slowest or most-called database reads.
- Cache them in Redis with a sensible TTL for each.
- Invalidate or update the cache whenever that data is written.
- Fall back to the database cleanly if Redis is down.
Done when: Cached endpoints respond in milliseconds and never serve stale data after a write.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 36. Debounce search

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a frontend with a search or filter box that queries as you type
- **Problem:** Search fires a request on every keystroke.

Prompt:

```text
Task: Debounce my search input so it only queries after the user stops typing.
Requirements:
- Wait about 300 ms after the last keystroke before searching.
- Cancel or ignore responses from older, outdated requests.
- Skip the search for empty or very short input.
- Show a small loading indicator while a search runs.
Done when: Typing a word sends one request, and results never flicker back to an older query.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 37. Lazy-load images

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a web or mobile frontend that shows images
- **Problem:** Pages load every image up front and take seconds to appear.
- **Needs first:** Stop layout shifts (reserve image space first) (#47)

Prompt:

```text
Task: Lazy-load the images in my app so only visible ones download.
Requirements:
- Use native loading="lazy" or an IntersectionObserver for below-the-fold images.
- Keep the first visible (hero) image eager so it is not delayed.
- Set width and height so the layout does not jump.
- Add a light placeholder while each image loads.
Done when: Initial page weight drops and images appear as the user scrolls.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 39. Brotli compression

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** an app that serves HTTP responses or static assets
- **Problem:** Large JavaScript and CSS bundles travel uncompressed.

Prompt:

```text
Task: Enable Brotli compression for my app's responses and static files.
Requirements:
- Turn on Brotli (with gzip fallback) at the server, CDN or build step.
- Pre-compress static assets at build time where possible.
- Skip already-compressed files like images and video.
- Verify with the Content-Encoding header.
Done when: Bundle transfer sizes shrink sharply, for example 900 KB down to a fraction.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 40. Use a CDN

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a web app with static assets served to users in more than one place
- **Problem:** Users far from the server wait seconds for the app to load.

Prompt:

```text
Task: Put my app's static files behind a CDN so it loads fast everywhere.
Requirements:
- Serve JS, CSS, images and fonts from a CDN.
- Set long cache headers on hashed file names and short ones on HTML.
- Purge or version assets on every deploy.
- Tell me which CDN fits my current hosting and what it costs.
Done when: Static files load from a nearby location for every user.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 38. Images to WebP

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a web frontend that serves its own JPG/PNG images
- **Problem:** Large JPG and PNG files slow every page.
- **Needs first:** Use a CDN (#40)

Prompt:

```text
Task: Convert my images to WebP and serve them in the right sizes.
Requirements:
- Convert existing images to WebP (keep originals as fallback).
- Generate a few responsive sizes and use srcset.
- Serve WebP with a fallback for browsers that lack it.
- Report the size saved per image.
Done when: Images are noticeably smaller with no visible loss in quality.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 41. Code splitting

- **Stage:** 6. Performance
- **Priority:** Soon after launch
- **Applies to:** a JavaScript/TypeScript frontend with several pages or routes
- **Problem:** One huge bundle makes the first page slow.

Prompt:

```text
Task: Split my code by page so the first page loads light.
Requirements:
- Lazy-load each route and heavy components like chat or admin.
- Keep shared code in a common chunk.
- Show a small fallback while a chunk loads.
- Report the bundle size of the first page before and after.
Done when: The first page downloads only what it needs, for example around 200 KB.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
