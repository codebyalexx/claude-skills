# Desktop Stack — Tauri 2 (UNSUPPORTED, RISKY)

## Warning — read this first

Tauri is **not** a supported Orbit stack. The reasons:

- No mature, opinionated auth solution that matches the web/mobile stacks.
- The Rust ↔ JS boundary makes "clean architecture" template guidance more situational.
- Updates, signing, and distribution are non-trivial and per-OS.
- Convex over Tauri is workable but requires per-OS deep-link handling for OAuth.

Before doing anything, surface a clear warning to the user and **re-confirm** they want to continue. Quote them this verbatim:

> Orbit doesn't officially support desktop apps yet. Tauri is a great framework, but the boilerplate Orbit ships here is best-effort and won't be as polished as the web/mobile stacks. You'll likely need to make additional decisions yourself. Continue?

Only proceed if they say yes.

## Goal (if they continue)

A running Tauri 2 desktop app with:

- Vite + React + TypeScript frontend.
- Tailwind (and optionally shadcn/ui — works fine on Tauri since it's just web).
- Optional Convex + better-auth backend if the user asks for auth.
- A Hello-World window reflecting the project's essence.

## Step 1 — Scaffold

Spawn `explore-docs` to confirm the **current** `create-tauri-app` invocation, then run:

```bash
npm create tauri-app@latest <project-name>
```

Walk through the interactive prompts and pick:

- Frontend language: **TypeScript / JavaScript**
- Package manager: match the user's preference
- UI template: **React**
- UI flavor: **TypeScript**

```bash
cd <project-name>
npm install
npm run tauri dev
```

Confirm the desktop window opens with the default Tauri page before proceeding.

## Step 2 — Clean structure

Tauri scaffolds a `src/` (frontend) + `src-tauri/` (Rust). Don't relocate the Rust folder. Inside `src/`, mirror the web layout where possible:

```
<project-name>/
├── src/                      # frontend (Vite + React + TS)
│   ├── routes/ or pages/     # only if a router is added
│   ├── components/ui/        # shadcn components if installed
│   ├── lib/
│   ├── styles/
│   ├── main.tsx
│   └── App.tsx               # Hello World
├── src-tauri/                # Rust side — leave Tauri-canonical
│   ├── src/
│   ├── tauri.conf.json
│   └── Cargo.toml
├── .env.local
├── .env.example
└── README.md
```

## Step 3 — Tailwind + shadcn (optional)

Since Tauri's frontend is plain Vite, the standard shadcn-on-Vite flow works:

```bash
npx shadcn@latest init -t vite
npx shadcn@latest add button card
```

Delegate to `explore-docs` if the CLI behavior has changed.

## Step 4 — Auth + backend (only if the user asks)

If the user says they want auth + backend, follow `web-stack.md` Steps 4–9 with these adjustments:

- **OAuth redirect**: Tauri apps use a custom scheme or `tauri://localhost` for dev. Better-auth's OAuth flow needs a real HTTPS URL for the provider callback, so:
  - Use Convex's `convex.site` URL as the OAuth callback (Convex receives it, exchanges, then redirects back into the Tauri app via a deep link).
  - Configure the deep-link plugin in Tauri (`@tauri-apps/plugin-deep-link`) to capture the redirect.
- **Session storage**: better-auth's web client expects cookies; in Tauri use the **`@convex-dev/better-auth` Expo-style flow** (token-based, AsyncStorage) and store the JWT in the OS keychain via `@tauri-apps/plugin-stronghold` instead of `AsyncStorage`.

This is non-trivial. **Spawn `explore-docs` aggressively**:

> Using Context7 MCP, fetch current docs for `better-auth` and `@convex-dev/better-auth` with desktop/Tauri usage, deep-link OAuth callback handling, and JWT-only (cookieless) sessions. Return: integration approach, key code snippets, gotchas. Under 400 words.

If the user just wants a local-only desktop app with no auth, **skip this step entirely** — leave the Hello World page unauthenticated.

## Step 5 — Hello World

`src/App.tsx`:

```tsx
import { invoke } from "@tauri-apps/api/core";
import { useState } from "react";
import { Button } from "./components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "./components/ui/card";

export default function App() {
  const [greeting, setGreeting] = useState("");

  return (
    <main className="grid min-h-screen place-items-center bg-background p-6">
      <Card className="w-full max-w-md">
        <CardHeader>
          <CardTitle>
            {/* essence-aware title written by Claude */}
            Hello from your desktop <span className="font-semibold">{"<essence>"}</span>.
          </CardTitle>
        </CardHeader>
        <CardContent className="flex flex-col gap-4">
          <p className="text-sm text-muted-foreground">{greeting || "Click below to ping Rust."}</p>
          <Button
            onClick={async () => setGreeting(await invoke<string>("greet", { name: "Orbit" }))}
          >
            Ping Rust backend
          </Button>
        </CardContent>
      </Card>
    </main>
  );
}
```

Tauri ships a default `greet` command in `src-tauri/src/lib.rs` — leave it as-is for the Hello World.

If a Claude design link was provided, follow [claude-design-import.md](claude-design-import.md) and use those visuals; auth code (if applicable) stays the same.

## Step 6 — Boot & hand off

```bash
npm run tauri dev
```

Confirm the window opens, Tailwind renders, the "Ping Rust" button calls the backend.

Hand off, including a clear paragraph about what is and isn't covered:

> Orbit scaffolded a Tauri 2 + Vite + React + TS + Tailwind project. Auth/backend [is wired to Convex via deep-link OAuth | was skipped — add it yourself later]. Production signing, OS-specific packaging, and updates are not configured. See `https://v2.tauri.app/distribute/` for next steps.

## Reminders

- Do not pretend Tauri is on par with web/mobile here. Be candid in the hand-off about gaps.
- Use `explore-docs` for almost every step in this file — Tauri 2 docs moved fast and the Rust side has more breaking changes than the JS side.
