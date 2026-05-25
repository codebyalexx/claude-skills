# Web Stack — TanStack Start + Convex + better-auth + shadcn/ui + Resend

## Goal

A running TanStack Start app with:

- TypeScript + SSR.
- shadcn/ui + Tailwind for components.
- Convex as the backend/database (typed, reactive).
- better-auth on top of Convex for sessions, with **Google** as the social provider.
- Resend wired (but only sends when the user actually triggers an email).
- A Hello-World page that reflects the project's essence and shows the signed-in user (or a Google sign-in button if not authed).

**The user must end with `npm run dev` showing the app working.**

## Why this stack (one paragraph, for context)

TanStack Start is a thin, file-routed, Vite-powered React framework with first-class SSR and server functions — much lighter and more transparent than Next.js. Convex gives you a real-time, typed backend with zero-config functions and a developer experience that pairs cleanly with TS-first frontends. better-auth is the modern, framework-agnostic auth library (vs. NextAuth's quirks) and has an official Convex component (`@convex-dev/better-auth`). shadcn/ui is the de-facto modern component library — accessible, themable, code-owned. Resend is the simplest credible email API.

## Pre-flight checks

Before touching the filesystem:

1. Confirm the project name and **essence** captured in Step 1.
2. Confirm the target directory is empty.
3. Verify the user has:
   - Node 20+ installed (`node -v`).
   - A package manager (prefer `bun` if available, else `pnpm`, else `npm`).
   - A Convex account (the CLI will prompt-login on first run — fine).
   - A Google Cloud project with OAuth credentials (or be ready to create one — link them to the docs below).

Ask the user **once, upfront**: "Do you have a Google OAuth Client ID + Secret ready? If not, I'll pause and link you to the Cloud Console when we get there." Don't block on it now, but flag it.

## Step 1 — Scaffold

Spawn `explore-docs` to confirm the **current** TanStack Start CLI invocation (the CLI moves fast):

> Using Context7 MCP, fetch current docs for `@tanstack/cli`. I need the exact command to create a new TanStack Start app with TypeScript, file router, Tailwind (default), no example pages, and the package manager set to `<bun|pnpm|npm>`. Return only the final command. Under 80 words.

Typical 2026 command (verify before running):

```bash
npx @tanstack/cli create <project-name> \
  --template file-router \
  --package-manager bun \
  --toolchain biome \
  --no-examples \
  --tailwind
```

Run it, `cd` in, install deps. Confirm `npm run dev` (or `bun dev`) boots a blank app before proceeding.

## Step 2 — Apply clean structure

See [project-structure.md](project-structure.md) for the full layout. Web-app target tree:

```
<project-name>/
├── convex/                       # Convex backend (auto-created next step)
│   ├── _generated/
│   ├── auth.config.ts
│   ├── auth.ts                   # better-auth instance + helpers
│   ├── schema.ts
│   └── http.ts                   # auth routes
├── src/
│   ├── routes/
│   │   ├── __root.tsx
│   │   ├── index.tsx             # Hello World (essence-aware)
│   │   ├── _authed.tsx           # auth boundary layout
│   │   └── api/auth/$.ts         # better-auth API route
│   ├── components/
│   │   └── ui/                   # shadcn/ui components
│   ├── lib/
│   │   ├── auth-client.ts        # better-auth React client
│   │   ├── auth-server.ts        # convexBetterAuthReactStart
│   │   └── utils.ts              # cn() helper + small utils
│   ├── styles/globals.css
│   └── router.tsx
├── .env.local                    # real secrets (gitignored)
├── .env.example                  # template, committed
├── README.md
└── package.json
```

Do not add folders that aren't immediately used (no `src/features/`, no `src/services/` until there's actual code).

## Step 3 — Install shadcn/ui

Delegate to `explore-docs` if unsure, otherwise run:

```bash
npx shadcn@latest init -t start
```

When prompted, accept the defaults except:

- Base color: pick to match the essence (neutral by default; pick `zinc` for serious tools, `stone` for warm/personal, `slate` for technical/devtools).
- CSS variables: **yes** (themable).

Then install a starter set:

```bash
npx shadcn@latest add button card input label avatar dropdown-menu sonner
```

`sonner` is for toast notifications — useful for auth feedback.

## Step 4 — Install Convex

```bash
npm install convex
npx convex dev --once   # logs in and creates the deployment
```

The CLI will:

- Open a browser to authenticate the user.
- Create a project on their Convex dashboard.
- Write `CONVEX_DEPLOYMENT` to `.env.local` and `VITE_CONVEX_URL`.

Add `VITE_CONVEX_SITE_URL` manually (this is the HTTP routes URL, not the WebSocket URL). Get both from the Convex dashboard — they look like:

```
VITE_CONVEX_URL=https://<deployment>.convex.cloud
VITE_CONVEX_SITE_URL=https://<deployment>.convex.site
```

Add to `.env.example` with placeholders.

## Step 5 — Install better-auth + the Convex component

```bash
npm install better-auth @convex-dev/better-auth
```

Delegate to `explore-docs` for any breaking changes in the **current** Convex Better Auth integration, then wire it.

### `convex/auth.config.ts`

```ts
export default {
  providers: [
    {
      domain: process.env.CONVEX_SITE_URL,
      applicationID: "convex",
    },
  ],
};
```

### `convex/convex.config.ts`

```ts
import { defineApp } from "convex/server";
import betterAuth from "@convex-dev/better-auth/convex.config";

const app = defineApp();
app.use(betterAuth);
export default app;
```

### `convex/auth.ts`

```ts
import { createClient, type GenericCtx } from "@convex-dev/better-auth";
import { convex, crossDomain } from "@convex-dev/better-auth/plugins";
import { betterAuth } from "better-auth/minimal";
import { components } from "./_generated/api";
import type { DataModel } from "./_generated/dataModel";
import { query } from "./_generated/server";
import authConfig from "./auth.config";

const siteUrl = process.env.SITE_URL!;

export const authComponent = createClient<DataModel>(components.betterAuth);

export const createAuth = (ctx: GenericCtx<DataModel>) =>
  betterAuth({
    baseURL: process.env.CONVEX_SITE_URL,
    trustedOrigins: [siteUrl],
    database: authComponent.adapter(ctx),
    socialProviders: {
      google: {
        clientId: process.env.GOOGLE_CLIENT_ID!,
        clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      },
    },
    plugins: [crossDomain({ siteUrl }), convex({ authConfig })],
  });

export const getCurrentUser = query({
  args: {},
  handler: async (ctx) => authComponent.getAuthUser(ctx),
});
```

### `convex/http.ts`

```ts
import { httpRouter } from "convex/server";
import { authComponent, createAuth } from "./auth";

const http = httpRouter();
authComponent.registerRoutes(http, createAuth);
export default http;
```

### Configure Convex environment variables

These live on the Convex deployment, not in `.env.local`:

```bash
npx convex env set GOOGLE_CLIENT_ID "<paste from user>"
npx convex env set GOOGLE_CLIENT_SECRET "<paste from user>"
npx convex env set SITE_URL "http://localhost:3000"
npx convex env set BETTER_AUTH_SECRET "$(openssl rand -base64 32)"
```

**Pause here.** Ask the user for the Google credentials. Link them to:

> https://console.cloud.google.com/apis/credentials → Create Credentials → OAuth client ID → Web application.
>
> **Authorized redirect URI** for local dev: `<VITE_CONVEX_SITE_URL>/api/auth/callback/google` (e.g., `https://your-deployment.convex.site/api/auth/callback/google`). For production, add the deployed URL too.

Do not move past this step with placeholder secrets.

## Step 6 — Frontend auth wiring

### `src/lib/auth-client.ts`

```ts
import { createAuthClient } from "better-auth/react";
import { convexClient, crossDomainClient } from "@convex-dev/better-auth/client/plugins";

export const authClient = createAuthClient({
  baseURL: import.meta.env.VITE_CONVEX_SITE_URL,
  plugins: [crossDomainClient(), convexClient()],
});
```

### `src/lib/auth-server.ts`

```ts
import { convexBetterAuthReactStart } from "@convex-dev/better-auth/react-start";
import { api } from "../../convex/_generated/api";

export const {
  handler,
  getToken,
  fetchAuthQuery,
  fetchAuthMutation,
  fetchAuthAction,
} = convexBetterAuthReactStart({
  convexUrl: import.meta.env.VITE_CONVEX_URL,
  convexSiteUrl: import.meta.env.VITE_CONVEX_SITE_URL,
  jwtCache: { enabled: true, expirationToleranceSeconds: 30 },
});
```

### `src/routes/api/auth/$.ts`

```ts
import { createAPIFileRoute } from "@tanstack/react-start/api";
import { handler } from "~/lib/auth-server";

export const APIRoute = createAPIFileRoute("/api/auth/$")({
  GET: ({ request }) => handler(request),
  POST: ({ request }) => handler(request),
});
```

## Step 7 — Hello World page

Goal: a single page that reflects the project's essence and either:

- Shows a **Google sign-in button** if the user is signed out.
- Shows **`Welcome, <name>` + Sign out** if signed in.

Use shadcn `Button`, `Card`, `Avatar`, `Sonner` (for toast on sign-in error).

```tsx
// src/routes/index.tsx
import { createFileRoute } from "@tanstack/react-router";
import { Button } from "~/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "~/components/ui/card";
import { authClient } from "~/lib/auth-client";

export const Route = createFileRoute("/")({ component: Home });

function Home() {
  const { data: session, isPending } = authClient.useSession();

  return (
    <main className="grid min-h-svh place-items-center bg-background p-6">
      <Card className="w-full max-w-md">
        <CardHeader>
          <CardTitle>
            {/* essence-aware title written by Claude based on the user's answer */}
            Hello — your <span className="font-semibold">{"<essence>"}</span> is taking off.
          </CardTitle>
        </CardHeader>
        <CardContent className="flex flex-col gap-4">
          {isPending ? (
            <p className="text-sm text-muted-foreground">Loading…</p>
          ) : session ? (
            <>
              <p>Welcome, {session.user.name ?? session.user.email}.</p>
              <Button variant="outline" onClick={() => authClient.signOut()}>
                Sign out
              </Button>
            </>
          ) : (
            <Button
              onClick={() =>
                authClient.signIn.social({ provider: "google", callbackURL: "/" })
              }
            >
              Sign in with Google
            </Button>
          )}
        </CardContent>
      </Card>
    </main>
  );
}
```

If the user provided a Claude design link, follow [claude-design-import.md](claude-design-import.md) before writing this component — the imported design takes precedence; only the auth logic above is mandatory.

## Step 8 — Resend (lightweight wiring, no email sent yet)

```bash
npm install resend
```

Create `convex/email.ts`:

```ts
import { action } from "./_generated/server";
import { v } from "convex/values";
import { Resend } from "resend";

export const sendWelcome = action({
  args: { to: v.string(), name: v.string() },
  returns: v.null(),
  handler: async (_ctx, { to, name }) => {
    const resend = new Resend(process.env.RESEND_API_KEY!);
    await resend.emails.send({
      from: process.env.RESEND_FROM ?? "Acme <onboarding@resend.dev>",
      to: [to],
      subject: "Welcome!",
      text: `Hi ${name}, welcome aboard.`,
    });
    return null;
  },
});
```

Set the Convex env:

```bash
npx convex env set RESEND_API_KEY "<ask user; can be left empty for now>"
npx convex env set RESEND_FROM "Acme <onboarding@resend.dev>"
```

If the user does not provide a Resend key, leave `RESEND_API_KEY` unset and put a comment in `README.md` explaining how to add it later. **Do not** call `sendWelcome` automatically — it's just wired and ready.

## Step 9 — `.env.example` and `README.md`

Write `.env.example` with **every** key the project reads, with placeholders:

```
# Convex (auto-populated by `npx convex dev`)
CONVEX_DEPLOYMENT=
VITE_CONVEX_URL=
VITE_CONVEX_SITE_URL=

# Set on the Convex deployment, not locally:
#   npx convex env set GOOGLE_CLIENT_ID ...
#   npx convex env set GOOGLE_CLIENT_SECRET ...
#   npx convex env set BETTER_AUTH_SECRET ...
#   npx convex env set SITE_URL http://localhost:3000
#   npx convex env set RESEND_API_KEY ...        # optional
#   npx convex env set RESEND_FROM "Acme <onboarding@resend.dev>"
```

`README.md` (≤40 lines): essence, prereqs, run commands, env setup, link to better-auth docs and Convex docs. No fluff.

## Step 10 — Boot it

In two terminals:

```bash
npx convex dev     # terminal 1
npm run dev        # terminal 2 (or `bun dev`)
```

Open `http://localhost:3000`. Click Sign in with Google. Confirm you can sign in and out. If anything errors, fix it before declaring done.

## Done

Hand off with:

- Path to project.
- Two-terminal run command.
- "Auth: Google via better-auth on Convex. Email: Resend (key optional, set when needed). UI: shadcn/ui."
- Suggested next steps: define a Convex schema for the user's domain entity, add a protected route via `_authed.tsx`, deploy.
