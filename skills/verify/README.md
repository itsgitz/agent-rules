# verify

[`SKILL.md`](SKILL.md) is an agent skill. It makes the agent run a change
and show evidence before it says the work is done.

![Animation: a code change goes from the executor to the reviewer, and each check gets a result with evidence](../../docs/how-verify-works.gif)

## Skill folders

| Tool | Personal folder | Project folder |
|------|-----------------|----------------|
| Claude Code | `~/.claude/skills` | `.claude/skills` |
| Codex | `~/.agents/skills` | `.agents/skills` |
| Pi | `~/.agents/skills` | `.agents/skills` |
| OpenCode | `~/.config/opencode/skills` | `.opencode/skills` |
| Antigravity | `~/.gemini/config/skills` | `.agents/skills` |

Codex and Pi use the same personal folder, so one link is enough for both.

## Personal install

Install the skill with a symlink. It then works in all your projects.

Run the commands from the root of the `agent-rules` repo. Set `SKILLS` to the
personal folder of your tool. Do the steps again for each tool.

```sh
SKILLS=~/.claude/skills
mkdir -p "$SKILLS"
ls -ld "$SKILLS/verify" || ln -s "$PWD/skills/verify" "$SKILLS/verify"
ls -lL "$SKILLS/verify/SKILL.md"
```

- On the first install, `ls` shows "No such file or directory". This is correct,
  and the command then makes the link.
- If `verify` exists, the command does not make a link. If it is a different
  skill, move it out of the skills folder, then run the commands again.
- The last command shows an error if the link is broken.
- Start a new session in the tool. Then look for `verify` in its skill list.

## Project install

A personal install is for you only. To share the skill with a team, copy it into
the project.

Run the commands from the root of that project. Set `SKILLS` to the project
folder of your tool. Replace `/path/to/agent-rules` with the path of this repo.

```sh
SKILLS=.claude/skills
mkdir -p "$SKILLS"
ls -ld "$SKILLS/verify" || cp -r /path/to/agent-rules/skills/verify "$SKILLS/verify"
```

- Do this only if the project rules allow new skills.
- Commit the copy. Do not use a link, because the path does not exist on other
  machines.
- A copy does not update itself. When the skill changes, remove the old copy, then
  run the commands again.
- If you have a personal and a project `verify` skill, Claude Code uses the
  personal one. OpenCode uses the project one.
- If a project needs its own steps, use another name, for example
  `verify-shop-api`.
