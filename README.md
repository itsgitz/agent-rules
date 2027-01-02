# agent-rules

Shared global agent instructions in [`AGENTS.md`](AGENTS.md): the main agent plans and reviews, while subagents perform repo work in the thread's checkout.

## What’s inside AGENTS.md

- Roles and delegation: main agent plans and reviews; subagents do repo work, with harness and prerequisite checks before delegation.
- Models and effort: session model and reasoning choices need explicit approval; no silent fallback or substitution.
- Concurrency: main agent chooses sequential or parallel for independent work within user constraints and resources; heavy tasks run sequentially on low-spec machines with one heavy job by default.
- Safety: built-in T3 worktree behavior, one worktree per thread in other harnesses, and Conventional Commits; sensitive actions need approval.
- Herdr: session check, worktree rules, and lineup for workers in Herdr panes.
- Verification: evidence-based review with explicit failure, retry, and done criteria.
- Cleanup: limited to the currently running session and its subagents, by inventory table and approval.

`AGENTS.md` is authoritative; this summary omits exact rules.

## Install

```sh
git clone https://github.com/itsgitz/agent-rules.git
cd agent-rules
```

## Customize

Edit the Config section in `AGENTS.md` so your available models, provider,
reasoning effort, and resource limits apply to the linked files. Edits apply
at once, also after you create the links. If the pinned subagent model is
unavailable, delegation stops until you configure a supported alternative.

Note: local edits can conflict with `git pull`. Commit them on a local branch
before you pull.

## Pi prerequisite

Pi has no built-in subagents. Delegation requires the
[pi-subagents extension](https://github.com/tintinweb/pi-subagents).

```sh
pi install npm:@tintinweb/pi-subagents
pi list
```

If needed, enable it via `pi config`, then reload/restart Pi. This
installed-and-loaded prerequisite is checked before work; a missing package
blocks delegation.

## Link to your tools

Warning: these links affect all projects. Run the commands from the repo root,
so each link uses an absolute path. Links update when you run `git pull`. If
you move or delete this clone, the links break.

```sh
mkdir -p ~/.claude
ln -s "$PWD/AGENTS.md" ~/.claude/CLAUDE.md

mkdir -p ~/.pi/agent
ln -s "$PWD/AGENTS.md" ~/.pi/agent/AGENTS.md

mkdir -p ~/.codex
ln -s "$PWD/AGENTS.md" ~/.codex/AGENTS.md
```

Note: `ln -s` does not overwrite. If a target exists, `ln -s` fails. If that
file has your own rules, merge them into `AGENTS.md` before you link.

Check each link: `ls -lL ~/.claude/CLAUDE.md ~/.pi/agent/AGENTS.md ~/.codex/AGENTS.md`.
`ls -lL` shows an error for a broken link.

Note: the Pi path is singular (`agent`, not `agents`).

## Skills

| Skill | What it does |
|-------|--------------|
| [`verify`](skills/verify/README.md) | Makes the agent run a change and show evidence before it says the work is done. |

Each skill has its own install instructions.

## Overrides

`CODEX_HOME` and `PI_CODING_AGENT_DIR` override the Codex and Pi home
directories. For Pi/Codex, `AGENTS.override.md` can take precedence over
`AGENTS.md`.

## Sources

- Claude Code: https://code.claude.com/docs/en/memory
- Codex: https://learn.chatgpt.com/docs/agent-configuration/agents-md
- Pi: https://github.com/earendil-works/pi

Start a new session after installing so the new instructions take effect.
