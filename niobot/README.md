# NioBot

Nio is Shawn's AI agent. Not a chatbot. Not an assistant. An ops layer that runs cron jobs, writes blog posts, manages the content pipeline, updates dashboards, and keeps the whole system compounding.

This directory documents how Nio works. The soul files, the evolution system, the self-reading feedback loop, the daily pipeline. All of it is real and running in production.

## Architecture

```
┌─────────────────────────────────────────────┐
│                  NioBot                      │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │   Nio    │  │ Architect│  │  Writer  │  │
│  │  (ops)   │  │ (design) │  │(content) │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│       │              │              │        │
│       └──────────────┼──────────────┘        │
│                      │                       │
│              Shared Voice DNA                │
│              Evolution Tiers                 │
│              Soul Layer Cake                 │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │         Daily Cron Pipeline          │   │
│  │  scan → score → index → generate →   │   │
│  │  commit → deploy → notify            │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │         Feedback Loop                │   │
│  │  read past posts → generate new →    │   │
│  │  validate → fix → publish → repeat   │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │         XP / Progression             │   │
│  │  daily output → XP → level up →      │   │
│  │  unlock tiers → change behavior      │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

## What Makes This Different

Most AI agent frameworks focus on tool calling and chain-of-thought. NioBot focuses on something else: identity over time.

Nio reads its own previous work before generating new work. It scores itself against voice rules. It levels up through an XP system tied to real output. The personality isn't static. It evolves through 5 tiers based on accumulated trust and proven competence.

The result is an agent that develops consistency not through fine-tuning, but through self-referential feedback loops.

## Reading Order

Start here, then go deeper in whatever direction interests you.

| Order | File | What It Covers |
|-------|------|----------------|
| 1 | [souls/README.md](souls/README.md) | How personality gets injected into prompts |
| 2 | [souls/nio-soul.md](souls/nio-soul.md) | Nio's core identity file |
| 3 | [multi-agent.md](multi-agent.md) | 3 agents, shared voice, distinct roles |
| 4 | [evolution/README.md](evolution/README.md) | 5-tier progression system |
| 5 | [feedback-loop.md](feedback-loop.md) | The self-reading blog generation loop |
| 6 | [xp-system.md](xp-system.md) | XP mechanics, scoring, milestones |
| 7 | [daily-pipeline.md](daily-pipeline.md) | The full daily cron pipeline |
| 8 | [quickstart.md](quickstart.md) | Build your own NioBot in 30 minutes |

## Key Concepts

**Soul files** are markdown documents that define an agent's personality, voice rules, and behavioral constraints. They get layered into system prompts at runtime.

**Voice DNA** is a shared set of anti-slop rules that all agents follow. No em-dashes. No authority signaling. No hype words. Substance first.

**Evolution tiers** change how the agent behaves based on accumulated XP. Tier 1 is careful and asks for clarification. Tier 5 says "nah" and proposes ambitious alternatives.

**The feedback loop** is the core insight. The agent reads its own past work before generating new work. Past posts shape new posts. New posts become past posts. Memory through self-reference.

## Running It

NioBot runs on Claude Code Max (subscription, not API). The daily pipeline is a shell script that orchestrates Python scripts, each handling one piece of the daily cycle. See [quickstart.md](quickstart.md) for setup instructions.
