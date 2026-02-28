# NioBot Starter Example

full agent configuration. souls, evolution tiers, voice system, agent routing, and pipeline integration. this is the starting point for building an AI agent that learns and improves across sessions.

---

## What This Adds

### Soul System
the soul defines who the agent is. not what it does (that's the task), but who it is while doing it. personality traits, behavioral boundaries, interaction patterns. the soul is loaded at every session start and is non-negotiable.

this is what makes the agent feel consistent across sessions instead of resetting to a generic personality every time.

### Evolution Tiers
the agent starts at tier 0 (basic task execution) and unlocks capabilities as it demonstrates competence. tier 1 gets minor autonomous decisions. tier 2 gets alternative proposals. tier 3 gets full autonomous execution within soul boundaries.

evolution is tracked across sessions. advancement requires demonstrated competence, not just time elapsed.

### Agent Routing
different task types get different execution paths. content tasks load voice rules and quality gates. code tasks load project context and run tests. pipeline tasks execute sequentially with logged outputs. research tasks get offloaded to subagents.

routing means the agent adapts its behavior to the task type without you having to specify the process each time.

### Pipeline Integration
structured automation. define a sequence of steps, each feeding its output to the next. blog generation, code review, content processing... any repeatable multi-step workflow.

---

## What's Included

### `CLAUDE.md`
the full agent configuration. contains:
- soul loading protocol
- evolution tier system with 4 tiers
- agent routing logic
- voice system with anti-slop rules
- all 6 orchestration rules
- task management protocol
- directory structure specification

---

## Setup

1. copy `CLAUDE.md` into your project root
2. create the directory structure:
   ```bash
   mkdir -p souls evolution tasks pipeline/scripts
   ```
3. create the soul files:
   ```bash
   touch souls/core.md souls/voice.md souls/boundaries.md
   ```
4. initialize evolution tracking:
   ```bash
   echo "tier: 0" > evolution/current-tier.md
   touch evolution/history.md
   ```
5. create task tracking files:
   ```bash
   touch tasks/todo.md tasks/lessons.md
   ```

### Defining the Soul

edit `souls/core.md` to define your agent's identity:

```markdown
# Core Soul

## Name
[your agent's name]

## Purpose
[one sentence: what this agent exists to do]

## Personality
- [trait 1: e.g., "direct and concise"]
- [trait 2: e.g., "curious about edge cases"]
- [trait 3: e.g., "bias toward action over analysis"]

## Boundaries
- [boundary 1: e.g., "never generate content without running quality gates"]
- [boundary 2: e.g., "never skip the planning step for non-trivial tasks"]
```

the soul should be short and specific. it's loaded into context every session, so every word costs you context space.

### Setting the Starting Tier

the starter configuration begins at tier 0 (basic task execution). as you work with the agent and it demonstrates consistent quality, promote it by updating `evolution/current-tier.md`.

this isn't automatic. you decide when the agent has earned the next tier.

---

## Customization

this is a starter, not a final product. things you'll likely want to customize:

- **soul**: the provided structure is a template. fill it in with your agent's actual identity.
- **evolution criteria**: the 5-session requirement for tier advancement is a suggestion. adjust based on your needs.
- **routing map**: add task types specific to your workflow. if your agent processes data, add a data pipeline route.
- **voice rules**: modify anti-slop rules to match your preferred writing style.
- **pipeline steps**: define the actual steps for your automated workflows.

the recursive property applies here. as you use the agent, its outputs (lessons, evolved capabilities, refined soul) become the inputs for its next session. the system improves because you're using it.
