# Anti-Patterns: What Recursive Drift Is Not

the fastest way to understand a system is to understand what it isn't. these anti-patterns show up constantly, especially when people hear "build with AI" and project their existing mental models onto the method.

---

## Not Vibe Coding

**the wrong version:** you open a chat, type "build me a landing page," accept whatever comes back, paste it into your project, and move on. no context loaded. no skill files. no voice docs. no review. you're generating, not building. the output has no relationship to anything you've built before.

**the correct version:** freefall has intent. you explore to find connections, not to avoid planning. when you're in freefall, you're actively looking for patterns, collisions, and unexpected overlaps. when you move to build, you load full context: prior work, constraints, voice, architectural decisions. the AI operates within a system, not in a vacuum.

the difference is context density. vibe coding is zero-context generation. recursive drift is high-context delegation. the output of vibe coding is disposable. the output of recursive drift feeds the next loop.

---

## Not Prompt Engineering

**the wrong version:** you spend forty-five minutes crafting the perfect prompt. you iterate on phrasing, add few-shot examples, tune the system message, test temperature settings. you optimize a single interaction to produce a single output.

**the correct version:** prompt engineering optimizes the interface. recursive drift optimizes the entire system. the unit of work isn't a prompt. it's a loop. the quality of any individual interaction matters less than the quality of the context flowing between interactions. a mediocre prompt with excellent context beats a perfect prompt with no context every time.

prompt engineering treats the AI as a function: input goes in, output comes out. recursive drift treats the AI as a participant in a feedback system where the output of one loop becomes the input of the next.

---

## Not "Let AI Do Everything"

**the wrong version:** you set up an autonomous agent, give it a high-level goal, and walk away. the agent makes every decision: what to build, in what order, with what tradeoffs. you come back to a finished product you don't understand and can't maintain.

**the correct version:** the human decides when to switch states. AI executes within states. the human navigates between them. you decide when to stop building and start questioning. you decide when the plan needs to be rewritten. you decide when to seed future work. the AI is powerful within a state, but the human is the state machine controller.

the distinction matters because state transitions require judgment that AI doesn't have: when does momentum become stubbornness? when does a plan need to be abandoned versus adjusted? when is "good enough" actually good enough? these are navigation decisions, not execution decisions.

---

## Not Linear

**the wrong version:** Phase 1: Research. Phase 2: Plan. Phase 3: Build. Phase 4: Test. Phase 5: Ship. you move through the phases in order. you don't go back. if something breaks in Phase 4, you patch it and keep moving forward. the process has a beginning and an end.

**the correct version:** there's no Phase 1, Phase 2, Phase 3 pipeline. you might start in build, realize you need to break, drop into ask, get an insight that sends you to freefall, crystallize that into a plan, and build again. the path through the states is determined by the work, not by a schedule. you might hit all six states in an hour or spend three days in one.

linearity assumes the plan survives execution. recursive drift assumes the plan will rewrite itself. linearity optimizes for predictability. recursive drift optimizes for compounding.

---

## Not a Productivity Hack

**the wrong version:** "10x your output with AI." you measure success by volume. more posts, more code, more shipped features. the goal is doing the same things faster.

**the correct version:** this isn't about shipping faster, though it does that. it's about shipping things that compound. a piece of content that becomes a skill file that generates future content is worth more than ten pieces of content that sit in a folder. the metric isn't output volume. it's how much of your output feeds back into the system to make future output better.

productivity hacks optimize for throughput. recursive drift optimizes for feedback loops. the difference shows up over time: a productivity hack gives you a linear speedup. a feedback loop gives you exponential density.

---

## Not Configuration Collecting

**the wrong version:** you spend weeks assembling the perfect setup. dozens of custom instructions. elaborate prompt libraries. carefully tuned system messages for every scenario. you have a config file for everything but you haven't shipped anything. the system is a museum of potential energy.

**the correct version:** configuration exists to serve execution. a skill file is useful because it gets loaded before a build and produces better output. a voice doc is useful because it keeps content consistent. if a configuration artifact doesn't directly improve the output of a loop, it's dead weight. build first, extract configurations from what works, not the other way around.

the tell is whether your configurations came from building or from theorizing. configurations extracted from real work tend to be short, specific, and battle-tested. configurations written in advance tend to be long, abstract, and untested. recursive drift produces the first kind naturally because the build always comes before the documentation.

---

## Not Solo Genius Mode

**the wrong version:** you treat the methodology as a personal superpower. the system lives in your head. nobody else can use it because nobody else has your context. the repo is a mess that only you can navigate. you're productive, but the work is fragile and non-transferable.

**the correct version:** the system is legible by design. skill files are written so any AI session can execute them. plans are documented so anyone can pick them up. the recursive property means the system describes itself. if someone new opens the repo, the documentation, the structure, and the artifacts should tell them how the system works without you standing over their shoulder.

legibility isn't optional. it's a requirement of the recursive property. if artifacts can't be consumed as context by a future session, the feedback loop breaks. the system has to be readable by humans and machines alike, or it stops compounding.

---

## Not "Move Fast and Break Things"

**the wrong version:** ship everything immediately. don't review. don't question. speed is all that matters. if something breaks, you'll fix it in the next cycle. the break state doesn't exist in your workflow because stopping feels like losing momentum.

**the correct version:** speed matters, but direction matters more. recursive drift has a break state specifically because unchecked momentum is one of the most expensive failure modes. three hours of building in the wrong direction costs more than fifteen minutes of questioning the direction. the method is fast because it prevents wasted work, not because it skips validation.

the fastest builders aren't the ones who never stop. they're the ones who stop early when something's wrong and redirect before the sunk cost gets painful. break is what makes the speed sustainable.
