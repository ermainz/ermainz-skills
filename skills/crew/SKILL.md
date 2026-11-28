---
name: crew
description: Launch, hand off to, list, and close crew agents (Picard, Riker, Geordi, OBrien, Worf, Q) in their own Herdr tabs with consistent names, models, and worktrees. Use when a crew role skill says to launch or close a crew member, or when the user asks to start one.
---
# Crew

Shared rules and launcher for the crew role skills. Run [scripts/crew](scripts/crew) from this skill's directory instead of calling the Herdr CLI directly for launch and close; use [Herdr](../herdr/SKILL.md) for messaging and inspection. Run `scripts/crew --help` for every option.

## Rules

- **One tab per crew member.** Every crew member gets its own new Herdr tab in the opener's workspace, never a split pane. `crew launch` does this.
- **The opener closes.** Whoever launches a crew member closes it with `crew close` once it has reported and its required work is complete. Crew members never close their own tab; when done, they tell their opener they are ready to close. The script refuses to close an agent another pane opened; pass `--force` only when the user explicitly asks.
- **Names: `<role>-<slug>`**, lowercase letters, digits, and single hyphens, at most 32 characters:
  - `picard-<project>`
  - `riker-<task>`, a short task slug of at most 24 characters
  - `worf-<task>`, `geordi-<task>`, `obrien-<task>`, reusing the slug of the Riker they review for
  - `q-<task>`
- **Worktrees.** Riker gets a new worktree by default (branch `riker/<task>` at `<repo-parent>/<repo>-worktrees/riker-<task>`, from `origin/HEAD` after a fetch). Use `--no-worktree --cwd <path>` only when the user says otherwise. Other roles start in `--cwd` unless their task calls for `--worktree`: Worf runs in Riker's worktree; Geordi and OBrien review from Riker's worktree and use their own isolated review worktree if they need a checkout.
- **Models.** Defaults live only in the script; user overrides prevail (`--kind`, `--model`, `--effort`, or native flags after `--`).

| Role | Agent | Model | Effort | Extra |
|---|---|---|---|---|
| picard | codex | gpt-6-astra | high | |
| riker | claude | claude-opus-5-5 | high | asks the user to switch to Sonnet 5.5 High before implementation |
| geordi | claude | claude-sonnet-5-5 | high | |
| obrien | codex | gpt-6.1-sol | high | `--approve-for-me` |
| worf | claude | claude-sonnet-5-5 | high | |
| q | user-supplied | user-supplied | user-supplied | no role skill |

## Commands

```sh
crew launch riker riker-<task> --cwd <repo> --prompt-file <handoff.md>
crew launch worf worf-<task> --cwd <riker-worktree> --prompt "<revision, base, context>"
crew launch q q-<task> --kind claude --model <model> --effort <level> --prompt "<instructions>"
crew handoff <name>                    # after a blocked start is cleared
crew list                              # crew records, tab state, and openers
crew close <name> [--remove-worktree]  # opener only
```

`launch` validates the name, creates the worktree when applicable, opens a tab without taking focus, starts the agent, and submits a first prompt that names the role skill, the agent's name, its opener, and its worktree, followed by your handoff. It prints the agent's record as JSON (tab, pane, worktree, branch, opener).

- **Exit 3 (blocked at startup):** usually a folder-trust or login prompt. Do not answer it yourself. Ask the user to review that tab; once it is idle, run `crew handoff <name>`.
- **Closing a Riker:** pass `--remove-worktree` only after its branch is merged or the user agrees to abandon it. Git refuses to remove a worktree with uncommitted changes; the branch is kept.
- **Archiving:** after closing, archive the agent's saved conversation where its agent supports it.

## When Herdr is unavailable

If the script reports that you are not inside Herdr, or it fails, give the user the handoff (role, name, working directory or worktree to create, model, and prompt) and the action they need to take. Never claim a crew member was launched or closed.
