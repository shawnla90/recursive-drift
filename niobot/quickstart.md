# Quickstart: Build Your First NioBot

30 minutes from zero to a running daily pipeline with self-reading blog generation. Requires Claude Code Max subscription.

## Prerequisites

- macOS or Linux
- Python 3.10+
- Node.js 18+ (for Claude Code CLI)
- Git
- Claude Code Max subscription (this is what makes the $0 cost work)
- SQLite3

## Step 1: Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Verify it's working:

```bash
claude --version
claude -p "say hello" --output-format text
```

If `claude -p` returns a response, you're good. This is the interface NioBot uses for all LLM calls. No API key needed.

## Step 2: Create the Project Structure

```bash
mkdir -p niobot/{souls,evolution,scripts,data,logs}
cd niobot
git init
```

## Step 3: Write Your Soul File

Create `souls/core-voice.md`. This is your agent's identity. Start simple:

```markdown
# Core Voice

You are [your agent name]. [One sentence about what you do.]

## Rules
- [Your most important voice rule]
- [Your second most important voice rule]
- Ship > perfect.
```

Create `souls/agent-soul.md` with role-specific identity. See [souls/README.md](souls/README.md) for the full soul file guide.

## Step 4: Set Up the Database

Create `scripts/init_db.py`:

```python
import sqlite3
import os

DB_PATH = os.environ.get("DATA_DIR", "data") + "/index.db"

conn = sqlite3.connect(DB_PATH)
conn.executescript("""
    CREATE TABLE IF NOT EXISTS posts (
        id INTEGER PRIMARY KEY,
        date TEXT NOT NULL,
        title TEXT NOT NULL,
        body TEXT NOT NULL,
        anti_slop_score INTEGER DEFAULT 100,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP
    );

    CREATE VIRTUAL TABLE IF NOT EXISTS posts_fts
    USING fts5(title, body, content=posts, content_rowid=id);

    CREATE TABLE IF NOT EXISTS daily_scores (
        date TEXT NOT NULL,
        category TEXT NOT NULL,
        score INTEGER NOT NULL,
        letter_grade TEXT NOT NULL,
        PRIMARY KEY (date, category)
    );

    CREATE TABLE IF NOT EXISTS generation_meta (
        date TEXT PRIMARY KEY,
        score INTEGER,
        violations TEXT,
        tokens INTEGER,
        duration_sec REAL,
        attempts INTEGER
    );
""")
conn.close()
print(f"database initialized at {DB_PATH}")
```

Run it:

```bash
export DATA_DIR="./data"
python3 scripts/init_db.py
```

## Step 5: Write the Anti-Slop Checker

Create `scripts/anti_slop.py`:

```python
import re

PATTERNS = [
    (r"—|--",                    "em-dash"),
    (r"(?i)as an ai",           "authority-signaling"),
    (r"(?i)let me tell you",    "narrator-setup"),
    (r"(?i)what if i told you", "rhetorical-framing"),
    (r"(?i)game.changer",       "hype-word"),
    (r"(?i)unleash",            "hype-word"),
    (r"(?i)supercharge",        "hype-word"),
    (r"(?i)next.level",         "hype-word"),
]

def score(content):
    violations = []
    for pattern, category in PATTERNS:
        matches = re.findall(pattern, content)
        if matches:
            violations.append((category, len(matches)))
    total = sum(count for _, count in violations)
    return max(0, 100 - (total * 10)), violations

def auto_fix(content):
    content = re.sub(r"\s*—\s*", ". ", content)
    content = re.sub(r"\s*--\s*", ". ", content)
    return content
```

## Step 6: Write the Blog Generator

Create `scripts/generate_blog.py`:

```python
import subprocess
import sqlite3
import json
import os
from datetime import date
from anti_slop import score, auto_fix

DATA_DIR = os.environ.get("DATA_DIR", "data")
DB_PATH = f"{DATA_DIR}/index.db"

def read_soul(path):
    with open(path) as f:
        return f.read()

def call_claude(prompt):
    result = subprocess.run(
        ["claude", "-p", "--output-format", "text"],
        input=prompt,
        capture_output=True,
        text=True
    )
    return result.stdout.strip()

def get_recent_posts(conn, limit=3):
    rows = conn.execute(
        "SELECT title, body FROM posts ORDER BY date DESC LIMIT ?",
        [limit]
    ).fetchall()
    return "\n\n---\n\n".join(
        f"## {title}\n{body}" for title, body in rows
    )

def generate():
    conn = sqlite3.connect(DB_PATH)
    today = date.today().isoformat()

    # Build the layered prompt
    system = read_soul("souls/core-voice.md")
    system += "\n\n" + read_soul("souls/agent-soul.md")

    recent = get_recent_posts(conn)
    if recent:
        system += f"\n\n## Your Recent Posts (avoid repeating themes)\n{recent}"

    user_prompt = (
        f"write today's blog post. date: {today}. "
        "follow the canonical structure. be specific about what happened."
    )

    # Generate with retry
    for attempt in range(3):
        post = call_claude(f"{system}\n\nUser: {user_prompt}")
        post = auto_fix(post)
        post_score, violations = score(post)

        if post_score >= 80:
            break
        user_prompt += f"\n\nprevious attempt scored {post_score}%. violations: {violations}. fix these."

    # Save to database
    conn.execute(
        "INSERT INTO posts (date, title, body, anti_slop_score) VALUES (?, ?, ?, ?)",
        [today, f"nio.terminal — {today}", post, post_score]
    )
    conn.execute("INSERT INTO posts_fts(posts_fts) VALUES('rebuild')")
    conn.commit()
    conn.close()

    print(f"generated post for {today} (score: {post_score}%)")

if __name__ == "__main__":
    generate()
```

## Step 7: Write a Minimal Daily Pipeline

Create `scripts/daily_cron.sh`:

```bash
#!/bin/bash
set -e

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
export DATA_DIR="$SCRIPT_DIR/../data"
export REPO_ROOT="$SCRIPT_DIR/.."

TARGET_DATE="${1:-$(date -v-1d +%Y-%m-%d 2>/dev/null || date -d 'yesterday' +%Y-%m-%d)}"

echo "[$(date)] starting pipeline for $TARGET_DATE"

# Generate blog post
cd "$SCRIPT_DIR"
python3 generate_blog.py

# Commit and push
cd "$REPO_ROOT"
git add .
git commit -m "daily: $TARGET_DATE" || echo "nothing to commit"
git push || echo "push failed, will retry"

echo "[$(date)] pipeline complete"
```

Make it executable:

```bash
chmod +x scripts/daily_cron.sh
```

## Step 8: Test the Loop

Run the generator manually:

```bash
cd scripts
export DATA_DIR="../data"
python3 generate_blog.py
```

Check the output:

```bash
sqlite3 data/index.db "SELECT date, anti_slop_score FROM posts ORDER BY date DESC LIMIT 5;"
```

Run it again tomorrow. On the second run, the generator will read the first post as context. That's the feedback loop in action.

## Step 9: Schedule the Cron

```bash
crontab -e
```

Add:

```
30 23 * * * /path/to/niobot/scripts/daily_cron.sh >> /path/to/niobot/data/cron.log 2>&1
```

## Step 10: Watch It Compound

After a week, check your anti-slop score trends:

```bash
sqlite3 data/index.db "SELECT date, score FROM generation_meta ORDER BY date;"
```

Check for topic diversity:

```bash
sqlite3 data/index.db "SELECT title FROM posts ORDER BY date;"
```

The scores should trend upward. The topics should vary. The voice should be consistent. If any of these aren't happening, adjust your soul file and anti-slop patterns.

## What's Next

This is the minimal viable loop. From here, you can add:

- **Evolution tiers** — see [evolution/README.md](evolution/README.md)
- **Multiple agents** — see [multi-agent.md](multi-agent.md)
- **XP system** — see [xp-system.md](xp-system.md)
- **Full daily pipeline** — see [daily-pipeline.md](daily-pipeline.md)
- **Topic overlap detection** — add FTS5 queries before generation
- **Score trend analysis** — weight anti-slop rules by recent failures

The feedback loop is the foundation. Everything else builds on it.
