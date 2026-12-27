# verify

[`SKILL.md`](SKILL.md) is an agent skill. It makes the agent run a change
and show evidence before it says the work is done.

Watch the 78-second video: [How verify works](../../docs/how-verify-works.mp4).

## Personal install

Install the skill with a symlink. It then works in all your projects.

Note: run the commands from the root of the `agent-rules` repo. First check the
path that you will link: `ls -ld ~/.claude/skills/verify` (Claude Code) or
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

## Project install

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
