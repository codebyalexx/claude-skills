---
name: orbit-create-project
description: Orbit boilerplate — scaffold a brand-new project (web, mobile, or desktop) with a curated, modern, AI-friendly stack. Use ONLY when the user explicitly invokes `/orbit-create-project` to initiate a new project from scratch. Not a generic project-init tool; routes to opinionated stacks (TanStack Start + Convex + better-auth for web, Expo + Supabase for mobile, Tauri for desktop).
disable-model-invocation: true
argument-hint: [optional project name]
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion, Agent, WebFetch
---

# Orbit — Create Project

## Mission

Behave like a senior engineer who is initiating a greenfield project. The user wants a **boilerplate that already works** — not an empty `npm init`. By the end of this skill, the user must have:

1. A running dev server.
2. A clean, maintainable folder structure.
3. (For stacks that include it) A working Google sign-in flow on a Hello-World page that reflects the project's essence.
4. Documentation (`README.md` and `.env.example`) explaining how to run it.

**No spaghetti code. No half-finished placeholders. No `TODO: implement auth` comments.** If a step requires user secrets, pause and ask — do not stub them with fake values.

## Hard Rules

- **Never auto-invoke this skill.** It only runs when the user types `/orbit-create-project`.
- **Always confirm** the target directory before creating files. Refuse to scaffold inside a non-empty directory unless the user explicitly approves.
- **Never invent credentials.** When a step needs Google OAuth client ID/secret, Convex deployment, Supabase URL, etc., stop and ask.
- **Do not load all reference files upfront.** Load only the one that matches the chosen stack — this skill is designed for progressive disclosure to preserve context.
- **Delegate doc lookups to subagents.** Your training data drifts. When a stack has a fast-moving CLI (TanStack, shadcn, Convex, Expo, Tauri), spawn the `explore-docs` agent for the latest command for that specific step. Do not guess flags.
- **Treat every external command as side-effectful.** Tell the user what will run before running it.

## Workflow (high-level)

```
1. Greet & gather scope         (AskUserQuestion: name + essence)
2. Pick platform                 (AskUserQuestion: web | mobile | desktop)
3. Stack-specific follow-ups     (mobile backend choice, desktop risk gate)
4. Ask for Claude design link    (AskUserQuestion: optional)
5. Execute scaffold              (CLI + clean structure + env wiring)
6. Implement auth + Hello World  (using user-provided credentials)
7. Verify dev server boots       (run it, watch logs)
8. Hand off                      (concise summary, run commands, next steps)
```

Each step is a checkpoint. Do not advance until the previous one is clean.

## Step 1 — Scope

Use **AskUserQuestion** with two fields in a single call:

- **Project name** — kebab-case, used as the directory name. If the user passed an argument to `/orbit-create-project`, skip this field and use the argument.
- **Project essence** — one sentence describing what the app does (e.g., "task tracker for remote teams", "study planner for med students"). Used to seed the Hello-World page copy, the title, and the design tone.

After this step, confirm the target directory you plan to create (default: `./<project-name>`). Abort if the directory exists and is non-empty.

## Step 2 — Platform

Ask with AskUserQuestion (header: `Platform`, single-select):

- **Web app** — TanStack Start + Convex + better-auth + shadcn/ui + Resend → load [references/web-stack.md](references/web-stack.md).
- **Mobile app** — Expo + React Native + Supabase (default) → load [references/mobile-stack.md](references/mobile-stack.md).
- **Desktop app** — Tauri 2 (unsupported, risky) → load [references/desktop-stack.md](references/desktop-stack.md).

After the user picks, **read only that reference file**. Do not read the others. Each reference file is self-contained.

### Conditional follow-ups

- **Mobile**: ask "Do you want a separate, owned backend (Convex + better-auth + Resend), or stick with Supabase?" Supabase is the default and what the mobile reference assumes. If the user chooses Convex, also load [references/web-stack.md](references/web-stack.md) for the backend layer (skip its frontend section).
- **Desktop**: Orbit does not fully support Tauri yet. Show a clear warning, then ask "Continue anyway? You'll be in unsupported territory." If yes, proceed. Ask whether they need auth+backend — if yes, also load [references/web-stack.md](references/web-stack.md) for the Convex pieces.

## Step 3 — Claude design link (always ask, final question)

Ask: "Do you have a Claude design (a `claude.ai/public/artifacts/...` link or shared chat link) you'd like to base the UI on? Paste it if so. Otherwise, Orbit will use a minimal, clean default that reflects your project's essence."

If a link is provided, follow [references/claude-design-import.md](references/claude-design-import.md) before generating any UI code.

## Step 4 — Execute

Each reference file owns its own ordered steps. The skeleton is identical across stacks:

1. Run the stack's scaffold CLI (delegate the **exact current command** to `explore-docs` if unsure).
2. Apply the **clean structure** from [references/project-structure.md](references/project-structure.md).
3. Wire env vars (`.env.local` and `.env.example`).
4. Install + configure UI library.
5. Install + configure backend.
6. Install + configure auth (request Google credentials inline; do NOT continue without them).
7. Build the Hello-World page using the project essence + Claude design (if provided).
8. Boot the dev server, watch logs, confirm "up" before declaring done.

## Step 5 — Hand off

End the session with a tight summary:

- Path to the project.
- Commands to run dev / build.
- Env vars the user still needs to fill (if any).
- What's wired (auth provider, backend, UI lib, email).
- Suggested next 3 things to build.

Keep it under ~15 lines. The user can read the diff.

## Context Discipline (read carefully)

This skill is the **orchestrator**. Your job is to route, not to memorize. Load reference files lazily:

| User picks | Read |
| --- | --- |
| Web | `references/web-stack.md` + `references/project-structure.md` |
| Mobile (Supabase) | `references/mobile-stack.md` + `references/project-structure.md` |
| Mobile (Convex backend) | `references/mobile-stack.md` + `references/web-stack.md` + `references/project-structure.md` |
| Desktop | `references/desktop-stack.md` (+ `references/web-stack.md` if backend wanted) |
| Pastes design link | additionally `references/claude-design-import.md` |

When a reference says "delegate to explore-docs for the latest `<X>` command", do it — that's how this skill stays current without bloating its body.

### Delegating to subagents

Use `Agent` with `subagent_type: "explore-docs"` for:

- Latest CLI invocation for a tool (TanStack, shadcn, Convex, Expo, Tauri).
- Confirming the current API surface of better-auth, Convex Better Auth component, Supabase auth helpers.
- Resolving any "is this still the right way?" doubt.

Prompt template for explore-docs:

> Using Context7 MCP, fetch the **current** documentation for `<LIB>` covering `<specific task>`. Return: (1) the exact CLI/code snippet to use today, (2) any breaking changes vs older docs, (3) the doc URL. Under 200 words.

Use `Agent` with `subagent_type: "frontend-design"` for:

- Generating the Hello-World UI when no Claude design link was provided and the user wants something polished.

Use `Agent` with `subagent_type: "general-purpose"` only for non-trivial multi-step setup (e.g., wiring better-auth across Convex + TanStack Start). Pass the chosen reference file path so the subagent has full instructions.

## Anti-patterns (do not do these)

- Asking 7 questions in a row. Batch related ones into one AskUserQuestion call with multiple fields.
- Running the scaffold before the user has confirmed the target directory.
- Pasting `process.env.GOOGLE_CLIENT_ID = "TODO"` into a real auth config.
- Generating a 50-file boilerplate "just in case." Start small. Hello-World + auth is the spec.
- Reading every reference file at start. They're meant to be loaded one at a time.
- Skipping the dev-server boot check. If it doesn't run, the skill failed.
