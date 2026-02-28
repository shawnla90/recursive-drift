# Examples

three adoption paths. pick the one that matches where you are.

each example is a self-contained configuration you can drop into a project. they build on each other, so the content-creator includes everything from solo-developer, and niobot-starter includes everything from both.

---

## Solo Developer

**what it is**: minimal orchestration rules and task tracking. no voice system, no agents, no pipeline. just a CLAUDE.md that makes Claude Code behave like a senior developer.

**who it's for**: individual developers who want structured AI-assisted development without the overhead of a full system.

**what you get**:
- 6 orchestration rules (plan mode, subagent strategy, self-improvement loop, verification gates, elegance checks, autonomous bug fixing)
- task management protocol (todo.md + lessons.md)
- core principles

[go to solo-developer/](solo-developer/)

---

## Content Creator

**what it is**: everything from solo-developer, plus a voice system for content quality. loads voice templates that enforce anti-slop rules and substance requirements.

**who it's for**: developers, writers, or teams producing technical content who want consistent quality and a distinctive voice.

**what you get**:
- everything in solo-developer
- voice system integration (anti-slop rules, substance-first writing)
- content quality gates

[go to content-creator/](content-creator/)

---

## NioBot Starter

**what it is**: full agent configuration with souls, evolution tiers, and pipeline routing. this is a starting point for building an AI agent that learns and evolves across sessions.

**who it's for**: builders who want to create an AI agent with persistent identity, iterative improvement, and automated content or task pipelines.

**what you get**:
- everything in content-creator
- soul system (personality and behavioral constraints)
- evolution tiers (agent capabilities unlock over time)
- agent routing (directing tasks to the right execution path)
- pipeline integration

[go to niobot-starter/](niobot-starter/)

---

## How to Use

1. pick an example that matches your needs
2. copy the CLAUDE.md into your project root
3. create a `tasks/` directory with `todo.md` and `lessons.md`
4. start a Claude Code session

the CLAUDE.md will be loaded automatically. Claude Code reads it on every session start and follows the rules defined in it.

if you outgrow an example, move to the next tier. the configurations are designed to stack.
