# Multi-Terminal Parallel Agents

run 3+ Claude Code sessions simultaneously. each session gets its own context window, its own focus, and its own execution thread. they share the same repo and coordinate through git.

---

## tmux Setup

tmux is the simplest way to manage multiple terminal sessions. one window, multiple panes, each running its own Claude Code instance.

### basic three-pane layout

```bash
# create a new tmux session
tmux new-session -s agents

# split into three panes
# pane 0: front-end agent
# pane 1: back-end agent (vertical split)
tmux split-window -h
# pane 2: reviewer agent (horizontal split on the right)
tmux split-window -v

# name the session for clarity
tmux rename-window "parallel-agents"
```

### starting agents in each pane

in each pane, navigate to your project and start Claude Code:

```bash
# pane 0 (front-end)
cd /path/to/project
claude

# pane 1 (back-end)
cd /path/to/project
claude

# pane 2 (reviewer)
cd /path/to/project
claude
```

each agent gets its own interactive session. give each one a specific focus:

- **pane 0**: "you are working on the front-end. focus on components in src/components/ and pages in src/pages/."
- **pane 1**: "you are working on the back-end. focus on API routes in src/api/ and database models in src/models/."
- **pane 2**: "you are reviewing changes. run tests, check for regressions, review diffs."

---

## How Agents Share the Same Repo

multiple Claude Code sessions reading and writing to the same repo will step on each other unless you coordinate. the simplest approach:

### option 1: separate directories

give each agent a non-overlapping scope. front-end agent only touches `src/components/`. back-end agent only touches `src/api/`. reviewer only reads. no conflicts.

### option 2: feature branches

each agent works on its own branch:

```bash
# pane 0
git checkout -b feat/frontend-dashboard

# pane 1
git checkout -b feat/api-endpoints

# pane 2 (reviewer stays on main)
git checkout main
```

agents commit to their own branches. the reviewer checks diffs against main. you merge when ready.

### option 3: worktrees

git worktrees let multiple agents work on different branches from the same repo without switching:

```bash
# create worktrees for each agent
git worktree add ../project-frontend feat/frontend
git worktree add ../project-backend feat/backend

# each agent opens its own worktree directory
# pane 0: cd ../project-frontend && claude
# pane 1: cd ../project-backend && claude
```

---

## When to Use Multi-Terminal vs. Team Mode

Claude Code has a built-in team mode (`CLAUDE_CODE_ENABLE_TEAM_MODE=true` in settings). here's when to use which:

### use multi-terminal when:
- you want full manual control over each agent's focus
- agents are working on truly independent tasks
- you want to see all agents' output simultaneously
- you're doing ad-hoc parallel work (not a repeating pattern)

### use built-in team mode when:
- agents need to communicate with each other programmatically
- you want a team lead agent coordinating the others
- the workflow is structured enough that agents can self-coordinate
- you're building a repeatable multi-agent pipeline

### use both together when:
- you want visual oversight (tmux) of a team mode session
- you're debugging how agents coordinate
- you need to manually intervene in one agent while others continue

---

## Real Workflow Patterns

### pattern 1: build + test loop

two agents. one builds, one tests. the builder writes code. the tester runs the test suite after each change and reports failures. the builder fixes them. loop until green.

```
terminal 1 (builder): "implement the user auth module. commit after each logical unit."
terminal 2 (tester):  "watch for new commits. run the test suite after each one. report failures."
```

### pattern 2: parallel feature development

three agents, three features, three branches. each agent builds independently. merge when done.

```
terminal 1: "build the dashboard page on feat/dashboard"
terminal 2: "build the API endpoints on feat/api"
terminal 3: "build the database migrations on feat/db"
```

### pattern 3: research + build

one agent researches. one agent builds based on the research output. the researcher writes findings to a shared file. the builder reads it and implements.

```
terminal 1 (researcher): "research auth patterns for this stack. write findings to docs/auth-research.md"
terminal 2 (builder):    "wait for docs/auth-research.md to exist, then implement the auth module based on those findings"
```

### pattern 4: front-end + back-end + integration

three agents working on a full-stack feature. front-end builds the UI. back-end builds the API. third agent writes integration tests and catches mismatches in the contract.

```
terminal 1: "build the settings page UI. use the API contract in docs/api-spec.md"
terminal 2: "build the settings API endpoints. follow the contract in docs/api-spec.md"
terminal 3: "write integration tests that verify the UI and API match the contract"
```
