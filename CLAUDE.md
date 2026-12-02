# GTM Engager Finder

## About me
- Madhur, CSE B.Tech student at LNMIIT Jaipur, learning GTM engineering by building things.
- Goal: a GTM engineer internship. This project is a portfolio piece (e.g. for a Valcat interview).
- I already know n8n (built a WhatsApp bot and a salon booking workflow with Google Sheets + Telegram alerts).

## How to work with me
- Plain language, concise, practical. No long preambles.
- When I share an idea, question it first: does it fit the market, who already does it, what will break, what it costs. Be honest, then suggest a fix.
- When building, give runnable steps or code, not just concepts. Point out weak assumptions.
- When explaining a term: plain meaning → real-world example → related market terms (one line each) → "Do this now" step. Say whose perspective it's from.

## What this project is
Learning project only, not for selling. An n8n + Apify workflow that runs weekly and builds a list of **people active in GTM on LinkedIn**, so I can connect with them manually.

1. Read top GTM creators from a Google Sheet.
2. Scrape each creator's recent posts.
3. Collect the **people** who liked or commented.
4. Keep only people whose headline looks like GTM.
5. Score each person on **frequency** (how often they comment across tracked posts) and **quality** (how good their comments are).
6. Put them into groups and write a `Connect_List` sheet, best first.
7. I send connection requests **by hand** with a personal note.

## Hard rules
- **Never automate LinkedIn connection requests or messages.** My account is my networking account.
- **No-cookie / no-login Apify Actors only.** Never use my LinkedIn cookie.
- **One Apify account** (free, $5/month). Apify's terms ban multiple personal accounts.
- **Never write secrets** (Apify token, n8n token, Telegram IDs) into this file, code, or anything committed. Use `.env` (gitignored) or n8n credentials.
- Keep scraped data private. No names or profile screenshots in public posts. Delete data when the project ends.
- Before spending Apify credits, state the caps and expected cost.

## Stack
- **n8n:** self-hosted on my laptop (`http://localhost:5678`). The schedule only fires when the laptop is on.
- **Apify:** 3 Actors, chosen in Phase 1 (no-cookie, $0.002 per result on the free plan):
  - A. Posts: `harvestapi/linkedin-profile-posts` (`targetUrls`, `maxPosts`, `postedLimit`, `includeReposts: false`). It can still return a post by someone else, so keep only posts whose `author.publicIdentifier` is the creator's.
  - B. Comments: `harvestapi/linkedin-post-comments` (`posts`, `maxItems`, `profileScraperMode: short`). A post URL returns only some replies. When `engagement.comments` is higher than the replies received, call it again with that **comment's** URL and `scrapeReplies: true` (the parent comment comes back too, so dedupe by `id`).
  - C. Reactions: `harvestapi/linkedin-post-reactions` (same input as B, without `scrapeReplies`).
  - Set `maxTotalChargeUsd` on every run.
- **Google Sheets:** `GTM Engager Finder`
  - ID: in `.env` as `GOOGLE_SHEET_ID` (not committed)
- Optional: Telegram for error alerts.

## Google Sheet tabs (headers are final, n8n depends on exact names)
- `Creators`: `name | profile_url | active` (active = yes/no dropdown)
- `Scraped_Posts`: `post_url | creator | post_date | scraped_on`
  - Workflow memory: posts listed here are never scraped again (saves credits, prevents double counting).
- `Raw_Engagement`: `person_url | name | headline | action | comment_text | distinct_repliers | post_url | creator | scraped_on`
  - `action` = `liked` or `commented`. Kept so scoring can be re-run without re-scraping.
- `Connect_List`: `name | profile_url | headline | group | priority | frequency | quality | comments | likes | posts_engaged | creators_engaged | best_comment | first_seen | last_seen | status | note_sent`
  - `status` (to connect / sent / accepted / skipped) and `note_sent` are filled **by me**. The workflow must never overwrite them.

## Budget
Start with 3 creators. Caps: **40 comments and 20 reactions per post**. Estimate: ~$4.20/month plus a little for missing replies. Check real cost in Apify Billing after the first run before scaling.

**Post selection:** look at each creator's last 10 posts, keep those 3–30 days old with at least 5 comments, drop already-scraped ones, then take the 3 with the most comments.

**Choosing creators:** test with 10 posts (~$0.02) first. Posts 3+ days old should typically have 10+ comments.

## Workflow design
```
Trigger (manual, or weekly Mon 9 AM IST)
→ Sheets: read Creators (active = yes)
→ HTTP: Actor A, posts → Code: keep posts 3–30 days old (newer ones are still getting comments)
→ Sheets: read Scraped_Posts → Code: drop already-scraped posts, keep top 3 per creator by comments (min 5)
→ Credit guard: stop if > 12 new posts
→ Loop (1 post at a time)
     → HTTP: Actor B comments → Code: Normalize comments
     → HTTP: Actor C reactions → Code: Normalize reactions
→ Merge → Sheets: append Raw_Engagement → append Scraped_Posts
→ Sheets: read Raw_Engagement (last 30 days)
→ Code: GTM headline filter
→ Code: group by person, score, assign group
→ Sheets: append/update Connect_List (match on profile_url)
Error workflow → Telegram alert
```
Apify calls use `POST https://api.apify.com/v2/acts/<user>~<actor>/run-sync-get-dataset-items` with the token in an n8n Header Auth credential. Set the HTTP timeout to ~300s.

**Normalize nodes are the only place Actor-specific field names appear.** Everything after them uses my field names, so swapping an Actor means editing one HTTP node and one Normalize node.

**Rescore only:** set `rescore_only` to `true` in the Config node to recalculate `Connect_List` from `Raw_Engagement` without calling Apify (free). Set it to `false` to scrape.

**Live workflows in n8n** (the finder ones share the same Sheet, so never run them at the same time):
- `GTM Engager Finder` (`gtmEngagerFinder`): manual, `rescore_only` = true, free. Leave it as it is.
- `GTM Engager Finder - Weekly` (`gtmEngagerWeekly`): published, Monday 9 AM IST, 3 posts per creator, ~$0.96 per run. Clicking Execute spends credits.
- `GTM Engager Finder - Error Alert` (`gtmErrorAlert`): sends the Telegram alert. It must stay **published**, or n8n 2.8.4 silently skips it. It only fires for automatic runs, not manual ones.

**Before importing over a workflow with the n8n CLI, close its browser tabs.** An old open tab autosaves over the import.

**Workflow files:** `workflow/gtm-engager-finder.json` (main, with the schedule) and `workflow/error-alert.json` are the public copies (no Sheet ID, chat ID or credentials). `*.local.json` is gitignored.

## Normalize rules
- `person_url`: the same ID format for likers and commenters, or they won't merge. Confirmed in Phase 1: reactions give encoded URLs and comments give `/in/` URLs, but `actor.id` (`ACoAA...`) is the same format in both. Match on `actor.id`.
- `distinct_repliers`: count unique reply authors, **excluding the commenter and the creator** (a creator's "Thanks!" isn't a conversation).

## GTM headline filter
- KEEP if headline contains: gtm, go-to-market, growth, outbound, inbound, sdr, bdr, account executive, revops, revenue operations, demand gen, lead gen, sales, clay, cold email, cold outreach, gtme, partnerships, marketing ops, sales ops, gtm engineer, pipeline
- DROP if headline contains: recruiter, talent acquisition, hiring for, hr, human resources
- "Founder" alone is not enough; another GTM word must match. Whole words only.
- Leave out the active creators themselves (matched by name).
- People already in `Connect_List` who stop passing become **Not a fit** (priority 6). Never delete rows.
- Undecided: whether to drop student/aspiring/seeking. Peers can be good connections.

## Scoring
- **Frequency** = posts commented on ÷ posts tracked (30 days), +0.2 if engaged with 2+ creators.
- **Quality** = average per comment (0–4): 15+ words +1, 2+ distinct repliers +2, not generic and 5+ words +1 (15+ words always counts as not generic).
  - Generic = starts with great / nice / well said / love this / thanks for sharing / so true / agreed / insightful / amazing / spot on.

| | Quality ≥ 2 | Quality < 2 |
|---|---|---|
| **Frequency ≥ 0.3** | Regular (priority 1) | Farmer (5, skip) |
| **Frequency < 0.3** | Hidden gem (2) | One-off (4) |

**Regular and Farmer also need comments on 2+ posts.** With few posts tracked, one comment alone can pass 0.3. Below that: Hidden gem or One-off.

Likes only, no comments → **Liker** (3). Sort by priority, then quality.

Cutoffs (0.3, 2) are starting guesses. Tune them by checking ~20 real people by hand. Frequency only means something after 3–4 weekly runs. "Rarely" only means rarely in my data.

## Phases and status
- [x] Phase 0: plan written, Google Sheet created with all tabs and headers
- [x] Add 3 creators to `Creators`
- [x] Phase 1: test Actors by hand (caps of 20), save `docs/samples/*.json`, check: post URL + date; commenter profile URL + headline; replies with replier profile URLs; reactor profile URL + headline. Choose on data quality, not price.
- [x] Phase 2: build the n8n workflow, one full manual run (3 posts, $0.37)
- [ ] Phase 3: weekly schedule, Telegram error alerts, credit guard (all live since 2 Dec 2026; tick after two Monday runs finish on their own: 7 and 14 Dec)
- [ ] Phase 4: connect manually with notes, track acceptance by group
- [ ] Phase 5 (optional): LLM headline check, LLM topic tags, profile enrichment for Regulars/Hidden gems only, Claude Code QA pass
- [ ] Phase 6: GitHub repo (secrets removed: search the JSON for token, pinData, email), README, 2-min Loom, LinkedIn post (patterns only)

Update this checklist as phases finish. Full step-by-step detail and all Code node drafts: `docs/plan.md`.

## Folder layout
```
gtm-engager-finder/
├── CLAUDE.md
├── .env               # tokens, gitignored
├── .gitignore
├── docs/
│   ├── plan.md        # full plan
│   └── samples/       # Actor JSON samples from Phase 1
├── workflow/          # exported n8n workflow JSON (sanitized)
└── README.md          # written in Phase 6
```

## Tools connected
- n8n via MCP (user scope, works in all projects): `claude mcp add --transport http -s user n8n http://localhost:5678/mcp-server/http`, then `/mcp` to authorize. MCP access must be on in n8n Settings → Instance-level MCP.
- Apify via MCP: `https://mcp.apify.com`. Every run spends credits, so state caps first.
- Google Sheets: via claude.ai connector.
