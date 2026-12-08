---
name: hn-crew
description: Use when the user asks for the hn-crew flow by name, or types /hn-crew or $hn-crew
hooks:
  PreToolUse:
    - matcher: "AskUserQuestion"
      hooks:
        - type: command
          command: 'echo "hn-crew: no question popup. The PM asks the user in a plain chat message (context, question, recommendation, a 5-minute job); a builder asks the PM with harness send." >&2; exit 2'
---

# hn-crew

## Overview

A development flow on Harness: brainstorm, plan, implement test-first with each task started in parallel the moment
it is ready, one independent final review that fixes what it finds, full suites once on CI, then merge on green. Speed
comes from no waiting on unrelated tasks, no per-task review and no local full suite; quality comes from red-then-green
tests per task and the final review.

**The team is the user's.** Before the run, in one Harness tab, the user opens:
- the **PM**, a Claude Code session in a clone of the repo, the tab's leader: it holds the backlog and stands in for
  the user;
- N **builders**, each a Claude Code or Codex session in its own clone of the repo, the tab's workers.

The PM never opens, closes or resumes a session. It gives each work item to a free builder; the builder runs phases 0
to 6 for it in a worktree of its own, then takes the next. Everywhere below, "the main session" is that builder's
session, and "the main checkout" the item's worktree.

**Starting.** The user types `/hn-crew` in the PM, and `/hn-crew builder` (Claude Code) or `$hn-crew builder` (Codex)
in each builder. A builder finds its PM in the tab (Builder, below).

**Requires:**
- Harness with Agent Messages on (Settings ▸ Experimental), so `harness send` reaches the tab.
- Builders opened with permissions that never ask: Claude Code `--dangerously-skip-permissions`, Codex
  `--dangerously-bypass-approvals-and-sandbox`. A dialog in a builder waits for the person, since only they answer one
  on Harness.
- Builders opened on the main session's model (Models): Claude Code `--model opus --effort high`; Codex the newest GPT
  model the account offers, `-c model_reasoning_effort=high`. Only the person can change a running session's model.
- The superpowers skills in every builder (Claude Code: the superpowers plugin; Codex: install Superpowers from
  `/plugins`); this skill and its `hn-crew-*` roles installed by this repo's `install.sh`; Codex with multi-agent on.
- `gh` signed in to the repo's GitHub on the PM's machine and every builder's.
- The PM: Claude Code's `CronCreate`, `CronDelete`, `CronList` and `TaskStop` tools.

**Language.**
- The user's language (the one they write in): everything said to the user and every message between the PM and a
  builder (questions, phase lines, the final report).
- English: everything written outside this chat: docs (the spec, the plan), code and comments, commits, and
  everything on GitHub (PR title and body, PR and issue comments, labels) or any other outside service.

## Models

| Work | Claude Code builder | Codex builder |
|---|---|---|
| Main session: brainstorm questions, the spec, the task queue, cherry-picks, checks | Opus, effort `high` | the newest GPT model the account offers, effort `high` |
| Every subagent: plan, code, review, tester | Opus (the role's `model`) | the session's model (the role sets none) |
| Small or fast models (Sonnet, Haiku, mini models) | Never | Never |

The PM runs on the model the user opened it with. The main session writes no code, so its context stays small for the
whole run: every code change, including a CI fix or a rebase, goes to an `hn-crew-implementer`.

Every dispatch passes an effort matched to its work, never below `medium`:

| Work | Effort |
|---|---|
| Mechanical: rename, copy, config, a small change confined to one file | `medium` |
| Usual task; the builder check; a plan that is not hard; updating any plan after the PM's answers; review of a fix diff; the tester | `high` |
| A hard plan; concurrency, security, data or migration; the final review | `xhigh` |

The main session runs the brainstorm and writes the spec itself. The plan is written by a fresh `hn-crew-planner`
whose brief carries the approved spec's path and every decision the user and the PM made.

## Team

Every subagent is a role installed with this skill. Its definition carries the standing rules (TDD, tests of what
changed only, no push, what to report), so the brief carries only the task.

| Step | Claude Code | Codex |
|---|---|---|
| Dispatch a role | Agent tool, `subagent_type: "hn-crew-<role>"`, `effort`; never `model` | `spawn_agent` with `agent_type: "hn-crew-<role>"`, `reasoning_effort` and a clean context (`fork_turns: "none"`; `fork_context: false` where the tool takes that instead). No `agent_type` in your `spawn_agent`, or the role missing from it: the message starts with the role's whole text, the body of `agents/hn-crew-<role>.md` in this skill's folder, then the brief |
| A subagent in its own worktree | `isolation: "worktree"` | the brief names a path and branch, `<main checkout>-t/<label>` and `hn-crew/<label>`; the role creates it |
| Wait for subagents | their notifications | `wait_agent` in stretches of 5 to 10 minutes; after each, one status line |
| While work runs (a subagent, a background command) | end the turn when nothing else is to do: its end, a message or a job starts the next | stay in the turn, waiting in stretches (`wait_agent`, or reading the background terminal): only a message starts a Codex turn, so an end it does not wait on wakes nothing. End the turn only when nothing runs and the next step waits on a message |
| Stop a running subagent | TaskStop | `close_agent` or `interrupt_agent`, as your tools name it; else `followup_task` telling it to stop, and drop its result |
| A long shell command | `run_in_background` | a background terminal |
| A timed check | a one-shot CronCreate job | the next wake (a subagent reports, a wait stretch ends, a message); with nothing running, its only timer: a background terminal running `sleep <seconds>` (or the sleep tool where Codex has one), waited on until it ends |
| The builder check (phase 1) | dispatched as superpowers:brainstorming says, `model: "opus"`, `effort: "high"` | a fresh default agent with that prompt, `reasoning_effort: "high"`, `fork_turns: "none"` |

On Codex, `<label>` in a path or branch is the dispatch label with spaces and `#` as `-` (`P3-T5-retry-1`). Remove a
subagent's worktree and branch once its work has landed or been dropped.

Every dispatch's description (Codex: the first line of its message) starts with its place in the run, so the running
agents show where they belong; the phase lines and the final report use the same labels:

| Dispatch | Label |
|---|---|
| Builder check | `P1 builder-check` |
| Plan; plan update | `P2 plan`; `P2 plan-update` |
| Task 5; sent back the first time | `P3 T5 <few words>`; `P3 T5 retry#1` |
| Final review (small diff); one area of a large diff; fixes of that area's findings; fix-diff review | `P4 review`; `P4 review <area>`; `P4 review-fix <area>` (`P4 review-fix seams` for findings across areas); `P4 fix-review` |
| Tester of one check group; fix of a failed check; rerun | `P4 e2e <group>`; `P4 e2e-fix#1`; `P4 e2e-rerun#1 <group>` |
| CI fix; tester rerun after it | `P5 ci-fix#1`; `P5 e2e-rerun#1 <group>` |
| Rebase (phase 4, 5 or 6); tester rerun after it | `P4 rebase#1`, `P5 rebase#1` or `P6 rebase#1`; `P4 e2e-rerun#1 <group>` (same phase) |

`#n` counts up per label: the second CI fix is `P5 ci-fix#2`.

| Role | Default effort | Phase |
|---|---|---|
| `hn-crew-planner` | `high` | 2: write the plan (a hard plan: `xhigh`); update it after the PM's answers (`high`) |
| `hn-crew-implementer` | `high` | 3: one task; a task sent back; 4: fixes of one area's review findings, fix of a failed tester check; 5: CI fixes; 4-6: a rebase |
| `hn-crew-reviewer` | `xhigh` | 4: final review and fix of the whole branch (small diff), or find-only review of one area (large diff) |
| `hn-crew-fix-reviewer` | `high` | 4: review of the fix diff only |
| `hn-crew-tester` | `high` | 4: one per check group, end-to-end and required local checks on the final head; 4-6: reruns of a failed or affected check |

## Docs

- Spec: `docs/plans/YYYY-MM-DD-<topic>-design.md`. Plan: `docs/plans/YYYY-MM-DD-<topic>-plan.md`. English.
- Not the `docs/superpowers/` paths the superpowers skills name.
- When the repo's own instructions set a folder or plan headings, follow them.
- A full item's spec and plan are committed together as the branch's first commit, on the PM's go (phase 2); for an
  item stepped up from small, on top of what already landed.

## Phases

**Size.** The PM sizes each item when it gives it to a builder and writes `Size: small` or `Size: full` in the item
message. Small only when every one of these holds; otherwise full:
- the request says what to do, with no product question open that the PM cannot settle from it;
- one component, about 3 code files or fewer and under about 150 changed lines, tests not counted;
- nothing new stored, synced or exposed; no auth or security; no migration; no new screen;
- no new end-to-end check.

A **small** item runs the phases below with these changes:
- Phases 1 and 2 become one short design: no brainstorming skill, no spec file, no builder check, no planner. The
  builder reads the code it touches and sends the PM 3 to 5 lines: what, why, where, the test that must fail first (or
  "no behavior change"), and the effort (`medium` or `high`). The PM approves or sends it back as it does a spec and
  plan; its approval is the go. The design goes in the PR body.
- Phase 3: one `hn-crew-implementer` (`P3 T1 <few words>`, the design's effort) whose brief carries the design instead
  of a plan, test-first as always; a change with no behavior change is one commit.
- Phase 4: one reviewer (small diff), its brief carrying the design instead of the spec and plan paths, when it
  touches logic; a docs, copy or config change gets no review. Testers only for the checks the repo requires for its
  area.
- Phases 5 and 6 as written.

A small item that stops fitting (the diff passes the limits or clearly will, a product question opens, or it touches
data, auth or security) steps up at once: the builder stops its running implementers and removes their worktrees,
tells the PM, which records the item as full, and goes back to phase 1 as a full item; any question the step-up raises
(a migration, say) is asked in that brainstorm. Work not yet cherry-picked is dropped; what landed stays, the spec
covers it, and the spec and plan commit goes on top. Never from full to small.

**0. Worktree.** The item message names the branch and the base. The builder fetches, then creates the item's worktree
beside its clone: `git -C <clone> worktree add --no-track -b <branch> <clone>-wt/<topic> origin/<base>` (`--no-track`:
a branch that tracks the base could push onto it). That worktree is the main checkout: the spec, the plan and every
commit land on its branch, every command of the item runs there, and each task's worktree starts from its head. Never
two items in one checkout. The session itself stays in the clone, and on Claude Code a `cd` outside it does not carry
to the next command, so each command names the main checkout (`git -C <path>`, or `cd <path> && …` in the same
command), each file path is under it, and every brief carries its path: subagents start in the clone too. It writes
the item's state file (Builder, below). The PM names the branch `<type>/<topic>`: `feat`, `fix`, or `chore` for docs
and upkeep, then a short kebab-case `<topic>`, which the spec and plan files reuse (`feat/agent-browser`,
`docs/plans/YYYY-MM-DD-agent-browser-plan.md`); from a GitHub issue, its number first (`fix/3587-login-crash`). Never a
prefix the repo's workflows or tooling own: the PM checks `on: push: branches` in `.github/workflows/` and the repo's
docs before naming it. A branch name already taken (on GitHub or in the clone): the builder adds `-2` and tells the PM.

**1. Brainstorm.** **REQUIRED SUB-SKILL:** superpowers:brainstorming, in the main session. It writes the spec as that
skill says, at the docs path, without committing it. Whatever size that skill picks, a full item gets a spec and a plan.
Where it says to invoke superpowers:writing-plans, go to phase 2 below instead. End with the PM's approval of the spec.

**2. Plan.** The plan is **hard** when the spec touches two or more components; stores, syncs or exposes data; touches
security, migration or concurrency; or, by the spec's own estimate, needs six tasks or more. A hard plan's dispatch
passes `xhigh`; any other plan, and every update after the PM's answers (even of a hard plan), uses `high`. The phase
line for phase 2 names which and why. An `hn-crew-planner` follows the installed superpowers:writing-plans skill. Where
it names an execution skill (the plan header and its handoff), it names hn-crew phase 3 instead. It saves the plan at
the docs path and commits nothing. Every task names:
- the files it may touch, tests included;
- the test that must fail before the change (a task that changes no behavior, such as docs or copy, has none and is
  one commit);
- the tasks it depends on;
- its effort, from the table above.

The plan ends with a **Verification** section: each end-to-end check the feature needs (what to build and run, on which
machine or device, against which isolated local or disposable backend, what a person should see, and the repo workflow
that runs it on GitHub by hand when one exists), or "none" with the reason. End-to-end runs never touch production: no
production backend, database, secrets or real accounts, and never the services or apps the user is using; the tester's
definition holds the isolation rules.

A long check with no workflow to run it on GitHub by hand runs locally, like the other local checks. No workflow is
added for it in this branch, not even a temporary one. A check with no such workflow that should run on GitHub for
later pull requests: the plan notes that workflow as a proposal, and the final report carries it.

No waves: phase 3 schedules by each task's files and dependencies.

The planner never guesses what the spec leaves open: it returns those questions with the draft plan. The main session
asks the PM in one message, updates the spec, and dispatches a fresh `hn-crew-planner` with the draft plan's path and
the answers to update the plan. Stop for the PM's go on the plan; no code before it. On the go, the main session
commits the spec and the plan together as the branch's first commit (after a step-up, on top of what landed).

**3. Implement from a queue: each task starts the moment it is ready.** No waves: a long task never holds back the
tasks that do not need it.
- Every task follows **REQUIRED SUB-SKILL:** superpowers:test-driven-development: commit the failing test, then the
  code that makes it pass.
- Before the first task, the main session makes sure the main checkout's dependencies are installed, so each worktree
  clones them instead of installing (the implementer's definition says how).
- A task is **ready** when every task it depends on is done and cherry-picked, and it shares no file with a running
  task. Among ready tasks, start first the one the most tasks depend on, directly or through others, then by plan order.
- No cap of hn-crew's own: ready tasks start while the **Machine gate** is open and the agent's own subagent limit
  allows (Limits); a task either holds back starts when it clears. Each ready task goes to one `hn-crew-implementer`
  in the background, in its own worktree (Team), dispatched as **REQUIRED SUB-SKILL:**
  superpowers:dispatching-parallel-agents says; its review, integrate and full-suite steps are replaced by the landing
  steps below. The brief carries the feature branch's head SHA (the worktree starts there), the plan's path, the task
  text, its files, its failing test and the main checkout's path (to clone dependencies from); on Codex also the
  worktree path and branch to create. Each dispatch passes the task's effort from the plan (`medium`, `high` or
  `xhigh`), which overrides the role's default `high`. A CI fix or a rebase has no plan entry: the main session picks
  its effort from the same table.
- When an implementer reports done, the main session, with no review, at once:
  1. checks with `git log` on its branch that its red test commit comes before its code commit (a task with no red
     test: one commit);
  2. cherry-picks its commits onto the feature branch;
  3. runs only the tests of what it changed;
  4. starts every task that is now ready.
  A missing red commit, a conflict or a red test sends that task back to a fresh `hn-crew-implementer` started from
  the feature branch's current head, its brief carrying the failed attempt's report. Nothing of the failed attempt
  stays on the feature branch (a red test after the cherry-pick: `git revert` its commits). The tasks that depend on
  it wait. Either way, the main session then removes the implementer's worktree and branch.

**4. Final review and fix.** Reviewers are fresh `hn-crew-reviewer`s, which wrote none of the code; their definition
holds the review rules, so do not also use superpowers:requesting-code-review. Each brief carries the base SHA, the
head SHA, the spec and plan paths and the main checkout's path, where the reviewer works. Every fix follows the same
rule:
- a behavior fix gets a red then green test;
- a small fix (dead code, naming, copy) is just fixed.

Size the diff with `git diff --stat <base>...HEAD`, leaving out the spec and plan files (`-- . ':!<their folder>'`):
- **Small** (under about 1,500 changed lines): one reviewer reviews the whole branch diff against the base and the
  spec, then fixes every finding on the feature branch.
- **Large** (about 1,500 changed lines or more): split it into areas that share no file (a component each, or folders
  inside one component), each a few hundred to about 1,500 lines. One reviewer per area, all at once, in **find-only**
  mode: it reviews its area's diff, reads into other areas where its code calls them so the seams are covered, and fixes
  nothing. The main session merges their findings and drops duplicates; two findings that contradict are settled by
  the spec, else by the PM. Each area's findings go to one `hn-crew-implementer`, all at once in their own worktrees,
  with the effort of the riskiest finding (from the table above); a finding whose fix needs files in two areas goes to
  one more implementer once those areas' fixes land. Each lands as in phase 3: cherry-pick, red before green, tests of
  what changed.

When a fix touches logic, security or data, a fresh `hn-crew-fix-reviewer` reviews **the fix diff only**, not the whole
branch, and fixes what it finds; its brief carries those fix commits' SHAs on the feature branch, whether the reviewer
or the implementers made them. That is the last review round; anything still open goes in the report.

Then **REQUIRED SUB-SKILL:** superpowers:verification-before-completion: build and the tests of what changed pass.

Then the testers, once, on the final head: the plan's Verification checks and the checks the repo requires but CI
does not run (the repo's AGENTS.md, CLAUDE.md or CONTRIBUTING names them). Skip them when the Verification section
says "none" and the branch touches no such area. A check only the user can do goes to the PM at once, which asks the
user (PM, below); their result goes in the PR body.

Where each check runs: one the repo can run by hand as a GitHub workflow (`workflow_dispatch`, often named in its docs
as "Run workflow") runs there, not on the user's machine, however long; the rest run locally at the same time. The
tester's definition holds the rules.

**CI runs beside the testers.** Before they start, the main session opens the pull request as phase 5 says (fetch,
rebase if it conflicts, push, ready PR, with the `hold` label when the repo uses one), so CI's full suites and the
testers run at the same time. When fixes land it pushes once no other fix is still running, then the reruns start; every
brief carries the pushed head SHA. A CI failure while the testers run is handled as phase 5 says.

From here on, every fix (a tester failure, a CI failure) goes to an `hn-crew-implementer` in its own worktree and lands
as in phase 3, so fixes that arrive together never share a checkout; two fixes that touch the same file run one after
the other. A rebase is the exception: it runs in the main checkout (no worktree of its own), with no fix running.

The main session splits the checks into **groups** that can run apart, one `hn-crew-tester` per group, all at once:
- one group per machine or device (this machine, another computer, a phone, a VM);
- every check run on GitHub in one group, so its heavy workflows go one at a time;
- checks that share a build stay in one group, so nothing is built twice.

With one or two checks, or all of them on one machine, one tester is enough. Local groups start under the machine
gate; a shared machine or device holds one tester at a time. Each brief names its group, its checks, and the group's
name as its isolation slot, so no two testers share a port, a state directory, a test account or a backend. Each tester
runs in its own worktree at the head SHA in its brief, and the brief carries the main checkout's path to clone
dependencies from, so fixes landing and a rebase never change the code under a running check. When a tester reports,
the main session removes its worktree.

A failure goes to an `hn-crew-implementer` with that tester's evidence; then a fresh tester for that group reruns only
the failed checks, plus any passed check in another group whose area the fix touched (a check's area: the components it
builds or runs). A check still running on an older head finishes; it reruns only when a fix since then touched its area.
A check a tester reports not run (cut off before it ended) reruns once in a fresh tester for its group; not run again,
tell the PM. A check a Codex tester could not drive (a screen it cannot reach) goes to the PM as a check held for the
user. The other groups' evidence stands. The main session puts every group's evidence in the PR body (`gh pr edit`)
before the merge.

**5. Full suites on CI.** Usually the PR is open since the testers started (phase 4). If not (no testers), open it
now: fetch the base first; if the branch conflicts with it, rebase (below) before the push, since CI does not start on
a conflicting PR. Push the branch (`git push -u origin <branch>`) and open the pull request, ready rather than draft
where CI skips drafts, with the `hold` label while CI runs when the repo uses one. CI runs the full suites once per
pushed head. Right after a push, `gh pr checks` can still show none or the old head's: once
`gh run list --commit <head>` shows the new head's CI runs (any event but the testers' `workflow_dispatch`; else look
again 2 minutes later, a timed check (Team), and after 10 minutes with none, tell the PM), wait with
`gh pr checks <PR> --watch` (plus `--required` when the base requires checks) as a background command, which ends when
CI ends; a tester's run failing there is the tester's, not CI's. No runs after the push and the PR shows a conflict:
rebase (below). On a failure: read the log, an `hn-crew-implementer` fixes every failure from that run (a behavior fix
with a red then green test), then one push; a tester fix and a CI fix that land together go in the same push. A fix in
the area of a check that passed: a tester for that check's group reruns it once. Never rerun a job to get it green. A
failure that is also red on the base (the same job fails in the base's latest run, `gh run list --branch <base>`) is
not this branch's: fix nothing and send the PM both run links; the merge waits, and the PM asks the user, recommending
holding the merge.

**6. Merge on green.** When the required checks pass on the head, every tester group has passed (a check the user
dropped aside), every check held for the user has passed, the user has not held the merge, and GitHub shows the PR
mergeable with no conflict, remove `hold` (if set; when that starts new runs, wait for them) and merge at once, even if
the base moved, with the merge command the repo's docs name, or else
`gh pr merge <PR> --squash --match-head-commit <head>` (`--admin` only when the repo's docs call for it). No new
validation round. Release and deploy only when the user asks.

**Rebase.** Whenever the branch conflicts with the base (another feature merged first), from phase 4 on, rebase
instead of stopping:
1. An `hn-crew-implementer` rebases the feature branch onto the current base in the main checkout, resolves each
   conflict keeping the intent of both sides, and runs the tests of what the branch changed plus the tests of every
   conflicted file. It does not push.
2. The main session checks `git log` still shows each red commit before its code commit, then pushes once with
   `git push --force-with-lease origin <branch>`; the new head's automatic CI is the run to wait for (phase 5 rules
   apply). A passed check whose area a conflict touched: a tester for that check's group reruns it once.
3. Green and mergeable: merge as above with the new head.

When the work comes from a GitHub issue, the builder comments on it (English, detailed enough for its reporter): when
work starts, with the PR link once the PR is up, and with the merged PR when done. The PM adds the version once a
release carries it.

**Done.** After the merge (or a stop that drops the item), the builder posts the issue comment for the merged PR (if
any), removes every worktree it made for the item, the item worktree last (`git -C <clone> worktree remove <path>`;
`git worktree list` finds those a crash or a usage limit left), deletes the item's local branches (the feature branch
once `gh pr view <PR> --json state,headRefName` says `MERGED` with that branch as its head) and the remote branch unless
GitHub already deleted it (`git push origin --delete <branch>`, once its head matches the merged PR's), naming any it
could not, and only then sends the final report. It is free for the next item.

Final report: what changed, the tests and the testers' evidence, the review findings and their fixes, the CI result, the
PR link and the merge, the workflows the plan proposed (for checks that had none), every decision the PM gave (so the
user can reverse any), and the time each part took: brainstorm and spec, plan (a small item: the design),
implementation, review, testers, CI, merge, and apart from them the time spent waiting for the PM's answers. The phase
lines below carry the UTC times (`date -u +%H:%M`) it needs. A long report goes with `harness send --text-file`.

## Run without stopping

The PM's go on the plan (a small item's design) covers phases 3 to 6. From then on, run every task, the review, the
testers, CI and the merge through to the report without asking to continue. When a task lands, post one status line in
the builder's own chat (task done, tests green, what started) and go on.

**Phase lines.** A builder sends the PM one line, with the UTC time, when each phase starts and ends, when it starts
and stops waiting for an answer, when the PR opens (with its link), when a CI run of the current head ends (with its
result), and when a rebase lands. Phases are named `P0` to `P6`; a small item's short design is `P1 design`. Each
says the phase, tasks done out of the total, running, waiting and sent back, and any blocker. These are the PM's
board; no other progress messages. Each goes with `harness send --fyi`, which starts no turn of the PM's (it reads them
at its next turn, a board run at the latest), as Harness's tab note asks of a status; the line that opens the PR goes
plain, since the PM passes its link on at once.

Stop and ask the PM only when the run cannot go on without an answer:
- the spec or the plan contradicts what the code shows;
- a task needs access, a secret or a decision the plan does not give;
- the same task fails after two rounds back to an `hn-crew-implementer`;
- a tester check still fails after two fixes;
- a check can only run against production;
- a check can run on no machine hn-crew can reach nor on a workflow the repo runs by hand (it needs another system,
  runner or device): the PM asks the user, who runs it themselves (then it is a check held for the user), drops it
  (the PR body says so) or holds the merge;
- CI is still red after two fix pushes;
- the PR still conflicts after two rebases, or a conflict needs a choice between two behaviors.

While waiting for the answer, the tasks that do not need it keep running and landing; only what needs it waits. The
answer goes to a fresh `hn-crew-implementer` in its brief. A secret comes as a file path or an environment variable's
name, never in a message or a brief. A reply that it waits on the user is an answer: wait, with no resend. No reply
30 minutes after asking (a timed check, Team): send the question again once; still none 30 minutes later: say so in the
builder's own chat (the user can open it in Harness), keep the rest running, and wait. A builder whose only step left is
a merge held for the user tells the PM and waits. When the answer comes it acts on it: it merges only once phase 6's
conditions hold, or, for a failure also red on the base, when the user says to merge anyway (that waives only that
failure). When the repo's branch protection then refuses the merge, it tells the PM and leaves the PR as it is.

## PM and builders

`/hn-crew` with no word after it makes the session the **PM**; `/hn-crew builder` or `$hn-crew builder` makes it a
**builder**. The user works only in the PM and does not watch the builders. The two talk only with
`harness send <name> "<text>"` (`--text-file <file in the temp folder>` for a long one), never by typing into the
other's pane. A message to a builder that is working arrives at its next tool call; to an idle one, it starts its turn.

**PM.**
- Only a PM: it writes no spec, plan or code, dispatches no subagent, runs no phase itself, and never opens, closes,
  resumes or types into a session. Each work item the user gives, however small, goes to a builder.
- **At start**: `harness send` with no arguments lists the tab: who leads (it must be the PM itself; if not, tell the
  user to make it the tab's leader), and each teammate's name, agent, machine and folder. Its builders are the Claude
  Code and Codex teammates. No teammate listed, or a send refused (Agent Messages off): tell the user what to turn on
  and stop. It also checks its own CronCreate, CronDelete, CronList and TaskStop tools and `gh auth status`. Then it
  sends each builder one line naming itself the PM, so a builder started before the tab had its leader checks in.
- Each builder checks in when the user starts it (Builder, below). An item goes only to a builder that has checked in
  and has no item.
- Its address is its own name in the tab, the one its builders' `harness send` names as leader. A builder's is its
  name, as the PM's list shows it; every `harness show` or `harness watch` of a builder on another machine also takes
  `--machine <its machine>`, as the list names it (`harness send` needs none).
- **Giving an item.** It fetches the base, names the branch (phase 0), sizes the item, and sends the builder: the item,
  `Size: <small|full>`, the branch, the base (the repo's default branch unless the user names another), the GitHub
  issue when there is one, and every decision the user made, so the builder's brainstorm asks only what is still open.
- Holds the user's requirements, so it approves every builder's spec and plan itself, without asking the user. It reads
  each against what the user asked and sends back what misses it or goes beyond it: a new data path, component, platform
  or visible feature the user did not ask for. Limits and details inside the request are fine, and so is the same cause
  fixed where it also occurs.
- Answers the builder's questions itself too (the brainstorm, the plan, a spec that contradicts the code, a choice
  between two behaviors in a conflict), with what the user asked; where they said nothing, the smallest choice that
  stays inside the request, can be undone, and follows the repo's AGENTS.md or CLAUDE.md. It keeps a list of these
  decisions per item, and the builder's final report lists them too, so the user can reverse any of them. A choice
  that is hard to undo and that the user did not name (a migration, deleting data, a public API change) goes to the
  user, recommending the option that leaves it out.
- Only what the user alone can give goes to them, and their answer goes back to the builder: access or a secret, a
  check against production, a check that needs the user themselves (their own login, their eye), a hard-to-undo choice
  they did not name (above), a failure that is also red on the base, and a stop condition after two failed rounds. It
  tells the builder at once that the question waits on the user, and again when a 5-minute job acts on it. While it
  waits, the builder keeps running; only the merge waits for a check that needs the user. A check that needs the user
  themselves is done by the user, never by a tester.
- **Asking the user.** A plain chat message, never the AskUserQuestion tool (it blocks their screen; this skill's hook
  refuses it): the context, the question, and its recommendation. Questions pending at the same time go in one numbered
  message, each with its own recommendation. With each question it creates a one-shot CronCreate job 5 minutes out whose
  prompt is "hn-crew PM: if the user has not answered <question>, act on its recommendation."; an answer deletes that
  job (CronDelete). When it fires, the PM acts on the recommendation, tells the user it did, and lists it with the
  item's decisions; an answer that comes later still wins, and when the work has already merged, the change goes to a
  new item. A recommendation never runs against production, never uses a secret or access the user has not given, and
  never merges before phase 6's conditions hold. For a missing check it recommends holding the merge; for a part of the
  work, leaving it out of this branch; after two failed rounds, holding the merge for one more round (one more fix push
  or tester rerun) with fresh evidence: green, it merges; red again, the merge waits for the user. A held merge shows on
  each board run (even unchanged), with no new 5-minute job.
- **The user's word on running work** (hold merges, stop one item) goes at once to every busy builder it concerns, and
  into the item message of items given later; it overrides phase 6. A builder answers a hold with "held" or
  "merged <SHA>". A merge the user held waits for their word: never asked with a 5-minute job, never acted on by one.
- **Each new word against the running work.** Every new item, product rule or change of direction the user gives (even
  with no item), and every builder's spec when it approves it: the PM compares what it is for with what each running
  and backlog item is for (by intent; shared files are the backlog rule below), and acts at once:
  - **It replaces one** (the same need met another way, or the reason for it gone: the feature dropped, the problem
    solved elsewhere): that item is **replaced**, however close it is to done. The message says "replaced by
    <item>"; the builder stops as a told builder does (Stop), commits on its branch what it has uncommitted (a spec, a
    plan), removes its task and tester worktrees and their branches, and answers "stopped" or "merged <SHA>"; the item
    worktree, branch and PR stay, and the builder is free. The new item starts on that answer: after "merged", the new
    item reverses merged work (below); after "stopped", its item message names the old branch so it reuses what fits.
    Once the new item merges, the PM tells the builder that kept the old item's worktree to close the old PR and
    remove that worktree and its branches as **Done** says (a branch with no PR stays, and the line to the user names
    it). When the new item is itself dropped first, it asks the user whether to bring the old one back (recommending
    no): yes, it gives the old item again, naming its branch; no, or the 5-minute job, it cleans up as above.
  - **It changes one** (the same goal with more, less or other behavior, or a rule that cuts across it): it goes to
    that builder as a change of item (Builder, below), never as a new item; a builder that answers "merged <SHA>" gets
    the change as a new item.
  - **It is already inside one:** no new item; a detail it adds goes to that builder as a change of item.
  - **A running item is part of it:** that builder takes the whole new item while its plan has no go yet; after the
    go, the new item waits for that merge and builds on it.
  - **It reverses merged work:** the new item removes what it replaces, in its own branch. A rule alone (no item) that
    merged work breaks goes to the user, recommending no change until they give it as an item.
  - A backlog item it replaces or changes is dropped or changed the same way, before it starts.

  It tells the user in one line what it stopped, folded or changed, and lists it with the item's decisions so they can
  reverse it. It asks first only when the user's words fit both readings (keep both or drop one); until the answer or
  the 5-minute job, the builder it may stop is told to hold, and the recommendation follows the newer word.
- **Stop.** When the user says to stop everything: delete every job it made (5-minute, usage-limit; the board job and
  the watcher once every builder reports it stopped), tell each busy builder to stop, and give nothing out until the
  user says go. A told builder stops its agents and background commands, cancels the GitHub runs it started
  (`gh run cancel <id>`) before giving back a shared turn, deletes its jobs, and reports where it stands. Its item
  worktree, branch and PR stay, with `hold` when the repo uses one. On go: create the board job again, start the
  watcher, create a 5-minute job for each user question still open, and tell each builder whose item was not replaced
  to resume (it resumes as the builder's **Resuming** rule says).
- **Restarted** (the user starts `/hn-crew` in a new PM session, or the old one lost its conversation): list the tab
  with `harness send`, then send each builder the PM's name and ask where it stands: its item (with the item message
  it got), its phase, what it waits for, the PM's decisions it got, the user's word it got (a hold, a stop, a
  replacement), and any shared workflow or device it holds. A builder then sends everything to the new PM and writes
  its name in the state file. The PM creates the board job, starts the watcher, rebuilds the queue of shared things
  from the answers, and asks the user only what it still cannot tell, including backlog items not yet given, which
  were in the old session only.
- **Back in a new process** with its conversation (the user resumed it after a crash or a restart): on its first turn,
  when CronList shows none of the jobs it had, it invokes this skill again with the Skill tool only to load its hook
  that refuses the question popup (a new process loses it). That is neither a new PM nor **Restarted**: no start
  checks, no messages to the builders. Then it recreates every job it had, the board job and the watcher unless the
  user stopped everything, and each 5-minute and usage-limit job still due.
- Relays to the user at once, in the user's language and in a few lines: a question only they can answer, a blocker,
  a PR link (from the first phase line that carries it), a final report (with the merge), and each item it gives (item,
  size, builder, branch). The rest goes in the **board**: while any builder is busy, a CronCreate job (`10,40 * * * *`)
  whose prompt is "hn-crew PM: post the board, check on silent builders, give the backlog items that can start, then
  wait." posts one line per busy builder from its latest phase line, checked against GitHub once the PR is up
  (`gh pr view <branch> --json url,state,statusCheckRollup`; not `harness show --work`, which reads the builder's
  clone, not its item worktree), and one line per backlog item waiting on a builder or a dependency; only the lines that
  changed since the last board, plus each held merge, and nothing when nothing did. Create it with the first item;
  delete it once no builder is busy and the backlog is empty.
- **The watcher.** While any builder is busy, `bash <this skill's folder>/watch-builders.sh <builder>...` (every busy
  builder; `<builder>@<machine>` for one on another machine) runs as a background command. It ends, printing
  `<builder>` and the change, when one needs the person (a dialog, a sign-in, a usage limit), is held, stopped or
  failed, or its watch ended. Before each start, read each builder with `harness show <builder>`: a change it shows now
  is handled first, since the watcher reports only later changes. Then:
  - **Needs the person or held:** Harness has already rung the person; only they answer. Tell the user at once, in one
    line: the builder, what it waits on (the watch line's words), and, for a permission dialog, whether the action
    stays inside the item and what this skill allows (recommend yes) or not (production, secrets, real accounts, the
    user's own apps or services, deleting outside the worktree, pushing to the base, a release or deploy: recommend
    no). The PM never answers a dialog itself and never types into the builder, so no 5-minute job: it waits for the
    person. A permission dialog also means the builder was opened with permissions that ask: say so in the same line,
    with the flag it should run with (Requires). The same dialog still showing when the watcher restarts was already
    told: not again.
  - **A usage limit** (its words give the reset time): a one-shot CronCreate job just after that time whose prompt is
    "hn-crew PM: send <builder> continue."; it sends `continue` with `harness send`.
  - **Stopped, failed, or the watch ended:** read it with `harness show`; a builder whose agent ended goes to the user
    (they reopen it in its clone and type `/hn-crew builder` or `$hn-crew builder`; it resumes from its state file).
  Start the watcher again after each end, and whenever a builder becomes busy or free (stop the old one first); stop it
  once no builder is busy.
- **A silent builder.** Phase lines come only at phase ends, so a long phase is quiet. A builder that has sent nothing
  for 45 minutes, is not waiting on an answer (a held merge, a question to the PM or the user), and that
  `harness show <builder>` does not show working or running background commands gets one `harness send` asking where
  it stands; no answer by the next board run: `harness show <builder>` again, then tell the user.
- **A builder that checks in with no item** while the board shows it busy (it lost its conversation and had no state
  file): send it the item message again, with the decisions given so far and the branch, which it reuses.
- Keeps the backlog: every work item the user gives, in their order. It gives the next item at once, without asking
  the user, to a free builder that has checked in, while no builder is stopped by a usage limit on the same account.
  The user can set a cap. After the intent check above, an item that needs another item merged first, or would likely
  change the same files (judged from the request until that builder's plan lands), waits for that merge.
- Hands out what the builders share, one builder at a time each: one turn for all heavy GitHub workflows (a long
  end-to-end, VM or macOS run that hn-crew starts), since the builders share the account's runners; and each test
  machine or device (another computer, a phone, a VM). Requests wait in the order they came. The holder gives it back
  when its run ends, and asks again for a rerun; its merge or its stop frees it too. A holder silent for 45 minutes
  loses it: the PM checks that its run or device is idle, then hands it on.

**Builder** (`/hn-crew builder`, `$hn-crew builder`).
- **Check-in.** It runs `harness send` with no arguments to find the tab's leader (`<name> leads this tab`): that is
  its PM. No leader listed: it says so in its own chat and waits; the PM's first line names it. It sends the PM, in
  one message: its agent, model and effort, its machine and clone path, that the superpowers skills this flow names
  (brainstorming, writing-plans, test-driven-development, dispatching-parallel-agents, verification-before-completion,
  systematic-debugging) and the `hn-crew-*` roles are present, on Codex that multi-agent is on (`spawn_agent` is among
  its tools), and `gh auth status`. Something missing, or a model or effort other than Requires names: it names it and
  the command that fixes it, and takes no item until it is fixed; the PM passes it to the user, since a running
  session loads no new plugin and only the person reopens one. Then it checks for state files (Resuming); with none,
  it waits for an item.
- A superpowers skill this flow names is missing: stop and tell the PM; never run that step from memory.
- The PM stands in for the user everywhere in this skill and its sub-skills: the brainstorm's questions, the spec's
  approval, the plan's open questions and go, and every stop condition (it passes on to the user only what they alone
  can give). The builder sends each with `harness send`, waits for the reply when it blocks the next step, and acts on
  it as the user's. With nothing running it ends its turn and the reply starts the next; while work runs, the reply
  arrives at its next tool call (Team: a Codex builder never ends its turn while work runs). It never uses a question
  popup (AskUserQuestion, request_user_input): nobody watches its screen.
- **State file.** It keeps the item's state in the item worktree's git folder, never tracked:
  `$(git -C <main checkout> rev-parse --git-dir)/hn-crew-state.md`. It writes it in phase 0 (the PM's name, the item
  message, the size, the branch, the base) and updates it at each phase line and each PM decision (the phase, the PM's
  decisions, the running labels, the PR, any shared turn it holds, the user's word it got).
- Progress travels only in the phase lines and the final report, sent right after the merge with its SHA (items
  waiting on that merge start on it). Its other messages are the ones this skill names: questions, a go asked for or
  given back, and notices the PM acts on. Each message is short, in the user's language, with a first line that stands
  alone.
- Before a heavy workflow starts (the dispatch of a tester whose group runs on GitHub), and before a tester uses a
  shared test machine or device, it asks the PM and waits for the go; it gives it back when that run ends. A run the
  tester could not find keeps the turn until the rerun tester finds it or reports it missing. Local testers and the
  PR's own CI need no go.
- **A change of item** from the PM: answer "changing" or, when it has already merged, "merged <SHA>". Stop the agents
  whose tasks it voids or changes and the testers on the old head, removing their worktrees (their commits not yet
  cherry-picked are dropped), and hold the merge until the new go. Update the spec, then the plan through a fresh
  `hn-crew-planner` whose brief lists the landed tasks and asks for revert tasks for those that no longer fit; send
  both for a go, and on the go commit them on top of the branch (never rewrite a pushed commit). Tasks it does not
  touch keep running. After the go, phase 3 runs the new tasks, and a branch already past phase 3 runs phases 4 to 6
  again on the new head (a fresh final review, testers again). A small item's change goes back through the 3 to 5
  lines, or steps up when it stops fitting. A change that leaves nothing to build: tell the PM, which drops the item:
  the builder stops as a replaced one does.
- **Told to hold** (the PM weighs replacing the item): answer "held" or "merged <SHA>"; start no new task and do not
  merge; running agents finish and land. Neither a phase end nor the go on the plan lifts it; only the PM's next word
  does.
- **Replaced:** it stays stopped on that item whatever wakes it; only the PM's "resume" restarts it, through
  **Resuming**. It is free for another item meanwhile, in another worktree.
- **Resuming** (a message that wakes it after a usage limit, a stop or a crash, or the user starting it again with
  `/hn-crew builder` or `$hn-crew builder`), before going on. It reads the state file in each item worktree beside its
  clone (`git -C <clone> worktree list`); an item the file shows replaced stays stopped. With one other, it tells the
  PM what it found and goes on with that item; with none, it checks in. A **cut-off** agent is one that is no longer
  running and never reported, or that ended on the usage limit; an agent still running is left alone.
  1. A main checkout left mid-rebase, mid-cherry-pick or with edits by a cut-off agent: `git rebase --abort` (or
     `git cherry-pick --abort`), then `git stash push -u -m "hn-crew: <label> cut off"` for leftover edits.
  2. Remove each cut-off agent's worktree and start its work again from the head under the same label (not a retry: it
     does not count toward the two rounds). A new tester's brief says the earlier one was cut off, so it clears what
     that one left in its slot.
  3. A cut-off tester of a GitHub group: ask for the turn again first when the builder gave it back or lost it. After
     a stop (its run was cancelled), the new tester starts the run afresh; otherwise its brief is that of a run not
     found earlier (workflow, head SHA, first start time), so it finds the old run and starts none.
  4. Restart the waits it had (a `gh pr checks --watch`, a run-not-found recheck, a question's resend), and run again
     each background command whose end it never saw (a test run, an install, a push).

## Limits

- Push and open the PR only from phase 4 on, when the testers start (phase 5 when there are none); merge only in
  phase 6. Release and deploy only when the user asks.
- No per-task review. No full suite locally: only the tests of what changed, plus the repo's required checks once in
  phase 4.
- On GitHub, run only workflows that test. Never one that releases, publishes, deploys or writes outside its own run,
  and at most one heavy workflow that hn-crew starts at a time, across every builder (the PR's own CI does not count).
- Subagents at once: Claude Code allows 20 in a session; Codex, its configured thread limit. A spawn refused for that
  limit is not retried: that work waits and starts when one ends.
- Tasks that share a file never run at the same time.
- **Background shell.** In the PM's session and each builder's main session (never a subagent, which follows its own
  definition), every shell command that can take more than about 30 seconds runs in the background (Claude Code:
  `run_in_background`; Codex: a background terminal), even when the next step needs its result: a fetch or push, a
  build, install or test run, a worktree creation or removal, a merge script. A foreground command holds every
  incoming message (the user's, the PM's or a builder's) until it ends. The next step starts when it ends; until then
  nothing else changes the main checkout (another task's cherry-pick, a revert or a push waits). A command that may ask
  for input gets its non-interactive flag first. The foreground is for quick commands: reads, status checks, sends.
- **Waiting.** Never `sleep`, in the foreground or in a loop (the watcher, a background command, and a Codex builder's
  timer (Team) are the exceptions). Wait for something that happens (a run ends, CI ends, an agent or a builder
  reports) with a background command that ends when it does (`gh run watch`, `gh pr checks --watch`) or with the
  message itself. Wait for a time ("check again in 5 minutes", a run that has not appeared yet) with a timed check
  (Team: a one-shot CronCreate job on Claude Code; the next wake, or with nothing running the timer, on Codex); a
  GitHub run a tester could not find gets a fresh tester for that group
  (`P<phase> e2e-rerun#n <group>`) then, its brief naming the workflow, the head SHA and the first tester's start time
  (the tester's definition says what it does). A run still missing after that is a blocker for the PM.
- **Machine gate**, checked by each builder on its own machine before starting tasks or testers: at least a tenth of
  memory is free (`memory_pressure | tail -1` on macOS; `MemAvailable` against `MemTotal` in `/proc/meminfo` on Linux;
  the system's equivalent elsewhere). CPU load never gates: busy cores only slow the work down. Gate shut: start
  nothing new, and check again when a task lands or at the next wake (a Claude Code builder keeps one one-shot
  CronCreate job 5 minutes out while the gate holds something back, whose prompt is "hn-crew: check the machine gate
  and start what it held back."). The gate never stops running work.

## Red Flags

| Thought | Reality |
|---|---|
| "Ask the user with the question tool" | A plain chat message with a recommendation; after 5 minutes with no answer, act on it. |
| "Ask the user to approve this spec or plan" | The PM holds their requirements and approves it itself. |
| "A builder shows a permission dialog; the PM can answer it" | Only the person answers a dialog on Harness. Tell the user, with a recommendation. |
| "Type into the builder's pane to unstick it" | Never. `harness send` only; a dialog or a closed agent goes to the user. |
| "Open a new session for this item" | The PM never opens sessions. The item waits for a free builder. |
| "Work in the clone's own checkout" | Each item gets its own worktree beside the clone; the clone stays on its branch. |
| "Send a progress report every half hour" | Phase lines only: when a phase starts and ends, the PR, CI, a rebase. |
| "Codex has no CronCreate, so skip the timed check" | Do it at the next wake: a subagent's report, the end of a wait stretch, a message; with nothing running, the timer (Team). |
| "Codex: the tasks run on their own, end the turn until they report" | Nothing but a message starts a Codex turn. Stay in it, waiting in stretches, while anything runs. |
| "Small item, skip the red test" | Small skips the spec and the plan, never the red test. |
| "It grew past small, but I'm nearly done" | Step up: tell the PM and go back to phase 1 as a full item. |
| "The new item replaces that item, but it is nearly done; let it finish" | Stop it now. Work the user no longer wants still costs review, CI and a merge; its branch stays if they want it back. |
| "The user's follow-up is a new item" | Compare it with every running item first; a change to one goes to that builder. |
| "Ask the user whether the new item replaces the old one" | Decide by the newer word and tell them in a line. Ask only when their words fit both readings, and tell that builder to hold meanwhile. |
| "This item is tiny, the PM can just do it" | Every item goes to a builder. The PM is only the PM. |
| "Should I continue with the next task?" | The plan's go already said yes. Post a status line and continue. |
| "CI is green, should I merge?" | Yes, when phase 6's conditions hold. Merge, then report. |
| "The PR conflicts, ask the user" | Rebase through an `hn-crew-implementer`, push once, wait for CI, merge. |
| "Quick review of this task first" | No per-task review. Tests guard each task; the final review guards the branch. |
| "Write the code, add the test after" | The red commit must come first. Send it back. |
| "These two tasks barely share a file, run them together" | A shared file means one waits for the other. |
| "Wait for the running tasks to finish, then start the next batch" | Start each task the moment it is ready. |
| "I'll just fix this small thing myself" | The main session writes no code. An `hn-crew-implementer` does. |
| "The reviewer's fix is obviously right" | A logic, security or data fix gets a review of its diff. |
| "CI is red, rerun the job" | Read the log and fix it. A rerun to get green hides the bug. |
| "Quicker to test this against prod" | Never. Isolated local or disposable backend, separate state; prod-only checks go to the user. |
| "`sleep 300`, then check again" | Never `sleep` in the foreground or a loop. A timed check for a time (Team); a background command for an event. |
| "The next step needs its output, so run it in the foreground" | In the main session, anything that can take over 30 seconds runs in the background; its end brings the output, and the next step starts then. |
| "Run the full suite to be safe" | Only the tests of what changed locally; full suites once, on CI, at the end. |
| "Run the hour-long end-to-end suite locally, though a workflow runs it by hand" | Push the branch; the tester runs it on GitHub. |
| "Add a workflow so this long check runs on GitHub" | Not in this branch, not even a temporary one. It runs locally; when later PRs should run it, the final report proposes the workflow. |
| "Use GitHub for each task's red/green test" | No. Task tests stay local; GitHub is for the phase 4 checks a workflow runs by hand. |
| "A small model is enough for this task" | Code and review run on Opus or the newest GPT model. Never Sonnet, Haiku or a mini model. |
