# GTM Engager Finder

> A learning project for GTM engineering. The weekly schedule is live; the first automatic run is due on 7 December 2026.

A weekly n8n + Apify workflow that finds people who actively engage with go-to-market content on LinkedIn, scores them, and builds a short list to connect with **by hand**.

![Workflow: collect posts and engagement, then filter, score and group people](docs/workflow-diagram.png)

## How it works

1. Read a list of GTM creators from a Google Sheet.
2. Scrape each creator's recent posts (no-login Apify Actors).
3. Collect the people who liked or commented.
4. Keep people whose headline looks GTM-related.
5. Score each person on **frequency** (how often they engage) and **quality** (how substantive their comments are).
6. Group them and write a ranked `Connect_List` sheet.
7. Send connection requests manually, with a personal note.

### Scoring groups

| | Quality ≥ 2 | Quality < 2 |
|---|---|---|
| **Frequency ≥ 0.3** | Regular | Farmer (skip) |
| **Frequency < 0.3** | Hidden gem | One-off |

Regular and Farmer also need comments on at least 2 posts. Likes only, no comments → **Liker**.

## Results (first run)

- 3 posts → 147 likes and comments → 133 people → 82 with a GTM headline
- 2 Regulars, 26 Hidden gems, 33 Likers, 20 One-offs, 1 Farmer
- Shortlist: 28 people (Regulars and Hidden gems)
- Cost: $0.37

This is a small sample. Frequency needs 3–4 weekly runs before it means much.

Sample output: [10 real rows, masked](docs/sample_connect_list_MASKED.csv). Names, profile links, headlines and comment text are removed, because a quoted comment can be searched.

## Problems and fixes

- **The first scoring was wrong.** With only 3 posts, one comment counted as "often", so 34 of 36 Regulars had commented just once. Regular now needs comments on at least 2 posts, and Regulars went from 36 to 2.
- **The word "founder" let in people outside GTM.** Another GTM word must now match too.
- **The scraper returned only some replies,** which are part of the quality score. The workflow compares expected and received counts, then fetches missing replies for up to 3 comments per post.
- **Alerts failed silently in testing.** n8n skipped the alert workflow because it wasn't published. Forcing a failure in a separate test copy showed this.
- **Scoring changes could have cost credits each time.** Raw data is saved, so `rescore_only` recalculates everything for free.

## Stack

- **n8n** (self-hosted) — orchestration
- **Apify** — LinkedIn post, comment and reaction scraping (no-cookie Actors only)
- **Google Sheets** — input, workflow memory and output

## Principles

- **No automated outreach.** The workflow never sends connection requests or messages.
- **No LinkedIn login or cookies** are used for scraping.
- **Scraped data stays private.** It is not committed to this repo.
- **Budget-capped:** runs within Apify's free tier (~$5/month).

## Status

- [x] Plan and sheet structure
- [x] Test Apify Actors
- [x] Build n8n workflow
- [x] Weekly schedule + error alerts
- [ ] Two automatic weekly runs checked
- [ ] Manual outreach and tuning

Full plan: [`docs/plan.md`](docs/plan.md)

## Setup

1. Import `workflow/gtm-engager-finder.json` into n8n.
2. Add your Google Sheet ID in the **Config** node.
3. Select an Apify credential (Header Auth) on the HTTP nodes and a Google Sheets credential on the Sheets nodes.
4. For failure alerts, import `workflow/error-alert.json`, add your Telegram chat ID and credential, and **publish** it. Then select it under **Settings → Error Workflow** in the main workflow.
5. Publish the main workflow to run it every Monday at 9 AM IST. Each run spends Apify credits.
6. Set `rescore_only` to `true` in **Config** to re-score saved data without calling Apify.

Copy `.env.example` to `.env` for local scripts. Never commit `.env`.
