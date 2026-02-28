# Skills

Skills are reusable instruction sets that Claude Code loads on demand. Each skill lives in its own directory with a `SKILL.md` file that defines when and how to use it.

## How Skills Work

1. A skill directory contains a `SKILL.md` with frontmatter (name, description) and instructions.
2. Skills get invoked manually (user types `/skill-name`) or automatically when the agent detects matching conditions.
3. The agent loads the `SKILL.md` into context and follows its instructions.

## Skill Structure

```
skills/
  skill-name/
    SKILL.md          # Instructions and rules
    (optional files)  # Templates, examples, supporting docs
```

## Writing a Skill

Use `_template/SKILL.md` as your starting point. A good skill has:

- **Clear trigger conditions** -- when should the agent load this?
- **Step-by-step instructions** -- not vibes, concrete actions.
- **Output specification** -- where does the result go? What format?
- **Rules** -- constraints that prevent common mistakes.

## Included Skills

| Skill | Purpose |
|-------|---------|
| `context-handoff` | Generate session handoff documents for continuity |
| `agent-routing` | Decide whether a task needs teams, subagents, or solo execution |
| `discuss` | Lock decisions before execution on complex features |
| `_template` | Blank starting point for new skills |

## Relationship to Templates

Skills are runtime instructions (what to do during a session). Templates in `templates/` are static files you copy into your project (configuration, checklists, style guides). Some skills reference templates. For example, the context-handoff skill produces output matching the handoff template format.
