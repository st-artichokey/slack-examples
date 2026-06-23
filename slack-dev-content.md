---
description: Assess current slack.dev writing and discover new topic opportunities
allowed-tools: WebFetch, WebSearch, Read, Glob, Grep
---

# slack.dev Content Audit & Topic Discovery

You are helping a developer advocate assess their published content on slack.dev and identify new topics to write about. Follow a systematic approach: audit existing content, analyze the landscape, then recommend next steps.

## Phase 1: Audit Existing Content

**Goal**: Build a complete picture of what's currently published on slack.dev

**Actions**:
1. Fetch the slack.dev homepage and sitemap to discover all published content:
   - `https://slack.dev` — main page and navigation
   - `https://slack.dev/sitemap.xml` or similar sitemap endpoints
   - Browse key sections: guides, tutorials, API references, blog posts
2. For each piece of content found, note:
   - Title and URL
   - Topic area (e.g., Block Kit, Events API, Workflows, Bolt, etc.)
   - Approximate depth (intro/tutorial/deep-dive/reference)
   - Whether it appears current or potentially outdated
3. Present a **Content Inventory** table organized by topic area

## Phase 2: Content Assessment

**Goal**: Evaluate the quality and coverage of existing content

**Actions**:
1. Identify **strengths**: well-covered topics, strong tutorials, comprehensive guides
2. Identify **gaps**: topic areas with thin or missing coverage
3. Flag **staleness risks**: content that references old APIs, deprecated features, or outdated patterns
4. Assess **content mix**: balance of beginner vs advanced, tutorial vs reference, conceptual vs practical
5. Present findings as a structured report with specific examples

## Phase 3: Landscape Research

**Goal**: Discover what topics are in demand and what competitors are covering

**Actions**:
1. **Slack API Changelog & Updates**: Search for recent Slack platform changes, new APIs, and features that lack documentation or tutorial coverage
   - Check `https://api.slack.com/changelog`
   - Look for recent Slack platform announcements
2. **Community Questions**: Search for common developer pain points and questions about Slack APIs:
   - Stack Overflow questions tagged `slack-api`, `slack-bolt`, `slack-block-kit`
   - GitHub issues on Slack SDK repos
   - Common patterns in developer forums
3. **Competitor Dev Blogs**: Check what other platform developer blogs are covering:
   - Discord developer blog
   - Microsoft Teams developer blog
   - Twilio/SendGrid developer content
   - Stripe developer content (as a gold standard for dev docs)
   - Note trending themes: AI integrations, workflow automation, developer experience, etc.
4. Present findings organized by source

## Phase 4: Topic Recommendations

**Goal**: Synthesize everything into actionable writing recommendations

**Actions**:
1. Generate a prioritized list of **10-15 topic ideas**, each with:
   - **Title**: A working title for the piece
   - **Type**: Tutorial / Guide / Deep-dive / Opinion / Announcement recap
   - **Audience**: Beginner / Intermediate / Advanced
   - **Why now**: What makes this timely or valuable
   - **Gap it fills**: What's missing from the current content
   - **Estimated effort**: Quick write / Medium / Deep research needed
2. Highlight the **top 3 highest-impact topics** with a brief pitch for each
3. Suggest a **content calendar** approach (which topics to tackle first based on timeliness and effort)

## Phase 5: Summary

**Goal**: Deliver a concise, actionable report

Present:
- Content inventory snapshot (count by topic area)
- Top 3 content strengths
- Top 3 content gaps
- Prioritized topic list with top 3 highlighted
- Suggested next steps

Keep the final summary scannable — use tables and bullet points. The user should walk away knowing exactly what to write next and why.
