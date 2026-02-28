# The Six States

six modes. no fixed order. you enter whichever one the work demands. the sequence emerges from the work itself, not from a predetermined pipeline. some days you cycle through all six in an hour. other days you spend the whole session in one.

the key insight: these aren't steps. they're states in a state machine. any state can transition to any other state. the human decides the transitions. the AI executes within each state.

---

## Freefall

explore without structure. let ideas collide. no outline, no destination, no rules about what belongs where.

freefall is where you dump everything into the same space and see what sticks together. a landing page concept sits next to a database schema sits next to a half-formed tweet sits next to an architecture diagram. the mess is the point. you're not organizing yet. you're generating surface area for unexpected connections to form. the more unrelated the inputs look, the more interesting the outputs tend to be.

most people skip freefall because it feels unproductive. there's no visible output. nothing ships. but freefall is where the raw material comes from that every other state refines. without it, you're building from a narrow set of inputs and wondering why the output feels predictable. the difference between a project that compounds and one that stalls is usually whether someone spent enough time in freefall before locking into a plan.

**when to enter:** you're starting something new. you feel stuck. the current plan feels stale. you have too many ideas and no way to prioritize them. you just shipped something and need to figure out what's next.

**transition signals:** patterns start emerging from the mess. you notice two unrelated ideas that solve each other. you feel the pull toward structure. that's freefall telling you it's time to move to Plan.

---

## Plan

crystallize freefall into parallel tracks. multi-plan, not single-plan.

planning in this system means stacking work that can run concurrently, identifying dependencies, and assigning execution order. a plan is not a roadmap. it's a snapshot of what you know right now about what needs to happen next. the plan assumes it will be wrong. the value is in the act of planning, not the plan itself.

the critical distinction: plan for parallel execution, not sequential. if you have three things to build, ask which ones can run at the same time. write separate context documents for each track so they can execute independently. the plan's job is to maximize how much work can happen simultaneously without creating conflicts.

plans are living documents. they rewrite themselves during execution as the build reveals what the plan got wrong. a plan that survives contact with the build unchanged probably wasn't ambitious enough. when you finish a build cycle, the first thing you do is update the plan with what you learned. the plan's output (what worked, what didn't) becomes the input for the next plan.

**when to enter:** freefall produced enough raw material to work with. you know what you want to build but not the sequence. you just finished a build cycle and need to re-orient.

**transition signals:** the plan feels solid enough to act on. you're spending more time refining the plan than the plan is worth. you realize you need to build something small to test an assumption the plan depends on. that's the signal to move to Build.

---

## Build

delegate to AI with full context and ship fast.

context is the differentiator. before a single line gets written, load everything the AI needs: skill files, voice playbooks, prior outputs, architectural decisions, constraints, examples of what good looks like. the build isn't "tell AI what to do." it's give AI everything it needs and get out of the way. the quality of the output is directly proportional to the quality of the context you provide.

build means shipping, not tinkering. the goal is working output, not perfect output. ship the first version, then loop back through the system to refine it. a shipped draft that exposes problems is more valuable than an unshipped plan that assumes it won't have any. build fast, learn fast, feed the learnings back into the next pass.

the human's role during build is navigation, not execution. you decide what gets built next. you evaluate whether the output matches intent. you catch when the AI is confidently heading in the wrong direction. but the actual construction happens through delegation. if you're writing every line yourself, you're not in build mode. you're just coding.

**when to enter:** the plan is clear enough to act on. you have sufficient context loaded. the next step is obvious and concrete.

**transition signals:** the output feels wrong but you can't articulate why. you're three hours into something that should have taken one. the build is revealing that the plan was based on a bad assumption. these are signals to move to Break.

---

## Break

stop mid-flow. question assumptions. redirect.

break is the state most people skip, and it's the one that prevents the most wasted work. when the output feels wrong, when the plan feels stale, when you notice you're forcing something that should flow naturally, that's break telling you to stop building and start questioning. the sunk cost of three hours of work is nothing compared to the cost of shipping something built on a bad foundation.

break is not a pause. it's an active state. you're interrogating the direction, not resting from it. pull up what you've built so far. look at the gap between what you intended and what exists. ask whether the gap is an execution problem or a design problem. if execution, go back to build with better context. if design, go back to plan or even freefall.

the hardest part of break is entering it. momentum feels productive. stopping feels like failure. but the builders who ship the most compounding work are the ones who break early and often. a break at hour one saves a rebuild at hour ten. the skill is recognizing the signals before you've invested too much to feel comfortable stopping.

**when to enter:** something feels off but you can't name it. you're pushing through resistance instead of flowing. the AI keeps producing output that misses the point despite good context. you realize the problem you're solving might not be the right problem.

**transition signals:** you've identified the issue. you know what assumption was wrong. you have a clear picture of what needs to change. move to Plan to restructure, Build to fix, or Freefall if the whole direction needs rethinking.

---

## Ask

interrogate the system. ask the AI about itself. ask the plan about the plan. ask the content about the content.

this isn't prompting. it's using the system's self-awareness as a debugging tool. when you ask an agent "what are you uncertain about in this implementation?" you get a different kind of answer than when you ask "is this implementation correct?" the first question surfaces gaps. the second invites reassurance. ask is about surfacing gaps.

ask works best when you treat the AI as a collaborator who has read everything but understood only some of it. ask what it thinks the weakest part of the plan is. ask it to find contradictions between what the code does and what the documentation says. ask it to predict where the next bug will come from. these questions turn the AI's broad context into specific, actionable insights.

the recursive version of ask is asking the system about the system. load your methodology docs and ask the AI where the methodology breaks down. load your project structure and ask what's missing. the system's ability to examine itself is one of its most underused capabilities. most people use AI to build things. fewer use it to question the things they've already built.

**when to enter:** you've built something and need to validate it. you suspect there's a gap but can't find it manually. you want a second perspective on an architectural decision. you need to debug not the code but the approach.

**transition signals:** the answers reveal a clear gap. you know exactly what to fix. move to Build. the answers reveal a fundamental flaw. move to Break. the answers generate new ideas you hadn't considered. move to Freefall.

---

## Seed

plant breadcrumbs and forward-references for future loops.

seeds are one-sentence asides dropped into current content that tee up future work. a blog post about your build process mentions "the automation layer we'll cover next." a README includes a section header with a placeholder that says "coming soon." a skill file includes a comment noting an optimization that isn't worth doing yet but will be when the system grows. seeds create pull toward future work without requiring you to do that work now.

the value of seeding is continuity. when you come back to a project after a week, the seeds tell you where past-you thought future-you should go next. they reduce the cold-start problem. instead of staring at a blank page wondering what to work on, you scan the seeds and pick the one that feels most urgent. the past work literally tells you what to do next.

seeds also create coherence for anyone following the work. when you eventually ship the thing you seeded three weeks ago, it feels inevitable instead of sudden. the audience saw the breadcrumb. they might not have noticed it consciously, but when the full piece lands, it connects to something they already absorbed. this is how you build a body of work that feels intentional even when the process was nonlinear.

**when to enter:** you're wrapping up a build cycle and have loose threads. you see a future connection that's not worth building yet. you want to create continuity between the current output and the next pass.

**transition signals:** the seeds are planted. the current work is documented. you've left enough context for the next loop to pick up where this one left off. move to whatever state the next piece of work demands.
