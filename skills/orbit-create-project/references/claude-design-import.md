# Claude Design Import

When the user pastes a Claude design link, the goal is to **preserve their intent**: visual structure, color palette, typography, copy, layout — translated faithfully into the target stack.

This guide assumes the user provided a link of one of these shapes:

- `https://claude.ai/public/artifacts/<id>` — a public Claude artifact (HTML/React/etc.).
- `https://claude.ai/chat/<id>` — a private conversation (only accessible if logged in; Claude Code generally can't fetch this).
- A pasted block of artifact source code (HTML, React, etc.) — no link, but treat the same way.

## Step 1 — Fetch the artifact

For a `claude.ai/public/artifacts/...` URL, use `WebFetch`:

```
WebFetch(
  url: "<link>",
  prompt: "Extract the complete source code of the artifact. Return: (1) the language/framework (HTML, React, etc.), (2) all CSS/Tailwind classes used, (3) the full source verbatim, (4) any visual notes (color palette, font choices, spacing rhythm)."
)
```

If WebFetch returns a paywall, login wall, or empty body, **ask the user** to paste the artifact source directly. Don't guess.

## Step 2 — Save a verbatim copy

Save the imported source to `design/claude-design.<ext>` at the project root **before** translating:

- React artifact → `design/claude-design.tsx`
- HTML artifact → `design/claude-design.html`
- Multiple files → `design/claude-design/` folder, original filenames preserved.

This is the source of truth for the design intent. Commit it. Don't edit it.

Add `design/` to the repo (not `.gitignore`) — it's project documentation.

## Step 3 — Extract the design system

From the saved file, pull out:

- **Color palette** — list every distinct color used. Identify primary, accent, background, surface, foreground, muted.
- **Typography** — fonts, weights, sizes used.
- **Spacing rhythm** — does the artifact use a consistent unit (4px / 8px / 16px)?
- **Component shapes** — corner radius, shadows, border weights.
- **Animations** — any transitions or motion.

Write this as `design/SYSTEM.md` — a 1-page summary the user (and future Claude sessions) can read.

## Step 4 — Translate to the target stack

The Hello-World page from the active stack reference (web/mobile/desktop) is the **anchor**. Re-skin it using the extracted design system:

### Web (TanStack + shadcn)

- Map the color palette to shadcn's CSS variables in `src/styles/globals.css`:
  ```css
  :root {
    --background: <hex>;
    --foreground: <hex>;
    --primary: <hex>;
    /* etc. */
  }
  ```
- If the artifact uses fonts beyond the default, add a `<link>` in `index.html` (or `next/font` style equivalent) and update Tailwind theme.
- Replace the Hello-World JSX with the artifact's structure, keeping the **auth state machine** from `web-stack.md` Step 7 intact.

### Mobile (Expo + NativeWind)

- Translate the palette into Tailwind class names or `tailwind.config.js` `theme.extend.colors`.
- React Native doesn't support every CSS feature — drop or approximate gradients, box-shadows, backdrop-filters with the closest RN equivalent (`react-native-linear-gradient`, `elevation`, etc.). Note the substitutions in `design/SYSTEM.md`.
- Re-skin `app/index.tsx` and `app/(auth)/sign-in.tsx`.

### Desktop (Tauri)

- Same as Web — Tauri's frontend is just Vite + React. Use the web translation steps.

## Step 5 — Verify

Run the dev server, view the Hello World, compare side-by-side against the original artifact (the user can open it in another window). Iterate on color/spacing until the user is happy. **Ask** if they want adjustments — don't keep tweaking silently.

## Rules

- **Never** invent visual elements the artifact didn't have.
- **Never** drop the auth flow to match the artifact more closely. If the artifact had a Sign-in button styled in a specific way, use that style for the Google button. If it had no Sign-in, add the Google button in a tasteful place (top-right or centered card).
- **Preserve copy verbatim** unless it conflicts with the project's essence — then ask the user which wins.
- Don't translate if the artifact is a non-UI thing (a code snippet, a markdown doc). In that case, ask the user to clarify or paste a UI artifact instead.

## When in doubt

Spawn `Agent` with `subagent_type: "frontend-design"`:

> Translate the design at `design/claude-design.tsx` into a `<stack>` Hello-World page that includes the auth flow at `<route-file>`. Preserve palette, typography, spacing. Return the new file's contents.

This gets you a better UI than reasoning about CSS in the main thread.
