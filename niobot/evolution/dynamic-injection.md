# Dynamic Prompt Injection

How soul files, voice DNA, and evolution tiers get composed into a single system prompt at runtime.

## The Problem

An agent's personality isn't one thing. It's a combination of:
- Base identity (who am I)
- Shared voice rules (how do I talk)
- Current maturity level (how autonomous am I)
- Task context (what am I doing right now)

These layers need to be composed dynamically. The evolution tier changes as XP accumulates. The task context changes every invocation. The soul files might get updated between runs.

## Composition Logic

### Pseudocode

```python
def build_system_prompt(agent_id, task_context=None):
    """
    Compose a layered system prompt from soul files and runtime state.
    """
    # Layer 1: Shared voice DNA (all agents inherit this)
    prompt = read_file("$REPO_ROOT/souls/core-voice.md")

    # Layer 2: Agent-specific soul
    agent_soul = get_agent_soul(agent_id)  # nio-soul.md, architect-agent.md, etc.
    prompt += "\n\n" + read_file(agent_soul)

    # Layer 3: Evolution tier (based on current XP)
    profile = read_json("$DATA_DIR/profile.json")
    tier = calculate_tier(profile["total_xp"])
    tier_fragment = get_tier_fragment(tier)
    prompt += "\n\n" + tier_fragment

    # Layer 4: Anti-slop rules (explicit, for content generation tasks)
    if agent_id == "writing" or task_context.get("type") == "blog":
        prompt += "\n\n" + read_file("$REPO_ROOT/souls/anti-slop-rules.md")

    # Layer 5: Task-specific context
    if task_context:
        prompt += "\n\n" + format_task_context(task_context)

    return prompt
```

### Tier Calculation

```python
TIER_THRESHOLDS = [
    (0,    "spark",     "tier-1-spark.md"),
    (500,  "blade",     "tier-2-blade.md"),
    (1500, "warden",    "tier-3-warden.md"),
    (3500, "sentinel",  "tier-4-sentinel.md"),
    (7000, "ascended",  "tier-5-ascended.md"),
]

def calculate_tier(total_xp):
    """Return the highest tier the agent qualifies for."""
    current_tier = TIER_THRESHOLDS[0]
    for threshold, name, file in TIER_THRESHOLDS:
        if total_xp >= threshold:
            current_tier = (threshold, name, file)
    return current_tier

def get_tier_fragment(tier):
    """
    Extract the system prompt fragment from the tier file.
    Each tier file has a '## System Prompt Fragment' section
    containing the text to inject.
    """
    _, name, file = tier
    content = read_file(f"$REPO_ROOT/evolution/{file}")
    # Extract the fragment between code fences in the
    # System Prompt Fragment section
    fragment = extract_section(content, "System Prompt Fragment")
    return fragment
```

### Task Context Builder

```python
def format_task_context(context):
    """
    Build the runtime context layer.
    For blog generation, this includes previous posts,
    daily scores, and git history.
    """
    sections = []

    if context.get("type") == "blog":
        # Recent posts for self-reference (avoid repetition)
        recent = query_db(
            "SELECT title, content FROM posts "
            "ORDER BY date DESC LIMIT 3"
        )
        sections.append(format_recent_posts(recent))

        # Today's output scores
        scores = query_db(
            "SELECT category, score, grade FROM daily_scores "
            "WHERE date = ?", [context["date"]]
        )
        sections.append(format_scores(scores))

        # Recent git commits for "what was built" context
        commits = shell("git log --oneline -10")
        sections.append(f"## Recent Commits\n{commits}")

    if context.get("type") == "ops":
        # Pipeline status
        status = query_db(
            "SELECT step, status, duration FROM pipeline_runs "
            "WHERE date = ? ORDER BY step_order",
            [context["date"]]
        )
        sections.append(format_pipeline_status(status))

    return "\n\n".join(sections)
```

## The Composed Prompt

For a Tier 3 Writer agent generating a blog post, the final system prompt looks like:

```
[Voice DNA: shared rules about tone, formatting, anti-patterns]

[Writer Soul: identity, blog structure, quality scoring rules]

[Tier 3 Fragment: be proactive, notice patterns, suggest automations]

[Anti-Slop Rules: the 10 regex-enforced constraints]

[Task Context: last 3 posts, today's scores, recent git commits]
```

The LLM sees this as one continuous system message. The layering is invisible to it. But each layer is independently version-controlled, testable, and swappable.

## Key Design Decisions

**Why not a single monolithic soul file?** Because evolution tiers change independently of soul files. And agent souls change independently of voice DNA. Monolithic files create merge conflicts in every dimension.

**Why markdown instead of structured config?** Because LLMs read markdown natively. No parsing, no schema validation, no serialization overhead. The soul file IS the prompt.

**Why extract fragments instead of injecting whole files?** Tier files contain documentation (examples, explanations) that the LLM doesn't need. The fragment section is the minimal effective dose.

**Why build context from SQLite instead of flat files?** Because the context queries need to be dynamic. "Last 3 posts" and "today's scores" change every day. SQLite with FTS5 also enables topic overlap detection to prevent the agent from writing about the same thing repeatedly.
