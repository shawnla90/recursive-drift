# The Recursive Property

output feeds back as input. that's the core mechanic.

every pass through the system produces artifacts. those artifacts become the context for the next pass. the system doesn't reset between loops. it accumulates. each cycle is informed by everything that came before it, which means each cycle is faster, denser, and more precise than the last.

this isn't a metaphor. it's a literal design constraint. the output of your build becomes the input of your next plan. the documentation you write becomes the context you load into future builds. the content about the system becomes part of the system. there's no separation between "doing the work" and "describing the work" because both produce artifacts that feed the next loop.

---

## Why Output-as-Input Is the Core Design Constraint

most systems treat output as terminal. you build something, you ship it, you start the next thing from scratch. each project is an island. the context you built up during one effort gets discarded when you move to the next.

recursive drift treats output as intermediate. nothing is final. everything is input for something else. this changes how you build. when you know your README will become context for future AI sessions, you write it differently. when you know your plan's failure modes will become the basis for the next plan, you document failures differently. when you know your content will become infrastructure, you structure it differently.

the design constraint is: every artifact should be consumable as context. if something can't be loaded, referenced, or built upon in a future pass, it's a dead end. this doesn't mean everything needs to be machine-readable. it means everything needs to be findable, parseable, and useful outside the moment it was created.

---

## The Loop in Practice

### 1. documentation that builds itself

you write a skill file that defines how a particular task should execute. the skill file is documentation. it's also infrastructure. the next time you need that task done, you load the skill file as context and the AI executes it. the output of that execution reveals gaps in the skill file. you update the skill file. the documentation got better because the system used itself.

this works at every scale. a project's architectural decision records become the context for future architectural decisions. a team's post-mortem becomes the context for the next sprint plan. the system documents itself because documentation and execution share the same artifacts.

### 2. plans that rewrite themselves

you write a plan. you start building. the build reveals that two of your five tasks are unnecessary and a sixth task you didn't anticipate is critical. you update the plan. the plan's output (what worked, what didn't, what surprised you) becomes the input for the next planning cycle.

over time, your plans get better. not because you got better at predicting the future, but because each plan inherits the failure modes of every previous plan. the system learns from itself. a plan written after ten cycles of this process looks nothing like a plan written cold.

### 3. content that becomes infrastructure

you write a blog post explaining your workflow for setting up a new project. the post describes a process. someone reads it and asks you to automate it. you take the post, convert the steps into a reusable script or skill file, and now the content became the prototype for the production system. the post was the spec. the skill is the implementation. they share the same lineage.

this happens naturally when you're building and publishing in the same loop. the act of explaining your process forces you to clarify it, and clarified processes are one step away from automated ones.

### 4. conversations that compound

you have a working session with an AI where you explore an architecture decision. the transcript of that session captures the reasoning, the tradeoffs, the rejected alternatives. you save it. three weeks later, when you need to revisit that decision, you load the transcript as context. the AI doesn't just have the decision. it has the reasoning behind the decision. the conversation was output. now it's input.

this is why context management matters more than prompt quality. a mediocre prompt with excellent context produces better output than a perfect prompt with no context. the recursive property rewards you for investing in context, because every investment pays forward into future loops.

### 5. errors that teach the system

a build fails. instead of just fixing the bug, you capture the failure mode: what went wrong, why, and what the fix was. that capture becomes a lesson file. the lesson file gets loaded as context in future builds. the AI avoids the same mistake not because it learned, but because you fed the learning back into the system as context.

over enough cycles, the system accumulates a library of failure modes and solutions. new builds start with the accumulated wisdom of every previous build. the error rate drops not because the AI improved, but because the input improved.

---

## How the System Gets Denser Without Getting Heavier

density and weight are different. a dense system has lots of interconnections and reusable parts. a heavy system has lots of dependencies and maintenance burden. recursive drift produces density because each pass adds connections between existing artifacts rather than adding new standalone artifacts.

when a blog post becomes a skill file, you don't have two independent things to maintain. you have one lineage with two expressions. when a plan rewrites itself, the new version supersedes the old one. the system doesn't accumulate dead weight because the recursive property naturally replaces outdated artifacts with current ones.

the practical effect: after ten loops, you're not managing ten plans. you're managing one plan that's been refined ten times. you're not maintaining ten separate documents. you're maintaining a connected body of work where each piece references and builds on the others. the system feels lighter at cycle fifty than at cycle five because the context is richer, the patterns are clearer, and less needs to be explained from scratch.

---

## Designing for Recursion Intentionally

most of the recursive property emerges naturally if you're working in the system. but you can accelerate it by designing for recursion on purpose.

**make artifacts consumable.** when you write anything, ask: could an AI load this as context and do something useful with it? if the answer is no, restructure it. use clear headings. separate concerns into distinct files. keep individual documents focused enough to load selectively.

**name things for retrieval.** file names, section headers, and project structure should optimize for finding things later, not for organizing things now. the person who needs to find your artifact in six months is you, loading context for a future loop.

**capture reasoning, not just decisions.** a decision without reasoning is a dead end. reasoning is reusable. when you record why you chose approach A over approach B, future loops can evaluate whether those reasons still hold or whether conditions have changed enough to revisit the decision.

**leave explicit forward-references.** when you know current work connects to future work, say so. a one-line note that says "this pattern will need to scale when we add the second integration" costs nothing to write and saves significant context-building when you eventually reach that work.

**close loops.** when you plant a seed, track it. when you start a plan, finish it or explicitly kill it. open loops create cognitive overhead. closed loops create compound returns. the system works best when artifacts have clear lifecycles: created, used, updated, superseded.
