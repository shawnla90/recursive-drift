# Recursive Drift Launch Plan: Sun Mar 1 - Thu Mar 5

## Context

The recursive-drift repo (`~/recursive-drift/`, remote: `github.com/shawnla90/recursive-drift`) was initial-committed Feb 27. The substance is strong -- methodology, templates, NioBot build guide, anti-slop system, evolution tiers -- but the presentation layer needs work for a public launch. Shawn is building Reddit karma (~30+, targeting 100 by Thursday) and seeding "recursive drift" in comments. Thursday March 5 is launch day, primarily on Reddit, with LinkedIn and possibly X.

**Goal**: Make the repo as usable and valuable as possible for anyone learning to build with AI (especially GTM engineers), then launch it where it'll get seen.

---

## Day 0: Sunday, March 1 -- README Restructure + Repo Hygiene

### Must Have

**1. Restructure README.md top section**
- Add a one-liner blockquote under the ASCII banner: `> a methodology for building AI agents that develop memory, voice, and personality over time. CLI-first. zero API keys. built for Claude Code.`
- Add badges: MIT License, "Built with Claude Code" (no stars badge yet -- shows 0)
- Replace "what is this" with a **problem statement** that hooks in 10 seconds
- Add table of contents for all 13 sections
- Add "what you'll learn" section (reframes content as educational)

**2. Reframe "getting started" as "quick start"**
- Lead with the 5-minute copy-paste path (not "read methodology" which is highest effort)
- Three tiers: 5 min (copy templates), 30 min (build NioBot), ongoing (learn methodology)
- Include actual shell commands people can copy-paste

**3. Set GitHub Topics**
```bash
gh repo edit shawnla90/recursive-drift --add-topic ai-agents,claude-code,llm,methodology,ai-tools,developer-tools,prompt-engineering,cli,automation
```

**4. Create CHANGELOG.md** -- Documents the initial release

**5. Fix CONTRIBUTING.md** -- Line 23 has wrong GitHub URL (`shawntenam` should be `shawnla90`)

### Nice to Have
- Add PR template (`.github/PULL_REQUEST_TEMPLATE.md`)
- Update repo description via `gh api`

**Commit**: `polish: restructure README, add badges, TOC, quick start, CHANGELOG`

---

## Day 1: Monday, March 2 -- Visual Assets + Diagrams

### Must Have

**1. Render Mermaid diagrams to PNG**
- Install `@mermaid-js/mermaid-cli`, render all 6 `.mmd` files to `assets/images/`
- Priority: feedback-loop and evolution-tiers (most compelling for launch posts)

**2. Embed rendered images in README**
- Add PNG images with Mermaid source in `<details>` blocks as fallback
- This ensures diagrams display on Reddit, LinkedIn, and anywhere outside GitHub

**3. Set social preview image on GitHub**
- Either create a simple banner or use a clean screenshot of the rendered README
- Critical for link previews when shared on Reddit/LinkedIn

### Nice to Have
- Terminal GIF of the 5-minute quick start (using VHS or asciinema)
- Hero banner image for Open Graph

**Commit**: `visual: render diagrams, embed images in README`

---

## Day 2: Tuesday, March 3 -- Launch Content Drafts

### Must Have

**1. Reddit launch post (r/ClaudeAI + r/ClaudeCode -- primary targets)**
- "I built X to solve Y" format, NOT promotional
- Lead with what Nio actually does (reads its own posts, scores against 29 patterns)
- Two clear action paths: 5-minute and 30-minute
- Ask for specific feedback (not generic "thoughts?")
- No hype words, no authority signaling, no em-dashes (eat our own anti-slop dogfood)

**2. Reddit comment seeds (5-8 drafts)**
- Target subs: r/ClaudeAI, r/ClaudeCode, r/claude, r/ContextEngineering (where Shawn is already active as u/Shawntenam)
- Existing comments already getting 400-800+ views on topics like code evolution frameworks, Max plan value, multi-terminal workflows
- Continue the natural voice (skill trees, building your own, Max plan leverage) -- these are recursive drift concepts without naming it
- Most don't mention recursive drift at all -- just share genuine tips
- Natural conversation that leads people to ask "can you share that?"

**3. LinkedIn post draft**
- Shorter, "what I learned" angle
- Three numbered ways to use it
- Professional but personal

### Nice to Have
- X/Twitter thread draft (5-7 posts)
- Hacker News "Show HN" draft
- Identify specific active Reddit threads to seed comments in

**Output**: Launch drafts stored in GTM OS content system (`~/Desktop/shawn-gtme-os/content/reddit/` and `content/linkedin/`)

---

## Day 3: Wednesday, March 4 -- QA + Final Polish

### Must Have

**1. First-time visitor walkthrough**
- Open the repo in a fresh browser, read as a stranger
- Verify all ~30+ internal links work
- Check rendered images display correctly
- Test link preview appearance (paste URL into Slack/Discord to see Open Graph)

**2. Test the 5-minute quick start literally**
- Fresh directory, follow every step, verify Claude Code loads CLAUDE.md
- Screenshot or GIF the result

**3. Anti-slop pass on all launch content**
- Run every draft through the 29 patterns in `templates/voice/anti-slop.md`
- Read each post aloud

**4. Karma check + subreddit requirements**
- Verify posting thresholds for target subreddits
- If below threshold for any sub, prioritize more comment seeding today

**5. Enable GitHub Discussions**
- Categories: "Show & Tell" + "Q&A"

### Nice to Have
- "Resources" section at bottom of README (links to Claude Code docs, related projects)
- Prepare responses to likely criticisms (anti-patterns.md already covers most)

**Commit**: `qa: fix broken links, final polish for launch`

---

## Day 4: Thursday, March 5 -- Launch Day

### Launch Sequence

| Time (Pacific) | Action |
|---|---|
| 6:00 AM | Post to r/ClaudeAI (primary) |
| 6:00-6:30 AM | Respond to every comment immediately (first 30 min = algorithm critical) |
| 6:30 AM | Post to r/ClaudeCode (adjust framing: more CLI/build focused) |
| 7:00 AM | Post to r/ContextEngineering (methodology angle) |
| 7:30 AM | Post to LinkedIn with banner image |
| 8:00 AM+ | Monitor and respond to everything within 30 min |
| Optional | Post to HN only if Reddit gets 20+ upvotes in first hour |

### Post-Launch
- Fix any issues reported in real-time (commit and push)
- Create GitHub Issues from feedback, label "good first issue" where appropriate
- Thank anyone who engages substantively
- The launch experience itself becomes content for the next cycle (recursive property in action)

---

## Priority Matrix (If Time Gets Tight)

### Protect (do not skip)
1. README restructure with problem statement + quick start (Sun)
2. At least feedback-loop + evolution-tiers diagrams rendered (Mon)
3. Reddit launch post, fully polished (Tue)
4. Link verification + karma check (Wed)
5. 6 AM post to r/ClaudeAI with immediate responses (Thu)

### Can Defer
- PR template, CHANGELOG, GIF, X thread, HN post, LinkedIn (can do Fri)

### Can Skip Entirely
- Banner image, GitHub Discussions (post-launch is fine)

---

## Critical Files

| File | What Changes |
|---|---|
| `~/recursive-drift/README.md` | Major restructure: problem statement, badges, TOC, quick start, images, "what you'll learn" |
| `~/recursive-drift/CONTRIBUTING.md` | Fix GitHub URL on line 23 |
| `~/recursive-drift/CHANGELOG.md` | New file |
| `~/recursive-drift/.github/PULL_REQUEST_TEMPLATE.md` | New file |
| `~/recursive-drift/assets/images/` | New directory with rendered PNGs |
| GitHub repo settings | Topics, social preview, Discussions |

---

## Verification

- [ ] Fresh browser visit to repo shows problem statement + quick start in first scroll
- [ ] All internal links resolve (no 404s)
- [ ] Rendered diagrams display as images (not just Mermaid source)
- [ ] Link preview on Reddit/LinkedIn shows meaningful image + description
- [ ] 5-minute quick start works literally from a fresh directory
- [ ] All launch drafts pass anti-slop check (29 patterns)
- [ ] Reddit karma sufficient for target subreddits
