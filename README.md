# LinkedIn Organic Content Strategy for B2B SaaS — Research Project

**Author:** Mohammed
**Assignment:** Growth Research — Alex Kravets
**Topic:** LinkedIn Organic Content Strategy for B2B SaaS
**Started:** 2026-06-21
**Last updated:** 2026-06-22

---

## Why I Chose This Topic

LinkedIn organic content is the highest-leverage channel for B2B SaaS companies right now. Three reasons:

1. **Algorithm shift:** LinkedIn moved from a follower-based ranking system to an AI-driven model ("360 Brew") that rewards educational content and semantic relevance. This created a moat for founders and operators who post consistently with a clear niche.
2. **Trust machine:** B2B buyers spend 70%+ of their buying journey doing independent research before talking to sales. LinkedIn is where that research happens. Content is the way in.
3. **Compounding returns:** Unlike paid ads (spend stops → leads stop), LinkedIn organic builds an owned audience that generates inbound indefinitely. Justin Welsh built a $15M business on zero ad spend.

I chose this topic to understand what separates LinkedIn content that builds pipeline from content that just builds vanity metrics.

---

## What I Collected

### 10 Sources — 5 LinkedIn Posts + 5 YouTube Transcripts

| # | Source | Format | Key Angle |
|---|--------|--------|-----------|
| 1 | Dave Gerhardt | LinkedIn post | Go deep on one channel — the strategic case for LinkedIn organic |
| 2 | Justin Welsh | LinkedIn post | $15M built on LinkedIn alone — proof of organic ROI |
| 3 | Lara Acosta | LinkedIn post | Solo founder built million-dollar SaaS via community and content |
| 4 | Brendan Hufford | LinkedIn post | Organic-first rule before paid amplification |
| 5 | Lashay Lewis | LinkedIn post | Job-to-be-done audit — content tied to buyer intent |
| 6 | Chris Donnelly | YouTube transcript | LinkedIn's new AI algorithm (360 Brew) explained |
| 7 | HubSpot Marketing | YouTube transcript | 5 data-backed organic growth strategies + 3C framework |
| 8 | John Stewart Marketing | YouTube transcript | Full SaaS lead funnel on LinkedIn, step by step |
| 9 | Chris Prouty | YouTube transcript | 3 pillars for B2B client acquisition: page, content, ads |
| 10 | Neil Patel | YouTube transcript | Dream 100, hook optimisation, algorithm timing tactics |

Full annotations, URLs, dates, and engagement data → [`/research/sources.md`](./research/sources.md)

---

## Repository Structure

```
/
├── README.md                              ← You are here
└── research/
    ├── sources.md                         ← All 10 sources with URLs, dates, annotations
    ├── linkedin-posts/
    │   └── posts.md                       ← 5 collected LinkedIn posts with analysis
    └── youtube-transcripts/
        └── all-transcripts.md             ← All 5 YouTube transcripts in one file
```

---

## How I Collected the Data

### LinkedIn Posts — Manual Collection
LinkedIn's official API does not expose personal post data publicly. Posts were collected manually by visiting each expert's recent activity page:

```
linkedin.com/in/[handle]/recent-activity/shares/
```

For each post collected: full post text, URL, date posted, and like/comment count were recorded. Posts were selected based on relevance to B2B SaaS content strategy — not just engagement numbers.

### YouTube Transcripts — Built-in YouTube Feature
Transcripts were collected using YouTube's built-in transcript tool:

1. Open the video on YouTube
2. Click the three dots `...` below the video
3. Select **"Show transcript"**
4. Copy the full text

Transcripts were then cleaned, structured with timestamps, and annotated with key takeaways for each video.

---

## Selection Criteria

### What I looked for in LinkedIn posts
- Teaches a specific framework or system for B2B content
- Shows real results with numbers (followers, revenue, engagement)
- Directly relevant to SaaS founders or B2B marketers — not generic advice
- Published within the last 30 days

### What I looked for in YouTube videos
- Creator has documented experience growing on LinkedIn or helping B2B SaaS companies
- Video covers strategy, not just surface-level tips
- Content is specific enough to extract actionable frameworks

### What I deliberately avoided
- Motivational posts with no tactical content
- Generic "LinkedIn tips" with no B2B SaaS context
- Creators with large followings but no documented results
- Redundant voices covering the same angle

---

## Key Themes Across All Sources

After reviewing all 10 sources, five themes appear consistently:

1. **Organic before paid** — test content organically first; ads amplify what already works (Brendan Hufford, John Stewart, Chris Prouty)
2. **Education over promotion** — content that teaches outperforms content that sells (Chris Donnelly, HubSpot, Chris Prouty)
3. **Personal profile over company page** — people trust people; founders should lead the content (HubSpot, Dave Gerhardt, Lara Acosta)
4. **Consistency compounds** — results come from sustained posting over months, not viral moments (Justin Welsh, Neil Patel)
5. **Content must connect to pipeline** — impressions are not the goal; DMs, demo requests, and revenue are (Lashay Lewis, John Stewart, Dave Gerhardt)

---

## Commit Log

| Date | Commit |
|------|--------|
| 2026-06-21 | Initial repo structure, README scaffolding |
| 2026-06-22 | Added sources.md with all 10 sources annotated |
| 2026-06-22 | Added posts.md with 5 LinkedIn posts collected |
| 2026-06-22 | Added all-transcripts.md with 5 YouTube transcripts |
| 2026-06-22 | Updated README to reflect actual collected content |
