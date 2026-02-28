# Solo Developer Example

the minimal starting point. orchestration rules and task tracking. nothing else.

---

## What's Included

### `CLAUDE.md`
the file Claude Code reads on every session start. contains:
- **6 orchestration rules**: plan mode, subagent strategy, self-improvement loop, verification gates, elegance checks, autonomous bug fixing
- **task management protocol**: how to track work in todo.md and capture lessons in lessons.md
- **core principles**: simplicity, no laziness, minimal impact, get shit done

### `tasks/todo.md` (you create this)
your session-level task tracker. write your plan here before building. mark items complete as you go. add a review section when done.

### `tasks/lessons.md` (you create this)
your self-improvement log. every time you correct Claude Code, it writes the pattern here. next session, it reads the log and avoids repeating the mistake. this is the recursive property in action: output feeds back as input.

---

## Setup

1. copy `CLAUDE.md` into your project root
2. create a `tasks/` directory:
   ```bash
   mkdir -p tasks
   touch tasks/todo.md tasks/lessons.md
   ```
3. start a Claude Code session in your project directory

that's it. Claude Code will read the CLAUDE.md automatically and follow the rules.

---

## What This Gets You

- structured planning before execution (fewer wasted iterations)
- self-correcting behavior across sessions (the lessons loop)
- verification gates (code is tested before it's declared done)
- autonomous bug fixing (hand it a bug report, walk away)

---

## When to Move Up

if you're producing content (blog posts, documentation, marketing copy) and want consistent voice and quality, move to [content-creator](../content-creator/).

if you're building an agent with persistent identity and evolving capabilities, move to [niobot-starter](../niobot-starter/).
