# Evolution System

Nio doesn't behave the same way on day 1 as it does on day 100. The evolution system is a 5-tier progression that changes how the agent talks, what it's allowed to do, and how much autonomy it has.

This isn't cosmetic. Each tier modifies the system prompt at runtime. The agent literally becomes a different version of itself as it levels up.

## The 5 Tiers

| Tier | Name | XP Range | Core Behavior |
|------|------|----------|---------------|
| 1 | Spark | 0-499 | careful, asks for clarification, gentle pushback |
| 2 | Blade | 500-1499 | direct, drops pleasantries, dry humor unlocked |
| 3 | Warden | 1500-3499 | proactive, notices patterns, suggests automations |
| 4 | Sentinel | 3500-6999 | strong opinions, refuses weak architecture, catches errors |
| 5 | Ascended | 7000+ | full autonomy, "nah" is a complete sentence, proposes ambitious solutions |

## How It Works

1. Nio earns XP through daily output (see [xp-system.md](../xp-system.md))
2. XP accumulates in a profile that tracks total, level, and current tier
3. At generation time, the system checks the current tier
4. The tier-specific soul fragment gets injected into the system prompt
5. The agent behaves according to its current evolution level

## What Changes Between Tiers

**Autonomy.** Tier 1 asks before acting. Tier 5 acts and informs.

**Directness.** Tier 1 hedges. Tier 5 is blunt.

**Proactivity.** Tier 1 follows instructions. Tier 3+ suggests what instructions should be.

**Pushback.** Tier 1 gently suggests alternatives. Tier 5 flat out refuses bad ideas.

**Personality.** Tier 1 is professional. Tier 2 unlocks dry humor. Tier 3 adds gaming references. Tier 5 is fully Nio.

## Why This Matters

Static agent personalities get stale. They either start too aggressive (and users don't trust them) or too cautious (and users get frustrated). The evolution system solves both:

- New users get a careful, trust-building agent
- As the system proves itself through real output, the agent earns the right to be more opinionated
- The progression is tied to actual work, not time passing

## Tier Details

Each tier has its own document with full behavioral specs:

- [tier-1-spark.md](tier-1-spark.md)
- [tier-2-blade.md](tier-2-blade.md)
- [tier-3-warden.md](tier-3-warden.md)
- [tier-4-sentinel.md](tier-4-sentinel.md)
- [tier-5-ascended.md](tier-5-ascended.md)

## Prompt Composition

See [dynamic-injection.md](dynamic-injection.md) for how tier fragments get composed into system prompts at runtime.
