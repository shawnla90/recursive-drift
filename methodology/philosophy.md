# Philosophy and Principles

---

## CLI-First, Zero-API-Dependency

maximize with what you have. the backbone is the CLI.

recursive drift builds on a constraint that turns out to be a feature: no API keys, no token billing, no rate limits. the foundation is a CLI-native AI tool with a flat subscription. you pay once and build without metering. this changes the economics of every decision. when each AI call costs tokens, you optimize for fewer, better calls. when calls are unlimited, you optimize for more passes through the system. the recursive property depends on volume. you can't get compounding feedback loops if every loop costs money.

the CLI is the backbone because it's the lowest-common-denominator interface that every tool supports. file system operations, git, shell scripts, text processing. everything flows through the terminal. skill files are just text files the CLI can read. voice docs are just markdown. plans are just documents in a directory. there's no platform lock-in because there's no platform. it's files and a command line.

external model APIs are optional sub-agents, not foundations. if you want to route specific tasks to specialized models, you can. but the core system doesn't depend on any external API. this means the system works offline (minus the AI), survives API deprecations, costs nothing to scale, and can be forked by anyone with a CLI tool and a text editor.

the principle extends beyond tools: minimize dependencies at every layer. if you can do something with a shell script, don't build a web service. if you can store something in a file, don't spin up a database. if you can coordinate work with documents in a repo, don't adopt a project management platform. every dependency you add is a dependency you maintain. every abstraction layer is a layer that can break.

---

## The Self-Description Principle

> if a system can't describe itself, it's not general enough.

this is the core test. load your project's documentation into an AI session and ask it to explain the system. if the explanation is accurate and complete, the system passes. if the AI can't reconstruct the methodology, the architecture, or the workflow from the artifacts alone, then the artifacts are insufficient.

this isn't about documentation for documentation's sake. it's about closing the loop. a system that describes itself is a system whose documentation is always current, because the documentation is generated from the same process that does the work. when you write a skill file and that skill file gets used to produce output, the skill file is both instruction and documentation simultaneously.

the self-description test also reveals gaps. when you ask an AI to describe your system and it gets something wrong, that's a signal: either the documentation is misleading or the system is more complex than it needs to be. both are worth fixing. the goal is a system simple enough to be fully described by its own artifacts.

most systems fail this test. they require oral tradition, institutional knowledge, or a specific person's context to operate. recursive drift pushes toward systems that carry their own context. the repo is the documentation is the system.

---

## The Paradox: Unstructured Process, Structured Output

recursive drift looks chaotic from the outside. no fixed sequence. no phase gates. freefall sessions that produce walls of unrelated ideas. plans that rewrite themselves mid-execution. a state machine with transitions determined by feel rather than rules.

but the output is structured. skill files have consistent formats. content follows voice guidelines. plans follow templates that evolved over multiple loops. the system produces order from disorder because each pass through the loop adds structure to the raw material of the previous pass.

this is the paradox: the process is nonlinear but the output is coherent. the coherence doesn't come from imposing structure on the process. it comes from the recursive property. each loop refines the output of the previous loop. freefall produces raw material. plan gives it shape. build makes it real. break questions it. ask validates it. seed connects it to the next loop. the structure emerges from the iteration, not from the plan.

people who need to see the structure before they start building will struggle with this. recursive drift asks you to trust that structure will emerge from the process. it does, every time, but you can't see it until you've completed a few loops. the first pass looks like chaos. the third pass looks like a system.

---

## Comparisons

how recursive drift relates to other approaches to building with AI:

| Dimension | Prompt Engineering | Config Collections | Agent Orchestration | Linear Frameworks | Recursive Drift |
|---|---|---|---|---|---|
| **unit of work** | single prompt | configuration set | automated pipeline | sequential phase | feedback loop |
| **optimizes for** | one interaction | setup consistency | automation | predictability | compounding |
| **human role** | prompt author | system configurer | pipeline designer | phase manager | state-switcher |
| **AI role** | responder | executor with config | autonomous agent | phase worker | participant in feedback system |
| **handles change by** | rewriting the prompt | updating configs | adjusting pipeline | replanning the phase | letting the plan rewrite itself |
| **context model** | per-conversation | pre-loaded templates | shared memory | phase-specific docs | output-as-input across loops |
| **scales by** | better prompts | more configs | more agents | more phases | denser feedback loops |
| **failure mode** | prompt doesn't generalize | configs drift from reality | agents go off-track | plan doesn't survive execution | loops without closure |
| **cost model** | per-token | per-token | per-agent-run | per-phase | flat (CLI subscription) |

**vs prompt engineering.** prompt engineering optimizes a single interaction. recursive drift optimizes across interactions. you might use prompt engineering techniques inside a build state, but the method operates at a higher level. the question isn't "how do I get the best response?" it's "how does this response feed the next loop?"

**vs config collections.** config collections are static. they capture a known-good setup and replay it. recursive drift is dynamic. the configurations evolve because the build reveals what the configurations got wrong. a config collection is a snapshot. recursive drift is a movie.

**vs agent orchestration.** agent orchestration automates the loop. recursive drift keeps the human in the loop as the state-switcher. this is a deliberate choice. the state transitions require judgment: when to stop building, when to question assumptions, when to redirect entirely. automating those decisions is possible but premature for most work. the human navigates. the AI executes.

**vs linear frameworks (GSD, agile sprints, waterfall).** linear frameworks assume the plan survives execution. recursive drift assumes it won't. linear frameworks optimize for predictability and stakeholder communication. recursive drift optimizes for learning speed and compounding output. if you need to tell a client what will ship by Friday, use a linear framework. if you need to build something that gets better every time you touch it, use recursive drift.

---

## Secondary Principles

**context over prompts.** the quality of AI output is determined more by what you load before the prompt than by the prompt itself. invest in context artifacts: skill files, voice docs, architectural decision records, prior outputs. these compound. clever prompts don't.

**ship, then refine.** a shipped first draft that exposes problems is more valuable than an unshipped plan that assumes it won't have any. the recursive property needs real output to work with. plans and ideas don't generate feedback. shipped work does.

**legibility is load-bearing.** if an artifact can't be loaded as context by a future AI session, the feedback loop breaks. legibility isn't a nice-to-have. it's a structural requirement. write for machines and humans simultaneously.

**break early.** the most expensive failure mode is building in the wrong direction for too long. the break state exists to catch this early. use it more than feels comfortable.

**compound, don't accumulate.** accumulation is adding more stuff. compounding is making existing stuff more valuable. a new skill file that references three existing ones compounds. a new skill file that sits alone accumulates. optimize for connections between artifacts, not quantity of artifacts.
