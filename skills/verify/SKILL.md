---
name: verify
description: Prove that a code change works by running it, not only by reading it. Selects the checks that fit the change (lint, types, build, tests, real use of the app, edge cases, visual), runs them, and reports evidence for each one. Use after any change to code, config, or dependencies and before you say that work is done, fixed, or ready to commit, merge, or ship. Also use when the user says "verify", "check your work", "does it work?", "test it end to end", or "try to break it". Not for changes to docs or comments alone.
---

# Verify

Code can look correct and still fail. Agents also write tests that agree with their own mistakes. This skill finds those mistakes: run the change, use it as a real user does, and show the evidence.

Verify does not replace code review, which reads the diff.

The repository's instructions and the user's global instructions win over this skill if they conflict.

## 1. Find the facts

If the user's instructions stop the main agent from repository work, delegate this step to the executor. Read these sources in order:

1. Repository instructions: `AGENTS.md`, `CLAUDE.md`, and any `## Verify` section or project verify skill.
2. Existing commands: `package.json` scripts, `Makefile`, `composer.json`, `go.mod`, `README.md`, and CI files.
3. The user's private file for this repository, if it exists:

   `~/.config/agent-verify/<host>/<owner>/<repo>.md`

   Get the path from `git remote get-url origin`. Remove the protocol, user, credentials, port, trailing `/`, and `.git`. In the short form `user@host:path`, the `:` becomes `/`. Keep nested groups. For example, `git@github.com:acme/shop-api.git` and `ssh://git@github.com:22/acme/shop-api` both give `github.com/acme/shop-api.md`. If there is no `origin`, or it is a local path, there is no private file.

If the private file and the repository rules conflict, follow the repository rules. Most repositories have no private file. That is normal, so continue without a comment.

Do not guess a command. If a necessary fact is missing, ask the user (a subagent asks the main agent), or report the check as `NOT RUN` with the reason.

## 2. Select the checks

Run only the checks that the change needs. A small change must not start every suite.

| # | Check | Run it when |
|---|---|---|
| 1 | Format, lint (check mode only) | Any code change |
| 2 | Types | The language or project has a type check |
| 3 | Build | The change can affect the build or bundle |
| 4 | Tests | Behavior changed. Run focused tests first, then the full suite if the risk justifies it |
| 5 | Real use | A user or caller can see the change |
| 6 | Edge cases | Together with check 5 |
| 7 | Visual | The UI changed |
| 8 | Special: security, performance, migration | The change has that risk |

For checks 5-7, use the real product:

- **CLI:** run the built command.
- **API:** start the service and send requests. Check the status, the body, and the stored data.
- **Web:** open the page in a browser and complete the user's task. Look at the layout and the console errors.
- **Mobile:** use the simulator or emulator.
- **Library:** call the public API from a small temporary script.

Then try to break it: empty, very large, or invalid input, the same action twice, cancel halfway, a missing service, or no permission. Select the cases that fit the change.

## 3. Assign the work

The agent that wrote the code must not be its only judge.

- **Main agent:** selects the checks, delegates them, and compares the reports.
- **Executor:** runs checks 1-4, from fast to slow.
- **Reviewer:** runs checks 5-7 and any special checks. Give it the diff, the expected behavior, and the executor's evidence.

Use the models and effort that the user's instructions set for these roles. If you are a subagent, run only the checks that you were given, and do not start more agents. If the harness has no subagents, follow the user's instructions for that case. If there are none, run the checks yourself and say that no independent agent checked the work.

## 4. Run safely

- Run one heavy job at a time: a build, test suite, install, or browser test.
- Do not use watch mode.
- Start a server only when a check needs it. Record its process or container ID, and stop it after the check. Stop only what you started.
- Use local or test environments. Read a command before you run it. Check which database and services the configuration points to. Deploys, database migrations, commands that delete data, and any use of staging, production, or secrets need the user's explicit approval.
- Verify must not change the code. Use check mode, for example `prettier --check`, `pint --test`, or `gofmt -l`. Do not use `--fix` or `--write`. You may start a local service that a check needs, if the user's instructions allow it. Write temporary files outside the repository when possible, and delete them. After the checks, the diff must be the same as before. If a check changed a file, report it. Never run `git checkout`, `git restore`, `git reset`, `git clean`, or `git stash` during verify, because they can destroy the user's work. To test without the change, export the old version to a temporary folder with `git archive HEAD`.
- Return a failure to the agent that owns the fix, then run the failed check again, plus any check that the fix can affect.
- After two failed attempts at the same step, stop and report what you tried.
- Never weaken, skip, or delete a test to get a pass.

## 5. Report the evidence

Always show this table to the user, also when only one check ran. If several agents ran checks, combine their results into one table. Do not replace the table with a summary.

Use this format:

```markdown
## Verify: ✅ PASS | ❌ FAIL | ⚠️ INCOMPLETE

| Check | Result | Command or action | Evidence |
|---|---|---|---|
| Tests | ✅ PASS | `npm test -- checkout` | 14 passed, 0 failed |
| Real use | ✅ PASS | `POST /checkout` with an empty cart | `422`, "Cart is empty" |
| Visual | ⚪ NOT RUN | - | No UI in this change |

Independent check: <yes, by an agent that did not write the code | no, the author did all the checks>
Problems: <what failed and the shortest useful error, or "none">
Not tested: <cases that matter but were not tried, or "none">
Notes: <other observations, or "none">
```

- Use only `✅ PASS`, `❌ FAIL`, or `⚪ NOT RUN` as a result. Keep the word next to the icon, because some terminals do not show icons correctly. Put small observations in `Notes`.
- `PASS` needs output from this session, on the current code, that you saw or that a delegated agent reported. If the code changed after a check, that result is out of date.
- `FAIL` means that the check ran and found a problem. A build error or crash that the change causes is a `FAIL`. Show the error. If the check also fails without the change, keep `FAIL`, and say how you know that the problem is older.
- `NOT RUN` means one of two things. Either the change does not need the check, or the check could not run, for example because a tool, service, or approval is missing. Say which one, and give the reason and any error.
- The overall result is `FAIL` if a check failed. It is `INCOMPLETE` if a check that the change needs did not run. Otherwise it is `PASS`.

## 6. Give the user a test

The checks show that the change works. Only the user can decide if it is what they wanted: the behavior, the words, the layout, and the feel.

Add this section after the report if a user can see the change, if the change is important (such as payments, login, permissions, or data loss), or if the user asks for it. Skip it for small internal changes.

```markdown
### Test it yourself

Start: `docker compose up -d redis && npm start`. Run the steps in a second terminal.

| # | Do this | You should see |
|---|---|---|
| 1 | Save an empty cart: `curl -X PUT localhost:3456/carts/a -H 'Content-Type: application/json' -d '[]'` | `{"ok":true}` |
| 2 | Check out: `curl -X POST localhost:3456/checkout/a` | "Cart is empty" |
| 3 | Decide if the message is clear for your users | Your opinion |

Stop: press `Ctrl+C`, then run `docker compose stop redis`

Human test: ⏳ waiting for you
```

- Give two to five steps. Each step has one action and one expected result. At least one step asks for the user's opinion.
- Use commands that worked in this verify run. If you did not run a command, say so.
- The safety rules in section 4 also apply to these steps. Use a local or test environment and test data. Do not put a deploy, a migration, a command that deletes data, or a secret in a step.
- Give the commands to start and stop the app. The user runs them, so verify leaves no server on.
- Offer to guide the user one step at a time. If they say yes, give one step, wait for the answer, then give the next step. If a step fails, stop the guide and record the problem.
- Use only `⏳ waiting for you`, `✅ accepted by you`, or `❌ problem found` as the status. Set `✅ accepted by you` only when the user says that they did the test and accept the result. A yes to the guide or to saving facts, a request to commit or merge, or no answer is not acceptance. Set `❌ problem found` only when the user reports a problem. If the code changes after the user's answer, set the status back to `⏳ waiting for you`. Never say that a person accepted the result unless they told you.
- The human test does not change the overall result in the report. If the user finds a problem, the work is not done. Return the problem to the agent that owns the fix.
- Only the main agent talks to the user. A subagent returns the proposed steps in its report.

## 7. Offer to save new facts

Do this only if the run found a fact that is not written in any source from step 1 and that the next session needs. For example: "Start Redis before the tests." Most runs have no such fact, so most runs ask nothing.

- First, look for a small project change that removes the problem for everyone, such as `TZ=UTC` in the test script. If the repository rules allow it, suggest that change in place of a saved fact. Do not make the change during verify.
- A subagent returns new facts in its report. Only the main agent asks the user.
- Ask once, at the end, after the report and the human test section. Put all facts in one question, with the exact text and the full file path. If the same message also offers the guide, ask the two questions separately. A yes to the guide is not a yes to save. Write nothing unless the answer clearly says to save.
- For a fact that must be saved, suggest the private file first. Suggest the repository's `AGENTS.md` only when its rules allow that and the team needs the fact.
- Write only after the user says yes. The executor writes the file. If there is no executor, write it yourself. If the file already exists, add to it and keep the other facts. No answer means no. After a no, do not ask again in this session.
- If a saved fact no longer works, show the correction and ask in the same way.
- Never save passwords, tokens, or personal data. Save where to find them.

Never add or edit instruction files or skills in a repository without the user's approval.

Private file format:

```markdown
# Verify facts: shop-api

- Start Redis before the tests: `docker compose up -d redis`
  - Why: without Redis, the tests fail with "cannot connect to Redis".
  - Confirmed: 2026-12-27
```

Add headings such as `## Start`, `## Always test`, `## Avoid`, and `## Login` only when the file becomes long.
