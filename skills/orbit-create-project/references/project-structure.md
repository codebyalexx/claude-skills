# Project Structure — Clean & Maintainable

Shared conventions for every Orbit project. The exact folder set varies per stack — see the matching `*-stack.md` for the canonical tree. This file defines the **principles** that govern those trees and the rules to follow when adding new code.

## Principles

1. **Folders earn their existence.** If a directory has fewer than two files, it shouldn't exist yet. Inline first, extract later.
2. **Vertical over horizontal.** Group by feature/domain when the project grows. The boilerplate stays flat because there's no scale yet.
3. **One place to look.** Every concept (auth, UI primitives, data access, env reading) has exactly one canonical location.
4. **No `utils.ts` graveyards.** `lib/utils.ts` is reserved for the `cn()` helper and trivial sharing. Domain logic goes in domain files.
5. **No "shared" until shared.** Don't create a `components/shared/` until two screens import the same thing.

## Boilerplate ceiling

Orbit boilerplates ship with exactly these top-level frontend folders:

- `routes/` (TanStack) or `app/` (Expo) or `src/` (Tauri) — the framework's canonical place.
- `components/ui/` — UI primitives from shadcn or react-native-reusables. **Owned by the project**, edit freely.
- `lib/` — small, framework-glue files (auth-client, supabase client, env reader, `cn()`).
- `styles/` — global CSS only.

That's it. The following are **forbidden in the boilerplate** (add them when there's a reason):

- `src/features/`
- `src/services/`
- `src/hooks/` (one-off hooks live in the component that uses them; promote when reused)
- `src/types/` (types live next to the code that owns them)
- `src/constants/`
- `src/store/`
- `src/api/` (the framework provides this — TanStack route handlers, Convex functions, Supabase client)

## Naming

- Files & folders: `kebab-case`.
- React components: `PascalCase` exports from `kebab-case` files (`auth-card.tsx` exports `AuthCard`).
- Hooks: `useThing.ts` is fine (camelCase) because React expects that pattern.
- Tests: colocated, `<file>.test.ts`.

## Imports

- Configure a `~/*` (or `@/*`) path alias to `src/*`. Use it.
- Inside `convex/`, use relative imports — Convex's bundler is happiest that way.

## Env handling

- One `.env.local` (gitignored) and one `.env.example` (committed) per project.
- **Never** read `process.env` outside `lib/env.ts` (or its stack-equivalent). For TanStack Start: `import.meta.env.VITE_*`. For Expo: `process.env.EXPO_PUBLIC_*`. For Convex: server-side env via `npx convex env set`.
- Every key in `.env.local` has a corresponding placeholder in `.env.example`.

## Components

- shadcn (or RN-reusables) components live in `components/ui/` and are **owned** by the project — patch them in place, don't wrap them in a "real" component unless you actually need to.
- Page-level composition lives in the route file itself (TanStack `routes/index.tsx`, Expo `app/index.tsx`). Don't make a `<HomePage>` component that's only used once.

## Data layer

- **TanStack Start + Convex**: queries/mutations/actions live in `convex/`. Call them from routes via the `convexQueryClient` (or `fetchAuthQuery` for authed loaders).
- **Expo + Supabase**: data access goes through `src/lib/supabase.ts`. Until there's a second consumer, query directly from the screen.
- **Expo + Convex**: same as web, but using the RN Convex client.

## When the project grows

These are signals to refactor — *not* to pre-create:

- 3+ screens share the same data fetch → extract a `useThing.ts` hook.
- 3+ files import the same type → move it to `src/types.ts` (single file, not a folder).
- A feature has ≥4 files (screen + hook + types + utility) → promote to `src/features/<feature>/`.

Until the signal appears, **stay flat**.

## Linting & formatting

- Use the toolchain the scaffold picked (Biome by default for TanStack; ESLint+Prettier for Expo).
- Don't add custom ESLint rules in the boilerplate. The defaults are sufficient.
- TypeScript: `strict: true`. No `any` in the boilerplate.

## Git

- After scaffold + initial wiring, the boilerplate should be one commit:
  - Subject: `chore: orbit scaffold (<stack>)`
  - Body lists what was set up (auth, backend, UI, email).
- `.gitignore` must cover: `node_modules`, `.env.local`, `.expo/`, `dist/`, `.tanstack/`, `convex/_generated/`, `src-tauri/target/`.

## Anti-patterns

- ❌ Pre-creating empty folders to "be organized."
- ❌ A `barrel index.ts` at the top of every directory.
- ❌ Wrapping every shadcn component in a `<MyButton>` "in case we need to change it later."
- ❌ Putting business logic in `lib/utils.ts`.
- ❌ Creating a `constants.ts` for two strings.
