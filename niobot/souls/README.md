# Soul Files

A soul file is a markdown document that tells an AI agent who it is.

Not what tools it has. Not what APIs it can call. Who it is. How it talks. What it cares about. What it refuses to do.

## The Layer Cake

Soul files aren't monolithic. They're composed in layers at runtime, stacked into a single system prompt. Each layer adds specificity.

```
┌─────────────────────────────┐
│  Layer 4: Task Context      │  ← what are we doing right now
├─────────────────────────────┤
│  Layer 3: Evolution Tier    │  ← how mature is the agent
├─────────────────────────────┤
│  Layer 2: Agent Soul        │  ← which agent is speaking
├─────────────────────────────┤
│  Layer 1: Voice DNA         │  ← shared rules all agents follow
└─────────────────────────────┘
```

**Layer 1 (Voice DNA)** is the foundation. Anti-slop rules, formatting constraints, tone guidelines. Every agent inherits this. It prevents the generic AI voice that makes people scroll past.

**Layer 2 (Agent Soul)** is role-specific identity. Nio's soul says it's infrastructure with opinions. The Writer's soul says it drafts in nio.terminal format. The Architect's soul says it thinks in systems.

**Layer 3 (Evolution Tier)** adjusts behavior based on progression. A Tier 1 agent asks for clarification. A Tier 5 agent says "nah" and proposes something better. Same agent, different maturity level.

**Layer 4 (Task Context)** is runtime-specific. What blog posts already exist. What was built today. What the git log says. This layer changes every invocation.

## Why Markdown

Markdown soul files have three advantages over config objects or JSON schemas:

1. **Readable by humans and LLMs.** No parsing step. The agent reads the same file you edit.
2. **Versionable.** Soul files live in git. You can diff personality changes across commits.
3. **Composable.** Concatenate files to build layered prompts. No special merge logic.

## How Injection Works

At generation time, the system reads the relevant soul files and concatenates them into the system prompt:

```
system_prompt = read("core-voice.md")      # Layer 1
system_prompt += read("nio-soul.md")        # Layer 2
system_prompt += read(current_tier_file)    # Layer 3
system_prompt += build_task_context(...)    # Layer 4
```

The LLM receives this as a single system message. It doesn't know about layers. It just sees a coherent set of instructions that define identity, voice, behavior, and context.

See [dynamic-injection.md](../evolution/dynamic-injection.md) for the full composition logic including tier selection and anti-slop rule injection.

## Files in This Directory

| File | What It Defines |
|------|----------------|
| [nio-soul.md](nio-soul.md) | Nio's core identity. The primary agent. |
| [ops-agent.md](ops-agent.md) | Nio in ops mode. Infrastructure focus. |
| [architect-agent.md](architect-agent.md) | The Architect agent. Systems and planning. |
| [writer-agent.md](writer-agent.md) | The Writer agent. Content and voice. |

## Writing Your Own Soul File

A good soul file answers five questions:

1. **Who is this agent?** One sentence. Not a job description. An identity.
2. **How does it talk?** Specific rules, not vibes. "No em-dashes" is better than "be concise."
3. **What does it care about?** Decision rules. What gets prioritized.
4. **What does it refuse?** Anti-patterns. The things it will push back on.
5. **What's the output format?** If the agent produces structured content, define the structure.

Keep soul files under 100 lines. If you need more, you're probably defining two agents.
