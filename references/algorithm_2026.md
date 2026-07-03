# LinkedIn Algorithm 2026 — Deep Reference

Source: LinkedIn engineering blog, arXiv paper 2501.16450, 360Brew analysis, Richard van der Blom
1.8M-post study, Favikon rankings data.

---

## The 4-Stage Distribution Model

LinkedIn's 2026 algorithm (codenamed internally as a 150B-parameter ranking model) distributes
each post through four sequential gates:

### Stage 1: Quality Filter (automated, instant)
- Spam detection, hate speech, low-quality content filter
- ~10% of posts fail here
- Passing this gets you an initial seed audience

### Stage 2: Audience Test (~300–600 impressions)
- Post shown to a sample of your 1st-degree connections
- Algorithm measures: dwell time, likes, shares, early comments
- If signals are weak → post is deprioritized (most posts die here)
- If signals are strong → advances to Stage 3

### Stage 3: Engagement Scoring (wider distribution)
- Post pushed to 2nd-degree connections and topic followers
- Algorithm weights: Saves/Sends > Comments > Shares > Dwell Time > Likes
- Comments from people outside your network = strongest signal
- Duration: 24–72 hours

### Stage 4: Extended Distribution (viral)
- Reserved for posts that generate ongoing engagement
- Can reach 3rd-degree connections and beyond
- Very few posts reach here; requires sustained comment velocity

---

## Signal Hierarchy (most to least valuable)

1. **Saves / Sends** (highest weight — 5×) — shows the content has lasting value
2. **Comments** (3×) — especially from outside your immediate network
3. **Shares / Reposts** (2×)
4. **Dwell time** — tracked via IntersectionObserver; posts that people stop and read rank higher
5. **Likes** (1×) — least valuable signal; doesn't trigger extended distribution alone

**Implication:** A post with 5 comments beats a post with 50 likes in distribution.

---

## Format Performance Benchmarks (2026 data)

| Format | Avg Engagement Rate | Distribution Boost |
|---|---|---|
| Document (carousel) | 6.60% | +3× vs image |
| Native video | 5.60% | +2.5× vs image |
| Image | ~2.0% | baseline |
| Text-only | ~1.8% | slight penalty |
| External link (in post) | ~0.8% | -60% reach penalty |
| PDF attachment | ~3.0% | moderate boost |

**Key insight:** LinkedIn penalizes external links in the body of a post by approximately 60%.
If you must share a link, put it in the first comment.

---

## What the Algorithm Rewards

- **Conversation starters**: Posts that generate back-and-forth comment threads
- **Educational content**: High dwell time, high save rate
- **Original perspectives**: Algorithm detects rehashed content
- **Consistency**: Regular posting (3–5×/week) builds authority score
- **Profile completeness**: Posts from complete profiles get wider initial distribution
- **Rapid early engagement**: First 60 minutes after posting are critical

## What the Algorithm Penalizes

- External links in post body (-60% reach)
- Engagement bait ("Like if you agree...") — detected and flagged
- Excessive hashtags (>3 relevant ones; 5+ actively hurts)
- Reposting without adding commentary
- Posts that get rapid unfollows from those who saw it
- Posting frequency gaps (extended breaks reset authority score)

---

## The "Golden Hour" Rule

LinkedIn's algorithm front-loads distribution in the first 60 minutes after posting.
Getting 3+ meaningful comments in the first hour can 2–3× the eventual reach.

**Practical implication:** Post when your audience is online (typically Tue–Thu, 7–9am or
12–1pm in your audience's timezone). Engage with comments immediately after posting.

---

## Creator Mode & Newsletter Boosts

- Creator mode enabled: ~15% wider initial distribution
- Newsletter send: bypasses algorithm, goes directly to subscribers' inboxes
- Polls: High comment rate but low save rate — good for Stage 2, weak for Stage 3

---

## How LinkedIn Detects "AI-Written" Content

LinkedIn's 2026 model includes a classifier for AI-generated text. Posts flagged as
AI-generated receive reduced distribution. Specific patterns it detects:

- Overuse of "delve", "game-changer", "tapestry", "unleash potential", "in today's fast-paced world"
- Perfect paragraph symmetry (every paragraph same length)
- Lists of exactly 5–7 items with parallel structure
- Missing typos, contractions, or personal quirks
- Generic openings: "In the world of X..." or "As we navigate..."

**Fix:** Add a personal anecdote, a specific number, or a genuine opinion that couldn't
be generated without lived experience.
