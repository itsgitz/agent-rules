# agent-rules

Shared global agent instructions in [`AGENTS.md`](AGENTS.md): the main agent plans and reviews, while subagents perform repo work in the thread's checkout.

## What’s inside AGENTS.md

- Roles and delegation: main agent plans and reviews; subagents do repo work, with harness and prerequisite checks before delegation.
- Models and effort: session model and reasoning choices need explicit approval; no silent fallback or substitution.
- Concurrency: main agent chooses sequential or parallel for independent work within user constraints and resources; heavy tasks run sequentially on low-spec machines with one heavy job by default.
- Safety: built-in T3 worktree behavior, one worktree per thread in other harnesses, and Conventional Commits; sensitive actions need approval.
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

## Verify skill

`skills/verify/SKILL.md` is an agent skill. It makes the agent run a change
and show evidence before it says the work is done. Install it with a symlink.

Watch the 78-second video: [How verify works](docs/how-verify-works.mp4).

Note: run the commands from the repo root. First check the path that you will
link: `ls -ld ~/.claude/skills/verify` (Claude Code) or
`ls -ld ~/.agents/skills/verify` (Pi). If it exists, move it out of the skills
directory. Do not run `ln -s` on an existing directory or directory link: it
makes a second link inside it.

Claude Code:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/verify" ~/.claude/skills/verify
```

Pi:

```sh
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/verify" ~/.agents/skills/verify
```

Check the link that you made: `ls -lL ~/.claude/skills/verify/SKILL.md` or
`ls -lL ~/.agents/skills/verify/SKILL.md`.

### Project install

The links above install the skill for you only. To share it with a team, copy it
into the project. Run this from the root of that project, and replace
`/path/to/agent-rules` with the path of this repo.

Claude Code:

```sh
mkdir -p .claude/skills
cp -r /path/to/agent-rules/skills/verify .claude/skills/verify
```

Pi:

```sh
mkdir -p .agents/skills
cp -r /path/to/agent-rules/skills/verify .agents/skills/verify
```

- Do this only if the project rules allow new skills.
- Do not run `cp` if the `verify` folder exists there. Remove the old copy first.
- Commit the copy. Do not use a link, because the path does not exist on other
  machines.
- A copy does not update itself. Copy the skill again when it changes.
- In Claude Code, your personal `verify` skill replaces the project one. If a
  project needs its own steps, use another name, for example `verify-shop-api`.

## Overrides

`CODEX_HOME` and `PI_CODING_AGENT_DIR` override the Codex and Pi home
directories. For Pi/Codex, `AGENTS.override.md` can take precedence over
`AGENTS.md`.

## Sources

- Claude Code: https://code.claude.com/docs/en/memory
- Codex: https://learn.chatgpt.com/docs/agent-configuration/agents-md
- Pi: https://github.com/earendil-works/pi

Start a new session after installing so the new instructions take effect.
