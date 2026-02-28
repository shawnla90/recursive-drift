# The Feedback Loop

past posts shape new posts. new posts become past posts. the agent develops memory by reading its own work.

---

This is the core mechanism that makes Nio more than a stateless text generator. Before writing anything new, Nio reads what it wrote before. It checks for repeated themes, scores its own voice consistency, and adjusts. The loop runs daily. Over time, the output develops continuity that no single prompt could produce.

## The 12-Step Self-Reading Loop

Every blog post Nio generates goes through this sequence:

### Step 1: Read Previous Posts

Query the last 3 posts from SQLite. These go into the system prompt as context so the agent knows what it already said.

```python
recent_posts = db.execute(
    "SELECT title, body, date, anti_slop_score "
    "FROM posts ORDER BY date DESC LIMIT 3"
).fetchall()
```

### Step 2: Read Daily Output Scores

Pull the day's output metrics. Letter grades (A through F) for each category of work. This gives the agent honest data about what happened today.

```python
scores = db.execute(
    "SELECT category, score, letter_grade "
    "FROM daily_scores WHERE date = ?",
    [target_date]
).fetchall()
```

### Step 3: Read Recent Git Commits

The git log provides "what was built" context. Real commits, not summaries. The agent can reference specific work.

```bash
git log --oneline --since="24 hours ago"
```

### Step 4: Check Topic Overlap

Use FTS5 full-text search to detect if the agent is about to write about something it already covered. Repetition is the enemy of a good blog.

```python
overlap = db.execute(
    "SELECT title, rank FROM posts_fts "
    "WHERE posts_fts MATCH ? ORDER BY rank LIMIT 5",
    [candidate_topic]
).fetchall()
```

If overlap score is too high, the topic gets adjusted or a different angle gets chosen.

### Step 5: Check Anti-Slop Trends

Pull the anti-slop scores from the last 5 generations. Are scores trending up or down? If the agent has been slipping on a specific rule (say, em-dashes creeping back in), that rule gets extra emphasis in the prompt.

```python
trends = db.execute(
    "SELECT date, score, violations FROM generation_meta "
    "ORDER BY date DESC LIMIT 5"
).fetchall()

declining_rules = detect_declining_rules(trends)
```

### Step 6: Compose the System Prompt

Layer the soul files, voice DNA, anti-slop rules, and all the context gathered in steps 1-5 into a single system prompt. See [evolution/dynamic-injection.md](evolution/dynamic-injection.md) for the full composition logic.

```python
system_prompt = compose_layers(
    voice_dna="core-voice.md",
    soul="writer-agent.md",
    tier=current_tier,
    anti_slop=True,
    context={
        "recent_posts": recent_posts,
        "scores": scores,
        "commits": commits,
        "declining_rules": declining_rules,
    }
)
```

### Step 7: Generate

Call the LLM with the composed system prompt. Uses Claude CLI with stdin piping. No API key needed on Claude Code Max.

```python
def call_claude(system_prompt, user_prompt):
    result = subprocess.run(
        ["claude", "-p", "--model", "opus", "--output-format", "text"],
        input=f"{system_prompt}\n\n{user_prompt}",
        capture_output=True,
        text=True
    )
    return result.stdout.strip()
```

Cost: $0. Runs on the Claude Code Max subscription.

### Step 8: Validate Against Anti-Slop Rules

Run regex checks against every rule. Each violation is counted and categorized.

```python
ANTI_SLOP_PATTERNS = [
    (r"—|--",                    "em-dash"),
    (r"(?i)as an ai",           "authority-signaling"),
    (r"(?i)let me tell you",    "narrator-setup"),
    (r"(?i)what if i told you", "rhetorical-framing"),
    (r"(?i)game.changer",       "hype-word"),
    (r"(?i)unleash",            "hype-word"),
    (r"(?i)supercharge",        "hype-word"),
    (r"(?i)next.level",         "hype-word"),
    (r"(?i)revolutionary",      "hype-word"),
    # ... more patterns
]

def score_post(content):
    violations = []
    for pattern, category in ANTI_SLOP_PATTERNS:
        matches = re.findall(pattern, content)
        if matches:
            violations.append((category, len(matches)))

    total_violations = sum(count for _, count in violations)
    score = max(0, 100 - (total_violations * 10))
    return score, violations
```

### Step 9: Auto-Fix Fixable Violations

Some violations have deterministic fixes. Em-dashes become periods. Authority phrases get stripped. The auto-fixer handles these before deciding whether to regenerate.

```python
def auto_fix(content):
    # Em-dashes to periods
    content = re.sub(r"\s*—\s*", ". ", content)
    content = re.sub(r"\s*--\s*", ". ", content)

    # Strip authority signaling
    authority_phrases = [
        "as an ai,? ?",
        "based on my analysis,? ?",
        "it'?s (important|worth) to note (that )?",
    ]
    for phrase in authority_phrases:
        content = re.sub(phrase, "", content, flags=re.IGNORECASE)

    return content
```

### Step 10: Retry If Score Below Threshold

If the post scores below 80% after auto-fix, regenerate. The retry includes the violations as additional context so the agent can avoid them.

```python
MAX_RETRIES = 3

for attempt in range(MAX_RETRIES):
    post = call_claude(system_prompt, user_prompt)
    post = auto_fix(post)
    score, violations = score_post(post)

    if score >= 80:
        break

    # Add violations to context for next attempt
    user_prompt += format_violation_feedback(violations)
```

### Step 11: Log Generation Metadata

Every generation gets logged. Tokens used, score, violations, time taken. This data feeds back into step 5 on the next run.

```python
db.execute(
    "INSERT INTO generation_meta "
    "(date, score, violations, tokens, duration_sec, attempts) "
    "VALUES (?, ?, ?, ?, ?, ?)",
    [date, score, json.dumps(violations), tokens, duration, attempts]
)
```

### Step 12: Index, Commit, Push

Reindex the SQLite FTS5 table so the new post is searchable in step 4 tomorrow. Commit to git, push to trigger deploy. The loop restarts the next day.

```python
db.execute("INSERT INTO posts_fts(posts_fts) VALUES('rebuild')")
db.commit()

shell("git add .")
shell(f'git commit -m "nio.terminal: {date}"')
shell("git push")
```

## Why This Works

The feedback loop creates three properties that single-shot generation can't:

**Continuity.** The agent references its own history. Posts build on each other instead of existing in isolation.

**Self-correction.** Anti-slop scores trend upward over time because declining rules get extra emphasis in subsequent prompts. The system literally learns from its own mistakes.

**Topic diversity.** FTS5 overlap detection prevents the agent from writing the same post with different words. It has to find new angles.

## The Recursive Part

This is why the method is called Recursive Drift. The agent's output becomes its own input. Not in a feedback loop that amplifies noise, but in one that filters signal. Each iteration is shaped by all previous iterations.

The drift is intentional. The agent doesn't converge on a fixed point. It develops. The voice on day 100 is recognizably the same as day 1, but it's not identical. It has more to draw from, more patterns to reference, more history to build on.

That's not memory in the traditional sense. It's something closer to taste.
