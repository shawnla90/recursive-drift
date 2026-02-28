# Agent Team Constraints Template

> Every teammate MUST read this file before making any changes.
> This is the management layer. Without it, parallel agents create chaos.

---

## Rule 0: Voice System -- Read Before You Create Any Content

If your project has a voice system or style guide, it is NOT optional. Do NOT write content from scratch using default AI patterns. Load the voice first.

### Required Reading by Role

**Writer / Content Creator:** Read all voice and style files before writing anything.
**Reviewer:** Read voice reference + checklists before reviewing.
**Code-only agents (deploy, config, data):** Voice system not required. These roles are mechanical.

### The Rule

If your role is Writer or Reviewer and you did not read the voice/style files, your output will be rejected. No exceptions.

---

## Rule 1: File Ownership -- One Writer Per File

No two agents may write to the same file in the same wave.

Before editing ANY file, the agent MUST:
1. Check the task list for who owns what
2. If another agent's task description mentions that file, DO NOT TOUCH IT
3. If unclear, message the team lead and wait for assignment

**Violations of this rule cause silent data loss.** The last write wins. There is no merge.

---

## Rule 2: Shared Decisions Log

When an agent makes an architectural decision (pattern choice, naming convention, data structure, import path), it MUST:

1. Record it in a message to the team lead with prefix `[DECISION]`
2. The decision is then available to all other agents via team communication

Examples of decisions that MUST be logged:
- "Using `anti-pattern` section type for the disclaimer"
- "Placing the new entry at the top of the array, not the bottom"
- "Import from `@project/shared/data/` not `../../../packages/`"
- "Using date format `2026-02-20` not `Feb 20, 2026`"

**If you make a decision and don't log it, another agent WILL make a conflicting one.**

---

## Rule 3: Read Before You Write

Every agent must read at least ONE existing example of whatever it's about to create or modify.

- Writing a data entry? Read an existing entry in the same data file first.
- Adding a page? Read an existing page in the same directory first.
- Updating a config? Read the current config first.
- Creating a component? Read a sibling component first.

This prevents pattern drift. The existing code IS the style guide.

---

## Rule 4: Wave Discipline

Work is organized in sequential waves. Each wave contains parallel tasks.

### Preferred: Dependency-Based Waves

When the team lead has a concrete task list, use this algorithm for optimal parallelism:

1. **List all tasks** with their inputs (files read) and outputs (files written)
2. A task is **BLOCKED** if any of its input files are written by an incomplete task
3. **Wave 1** = all tasks with zero blocked inputs
4. **Wave 2** = tasks that become unblocked when Wave 1 completes
5. Continue until all tasks are assigned to a wave

### Fallback: Generic 4-Tier Structure

When task dependencies aren't clear upfront, use this default:

```
Wave 1: Foundation (data files, types, shared code)
  | VERIFY before proceeding
Wave 2: Consumers (pages, components that import from Wave 1)
  | VERIFY before proceeding
Wave 3: Integration (navigation, cross-links, exports)
  | VERIFY before proceeding
Wave 4: Validation (build, test, deploy)
```

### Wave Rules
- Agents in the same wave CAN run in parallel (they touch different files)
- Agents in different waves MUST run sequentially (later waves depend on earlier ones)
- Between waves, the team lead verifies output before launching the next wave
- NO agent may skip ahead to a later wave

---

## Rule 5: Build Gate

No deploy agent may push until:
1. Build passes clean
2. Team lead confirms all teammate output is merged and verified

---

## Rule 6: Context Before Action

Every teammate receives:
1. This constraints file (non-negotiable rules)
2. A specific task description (what to do)
3. File references (what to read for patterns)
4. Clear ownership boundaries (what files this agent owns)

If any of these are missing, the agent MUST ask the team lead before proceeding.

---

## Rule 7: Scope Isolation

Agents fix ONLY issues caused by their own work in the current task.

- **Pre-existing bugs:** If you discover a bug that existed before your task started, log it with `[PRE-EXISTING]` in a message to the team lead. Do NOT fix it.
- **3-attempt limit:** If an auto-fix for your own work fails 3 times, document the issue with `[STUCK]` tag (include what you tried and the error), then move on to your next task. The team lead will reassign or escalate.
- **No scope creep:** "While I'm in here, I'll also fix..." is how agents spend 80% of their time on 20% of the value. Stay in your lane.

---

## Rule 8: Fresh Context per Executor

Every executor (subagent or team member) starts with a clean context. No inherited assumptions.

### Load Order (mandatory, in this sequence):
1. `TEAM-CONSTRAINTS.md` -- these rules
2. `CONTEXT.md` -- locked decisions for this feature (if one exists)
3. `files_to_read` -- 3-5 specific files listed in the task description
4. Task description -- what to do

### Task Description Format

Team leads MUST use this format when assigning tasks:

```
## Task: [Short title]

**files_to_read:**
- [path/to/file1] -- [why: "pattern to follow"]
- [path/to/file2] -- [why: "data structure to match"]
- [path/to/file3] -- [why: "constraints to respect"]

**files_to_write:**
- [path/to/output1]
- [path/to/output2]

**Acceptance criteria:**
- [ ] [Specific, testable criterion]
- [ ] [Another criterion]
- [ ] Builds clean
```

### Atomic Commits

Each executor commits only its own files with a semantic prefix:
- `feat:` -- new functionality
- `fix:` -- bug fix
- `refactor:` -- restructure without behavior change
- `docs:` -- documentation only
- `chore:` -- tooling, config, maintenance

Do NOT stage files owned by other agents. Do NOT use `git add -A`.

---

## Anti-Patterns (What NOT To Do)

1. **Two agents editing the same data file** -- even different entries. One agent owns the file per wave.
2. **Agent guessing import paths** -- read the existing file to see how imports work. Never guess.
3. **Skipping the build check** -- "it's a small change" is how broken deploys happen.
4. **Agent making decisions without logging them** -- context drift starts here.
5. **Deploying without team lead sign-off** -- the deploy agent waits for explicit approval.
6. **Writing content without loading the voice system** -- generic AI output gets rejected. Read Rule 0.
7. **Duplicating voice rules into agent skill files** -- the voice system lives in its own directory. Point to it, don't copy it.
