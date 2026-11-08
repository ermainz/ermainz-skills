# ermainz-skills

Personal [Agent Skills](https://agentskills.io) shared across coding agents (Claude Code, Codex, Cursor, Gemini CLI, pi, etc.). Installed and kept up to date with the [skills.sh](https://skills.sh) CLI.

## Install

```sh
# Pick skills and agents interactively
npx skills add ermainz/ermainz-skills -g

# See what's available without installing
npx skills add ermainz/ermainz-skills --list

# Install everything to specific agents, no prompts
npx skills add ermainz/ermainz-skills -g --skill '*' -a claude-code -a codex -y

# Install one skill
npx skills add ermainz/ermainz-skills -g --skill <skill-name>
```

`-g` installs globally (e.g. `~/.claude/skills/`, `~/.agents/skills/`). Leave it off to install into the current project.

## Update

```sh
npx skills check        # list available updates
npx skills update -g    # update all globally installed skills
```

## Layout

```
skills/
  <skill-name>/
    SKILL.md        # required: frontmatter + instructions
    scripts/        # optional: executable helpers
    references/     # optional: docs loaded on demand
    assets/         # optional: templates, data files
```

See [AGENTS.md](AGENTS.md) for authoring rules.
