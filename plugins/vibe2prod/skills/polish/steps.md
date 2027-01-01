# Stage 7: UX polish

Users judge quality by how the app feels: clear feedback, no jumping layouts, helpful errors, and screens that work on every device and for every person.

Steps in order:

### 42. Responsive layouts

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** a web frontend used on phones and desktops
- **Problem:** The app breaks on phones or large screens.

Prompt:

```text
Task: Make my layouts fully responsive from phone to desktop.
Requirements:
- Use a mobile-first approach with flexible grids.
- Fix overflowing text, tables and images.
- Make tap targets at least 44 px.
- Check key screens at 360, 768 and 1280 px widths.
Done when: Every main screen works cleanly on any screen size.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 43. Toast messages

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** a frontend where actions succeed or fail
- **Problem:** Users can't tell whether an action worked.

Prompt:

```text
Task: Add toast messages for success and error feedback.
Requirements:
- Show a short toast after save, delete and other key actions.
- Use distinct styles for success, error and info.
- Auto-dismiss after a few seconds, with a close button.
- Make toasts readable by screen readers.
Done when: Every important action gives clear, brief feedback.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 44. Clear form errors

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** a frontend with forms
- **Problem:** Forms show a vague "Error!" and users don't know what to fix.

Prompt:

```text
Task: Show clear form errors.
Requirements:
- Validate each field and show the message next to it.
- Say exactly what's wrong and how to fix it.
- Validate on blur and on submit, not on every keystroke.
- Keep what the user typed when there's an error, and match server and client rules.
Done when: Users can see and fix every form mistake without guessing.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 45. Skeleton loaders

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend with screens that wait on data
- **Problem:** Blank screens or spinners while data loads.

Prompt:

```text
Task: Add skeleton loaders to screens that wait on data.
Requirements:
- Create skeletons that match the real layout of each card or list.
- Show them only while data is loading.
- Add a gentle shimmer that respects reduced-motion settings.
- Swap to real content without layout jumps.
Done when: Screens feel fast and keep their shape while loading.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 46. Empty states

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend with lists or pages that can be empty
- **Problem:** Empty pages leave users lost.

Prompt:

```text
Task: Create proper empty states for every list and page that can be empty.
Requirements:
- Find every place that can show zero items.
- Add a short message that explains why it is empty.
- Add one clear next action, like a button to create the first item.
- Use a simple illustration or icon.
Done when: Users always know what to do next, even with no data.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 47. Stop layout shifts

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a web frontend
- **Problem:** Content jumps as ads, images or fonts load, causing mis-taps.

Prompt:

```text
Task: Prevent layout shifts across my app.
Requirements:
- Reserve space for images, embeds and ads with fixed sizes or aspect-ratio.
- Load fonts without reflow (font-display and matching fallbacks).
- Avoid inserting content above what the user is reading.
- Measure CLS before and after.
Done when: Nothing moves under the user's finger; CLS is under 0.1.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 48. Optimistic UI

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend where users create, edit or delete things
- **Problem:** Likes, toggles and edits feel laggy.
- **Needs first:** Toast messages (#43)

Prompt:

```text
Task: Add optimistic UI updates so actions feel instant.
Requirements:
- Update the UI immediately when the user acts.
- Send the request in the background.
- Roll back and show a clear message if it fails.
- Apply this to the most common small actions first.
Done when: Actions feel instant, and failures are handled gracefully.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 49. Undo button

- **Stage:** 7. UX polish
- **Priority:** Soon after launch
- **Applies to:** a frontend with deletes or other destructive actions
- **Problem:** Deleting something by mistake can't be reversed.
- **Needs first:** Toast messages (#43)

Prompt:

```text
Task: Add an undo option for deletes and other destructive actions.
Requirements:
- Soft-delete first, then delete for real after a short delay.
- Show an Undo action in a toast for a few seconds.
- Restore the item exactly as it was when Undo is pressed.
- Apply it to the most common destructive actions first.
Done when: An accidental delete can be undone in one tap.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 50. Page transitions

- **Stage:** 7. UX polish
- **Priority:** When you grow
- **Applies to:** a frontend with several pages or routes
- **Problem:** Screens change abruptly.

Prompt:

```text
Task: Add smooth page transitions to my app.
Requirements:
- Add short fade or slide transitions between routes (150 to 250 ms).
- Keep them subtle and consistent.
- Respect prefers-reduced-motion.
- Make sure transitions never block input.
Done when: Navigation feels smooth and polished without slowing anything down.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 51. Dark mode

- **Stage:** 7. UX polish
- **Priority:** When you grow
- **Applies to:** a user-facing frontend
- **Problem:** The app is hard on the eyes at night.

Prompt:

```text
Task: Add dark mode to my app.
Requirements:
- Use CSS variables or theme tokens for all colours.
- Follow the system setting by default, with a manual toggle.
- Remember the user's choice.
- Check contrast in both themes and avoid a flash of the wrong theme on load.
Done when: Every screen looks right in both light and dark.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 52. Accessibility

- **Stage:** 7. UX polish
- **Priority:** Before launch
- **Applies to:** any user-facing frontend
- **Problem:** Keyboard and screen-reader users can't use parts of the app.

Prompt:

```text
Task: Make my app accessible.
Requirements:
- Give every button, input and image a label or alt text.
- Make everything usable with the keyboard, with a visible focus ring.
- Fix colour contrast and other issues to WCAG 2.2 level AA.
- Run an automated audit (for example axe or Lighthouse) and fix what it finds.
Done when: Key flows work by keyboard and screen reader, and the audit shows no serious issues.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```

### 53. Basic SEO

- **Stage:** 7. UX polish
- **Priority:** Before launch (if you have public pages)
- **Applies to:** a web app with public pages that should show up in search
- **Problem:** Public pages are hard to find and share.

Prompt:

```text
Task: Add basic SEO to my app's public pages.
Requirements:
- Give each page a unique title and meta description.
- Add Open Graph tags so links preview well.
- Add a sitemap and robots.txt.
- Render public pages on the server or pre-render them.
Done when: Public pages have titles, previews and a sitemap, and search engines can read them.
Constraints: read the code first and tell me what you found; change only what this task needs; keep existing behaviour; list any new dependency before adding it; work in small steps, show me the diff and tell me how to test it.
```
