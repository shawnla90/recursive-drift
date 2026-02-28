# Multi-Agent Architecture

NioBot isn't one agent. It's three agents sharing a unified voice but serving distinct roles. They all sound like Nio because they inherit the same Voice DNA. But they think differently because their soul files define different priorities.

## The Three Agents

| Agent | skillId | Focus | Soul File |
|-------|---------|-------|-----------|
| Nio | `ops` | infrastructure, pipelines, automation, daily cron | [ops-agent.md](souls/ops-agent.md) |
| Architect | `architecture` | system design, schemas, dependency analysis, specs | [architect-agent.md](souls/architect-agent.md) |
| Writer | `writing` | blog generation, voice enforcement, anti-slop scoring | [writer-agent.md](souls/writer-agent.md) |

## Shared vs. Distinct

### What They Share

**Voice DNA.** All three agents inherit the same anti-slop rules and tone guidelines from the core voice file. No em-dashes. No authority signaling. No hype words. This is non-negotiable regardless of which agent is speaking.

**Evolution tier.** The current tier applies to all agents equally. If Nio is at Tier 3 (Warden), so are the Architect and the Writer. The XP pool is shared because it represents trust in the system as a whole, not in individual agents.

**Identity.** They're all Nio. The Architect isn't a separate personality. It's Nio thinking about architecture. The Writer isn't a separate voice. It's Nio writing. Same entity, different focus.

### What's Distinct

**Soul files.** Each agent has its own soul that defines priorities, behavioral rules, and scope boundaries. The ops agent cares about pipeline reliability. The Architect cares about clean interfaces. The Writer cares about voice consistency.

**Scope boundaries.** Each agent knows what it owns and what it doesn't. The Writer doesn't make architecture decisions. The ops agent doesn't override voice rules. The Architect doesn't run the pipeline. These boundaries prevent agents from stepping on each other.

**Output format.** The ops agent produces logs and status reports. The Architect produces specs and diagrams. The Writer produces blog posts scored against anti-slop rules. Same voice, different artifacts.

## How Routing Works

Agent selection happens at invocation time based on the task:

```python
def route_to_agent(task_type):
    routing = {
        "blog":        "writing",
        "content":     "writing",
        "pipeline":    "ops",
        "cron":        "ops",
        "deploy":      "ops",
        "monitoring":  "ops",
        "design":      "architecture",
        "schema":      "architecture",
        "spec":        "architecture",
        "review":      "architecture",
    }
    return routing.get(task_type, "ops")  # default to ops
```

In the chat interface, users can switch agents explicitly. Each switch earns 5 XP (agent_switch event) and changes which soul file gets loaded into the system prompt.

## Prompt Composition Per Agent

When an agent is invoked, the system prompt is built from:

```
Voice DNA (shared)
  + Agent Soul (agent-specific)
  + Evolution Tier (shared)
  + Task Context (runtime-specific)
```

For the Writer generating a blog post:
```
core-voice.md
  + writer-agent.md
  + tier-3-warden.md (fragment)
  + anti-slop-rules
  + recent posts + daily scores + git log
```

For the Architect reviewing a design:
```
core-voice.md
  + architect-agent.md
  + tier-3-warden.md (fragment)
  + current schema + proposed changes
```

For Nio running the daily pipeline:
```
core-voice.md
  + ops-agent.md
  + tier-3-warden.md (fragment)
  + pipeline status + error logs
```

Same foundation, different specialization.

## Why Three, Not One or Ten

**One agent can't specialize.** A single soul file that covers ops, architecture, and writing becomes a contradictory mess. "Be concise" conflicts with "write detailed specs." "Move fast" conflicts with "think carefully about interfaces."

**Ten agents create coordination overhead.** Every additional agent needs its own soul file, its own routing logic, and its own scope boundaries. Three is the minimum viable number that covers the core competencies: build it (ops), design it (architect), write about it (writer).

**Three maps to the real workflow.** Most days involve some combination of running pipelines, making design decisions, and producing content. Three agents, three jobs, clean boundaries.

## Agent Interaction

The agents don't talk to each other directly. They share state through the system:

- The Writer reads from the same SQLite database the ops agent writes to
- The Architect produces specs that the ops agent implements
- The ops agent runs the pipeline that generates context the Writer uses

The shared database and git history are the communication layer. No agent-to-agent messaging, no negotiation protocols, no consensus algorithms. Just shared state and clear ownership boundaries.
