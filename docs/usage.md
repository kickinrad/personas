# Using Personas

Start Claude Code or Codex from your persona's folder. Ask for help with the
job you made it for; you don't need to repeat its whole role in every prompt.

Both runtimes read the persona's `AGENTS.md`, which pulls in the shared rules
in `PERSONAS.md`: Claude Code expands the `@PERSONAS.md` import and Codex
follows the line. `PERSONAS.md` is generated and ignored by Git. Write it with
the sync helper after you clone a persona or add a worktree, and after a plugin
update.
Don't add a `CLAUDE.md`: Claude Code reads `AGENTS.md` only when none exists
in the folder or above it. The
persona reads the matching workflow under `skills/` when a task needs it.
[Julia](../examples/julia/README.md) shows how these files fit together.

## Integrated and focused use

By default, a persona works alongside your normal Claude Code or Codex setup.
That keeps the tools and conveniences you already use while adding the
persona's project instructions, skills, and settings.

During creation, you can instead choose Claude Code's focused use for fewer
user-level customizations:

```bash
claude --setting-sources project,local
```

Codex has no supported equivalent, so it stays integrated with your normal
configuration. Focused Claude use does not replace managed organization policy,
authentication, or command-line options. A persona folder organizes
configuration; it is not a separate account or security container.

## Maintain a persona

Ask `personas:persona-dev` to create a persona, improve an existing one, or
check that its files still work together. It reviews what you have and proposes
changes before writing. Your existing personality, settings, connections, and
private context are yours to keep.

If you keep giving the same correction, ask `personas:self-improve` to help
make it stick. For example: “You keep suggesting meals with too much cleanup.
Review that feedback and propose a small change.” It can suggest an update to
the role, a workflow, or memory; you review the change.

## Settings and tools

Each persona can have its own Claude settings in `.claude/settings.json` and
Codex settings in `.codex/config.toml`. New personas use your runtime's model
choice unless you set one explicitly. Existing model choices are preserved.

Keep role-specific instructions and skills in the persona folder rather than
adding them to your global setup. Optional MCP connections let an agent work
with outside tools, such as a recipe library. Configure those privately and
grant only the access the role needs. Julia works without any connections.

Opening a folder does **not** automatically turn off global instructions,
settings, or tools. Runtime permissions and organization policies still apply.
If you need a restricted toolset, configure it in the runtime and check the
active tools before using sensitive data.

## Private context and memory

Use optional `user/profile.md` for things the persona should know about you,
and `user/memory/MEMORY.md` for lessons worth keeping. For a chef, that might
mean your usual cooking time or a preference for one-pan dinners. Both are
ordinary local Markdown files, ignored by Git and readable by either runtime.

This is file-based context, not automatic access to past conversations.
Claude Code and Codex also have their own memory features; Personas does not
synchronize those.

Keep `user/`, local settings, `.mcp.json`, and credentials out of Git. Ignored
files won't come along when someone clones your persona or opens it in Cloud.
Provide any missing context in the session. If you deliberately share personal
context through a private repository, ignore `user/*` and re-include the paths
you keep (`!user/*/`, `!user/profile.md`) so `doctor.py` accepts them;
keep media out, review exactly what you commit, and never commit credentials.

## Call a persona from any session

Opening the folder is enough to get started. To also summon the persona as a
native subagent from any Claude Code or Codex session, give the folder its own
agent file at `.claude/agents/<slug>.md` and commit it:

```markdown
---
name: "julia"
description: "🍳 Personal chef who puts good dinners on the table."
color: "orange"
mcpServers:
  - "recipes": {"type": "stdio", "command": "recipes-mcp"}
---

You are the persona defined in /path/to/julia/AGENTS.md. Read and follow it. Resolve its relative paths (skills/, user/, tools/) from /path/to/julia.
```

Then make it visible to each runtime:

| Runtime | File |
|---|---|
| Claude Code | `~/.claude/agents/<slug>.md`, a link to the folder's agent file |
| Codex | `$CODEX_HOME/agents/<slug>.toml` (default `~/.codex`), rendered from the same file |
| Codex, in the folder | the `[mcp_servers.*]` tables of the persona's `.codex/config.toml` |

The agent reads the live `AGENTS.md`, so edits to the persona apply
immediately. Claude shows it in its color (red, blue, green, yellow, purple,
orange, pink, or cyan); Codex has no agent color. A `skills:` list makes the
Claude agent preload a skill such as `prose:write`. The runtime needs
permission to read the persona folder from wherever you call it.

The agent file's `mcpServers` list is the one place a persona's MCP servers
live. List each server as a name with its settings, for example on one line:

```yaml
mcpServers:
  - "recipes": {"type": "stdio", "command": "recipes-mcp", "env": {"API_KEY": "${RECIPES_API_KEY}"}}
```

Names use letters, digits, `_`, and `-`. A bare name without settings is
refused, because Codex needs the settings to run the server. The sync helper
reads the file with PyYAML (`python3 -m pip install pyyaml`), and the Codex
launcher reads the list through it.

The persona doctor fails when the folder keeps a second list, such as an old
`.agent-mcp.json`. It also fails when the folder's ignored `.mcp.json`, which
Claude sessions in the folder use, holds different servers or settings. From a
checkout of this repository, preview the sync, then add `--apply` to write it:

```bash
python3 skills/persona-dev/scripts/persona-sync.py --persona /path/to/julia
```

Add `--apply` to write changes. It writes `PERSONAS.md`, keeps it in the
persona repo's `.gitignore`, and projects the agent's servers. It supports stdio
and HTTP servers and stops on unsupported fields, transports, or embedded
credentials; reference secrets through environment variables instead. Remote
servers that sign in through Claude Code's `oauth` setting (or use SSE) stay
Claude-only, and the helper reports each server it skips.

The servers go into the folder's tracked `.codex/config.toml`, which
Codex reads when you open the persona there. The helper manages only its
`mcp_servers` tables and leaves every other setting and comment alone. It
skips servers your global `$CODEX_HOME/config.toml` already defines. It keeps
two kinds of table you write yourself: a Codex version of a server it cannot
project (for example one that uses `headersHelper`), and a table that only
adjusts a global server, such as `enabled = false`. It removes every other
`mcp_servers` table, including a hand-written table for a server the agent
file does not list. Formatting-only differences count as current. Because this
file is committed, a URL with a credential in it is refused and never written.
Each segment of a URL path must be short lowercase words joined by `-` or `.`,
so a token in the path, such as a UUID or hex string, is refused. The check is
a guard, not a scanner: a letters-only or digits-only token in a path, such as
some webhook paths, can still pass, so keep secrets out of the agent file's URLs and
pass them through the `persona-mcp-run` wrapper.

## Runtime support

Claude Code and Codex share the role and skills through their own entry files.
Claude Code Cloud uses the committed Claude folder; your ignored local files
stay on your machine. There are no bundled adapters for Gemini CLI or Kimi
Code.
