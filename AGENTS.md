# AGENTS.md

This repo holds Agent Skills that follow the [Agent Skills specification](https://agentskills.io/specification) and are installed with the [skills.sh](https://skills.sh) CLI (`npx skills`). They must work in any agent: Claude Code, Codex, Cursor, Gemini CLI, pi, and others.

## Layout

Each skill is a directory under `skills/`:

```
skills/<skill-name>/
  SKILL.md        # required
  scripts/        # optional: executable code the agent can run
  references/     # optional: extra docs read only when needed
  assets/         # optional: templates, images, data files
```

Keep skills flat under `skills/`. Don't add manifests (`skills.sh.json`, `.claude-plugin/`); the CLI discovers `skills/<name>/SKILL.md` on its own.

## SKILL.md format

```markdown
---
name: skill-name
description: What the skill does and when to use it, with keywords an agent would match on.
---

# Skill Name

Instructions...
```

Frontmatter rules:

- `name` (required): 1-64 chars, lowercase `a-z`, `0-9`, and `-` only. No leading, trailing, or consecutive hyphens. **Must match the directory name.**
- `description` (required): 1-1024 chars. Say what the skill does *and when to use it*. This is the only part agents read before deciding to load the skill, so make it specific.
- `license`, `compatibility` (≤500 chars, only for real environment requirements), `metadata` (string-to-string map): optional.
- `allowed-tools`: experimental and agent-specific. Avoid it.

Body guidance:

- Keep `SKILL.md` under 500 lines and roughly 5000 tokens. Move detail into `references/` and link it with a relative path, one level deep (e.g. `[details](references/details.md)`).
- Write step-by-step instructions, with examples and edge cases where they help.

## Keep skills agent-agnostic

Skills must not assume a particular agent or harness:

- Don't name agent-specific tools (`TodoWrite`, `Task`, `Bash` tool, `apply_patch`, etc.). Describe the action instead: "track the steps in a todo list", "run the tests", "use a subagent if one is available".
- Don't use agent-specific templating like `$ARGUMENTS` or `{{input}}`. Refer to "the file or input the user provided".
- Don't rely on agent-specific config paths (`~/.claude/`, `.cursor/`) or slash-command syntax.
- When a capability may be missing (subagents, web access, a todo list), give a fallback.
- Scripts in `scripts/` should be self-contained, document their dependencies, and print clear errors.

Exception: the crew skills (`crew`, `picard`, `riker`, `geordi`, `obrien`, `worf`) are intentionally tied to specific agents, models, Herdr, and Claude Code's `/security-review`, and they link to each other (including the separately installed `herdr` skill). Model defaults live only in `skills/crew/scripts/crew`. Keep those specifics; don't make them agent-agnostic unless asked.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` (or run `npx skills init <skill-name>` inside `skills/`).
2. Check that the CLI discovers it: `npx skills add . --list`
3. Optionally validate it with [`skills-ref validate skills/<skill-name>`](https://github.com/agentskills/agentskills/tree/main/skills-ref).
4. Test it locally: `npx skills add . -g --skill <skill-name>`
