# hn-crew design

## Intent

devcrew runs a feature from brainstorm to merged pull request with one PM session and one child session per work item,
but it is built on Orca: Orca creates each child's worktree and session, carries every read of and keystroke into a
child's terminal, and moves children between accounts. Teams that run their agents in Harness instead of Orca need the
same flow there. hn-crew is that flow on Harness. devcrew stays as it is.

## Goals

- The devcrew flow, unchanged where Harness allows it: sizes, phases 0 to 6, test-first tasks started the moment they
  are ready, one independent final review, testers, full suites on CI, merge on green, the PM answering for the user.
- The team is the user's: in one Harness tab they open a PM (the tab's leader) and N builders (workers) before the run.
  The PM never opens, closes or resumes a session.
- A builder is Claude Code or Codex. One skill text serves both.
- Every PM-builder message goes through Harness (`harness send`); the PM follows builders with `harness watch` and
  `harness show`.

## Non-goals

- Other agents as builders (OpenCode, Cursor and the rest). Later, if asked.
- Moving or resuming sessions: on Harness the person signs in again in the console when the account changes, and every
  session runs on the new account with no resume.
- Changing devcrew or Harness itself.

## Anti-goals

- The PM answering a builder's permission dialog. Harness lets only the person answer one; hn-crew never works around
  that.
- Two skills, one per agent, that drift apart.

## Constraints (Harness CLI 0.7.24, Codex CLI 0.174)

- `harness send <name> "text"` reaches harnesses in the sender's tab while the person has Agent Messages on (Settings ▸
  Experimental). A message to a working harness arrives at its next tool call; to an idle one, it starts a turn.
  `--text-file` (from the temp folder) carries a long message.
- `harness watch <name>` prints a line on each state change (working, needs_person with its last words, background,
  done, idle, stopped); `harness show <name> --work` gives its branch, pull request, changed files and checks.
- No Harness command answers a dialog or types into a working pane for an agent; `harness reply`, `resume` and `route`
  are for the person or a program acting for them.
- Codex: subagent roles are TOML files in `~/.codex/agents/<name>.toml` (`name`, `description`,
  `developer_instructions`, optional `model`, `model_reasoning_effort`); skills load from `~/.agents/skills`; there is
  no cron tool; hooks exist but none is known to block `request_user_input`; superpowers installs from `/plugins`.

## Approaches

1. **One skill, a per-agent tool table, builders dispatch subagents (chosen).** The flow text is shared; a short table
   says which tool does each step on Claude Code and on Codex. Roles are written once as Markdown; `install.sh` links
   them for Claude Code and generates TOML for Codex. Parallel tasks and independent review as in devcrew.
2. Builders do every task themselves, in order, and the PM sends each branch's final review to the other builder
   (Codex reviews Claude's and the reverse). The same on both agents and a cross-lab review, but much slower and the
   builder's context fills fast.
3. Two skills, one per agent. Dropped: they drift.

The user picked 1.

## Design

### Roles

- **PM**: the tab's leader, Claude Code (it needs CronCreate for the board and the 5-minute "act on the recommendation"
  jobs). Writes no spec, plan or code and dispatches no subagent. Keeps the backlog, gives each item to a free builder,
  approves specs and plans, answers builders' questions, asks the user only what only they can give (as devcrew's
  orchestrator does).
- **Builder**: a worker in the same tab, Claude Code or Codex, opened by the user in a clone of the repo. One item at a
  time. For each item it is devcrew's child: it runs phases 0 to 6 and reports to the PM.

### Start

- The PM runs `harness send` with no arguments to list the tab: its builders (name, agent, machine, folder). A builder
  the PM cannot reach (Agent Messages off, not in the tab) is a blocker for the user.
- Before the first item, each builder confirms to the PM: its agent, that the superpowers skills and the `hn-crew-*`
  roles are installed, that Codex has multi-agent on, `gh auth status`, and its repo folder.

### An item

1. The PM sizes it (devcrew's small/full rules) and sends the builder: the item, size, branch name, base, and the user's
   decisions.
2. The builder fetches and creates the item's worktree from its own clone:
   `git worktree add <clone>-wt/<topic> -b <type>/<topic> origin/<base>`, and works there for the whole item (every
   command and edit under that path; its implementer and tester worktrees start from that branch's head).
3. Phases 0 to 6 as devcrew, the PM standing in for the user.
4. After the merge (or a stop), the builder removes the item's worktree and the branches it made, sends the final
   report, and is free. The PM gives it the next item.

### Messages

- Everything between PM and builder: `harness send <name> "<text>"`, in the user's language; `--text-file` for a long
  one (a spec summary, the final report).
- No 30-minute reports (Codex has no cron). A builder sends one line when each phase starts and ends, and when it
  starts and stops waiting on an answer; the PM's board is built from those.
- A question the builder waits on: it sends it and stops its turn; the PM's reply starts its next turn. A builder
  never uses the question popup (AskUserQuestion or request_user_input): nobody watches its screen.

### Watching

- The PM runs one `harness watch <builder>` per busy builder as a background command. A `needs_person` line (a dialog,
  a sign-in, a limit) goes to the user at once in a plain message: Harness has rung the dial; only the person answers.
  A `stopped` or `failed` line is a blocker for the user.
- Builders run with permissions that rarely ask (Claude Code `--dangerously-skip-permissions` or `--permission-mode
  bypassPermissions`; Codex `--full-auto` or a sandbox and approval policy that does not ask), set by the user when they
  open them. The skill says so in its requirements.
- The board (PM, CronCreate `10,40 * * * *`): one line per busy builder from its latest message, checked against
  `gh pr view <branch>` (`harness show --work` reads the builder's clone, not its item worktree); a builder silent 45 minutes with no question pending gets one message asking where it
  stands, then goes to the user.

### Claude Code and Codex

| Step | Claude Code | Codex |
|---|---|---|
| Dispatch a role | Agent tool, `subagent_type: hn-crew-<role>`, `effort` | `spawn_agent` with `agent_type: hn-crew-<role>`, `reasoning_effort`, clean context |
| Subagent in its own worktree | `isolation: "worktree"` | the subagent creates its worktree first (`git worktree add` from the given head) |
| Wait for subagents | their notifications | `wait_agent` in stretches of 5 to 10 minutes |
| Send a fix to a running subagent | a fresh subagent | `followup_task` or a fresh one |
| Timed check | one-shot CronCreate | a background `sleep` it waits on (Codex wakes only on a message) |
| Long shell command | `run_in_background` | background terminal (unified exec) |
| Model | Opus, effort `high` (the session) | the newest GPT model the account offers, effort `high` |

Subagents use the builder's own model: Opus on Claude Code; on Codex, the role sets no model, so it inherits.

### Roles and install

- `skills/hn-crew/agents/hn-crew-{planner,implementer,reviewer,fix-reviewer,tester}.md`: devcrew's roles with devcrew
  and orchestrator words changed to hn-crew and PM, and the worktree step for Codex.
- `install.sh` also: links each skill into `~/.agents/skills/` (Codex) and writes each role as
  `~/.codex/agents/<name>.toml` (`name`, `description`, `model_reasoning_effort` from `effort`,
  `developer_instructions` from the body). A generated TOML is ours to replace; it carries a first-line marker.
- README: the new skill, Codex install, Harness settings.

### Kept from devcrew

Sizes and step-up; phases and their rules; the effort table (Opus or the newest GPT, never a small model); limits
(push only from phase 4, workflows that only test, one heavy workflow at a time across builders, background shell,
no sleep); the machine gate, checked by each builder on its own machine; the PM handing out shared workflows and test
devices; asking the user (plain message, recommendation, 5-minute job); the user's word on running work (hold, stop,
replace, change); the final report.

### Removed from devcrew

Every `orca` command; `SendMessage` and `ListAgents`; the dialog watcher script and the PM answering dialogs; Move a
child; restart by `orca worktree list` (a restarted PM asks each builder in the tab where it stands, with
`harness send`).

## Calls made after the builder check

These were open after the user's decisions; each is the designer's call and can be reversed.

- **Builder permissions.** Claude Code builders run with `--dangerously-skip-permissions`; Codex builders with
  `--dangerously-bypass-approvals-and-sandbox`. Fetch, push, `gh`, `harness send` and worktrees outside the clone all
  need network and writes outside the workspace, so a sandboxed builder would stop on a dialog only the person can
  answer. Item worktrees go in `<clone>-wt/<topic>`, beside the clone.
- **Entering the flow.** The user starts each session once: `/hn-crew` in the PM, `/hn-crew builder` in a Claude Code
  builder, `$hn-crew builder` in a Codex builder. The builder learns the PM's name from `harness send` (no arguments:
  it names the tab's leader) and checks in. A skill invoked this way loads its hook in Claude Code builders too.
- **Watching a builder the PM did not start.** Checked on Harness 0.7.24: `harness show` (with `--work`) and
  `harness watch` work on a harness the person started.
- **A builder that loses its process.** Each builder keeps its item's state in the item worktree's git folder
  (`$(git rev-parse --git-dir)/hn-crew-state.md`, never tracked): item, size, branch, base, PM name, phase, the PM's
  decisions, running labels, the PR. When the person reopens a builder and it enters the flow again, it reads that file
  in every worktree beside its clone and resumes by devcrew's Resuming rule; the PM, seeing a check-in with no item from
  a builder its board shows busy, sends the item's brief again.
- **Usage limit.** The PM's watch shows the builder held or needing the person with the limit's message. The PM makes
  a one-shot CronCreate job just after the reset time that sends the builder `continue` with `harness send`.
- **Codex testers.** Codex has no `run` skill: its tester builds and drives the software from the shell and the repo's
  own scripts. A check it cannot drive (a screen it cannot reach) is reported not run, and the builder sends it to the
  PM as a check held for the user.

## Left to the builder

The exact wording, the order of sections, how much of devcrew's text is shared verbatim, and the TOML generation
details.
