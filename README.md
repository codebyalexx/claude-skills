# claude-skills

My personal collection of Claude Code skills and subagents. Mirrored from
my live `~/.claude/` so I can clone it onto a fresh machine — and so
teammates can pick up the same toolkit.

## What's inside

### `skills/` — slash commands
Each subdirectory is a Claude Code skill, invoked with `/<skill-name>`.

**The headliner is [`workflow-apex-free`](skills/workflow-apex-free/)** (and
its sibling [`apex`](skills/apex/)) — a structured Analyze → Plan → Execute →
Validate loop with parallel subagents and self-validation. Use it for any
non-trivial feature or bug fix: `/workflow-apex-free <task description>`.

Flags worth knowing:
- `-a` / `--auto` — autonomous mode (skip the approval prompts)
- `-s` / `--save` — persist outputs to `.claude/output/apex/`
- `-e` / `--economy` — no subagents, save tokens
- `-r` / `--resume <task-id>` — resume a previous APEX run

Other skills cover: commits (`commit`, `caveman-commit`), PR workflow
(`create-pr`, `fix-pr-comments`, `review`), refactoring helpers
(`fix-errors`, `fix-grammar`, `merge`), scaffolding (`oneshot`,
`orbit-create-project`), meta-tools (`skill-creator`, `subagent-creator`,
`prompt-creator`), MCP integrations (`context7-mcp`, `supabase`), and a
handful more. Run `/find-skills` from Claude Code to discover them
interactively.

### `agents/` — subagents
Custom Task-tool subagents that several of the skills (including
`workflow-apex-free`) call out to:

- `action` — conditional action executor
- `explore-codebase` — focused codebase exploration
- `explore-docs` — library doc lookups via Context7 MCP
- `websearch` — quick web search wrapper

## Install

> The simplest install is to **symlink** the two directories into your
> `~/.claude/` config — that way `git pull` here updates them all at once.

```bash
git clone https://github.com/codebyalexx/claude-skills.git ~/Developer/claude-skills

# Back up anything you already have, then link:
mkdir -p ~/.claude
[ -d ~/.claude/skills ] && mv ~/.claude/skills ~/.claude/skills.backup.$(date +%s)
[ -d ~/.claude/agents ] && mv ~/.claude/agents ~/.claude/agents.backup.$(date +%s)
ln -s ~/Developer/claude-skills/skills ~/.claude/skills
ln -s ~/Developer/claude-skills/agents ~/.claude/agents
```

Restart Claude Code (`/exit` then relaunch) so it re-scans the skills
directory. Verify with `/find-skills` or just type `/` and look for
`apex` / `workflow-apex-free` in the list.

### Don't want symlinks?
Copy instead — you'll just need to re-copy after each `git pull`:

```bash
git clone https://github.com/codebyalexx/claude-skills.git /tmp/claude-skills
mkdir -p ~/.claude/skills ~/.claude/agents
cp -R /tmp/claude-skills/skills/* ~/.claude/skills/
cp -R /tmp/claude-skills/agents/* ~/.claude/agents/
```

## Cherry-picking just one skill

If you only want APEX (and the agents it depends on):

```bash
git clone --depth 1 https://github.com/codebyalexx/claude-skills.git /tmp/cs
mkdir -p ~/.claude/skills ~/.claude/agents
cp -R /tmp/cs/skills/workflow-apex-free ~/.claude/skills/
cp -R /tmp/cs/skills/apex ~/.claude/skills/
cp -R /tmp/cs/agents/* ~/.claude/agents/
```

## Notes & credits

These skills come from a mix of sources: some are mine, some are from
public Claude Code skill packs, and some are forks I've tweaked over
time. Each skill's own `SKILL.md` should give attribution where it
applies. Treat this repo as a snapshot of my working config, not a
curated marketplace — anything broken on your machine is fair game to
patch and PR back.

No secrets, no API keys, no personal absolute paths are baked into these
files. If you spot something that looks like one, open an issue.
