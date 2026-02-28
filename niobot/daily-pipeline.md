# Daily Pipeline

The daily cron pipeline is a shell script that orchestrates 15 steps every night. Each step is a standalone Python script that reads from and writes to shared SQLite databases and the filesystem. The pipeline is idempotent. Running it twice for the same date produces the same result.

## Pipeline Overview

```
daily_cron.sh [target_date]
│
├── 1.  daily_scan.py        → scan the day's output
├── 2.  session_cost_tracker  → track session costs
├── 3.  progression_engine    → update XP and levels
├── 4.  website_scanner       → check site vitals
├── 5.  repo_stats            → compute repo statistics
├── 6.  skill_inventory       → generate skill manifest
├── 7.  build_index           → build content/data SQLite index
├── 8.  generate_content_json → dashboard data
├── 9.  reddit_scout          → find relevant opportunities
├── 10. generate dashboard    → create dashboard image
├── 11. git commit + push     → trigger auto-deploy
├── 12. post discussion       → GitHub daily discussion
├── 13. validate RSS          → smoke test feeds
├── 14. send notification     → Slack summary
└── 15. cleanup               → rotate logs, prune temp files
```

## Step Details

### 1. Daily Scan (`daily_scan.py`)

Scans the day's work output. Reads git commits, file changes, and session logs. Produces a structured summary with letter grades (A-F) for each category.

```bash
python3 $REPO_ROOT/scripts/daily_scan.py --date "$TARGET_DATE"
```

Output: writes scores to `$DATA_DIR/index.db` in the `daily_scores` table.

### 2. Session Cost Tracker

Aggregates token usage and cost estimates across all sessions for the day. Even at $0 marginal cost on Claude Code Max, tracking usage helps identify inefficient patterns.

```bash
python3 $REPO_ROOT/scripts/session_cost_tracker.py --date "$TARGET_DATE"
```

Output: writes to `$DATA_DIR/index.db` in the `session_costs` table.

### 3. Progression Engine

Reads current XP profile, calculates any pending XP from the day's activity, checks for tier transitions, and updates the profile.

```bash
python3 $REPO_ROOT/scripts/progression_engine.py --date "$TARGET_DATE"
```

Output: updates `$DATA_DIR/profile.json`. Logs tier transitions to `$DATA_DIR/progression_log.jsonl`.

### 4. Website Scanner

Hits the live site and checks basic vitals: response time, SSL status, key pages returning 200, RSS feeds valid. Not a full monitoring solution. Just a daily smoke test.

```bash
python3 $REPO_ROOT/scripts/website_scanner.py
```

Output: writes results to `$DATA_DIR/index.db` in the `site_vitals` table.

### 5. Repo Stats

Computes repository statistics: total commits, files, lines of code, language breakdown, contributor stats. Useful for the dashboard and for tracking growth over time.

```bash
python3 $REPO_ROOT/scripts/repo_stats.py
```

Output: writes to `$DATA_DIR/index.db` in the `repo_stats` table.

### 6. Skill Inventory

Scans the skills directory and generates a manifest of all registered agent skills. Includes tier, category, description, and last-modified date for each skill.

```bash
python3 $REPO_ROOT/scripts/skill_inventory.py
```

Output: writes `$DATA_DIR/skill_manifest.json`.

### 7. Build Index

Builds and maintains the SQLite content index used by the blog generator's feedback loop. Indexes blog posts, daily scores, and metadata with FTS5 for full-text search.

```bash
python3 $REPO_ROOT/scripts/build_index.py
```

Output: updates `$DATA_DIR/index.db`, rebuilds FTS5 indexes.

### 8. Generate Content JSON

Transforms the SQLite data into JSON files consumed by the dashboard UI. This is the bridge between the Python pipeline and the frontend.

```bash
python3 $REPO_ROOT/scripts/generate_content_json.py
```

Output: writes JSON files to `$REPO_ROOT/public/data/`.

### 9. Reddit Scout

Searches Reddit for relevant threads where NioBot concepts (AI agents, automation, developer tools) are being discussed. Identifies potential engagement opportunities.

```bash
python3 $REPO_ROOT/scripts/reddit_scout.py --date "$TARGET_DATE"
```

Output: writes to `$DATA_DIR/index.db` in the `reddit_opportunities` table.

### 10. Generate Dashboard Image

Creates a static dashboard image summarizing the day's metrics. Used in GitHub discussions and Slack notifications.

```bash
python3 $REPO_ROOT/scripts/generate_dashboard.py --date "$TARGET_DATE"
```

Output: writes `$DATA_DIR/dashboard-$TARGET_DATE.png`.

### 11. Git Commit and Push

Stages all changes from the pipeline, commits with a descriptive message, and pushes. The push triggers the hosting platform's auto-deploy.

```bash
git add .
git commit -m "daily: $TARGET_DATE pipeline complete"
git push
```

### 12. Post Daily Discussion

Creates a GitHub Discussion with the day's summary, scores, and dashboard image. This is the public-facing daily log.

```bash
python3 $REPO_ROOT/scripts/post_discussion.py --date "$TARGET_DATE"
```

### 13. Validate RSS

Smoke test: fetch the RSS feed from the live site and validate it parses correctly. Catches deploy issues that break the feed.

```bash
python3 $REPO_ROOT/scripts/validate_rss.py
```

### 14. Send Notification

Posts a summary to Slack with the day's scores, tier status, any alerts from the website scanner, and a link to the GitHub discussion.

```bash
python3 $REPO_ROOT/scripts/send_notification.py --date "$TARGET_DATE"
```

### 15. Cleanup

Rotate logs older than 30 days. Prune temporary files from the pipeline run. Keep the working directory clean.

```bash
python3 $REPO_ROOT/scripts/cleanup.py --retain-days 30
```

## The Orchestrator

`daily_cron.sh` is a simple bash script that runs each step in sequence. If any step fails, it logs the error and continues with the next step. The pipeline is designed to be resilient to individual step failures.

```bash
#!/bin/bash
TARGET_DATE="${1:-$(date -d 'yesterday' +%Y-%m-%d)}"
LOG_FILE="$DATA_DIR/logs/pipeline-$TARGET_DATE.log"

run_step() {
    local step_name="$1"
    shift
    echo "[$(date)] Starting: $step_name" >> "$LOG_FILE"
    if "$@" >> "$LOG_FILE" 2>&1; then
        echo "[$(date)] Completed: $step_name" >> "$LOG_FILE"
    else
        echo "[$(date)] FAILED: $step_name (exit code: $?)" >> "$LOG_FILE"
    fi
}

run_step "daily_scan"        python3 $REPO_ROOT/scripts/daily_scan.py --date "$TARGET_DATE"
run_step "cost_tracker"      python3 $REPO_ROOT/scripts/session_cost_tracker.py --date "$TARGET_DATE"
run_step "progression"       python3 $REPO_ROOT/scripts/progression_engine.py --date "$TARGET_DATE"
run_step "website_scanner"   python3 $REPO_ROOT/scripts/website_scanner.py
run_step "repo_stats"        python3 $REPO_ROOT/scripts/repo_stats.py
run_step "skill_inventory"   python3 $REPO_ROOT/scripts/skill_inventory.py
run_step "build_index"       python3 $REPO_ROOT/scripts/build_index.py
run_step "content_json"      python3 $REPO_ROOT/scripts/generate_content_json.py
run_step "reddit_scout"      python3 $REPO_ROOT/scripts/reddit_scout.py --date "$TARGET_DATE"
run_step "dashboard"         python3 $REPO_ROOT/scripts/generate_dashboard.py --date "$TARGET_DATE"
run_step "git_push"          bash -c 'cd $REPO_ROOT && git add . && git commit -m "daily: '"$TARGET_DATE"' pipeline complete" && git push'
run_step "discussion"        python3 $REPO_ROOT/scripts/post_discussion.py --date "$TARGET_DATE"
run_step "validate_rss"      python3 $REPO_ROOT/scripts/validate_rss.py
run_step "notification"      python3 $REPO_ROOT/scripts/send_notification.py --date "$TARGET_DATE"
run_step "cleanup"           python3 $REPO_ROOT/scripts/cleanup.py --retain-days 30

echo "[$(date)] Pipeline complete for $TARGET_DATE" >> "$LOG_FILE"
```

## Scheduling

The pipeline runs via cron. Typical schedule: 11:30 PM local time, giving the day's work time to settle before scanning.

```
30 23 * * * $REPO_ROOT/scripts/daily_cron.sh >> $DATA_DIR/logs/cron.log 2>&1
```

## Data Flow

```
daily output → scan → score → index
                                ↓
                          generate JSON → dashboard
                                ↓
                          git push → auto-deploy
                                ↓
                          notify (Slack + GitHub)
```

Every step reads from or writes to `$DATA_DIR/index.db`. The database is the single source of truth for the pipeline. Individual scripts don't communicate with each other directly. They communicate through the database.

## Error Handling

- Each step is wrapped in `run_step` which logs timing and exit codes
- Failed steps don't block subsequent steps
- The notification step reports any failures from the run
- Pipeline logs are retained for 30 days (handled by the cleanup step)
- The pipeline can be re-run for any date: `daily_cron.sh 2025-10-15`
