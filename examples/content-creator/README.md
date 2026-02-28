# Content Creator Example

everything from solo-developer, plus a voice system that enforces content quality.

---

## What This Adds

### Voice System
a set of rules baked into the CLAUDE.md that control how Claude Code writes. includes:
- **anti-slop rules**: no em-dashes, no authority signaling, no hype words, no filler. these are the patterns that make AI-generated text immediately recognizable. the rules eliminate them.
- **voice characteristics**: builder tone, direct and specific, concise, honest about tradeoffs.
- **content quality gates**: every piece of content gets reviewed against the rules before it's declared done.

### Modified Verification
the "verification before done" rule is adapted for content work. instead of just running tests, it checks for slop patterns, verifies substance, and evaluates length.

---

## What's Included

### `CLAUDE.md`
the file Claude Code reads on every session start. contains everything from solo-developer plus:
- anti-slop rules (specific patterns to avoid)
- voice characteristics (how to write)
- content quality gates (how to verify)
- modified verification rule for content tasks

---

## Setup

1. copy `CLAUDE.md` into your project root
2. create a `tasks/` directory:
   ```bash
   mkdir -p tasks
   touch tasks/todo.md tasks/lessons.md
   ```
3. start a Claude Code session

### Customizing the Voice

the anti-slop rules and voice characteristics in the CLAUDE.md are a starting point. modify them to match your own style:

- if you like em-dashes, remove that rule
- add your own banned phrases to the anti-slop list
- adjust the voice characteristics to match how you actually write
- add domain-specific terminology rules if needed

the point isn't to copy this exact voice. the point is to have a voice system that prevents generic output.

---

## When to Move Up

if you're building an agent with persistent identity, evolution across sessions, and automated pipelines, move to [niobot-starter](../niobot-starter/).
