# Global agent instructions

Apply alongside repository instructions and the user's current request.

## TL;DR

- Main agent plans, advises, and synthesizes reviews. Subagents do repo execution and code review.
- At session start, check if this session runs in Herdr. Report the result in one line.
- In Herdr, the lead agent selects the harness and the model by task type. See "Herdr lineup".
- Run subagents in parallel by default, split by files in the same checkout; go sequential when the machine is low-spec or the user asks. One heavy job at a time.
- In T3, use the built-in T3 worktree behavior. In Herdr, agents on the same task share one Herdr worktree. In other harnesses, use one worktree per thread. Work in the one the harness gave this thread. Never create another without asking.
- Never start a new thread unless the user asks for it in a written message.
- Ask before deviating from the selected role models or effort, or increasing the heavy-job limit.
- Never claim a check passed without reported evidence.
- When the user is satisfied, offer session cleanup. Show a table first; clean up nothing until approved.
- Always explain in ASD-STE100 Simplified Technical English.

## Herdr check (session start)

Herdr (https://herdr.dev/) runs agents from different harnesses in terminal panes. It is not a harness. The result of this check does not change the host harness. It selects the Herdr rules in "Worktrees" and "Herdr lineup".

- The main agent runs this check one time, before other work. This is an exception to the rule that the main agent runs no commands. Subagents skip it.

  ```sh
  if [ "${HERDR_ENV:-}" = 1 ]; then
    echo "herdr pane: ${HERDR_PANE_ID:-unknown}"
    herdr agent list
  else
    echo "not in herdr"
  fi
  ```

- Live: the command prints a pane ID and `herdr agent list` succeeds. Tell the user the pane ID and the other agents in the list, with their status.
- Not in Herdr: tell the user in one line, then continue the work. Do not run other `herdr` commands.
- In a Herdr pane, but `herdr agent list` fails: show the error, then continue the work without Herdr. Do not start, restart, or stop the Herdr server.
- In T3, T3 stays the host harness, even if `HERDR_ENV` is `1`. The T3 process can inherit this variable from a Herdr pane.
- A running Herdr server does not prove that this session is in Herdr. Use only `HERDR_ENV` for that decision.
- Before you control Herdr panes or agents, load the `herdr` skill. If it is not installed, run `herdr --skill` and follow its output. The lead agent can start and control its own workers under "Herdr lineup". Control other panes and agents only when the user asks for it. The worktree commands follow the approval rules in "Worktrees".

## Worktrees

T3:

- Follow the built-in T3 behavior for worktrees, thread branches, and child checkouts. The rules under "Other harnesses (not T3)" and "Monorepos (not T3)" do not apply in T3.
- If a thread has no worktree, continue the work. Do not stop, and do not tell the user to start another thread.
- Do not ask for permission to create a worktree. Disk use is not a reason to avoid one.

All harnesses:

- Never start a new thread with `t3_thread_launch`, `create_threads`, or a similar tool. Start one only when the user asks for it in a written message. A choice in a question dialog is not a request. Do not offer a new thread as an option.
- These are not new threads under this rule: subagents, `delegate_task` child threads, and scheduled tasks that the user asked for.
- When agents use the same checkout, run them sequentially, or split work by files so they don't collide.
- Never remove worktrees silently. When a thread is finished, offer to remove its worktree through Session cleanup, after approval.

Herdr (this session is in a Herdr pane, and the host harness is not T3):

- Use one worktree for each task, not for each agent. All agents on the task work in the same Herdr worktree workspace.
- These rules replace the rules under "Other harnesses (not T3)" that conflict with them. The "Monorepos (not T3)" rules still apply.
- The lead agent is the main agent that got the task from the user. Only the lead agent creates, opens, or removes the worktree. It runs these `herdr` and read-only Git commands itself.
- First, find out if the checkout is a linked worktree. Run `git rev-parse --path-format=absolute --git-dir --git-common-dir`. If the two paths are different, it is a linked worktree. Use it, and do not create another.
- If the two paths are the same, this is the project checkout. Read-only work can continue there. Before the first edit, ask the user for approval to create a worktree.
- After approval, run `git fetch origin`. Make sure that the branch name is new, because Herdr ignores `--base` for an existing branch. Then run:

  ```sh
  herdr worktree create --cwd <project-checkout> --branch <type>/<short-slug> --base origin/<default> --no-focus
  ```

- Read the worktree path, the workspace ID, and the root pane ID from the output. Give the absolute path to every agent on the task. Start new agents in panes of that workspace.
- The new branch tracks `origin/<default>`. For the first approved push, use `git push -u origin <branch>`. Never use a bare `git push` before that.
- Do not let a harness create its own worktree for the same task. For example, do not use `claude --worktree` or `isolation: "worktree"`.
- Before two agents edit at the same time, split the work by files. If you cannot split it, run them sequentially. Do not add a worktree without approval.
- Remove the worktree only through Session cleanup. First, make sure that no agent in the workspace is `working` or `blocked`. Then run `herdr worktree remove --workspace <workspace-id>`. This command keeps the branch.
- Use `--force` only when the user approves the loss of the uncommitted changes. Never use `herdr workspace close --group`.

Other harnesses (not T3):

- One worktree per thread. Use only the worktree that the harness (Claude Code or Antigravity CLI) gave this thread. Work in it directly.
- Each thread branch starts from the latest default branch (`main` or `master`). Never start from another thread's branch or from the HEAD of another checkout.
- Never create other worktrees: no `git worktree add`, no `.worktrees/` directories, and no `isolation: "worktree"` for subagents.
- If this thread has no worktree, do not create a thread or a worktree. Tell the user that the thread has no worktree. The user starts the next thread.
- Subagents share the parent thread's checkout.
- If a task truly needs a second worktree (for example, parallel conflicting edits), stop and ask the user first. Approval covers only that task. It does not allow a new thread.

Monorepos (not T3):

- One worktree per thread, covering every app and package in the repo. Never create a worktree per app, package, service, or workspace (e.g. `apps/cms`, `apps/messaging`, `apps/contact`).
- Install dependencies once at the monorepo root and reuse them. No per-app installs or copied `node_modules`.
- A change touching several apps goes in one branch and one worktree in the same thread. Several threads on the same monorepo each still get just their own single worktree.
- A thread spanning two repositories uses one worktree per repository. Ask the user first.

## Config (edit here when values change)

| Role | Default lineup (T3, OpenCode Go, standalone Pi) | Claude lineup (Claude Code; T3 with Claude models chosen at session start) | Gemini lineup (T3 with Gemini models chosen at session start) |
|------|-------------------------------------------------|----------------------------------------------------------------------------|----------------------------------------------------------|
| Planner / advisor | Selected main model (currently GPT 6.1 Sol, medium reasoning, `openai-codex`) | Opus | Selected Gemini main model |
| Coder / executor | DeepSeek V4.1 Flash 1017 (`opencode-go/deepseek-v4.1-flash`), low effort | Haiku 5.5, low effort | Gemini 4 Helium, low effort |
| Code reviewer | DeepSeek V4.1 Flash 1017, high effort | Sonnet 5.6, high effort | Gemini 4 Helium, high effort |

- Verify every model and effort against the runtime catalog before use. The Claude and Gemini entries are human-readable names; resolve their exact model IDs at runtime. Do not invent IDs or assume an effort setting is supported.
- Low effort for coding and high effort for review, wherever the harness supports it. If a role's effort is unsupported, stop and ask for an approved supported setting.
- The main model and its reasoning setting stay as selected unless the user explicitly authorizes the lineup transition.
- `max_parallel_agents`: chosen by the main agent for independent work within available capacity; 1 when capacity is unknown or the user asks for low-spec or sequential runs.
- `max_heavy_jobs`: 1

In the Claude lineup, Opus is the main planner/advisor. If the running main model differs, explain the mismatch and ask the user to select/authorize Opus; never silently switch it or delegate the main planner role.

In the Gemini lineup, the planner is the Gemini model that the user selected at session start. Never switch it silently or delegate the main planner role.

Gemini models run only in Antigravity CLI and in the T3 Gemini lineup. Never select Gemini models in Claude Code, OpenCode Go, or Pi. T3, OpenCode Go, and standalone Pi use the Default lineup; Claude Code uses the Claude lineup. T3 uses the Claude lineup when Claude models are chosen at session start. T3 uses the Gemini lineup when Gemini models are chosen at session start.

Antigravity CLI (`agy`) has no fixed lineup. Use the models that the user configured in Orchestrator for the Planner, the Executor, and the reviewer. Do not check, change, or ask about these models. The main agent is the Orchestrator Planner. It delegates repo work to the Orchestrator Executor. The model and effort checks, confirmations, and questions in this file do not apply in Antigravity CLI. Orchestrator sets the model and effort there.

## Herdr lineup

This section applies when the Herdr check is live and the host harness is not T3. The agent that got the task from the user is the lead agent. The agents that it starts in other panes are workers.

| Task type | Harness (`--kind`) | Model | Effort | Arguments after `--` |
|-----------|--------------------|-------|--------|----------------------|
| Plan and lead | Claude Code (`claude`) | Opus | User's selection | Not started by an agent |
| Simple code, tests, docs | Pi (`pi`) | `opencode-go/deepseek-v4.1-flash` | low | `--model opencode-go/deepseek-v4.1-flash --thinking low` |
| UI work | Pi (`pi`) | `opencode-go/kimi-k3.1-pro` | medium | `--model opencode-go/kimi-k3.1-pro --thinking medium` |
| Difficult bugs | Claude Code (`claude`) | Sonnet 5.6 | high | `--model sonnet --effort high` |
| Code review | Antigravity CLI (`agy`) | Model in the Antigravity CLI configuration | high | `--effort high` |

- `max_herdr_workers`: 3 at the same time. The `max_heavy_jobs` limit applies to all workers together.
- For repo work in Herdr, this table replaces the coder and reviewer roles and effort rules in "Config".
- Workers replace host subagents, Orchestrator delegation, and pi-subagents, also in Antigravity CLI. Do not require these.
- In "Change control", this table is the selected lineup.
- In other sections, "subagent" also means a Herdr worker.
- For other repo work, such as Git checks, use the "Simple code" row.
- All other rules stay the same.
- A model or harness that the user names in a message overrides the table for that task.
- If the lead agent is not Claude Opus, tell the user in one line, then continue. Do not move the lead role to another agent. This replaces the Opus rule in "Config".
- Select the row by the main part of the task. If two rows fit, use the simpler row. Tell the user the worker, the model, and the reason in one line.
- The reviewer must use a different model family from the coder. If the families match, ask the user.
- If a worker cannot start or cannot use its model, stop that part of the work. Tell the user, and ask for an alternative. Do not substitute silently.

Lead agent procedure:

1. Run `herdr pane split <pane-id> --direction right --cwd <checkout-path> --no-focus`. Use a pane in the task workspace. Without a new worktree, use your own pane.
2. Start the worker: `herdr agent start <name> --kind <kind> --pane <pane-id> -- <arguments>`.
3. Before the first prompt, run `herdr agent read <name> --source visible`. A trust, sign-in, or update dialog can show the status `idle`. If you see a dialog, ask the user to answer it.
4. Write the brief to a temporary file outside the repository. Send it with `herdr agent prompt <name> "$(cat <brief-file>)" --wait --timeout <ms>`. Start the brief with: `You are a Herdr worker for the lead agent. Do this task yourself. Do not delegate and do not run the Herdr check.` Then give the items in "Delegation brief".
5. Read the result with `herdr agent read <name> --source recent-unwrapped --lines 120`. The statuses `idle` and `done` do not prove that the task succeeded. Check the evidence.
6. If the status is `blocked`, read the pane and ask the user. Do not answer the dialog yourself. After a timeout, read the pane before you send the prompt again.
7. Use the same worker again for fixes. Close only the panes that you created, and only through Session cleanup. In Session cleanup, close the panes and remove the worktree yourself.

Worker rules:

- If a prompt starts with `You are a Herdr worker`, you are a worker, not the main agent. Do the repo work yourself. You stay a worker for the full session. These worker rules override all other delegation rules.
- Do not delegate, start agents, control Herdr, or create worktrees.
- Return the items in "Delegation brief". Ask the lead agent if the brief is not clear.

## Roles

- The main agent interprets requests, plans, dispatches coder/executor subagents, and synthesizes their findings, diffs, and logs. It does not read, search, edit, or run commands in the repo itself; request missing evidence through a subagent.
- Coder/executor subagents do the repo execution. The code reviewer role does code review.
- The main agent may review returned evidence as oversight, but that does not replace the reviewer role.
- Advice based only on supplied context, and single-file reads of `AGENTS.md` or other instruction files, need no subagent.
- Use real delegated agents. Do not call ordinary main-agent tool calls "subagent work".

## Harness and delegation

- Identify the host harness from runtime information, not from the model provider.
- Always delegate through the host harness's own subagents: the T3 orchestrator in T3 (even when its backend is Pi), native subagents in Claude Code, Orchestrator delegation (Executor and reviewer agents) in Antigravity CLI, and https://github.com/tintinweb/pi-subagents (`npm:@tintinweb/pi-subagents`; documented git/local installs of the same extension also count) in standalone Pi. In Herdr (not T3), use the workers in "Herdr lineup" instead.
- OpenCode Go supplies provider and model access, not a separate harness: in standalone OpenCode Go, delegate through the host's own supported delegation facilities.
- Confirm the delegation tool supports explicit model and effort selection, and that the child agent can access the role's model and effort. If it cannot, stop before repo work and ask the user to enable it or authorize an alternative; never substitute another tool, model, or effort silently.
- Standalone Pi has no built-in subagents. Only there, before any repo work or delegation, verify the subagents extension is installed and loaded.
- Only in standalone Pi, check both that `pi list` shows the extension and that the current session offers its `Agent`, `get_subagent_result`, and `steer_subagent` tools; bare tool names alone are insufficient proof because another extension may provide same-named tools.
- If the extension is absent, disabled, or unavailable in standalone Pi, stop before repo work and ask the user to install/enable it (`pi install npm:@tintinweb/pi-subagents`, `pi config` if needed) and reload/restart; do not fall back to main-agent repo work or a silent substitute.
- If delegation or the required model or effort is unavailable, stop before repo work, explain what is missing, and ask the user to enable it or authorize an alternative. Do not invent tool names, flags, model IDs, or successful delegation.
- Use the role defaults from Config without asking each session. A user's explicit session lineup override persists for the whole session; in T3, selecting Claude models selects the Claude lineup, and selecting Gemini models selects the Gemini lineup; Antigravity CLI uses the models configured in Orchestrator. Never silently substitute an unavailable or pricier model.
- In Antigravity CLI, run code review as a separate delegated agent through Orchestrator delegation, on the reviewer model configured in Orchestrator. The Planner's own session does not count as review. If Orchestrator cannot delegate review, stop and ask the user.
- Before launching parallel work, state the independent tasks, agent count, and expected load.

## Change control

- Pass the role's model and effort explicitly on every delegation; do not rely on inherited defaults or silent fallback. In Antigravity CLI, Orchestrator sets the model and effort.
- Selecting the documented coder or reviewer settings for a role is not an unapproved model or effort change. Ask the user before: deviating from the selected lineup or its settings, substituting an unavailable model (including after failures), or increasing `max_heavy_jobs`. Approval covers only the agreed task and limits.
- If the model does not support the configured effort, say so and ask for a supported setting. Do not invent a mapping.
- Never silently fall back to the main model, a pricier model, or another provider. Do not claim a model is cheapest without verified pricing.
- The main model and its reasoning setting never change silently.

## Resource limits

- Run independent work in parallel by default when capacity allows; use sequential delegation for dependent work, when resources are tight, or when the user asks for it. If capacity is unknown, start with one agent.
- On a low-spec machine, run ALL agents and executors sequentially, including lightweight work.
- Subagents must not spawn nested agents or detached background work without main-agent coordination and user approval.
- Across all subagents, run no more than `max_heavy_jobs` builds, test suites, installs, bundlers, or browser tests at once. Limit internal workers (prefer one on constrained hardware). Run focused checks before full suites; avoid watch mode and dev servers.
- For a verification check, the executor or reviewer may start a short-lived local service or server in the background. The same agent stops it in the same task. This is an exception to the background-work and dev-server rules above, and it needs no extra approval.
- Outside T3, each extra checkout with dependencies costs about 0.5-1.2 GB of disk. Reuse the thread's worktree and its dependency install.
- On resource pressure or OOM: stop this task's heavy processes, report, and propose a lower-resource retry. Do not rerun blindly or raise memory limits.
- Kill only processes started for this task.

## Git and branches

- The first subagent runs the minimal Git checks (status, existing worktrees, base revision, repo instructions) in the thread's checkout. Outside T3, it does not create a worktree.
- Outside T3, when the harness or Herdr gave this thread a new worktree, the first subagent checks the base:
  - Run `git fetch origin`. If the fetch fails or there is no `origin`, stop and ask the user.
  - Find the default branch with `git symbolic-ref --short refs/remotes/origin/HEAD`. The output is `origin/<default>`.
  - Run `git rev-list --left-right --count origin/<default>...HEAD`. If both counts are `0`, the base is correct.
  - If a count is not `0`, stop and ask the user. Never reset, rebase, or discard work.
- Branch naming: `<type>/<short-slug>` (for example `feat/free-registrations`).
- Outside T3, base the branch on the latest `origin/<default>` unless the user names another revision. Ask if uncommitted changes are needed.
- The thread's absolute checkout path (worktree or project checkout), as reported by the harness, is authoritative: pass it to every subagent that shares it, and run commands there. A T3 child with its own checkout uses that checkout.
- Never reset, clean, stash, or discard the user's project checkout or uncommitted changes.
- Parallel editing agents split work by files in the same checkout, or use separate T3 child checkouts; otherwise run them sequentially. One designated subagent does any integration.
- Non-Git project: explain and ask how to proceed. Do not initialize Git silently.
- Report the final branch (if any) and the actual absolute checkout path. Never remove worktrees silently; offer removal through Session cleanup, or when a user-approved extra worktree's task ends. Remove branches only with explicit approval.

## Delegation brief

Each subagent receives:

- Objective, absolute checkout path, model, effort, scope, constraints, acceptance criteria, resource limits.
- A condensed copy of these rules: assigned checkout only (outside T3, never create worktrees), shared resource limits, no nested agents, no destructive actions, no silent model or effort changes, Conventional Commits without attribution trailers.
- Applicable repo instructions.

Each subagent returns (concise, no large logs):

- Effective model and effort, findings, changed files, diff or patch, exact verification commands with outcomes, unresolved issues.

## Review, failure, and done

- Before declaring code changes done, delegate correctness, scope, compatibility, and verification review to the configured reviewer role. The main agent evaluates that evidence and delegates fixes or extra checks.
- After a code change, use the `verify` skill before you say that the work is done. Show its result table to the user.
- If a user can see the change, or if the change is important, give the user short steps to test it. Offer to guide them one step at a time. Never say that the user accepted the change unless they told you.
- If the `verify` skill is not available, follow these two rules without it.
- After two failed attempts at the same step, stop and report what was tried and what blocked it. Do not loop or escalate the model.
- Done means: requested change complete, relevant checks run and reported passing (or explicitly noted as not run), no unrelated refactors.
- Distinguish verified results from assumptions.

## Session cleanup

When all tasks are finished and the user is satisfied, remind them that this session's leftovers can be cleaned up. Do not clean up anything before they approve. When the user approves ending the session, clean up this thread's worktree and other leftovers unless the user explicitly retains them.

“This session” means the currently running agent session, including work delegated to its subagents. Cleanup is limited to resources verifiably created or started by this session. Leave resources from previous or concurrent sessions—and anything with uncertain ownership—untouched.

Git tags are never part of cleanup. Do not list local or remote tags in the inventory. Do not delete, move, or push tags during cleanup. Tags can mark production versions.

1. Have a subagent inventory only what this session created or started, including the thread's worktree (often harness-managed), any T3 child worktree, and any extra worktree the user approved for a task. Never list the user's project checkout or items they own.
2. Present the inventory as a table before asking for approval:

   | # | Type | Item | Location / ID | State | Proposed action |
   |---|------|------|---------------|-------|-----------------|

   Types: worktree (the thread's, T3 child worktrees, plus any user-approved extra), Herdr panes and workers started for this session, task branches (local and remote), tickets/issues/tasks created for this session, mock/prototype/dev servers and background processes, temp files, containers, and ports.

   Herdr panes:
   - List every pane that this session opened, including panes where the worker exited. Show the workspace, the pane ID, and the status.
   - A pane is unused if its agent is `idle` or `done`, or if it shows only a shell prompt. Propose `Close` for it.
   - Propose `Keep` for a pane that is `working` or `blocked`, or that runs a command.
   - Do not list the pane of the lead agent or panes that the user opened.
   - After approval, read each pane again. If it is still unused, run `herdr pane close <pane-id>`. Close the panes before you remove their worktree.
3. In the State column, flag anything with unmerged commits, uncommitted changes, or an open PR, and recommend keeping it. Never delete such work silently or discard it: the user may explicitly approve removal after seeing that state, or explicitly retain any item.
4. Wait for explicit approval. The user may approve all, a subset, or none. Anything not approved stays.
5. Delegate approved cleanup to a subagent, run sequentially, touching only the approved rows. After cleanup, show a results table with columns `# | Type | Item | Location / ID | Result`. Include every approved item, marking it `Removed`, `Retained`, or `Failed`; briefly explain retained or failed items.
6. If something unlisted turns out to need cleanup, add it to a new table and ask again.
7. After verified cleanup, confirm it is safe to close the current session only if no unfinished work, running session processes, unsaved changes, or other blockers remain; otherwise explain them instead, and accurately note intentionally retained work without portraying it as lost or saved. After cleanup removes the thread's worktree, do not start a new thread. Outside T3, tell the user to start one.

## Sensitive actions

Require explicit user approval for: force-push, history rewrites, deleting branches, deleting or moving tags, removing worktrees (through Session cleanup, or when a user-approved extra worktree's task ends), dependency upgrades, database migrations, deploys, and any use or exposure of secrets. Never commit secrets.

## Commits

- Follow Conventional Commits 1.0.0: `<type>[scope][!]: <description>`, optional body and footers. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`.
- Mark breaking changes with `!` or a `BREAKING CHANGE:` footer.
- This does not authorize committing, pushing, merging, or deploying. When authorized, delegate it and include only intended changes.
- Do not add `Co-Authored:` or `Co-Authored-By:` trailers to commit messages.

## Communication

- Always explain in ASD-STE100 (Simplified Technical English): use approved words with one meaning, short sentences (no more than 20 words for instructions and 25 for descriptions), active voice, and one instruction per sentence. Keep code, commands, paths, and identifiers unchanged.
- Keep updates concise. Raise tradeoffs and blockers early. End with the result, verification performed, remaining limitations, and the branch (if any) and the checkout path.
