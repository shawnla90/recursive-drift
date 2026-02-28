# XP System

Nio earns experience points from real work. Not engagement metrics. Not time spent. Actual output that moves the system forward.

The XP system is server-authoritative. The client tracks events and submits them, but the server validates every claim before awarding points. No inflating your own score.

## XP Sources

| Source | XP | Trigger |
|--------|-----|---------|
| Message sent | 10 | user sends a message to an agent |
| Response received | 15 | agent responds |
| Daily bonus | 50 | first interaction of the day |
| Deep session (5+) | 30 | 5+ user messages in one conversation |
| Deep session (10+) | 50 | 10+ user messages in one conversation |
| Agent switch | 5 | switching between agents in one session |
| Bootstrap | 100 | one-time, system initialization |

## Anti-Cheat

The server enforces hard limits:

- **MAX_XP_PER_REQUEST = 200.** No single event can award more than 200 XP. This caps the damage from any bug or exploit.
- **Daily bonus flag.** A per-day flag prevents claiming the daily bonus twice. Resets at midnight.
- **Deep session flags.** The 5+ and 10+ bonuses can only be claimed once per conversation. The client tracks message count and submits when thresholds are crossed.
- **Server validation.** Every XP submission hits `POST /api/dna/xp` which checks the source type, amount, and daily flags before writing to the database.

```
POST /api/dna/xp
{
  "source": "deep_conversation_5",
  "amount": 30
}

Response (success):
{
  "awarded": 30,
  "total_xp": 2340,
  "level": 12,
  "tier": "warden"
}

Response (rejected):
{
  "awarded": 0,
  "reason": "daily bonus already claimed"
}
```

## Tier Thresholds

XP accumulates into tiers that change agent behavior:

| Tier | Name | XP Required | Cumulative Work |
|------|------|-------------|-----------------|
| 1 | Spark | 0 | just starting |
| 2 | Blade | 500 | ~2 weeks of daily use |
| 3 | Warden | 1,500 | ~1 month |
| 4 | Sentinel | 3,500 | ~2-3 months |
| 5 | Ascended | 7,000 | ~5-6 months |

These numbers assume regular daily interaction. The XP curve is intentionally slow. Earning Tier 5 should feel like it means something.

## Streak Multipliers

Consecutive days of interaction earn bonus multipliers:

| Streak | Multiplier |
|--------|-----------|
| 3 days | 1.1x |
| 7 days | 1.25x |
| 14 days | 1.5x |
| 30 days | 2.0x |

Streaks apply to the daily bonus only, not individual message XP. Miss a day and the streak resets to 0.

## Level Calculation

Levels are derived from total XP using a standard curve:

```python
import math

def calculate_level(total_xp):
    if total_xp <= 0:
        return 1
    return int(math.floor(math.sqrt(total_xp / 25))) + 1
```

This gives roughly:
- Level 1: 0 XP
- Level 5: 400 XP
- Level 10: 2,025 XP
- Level 20: 9,025 XP
- Level 30: 21,025 XP

## Milestones

Named achievements for reaching XP landmarks:

| XP | Milestone Name |
|----|---------------|
| 100 | Boot Sequence |
| 500 | Kilobyte Club |
| 1,000 | S-Rank Streak |
| 2,500 | Pattern Buffer |
| 5,000 | Deep Index |
| 7,500 | Full Autonomy |
| 10,000 | Recursive Loop |

Milestones are recorded in the profile and surfaced in the dashboard. They're permanent. You don't lose a milestone if XP somehow decreases (it shouldn't, but defense in depth).

## Profile Structure

The profile is stored as JSON and updated by the progression engine:

```json
{
  "total_xp": 2340,
  "level": 12,
  "tier": "warden",
  "tier_name": "Warden",
  "streak": {
    "current": 8,
    "longest": 23,
    "multiplier": 1.25
  },
  "milestones": [
    "Boot Sequence",
    "Kilobyte Club",
    "S-Rank Streak"
  ],
  "daily_flags": {
    "bonus_claimed": true,
    "date": "2025-11-15"
  },
  "history": {
    "total_sessions": 187,
    "total_messages": 2891,
    "first_interaction": "2025-06-01",
    "last_interaction": "2025-11-15"
  }
}
```

## Client-Side Tracking

The client (chat UI) tracks events locally and submits them to the server:

1. On each user message: submit `message_sent` (10 XP)
2. On each agent response: submit `response_received` (15 XP)
3. On first interaction of the day: submit `daily_bonus` (50 XP)
4. When message count hits 5: submit `deep_conversation_5` (30 XP)
5. When message count hits 10: submit `deep_conversation_10` (50 XP)
6. On agent switch: submit `agent_switch` (5 XP)

The client tracks which bonuses have been submitted for the current session to avoid duplicate requests. The server is the final authority on whether XP is actually awarded.

## Integration with Evolution

The progression engine runs as part of the daily cron pipeline (see [daily-pipeline.md](daily-pipeline.md)). It:

1. Reads the current profile
2. Checks for tier-up transitions
3. Updates the profile JSON
4. Logs the transition if a tier changed
5. The next agent invocation picks up the new tier automatically

Tier transitions are logged so you can see exactly when the agent evolved:

```
2025-08-14: tier_up spark → blade (total_xp: 512)
2025-09-30: tier_up blade → warden (total_xp: 1523)
```
