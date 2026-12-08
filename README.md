# agent-skills

Skills for coding agents, each with the subagents it dispatches.

| Skill | Use it for |
|---|---|
| [devcrew](skills/devcrew/SKILL.md) | Running a feature from brainstorm to merged pull request: one PM session hands each work item to its own session, which plans, builds test-first with parallel subagents, reviews, tests end to end, waits for CI and merges. Type `/devcrew <what you want>`. |
| [hn-crew](skills/hn-crew/SKILL.md) | The same flow on [Harness](https://harness.autonomous.ai): in one Harness tab you open a PM and the builders (Claude Code or Codex); the PM gives each work item to a free builder, which runs it to a merged pull request in its own worktree. |

## Install

```sh
git clone https://github.com/0xken15/agent-skills.git
cd agent-skills
./install.sh
```

`install.sh`:
- links each `skills/<name>/` into `~/.claude/skills/` (Claude Code) and `~/.agents/skills/` (Codex), and each
  `skills/<name>/agents/*.md` into `~/.claude/agents/`, so a `git pull` updates them;
- writes each `skills/<name>/agents/*.md` as a Codex agent role, `~/.codex/agents/<role>.toml`; run it again after a
  `git pull` to update those.

`$CLAUDE_CONFIG_DIR`, `$AGENTS_SKILLS_DIR` and `$CODEX_HOME` move those folders; run it once per config dir you use.
It never overwrites a file that is not its own; it skips that file, says so, and exits 1.

Both flows need the [superpowers](https://github.com/obra/superpowers) skills (Claude Code: the superpowers plugin;
Codex: Superpowers from `/plugins`) and the `gh` CLI signed in.

devcrew also needs the `orca` CLI for its worktree sessions, the `run` skill (built into Claude Code), and Claude Code's
`CronCreate`, `CronDelete`, `SendMessage`, `ListAgents` and `TaskStop` tools.

## hn-crew on Harness

1. Turn on Agent Messages in Harness (Settings ▸ Experimental).
2. In one Harness tab, open the PM in Claude Code in a clone of the repo, and make it the tab's leader.
3. In the same tab, open each builder in its own clone of the repo:
   `claude --dangerously-skip-permissions --model opus --effort high`, or
   `codex --dangerously-bypass-approvals-and-sandbox -m <the newest GPT model> -c model_reasoning_effort=high`.
   Builders fetch, push and open pull requests, and a permission dialog would wait for you. Codex needs its subagent
   tools (`spawn_agent`), on by default: `codex features list` shows `multi_agent` true.
4. Type `/hn-crew` in the PM, then `/hn-crew builder` (Claude Code) or `$hn-crew builder` (Codex) in each builder.
5. Give the PM your work items. It answers the builders for you and asks you only what only you can answer.

## Layout

```
skills/<name>/SKILL.md        the skill
skills/<name>/agents/*.md     the subagents it dispatches, named <name>-<role>
skills/<name>/*.sh            scripts it runs (with bash)
tests/                        tests of install.sh
```

A new skill is a new folder under `skills/`; run `./install.sh` again to link it.
