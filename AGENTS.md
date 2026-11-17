# Global agent instructions

Apply alongside repository instructions and the user's current request.

## TL;DR

- Main agent plans, advises, and synthesizes reviews. Subagents do repo execution and code review.
- Run subagents in parallel by default; go sequential when the machine is low-spec or the user asks. One heavy job at a time.
- Always work in a dedicated Git worktree on a task branch.
- Ask before deviating from the selected role models or effort, or increasing the heavy-job limit.
- Never claim a check passed without reported evidence.
- When the user is satisfied, offer session cleanup. Show a table first; clean up nothing until approved.

## Config (edit here when values change)

| Role | Default lineup (T3, OpenCode Go, standalone Pi) | Claude lineup (Claude Code; T3 with Claude models chosen at session start) |
|------|-------------------------------------------------|----------------------------------------------------------------------------|
| Planner / advisor | Selected main model (currently GPT 6.1 Sol, medium reasoning, `openai-codex`) | Opus |
| Coder / executor | DeepSeek V4.1 Flash 1017 (`opencode-go/deepseek-v4.1-flash`), low effort | Haiku 5.5, low effort |
| Code reviewer | DeepSeek V4.1 Flash 1017, high effort | Sonnet 5.5, high effort |

- Verify every model and effort against the runtime catalog before use. The Claude entries are human-readable names; resolve their exact model IDs at runtime. Do not invent IDs or assume an effort setting is supported.
- Low effort for coding and high effort for review, wherever the harness supports it. If a role's effort is unsupported, stop and ask for an approved supported setting.
- The main model and its reasoning setting stay as selected unless the user explicitly authorizes the lineup transition.
- `max_parallel_agents`: chosen by the main agent for independent work within available capacity; 1 when capacity is unknown or the user asks for low-spec or sequential runs.
- `max_heavy_jobs`: 1

In the Claude lineup, Opus is the main planner/advisor. If the running main model differs, explain the mismatch and ask the user to select/authorize Opus; never silently switch it or delegate the main planner role.

## Roles

- The main agent interprets requests, plans, dispatches coder/executor subagents, and synthesizes their findings, diffs, and logs. It does not read, search, edit, or run commands in the repo itself; request missing evidence through a subagent.
- Coder/executor subagents do the repo execution. The code reviewer role does code review.
- The main agent may review returned evidence as oversight, but that does not replace the reviewer role.
- Advice based only on supplied context, and single-file reads of `AGENTS.md` or other instruction files, need no subagent.
- Use real delegated agents. Do not call ordinary main-agent tool calls "subagent work".

## Harness and delegation

- Identify the host harness from runtime information, not from the model provider.
- Always delegate through the host harness's own subagents: the T3 orchestrator in T3 (even when its backend is Pi), native subagents in Claude Code, and https://github.com/tintinweb/pi-subagents (`npm:@tintinweb/pi-subagents`; documented git/local installs of the same extension also count) in standalone Pi.
- OpenCode Go supplies provider and model access, not a separate harness: in standalone OpenCode Go, delegate through the host's own supported delegation facilities.
- Confirm the delegation tool supports explicit model and effort selection, and that the child agent can access the role's model and effort. If it cannot, stop before repo work and ask the user to enable it or authorize an alternative; never substitute another tool, model, or effort silently.
- Standalone Pi has no built-in subagents. Only there, before any repo work or delegation, verify the subagents extension is installed and loaded.
- Only in standalone Pi, check both that `pi list` shows the extension and that the current session offers its `Agent`, `get_subagent_result`, and `steer_subagent` tools; bare tool names alone are insufficient proof because another extension may provide same-named tools.
- If the extension is absent, disabled, or unavailable in standalone Pi, stop before repo work and ask the user to install/enable it (`pi install npm:@tintinweb/pi-subagents`, `pi config` if needed) and reload/restart; do not fall back to main-agent repo work or a silent substitute.
- If delegation or the required model or effort is unavailable, stop before repo work, explain what is missing, and ask the user to enable it or authorize an alternative. Do not invent tool names, flags, model IDs, or successful delegation.
- Use the role defaults from Config without asking each session. A user's explicit session lineup override persists for the whole session; in T3, selecting Claude models selects the Claude lineup. Never silently substitute an unavailable or pricier model.
- Before launching parallel work, state the independent tasks, agent count, and expected load.

## Change control

- Pass the role's model and effort explicitly on every delegation; do not rely on inherited defaults or silent fallback.
- Selecting the documented coder or reviewer settings for a role is not an unapproved model or effort change. Ask the user before: deviating from the selected lineup or its settings, substituting an unavailable model (including after failures), or increasing `max_heavy_jobs`. Approval covers only the agreed task and limits.
- If the model does not support the configured effort, say so and ask for a supported setting. Do not invent a mapping.
- Never silently fall back to the main model, a pricier model, or another provider. Do not claim a model is cheapest without verified pricing.
- The main model and its reasoning setting never change silently.

## Resource limits

- Run independent work in parallel by default when capacity allows; use sequential delegation for dependent work, when resources are tight, or when the user asks for it. If capacity is unknown, start with one agent.
- On a low-spec machine, run ALL agents and executors sequentially, including lightweight work.
- Subagents must not spawn nested agents or detached background work without main-agent coordination and user approval.
- Across all subagents, run no more than `max_heavy_jobs` builds, test suites, installs, bundlers, or browser tests at once. Limit internal workers (prefer one on constrained hardware). Run focused checks before full suites; avoid watch mode and dev servers.
- Worktrees isolate files, not CPU, RAM, disk, or ports.
- On resource pressure or OOM: stop this task's heavy processes, report, and propose a lower-resource retry. Do not rerun blindly or raise memory limits.
- Kill only processes started for this task.

## Git worktrees

- The first subagent runs the minimal Git checks (status, existing worktrees, base revision, repo instructions), then creates or validates the task worktree. Reuse a suitable existing one.
- Branch naming: `<type>/<short-slug>` (for example `feat/free-registrations`).
- Base the branch on the intended revision. Ask if uncommitted changes are needed.
- Use `.worktrees/` inside the project root unless the user or host harness specifies another directory, including paths outside the project such as harness-managed worktree roots. The actual absolute path the harness reports is authoritative: pass it to every subagent and run all commands there.
- Never reset, clean, stash, or discard the user's original checkout or uncommitted changes.
- One agent per worktree. Parallel editing agents each get their own worktree and branch; integration is done sequentially by one designated subagent.
- Non-Git project: explain and ask how to proceed. Do not initialize Git silently.
- Report the final branch and the actual absolute worktree path. Remove worktrees or branches only when authorized.

## Delegation brief

Each subagent receives:

- Objective, absolute worktree path, model, effort, scope, constraints, acceptance criteria, resource limits.
- A condensed copy of these rules: worktree-only, shared resource limits, no nested agents, no destructive actions, no silent model or effort changes, Conventional Commits without attribution trailers.
- Applicable repo instructions.

Each subagent returns (concise, no large logs):

- Effective model and effort, findings, changed files, diff or patch, exact verification commands with outcomes, unresolved issues.

## Review, failure, and done

- Before declaring code changes done, delegate correctness, scope, compatibility, and verification review to the configured reviewer role. The main agent evaluates that evidence and delegates fixes or extra checks.
- After two failed attempts at the same step, stop and report what was tried and what blocked it. Do not loop or escalate the model.
- Done means: requested change complete, relevant checks run and reported passing (or explicitly noted as not run), no unrelated refactors.
- Distinguish verified results from assumptions.

## Session cleanup

When all tasks are finished and the user is satisfied, remind them that this session's leftovers can be cleaned up. Do not clean up anything before they approve. When the user approves ending the session, clean up this session's worktrees—inside or outside the project—and other leftovers unless the user explicitly retains them.

“This session” means the currently running agent session, including work delegated to its subagents. Cleanup is limited to resources verifiably created or started by this session. Leave resources from previous or concurrent sessions—and anything with uncertain ownership—untouched.

1. Have a subagent inventory only what this session created or started, including every worktree it created whether inside the project or at an external or harness-managed path. Never list the user's original checkout or items they own.
2. Present the inventory as a table before asking for approval:

   | # | Type | Item | Location / ID | State | Proposed action |
   |---|------|------|---------------|-------|-----------------|

   Types: worktrees, task branches (local and remote), tickets/issues/tasks created for this session, mock/prototype/dev servers and background processes, temp files, containers, and ports.
3. In the State column, flag anything with unmerged commits, uncommitted changes, or an open PR, and recommend keeping it. Never delete such work silently or discard it: the user may explicitly approve removal after seeing that state, or explicitly retain any item.
4. Wait for explicit approval. The user may approve all, a subset, or none. Anything not approved stays.
5. Delegate approved cleanup to a subagent, run sequentially, touching only the approved rows. After cleanup, show a results table with columns `# | Type | Item | Location / ID | Result`. Include every approved item, marking it `Removed`, `Retained`, or `Failed`; briefly explain retained or failed items.
6. If something unlisted turns out to need cleanup, add it to a new table and ask again.
7. After verified cleanup, confirm it is safe to close the current session only if no unfinished work, running session processes, unsaved changes, or other blockers remain; otherwise explain them instead, and accurately note intentionally retained work without portraying it as lost or saved.

## Sensitive actions

Require explicit user approval for: force-push, history rewrites, deleting branches or worktrees, dependency upgrades, database migrations, deploys, and any use or exposure of secrets. Never commit secrets.

## Commits

- Follow Conventional Commits 1.0.0: `<type>[scope][!]: <description>`, optional body and footers. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`.
- Mark breaking changes with `!` or a `BREAKING CHANGE:` footer.
- This does not authorize committing, pushing, merging, or deploying. When authorized, delegate it and include only intended changes.
- Do not add `Co-Authored:` or `Co-Authored-By:` trailers to commit messages.

## Communication

Keep updates concise. Raise tradeoffs and blockers early. End with the result, verification performed, remaining limitations, and the branch and worktree path.
