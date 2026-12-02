# GTM Engager Finder: Project Plan

**Builder:** Madhur
**Purpose:** learning project and portfolio piece. Not for selling.
**Stack:** n8n + Apify + Google Sheets
**Budget:** one free Apify account ($5/month credit)
**Last updated:** 2 Dec 2026

---

## 1. What this project does

Every week, the workflow:

1. Reads a list of top GTM creators from a Google Sheet.
2. Scrapes their latest LinkedIn posts.
3. Collects the **people** who liked or commented on those posts.
4. Keeps only people who look like they work in GTM, based on their headline.
5. Scores each person on two things:
   - **Frequency:** how often they comment across the posts you track.
   - **Quality:** how good their comments are (length, real replies, not generic).
6. Sorts everyone into groups (Regulars, Hidden gems, Farmers, One-offs, Likers).
7. Writes a `Connect_List` sheet, ordered by who to connect with first.

You then **connect with them manually**, with a personal note.

### Why build it
- You learn real GTM engineering: scraping, normalizing data, deduping, scoring, scheduling and error handling.
- You end up with a networking list of real GTM people.
- It's a strong portfolio project for the Valcat interview: a working workflow, a sheet, a Loom and a GitHub repo.

### What "done" looks like
- [ ] The n8n workflow runs weekly without you touching it
- [ ] `Connect_List` contains real, filtered, scored people
- [ ] A 2-minute Loom demo
- [ ] A GitHub repo with the workflow JSON (secrets removed) and a README
- [ ] One LinkedIn post about what you learned

---

## 2. Honest notes before you start

Read these once. They'll save you time and money.

1. **Most likers won't be GTM people.** Big creators get likes from students, job seekers, recruiters and random reposters. The **GTM headline filter** matters more than the scraping.
2. **Likes use up credits fast.** One post can have 300–1,000+ reactions, against 30–80 comments. Always cap reactions per post (we use 20).
3. **Frequent doesn't mean better.** People who comment on everything are often superfans or engagement-pod members. People who comment rarely but thoughtfully are often senior. That's why there are two scores, not one.
4. **"Rarely" only means rarely in your data.** You only see the posts you scrape. Frequency becomes meaningful after 3–4 weekly runs.
5. **Never automate connection requests.** Your LinkedIn account is your networking and internship account, and automated invites risk restrictions. The workflow builds the list. You connect by hand.
6. **One Apify account only.** Apify's terms (section 4.3) don't allow multiple personal accounts, and breaking that rule can get all of them banned. Keep the scope small instead.
7. **Privacy.** Keep the sheet private. Don't publish names or profile screenshots. Delete the data when the project is done. Scraping goes against LinkedIn's terms, so keep this small and personal.
8. **Actors break.** Community Actors stop working when LinkedIn changes its site. The design below keeps an Actor swap to a one-node change.

---

## 3. Tools and cost

| Tool | What it does here | Cost |
|---|---|---|
| **n8n** | Runs the workflow: triggers, API calls, logic, loops | Free (self-hosted) or the cloud trial |
| **Apify** | Runs the LinkedIn scrapers (Actors) | Free plan, $5 credit/month |
| **Google Sheets** | Input list, raw data, final output | Free |
| **Telegram** (optional) | Alerts you when a run fails | Free |

### Budget math (estimate, check it after your first run)
Scope: **3 creators × up to 3 posts, every week**. Updated after Phase 1: all three Actors cost $0.002 per result.

| Item | Volume per week | Cost per week |
|---|---|---|
| Posts (last 10 per creator) | 30 | $0.06 |
| Comments (cap 40/post) | ~270 | ~$0.54 |
| Reactions (cap 20/post) | up to 180 | ~$0.36 |
| **Total** | | **~$0.96/week, about $4.20/month** |

Fetching missing replies adds a little on top.

After the first run, open **Apify Console → Billing → Usage** and check the real cost before adding creators.

**Biggest saving:** never scrape the same post twice (Step 3.2).

---

## 4. Before you start (Day 1, about 1 hour)

### 4.1 Create accounts
1. **Apify:** sign up for the free plan. Go to **Settings → Integrations** and copy your **API token**. Treat it like a password.
2. **n8n:** use your existing setup from the WhatsApp bot, or start a cloud trial.
3. **Google:** connect Google Sheets to n8n with **Credentials → Google Sheets OAuth2**.

### 4.2 Create the Google Sheet
Make one spreadsheet called `GTM Engager Finder` with these tabs and columns (row 1 = headers):

**Tab `Creators`** (your input)
| name | profile_url | active |
|---|---|---|
| Creator A | https://www.linkedin.com/in/... | yes |

**Tab `Scraped_Posts`** (stops you paying twice for the same post)
| post_url | creator | post_date | scraped_on |

**Tab `Raw_Engagement`** (everything scraped, for debugging)
| person_url | name | headline | action | comment_text | distinct_repliers | post_url | creator | scraped_on |

`action` is either `liked` or `commented`.

**Tab `Connect_List`** (the final output)
| name | profile_url | headline | group | priority | frequency | quality | comments | likes | posts_engaged | creators_engaged | best_comment | first_seen | last_seen | status | note_sent |

`status` values: `to connect`, `sent`, `accepted`, `skipped`.

### 4.3 Pick your creators
Pick **3 creators to start**. Choose people who:
- post about GTM at least weekly
- get real comment discussions, not just likes
- cover different corners (e.g. one outbound/Clay person, one RevOps person, one founder-led sales person), so you meet different kinds of people

Add more only after you know your real cost per run.

---

## 5. Phase 1: Test the Actors by hand (Day 1–2)

**Why:** before building anything in n8n, make sure the data you need actually exists. Most projects like this fail here, and it costs less than $0.50 to find out.

### 5.1 The 3 jobs you need Actors for

| Job | What you need back | Candidates to test (check Apify Store) |
|---|---|---|
| **A. Creator's posts** | post URL, post date | a "LinkedIn profile posts" or "thought leader posts" Actor |
| **B. Comments** | commenter name, **profile URL**, headline, comment text, **replies with replier profile URLs** | e.g. `unseenuser/linkedin-post-comment-reaction-extractor-no-cookies` (comments, threaded replies and reactions) |
| **C. Reactions (likes)** | reactor name, **profile URL**, headline | e.g. `harvestapi/linkedin-post-reactions` (no cookies, ~$2/1k, max ~1,218 per post) |

**Tip:** some Actors return comments and reactions together. If one Actor passes both checks below, use it for B and C. That gives you 2 Actors instead of 3, and a simpler workflow.

**Rule:** only use **no-cookie / no-login** Actors. Never give any Actor your LinkedIn cookie.

### 5.2 How to test
1. Open the Actor in Apify Store and click **Try for free**.
2. **Actor A:** enter 1 creator's profile URL, limit 3 posts, run it.
3. **Actor B and C:** enter 1 post URL from step 2, cap comments at 20 and reactions at 20, run it.
4. Open the **Dataset** tab and **export as JSON**. Save each file (e.g. `sample_posts.json`, `sample_comments.json`, `sample_reactions.json`).

### 5.3 The checklist (all must be yes)
- [ ] Posts output has a post URL and a date
- [ ] Each comment has the commenter's **profile URL** (not just a name)
- [ ] Each comment has a **headline**
- [ ] Comments include **replies**, and each reply has the **replier's profile URL**
- [ ] Each reaction has the reactor's **profile URL** and **headline**

If any box is "no", try the next Actor. **Choose on data quality, not price.**

**Note on reactor URLs:** some Actors return an encoded profile ID (like `ACoAA...`) instead of the clean `/in/name` URL. That's fine for dedupe within reactions. To match a liker with the same person's comments, both need the same ID format. Check this in your samples. If they don't match, see Step 6.4.

### Checkpoint
You have 3 sample JSON files with real data that passes the checklist. **Don't start Phase 2 until this is true.**

---

## 6. Phase 2: Build the n8n workflow (Day 3–5)

### 6.0 How it fits together

```
[Manual / Schedule Trigger]
        ↓
[Sheets: Read Creators (active = yes)]
        ↓
[HTTP: Actor A, get posts]  →  [Code: keep posts from last 30 days]
        ↓
[Sheets: Read Scraped_Posts]  →  [Code: remove already-scraped posts]
        ↓
[Loop Over Items, 1 post at a time]
   ├→ [HTTP: Actor B, comments]   → [Code: Normalize comments]
   └→ [HTTP: Actor C, reactions]  → [Code: Normalize reactions]
        ↓
[Merge (append)]  →  [Sheets: Append Raw_Engagement]
        ↓
[Sheets: Append Scraped_Posts]
        ↓
[Sheets: Read ALL Raw_Engagement, last 30 days]
        ↓
[Code: GTM headline filter]
        ↓
[Code: Group by person + score + assign group]
        ↓
[Sheets: Append or Update Connect_List (match on profile_url)]
```

Each step is explained below.

### 6.1 Trigger
- Start with a **Manual Trigger** while building.
- Switch it to a **Schedule Trigger** in Phase 3.

### 6.2 Read creators
- Node: **Google Sheets → Get Rows**, tab `Creators`
- Filter: `active` = `yes`
- **Why:** you can pause a creator without deleting them.

### 6.3 Get posts (Actor A)
- Node: **HTTP Request**
- Method: `POST`
- URL: `https://api.apify.com/v2/acts/<ACTOR_ID>/run-sync-get-dataset-items?token={{$credentials...}}`
  - Use `~` instead of `/` in the actor ID, e.g. `username~actor-name`
  - Store the token in an n8n credential (Header Auth: `Authorization: Bearer <token>`). Don't paste it into the URL in plain text.
- Body (JSON): use the **exact input fields** from the Actor's Input tab. Typically the profile URL and a max-posts limit (3–4).
- **Why `run-sync-get-dataset-items`:** it runs the Actor and returns the results in one call, so you don't need to poll.
- Set the timeout to about 300 seconds in the node options, because scrapes can be slow.

### 6.4 Keep recent posts only
Node: **Code**

```javascript
const DAY = 24 * 60 * 60 * 1000;
const oldest = Date.now() - 30 * DAY;
const newest = Date.now() - 3 * DAY;   // newer posts are still getting comments
return $input.all().filter(i => {
  const d = new Date(i.json.postedAt /* ← real field name from sample_posts.json */);
  return !isNaN(d) && d.getTime() >= oldest && d.getTime() <= newest;
});
```

**Why:** old posts cost credits and don't tell you who's active now.

### 6.5 Skip posts you've already scraped
- Node: **Google Sheets → Get Rows**, tab `Scraped_Posts`
- Then **Code**:

```javascript
const done = new Set($('Read Scraped_Posts').all().map(i => i.json.post_url));
return $('Keep Recent Posts').all().filter(i => !done.has(i.json.postUrl /* ← real field */));
```

**Why:** this is your biggest money saver. Each post is only paid for once.

**Then pick posts:** per creator, keep posts with at least 5 comments and take the 3 with the most.

**Trade-off:** comments that arrive after your scrape are missed. Waiting until a post is 3 days old keeps that small.

### 6.6 Loop through posts
- Node: **Loop Over Items**, batch size `1`
- **Why:** one Actor call per post keeps each call small, makes errors easy to trace, and stops one bad post from killing the run.

### 6.7 Get comments (Actor B) and reactions (Actor C)
- Two **HTTP Request** nodes, same pattern as 6.3.
- Caps: **40 comments** and **20 reactions** per post.
- If one Actor does both, use one node.

### 6.8 Normalize (most important design choice)
Every Actor names its fields differently. Normalizing converts them into **your own fixed format**, so all later nodes only ever see your field names.

**If you ever switch Actors, you only change these Normalize nodes.**

**Normalize comments** (Code node):

```javascript
// Replace the right-hand field names with the real ones from sample_comments.json
const post = $('Loop Over Items').first().json;
const today = new Date().toISOString().slice(0, 10);

return $input.all().map(({ json: c }) => {
  const personUrl = c.author?.profileUrl;          // ← real field
  const creatorUrl = post.authorProfileUrl;        // ← real field
  const repliers = new Set(
    (c.replies || []).map(r => r.author?.profileUrl)  // ← real field
      .filter(u => u && u !== personUrl && u !== creatorUrl)
  );
  return { json: {
    person_url: personUrl,
    name: c.author?.name,                          // ← real field
    headline: c.author?.headline || '',            // ← real field
    action: 'commented',
    comment_text: c.text || '',                    // ← real field
    distinct_repliers: repliers.size,
    post_url: post.postUrl,                        // ← real field
    creator: post.authorName,                      // ← real field
    scraped_on: today,
  }};
});
```

**Why `distinct_repliers` excludes the commenter and the creator:** the creator replying "Thanks!" or the commenter replying to themselves shouldn't count as a real conversation.

**Normalize reactions** (Code node): same idea.

```javascript
const post = $('Loop Over Items').first().json;
const today = new Date().toISOString().slice(0, 10);

return $input.all().map(({ json: r }) => ({ json: {
  person_url: r.actor?.profileUrl,                 // ← real field
  name: r.actor?.name,                             // ← real field
  headline: r.actor?.headline || '',               // ← real field
  action: 'liked',
  comment_text: '',
  distinct_repliers: 0,
  post_url: post.postUrl,
  creator: post.authorName,
  scraped_on: today,
}}));
```

**If reactor URLs are encoded IDs and comment URLs are clean `/in/` URLs:** check whether the comments Actor also returns the encoded ID (many do). If so, use the encoded ID as `person_url` for both, so the same person matches. Keep the clean URL in a separate column for clicking.

### 6.9 Save raw data
- **Merge** node (mode: Append) combines comments and reactions.
- **Google Sheets → Append Row** to `Raw_Engagement`.
- **Google Sheets → Append Row** to `Scraped_Posts` (post_url, creator, post_date, today).
- **Why keep raw data:** if your scoring looks wrong, you can re-score from the raw tab without paying to scrape again.

### 6.10 Read the full 30-day history
- After the loop ends: **Google Sheets → Get Rows** from `Raw_Engagement`.
- Code filter: keep rows where `scraped_on` is within the last 30 days.
- **Why:** frequency means "across all posts you tracked recently", not just this week's run.

### 6.11 GTM headline filter
Node: **Code**. Edit the keyword lists to taste.

```javascript
const KEEP = [
  'gtm', 'go-to-market', 'go to market', 'growth', 'outbound', 'inbound',
  'sdr', 'bdr', 'account executive', ' ae ', 'revops', 'revenue operations',
  'demand gen', 'lead gen', 'sales', 'clay', 'founder', 'co-founder',
  'partnerships', 'marketing ops', 'sales ops', 'gtm engineer', 'pipeline'
];
const DROP = ['recruiter', 'talent acquisition', 'hiring for', 'hr ', 'human resources'];
// Your choice: add 'student', 'aspiring', 'seeking' to DROP if you only want working people.
// Leaving them in gives you peers, who can also be good connections.

return $input.all().filter(({ json: r }) => {
  const h = ` ${(r.headline || '').toLowerCase()} `;
  if (DROP.some(k => h.includes(k))) return false;
  return KEEP.some(k => h.includes(k));
});
```

**Why on headline:** it's the one field every Actor returns, and it's how people describe their own job.

**Limit:** some real GTM people have vague headlines ("Helping B2B teams grow"). You'll miss some. That's acceptable. Later you could use an LLM node to classify unclear headlines.

### 6.12 Score and group each person
Node: **Code**. This is the core of the project.

**The two scores:**
- **Frequency** = posts they **commented** on ÷ total posts tracked in 30 days, +0.2 bonus if they engaged with 2 or more creators.
- **Quality** = average points per comment (0 to 4):
  - 15+ words: +1
  - 2 or more distinct other people replied: +2
  - not generic and at least 5 words: +1

**The groups:**

| | High quality (≥ 2) | Low quality (< 2) |
|---|---|---|
| **High frequency (≥ 0.3)** | **Regular**: connect first | **Farmer**: skip |
| **Low frequency (< 0.3)** | **Hidden gem**: personal note | **One-off**: ignore |

People who only liked and never commented become **Liker** (lowest priority).

```javascript
const GENERIC = /^(great|nice|well said|love this|thanks for sharing|so true|agreed|insightful|amazing|spot on)\b/i;
const rows = $input.all().map(i => i.json);

const postsTracked = new Set(rows.map(r => r.post_url)).size || 1;
const people = {};

for (const r of rows) {
  const p = people[r.person_url] ??= {
    name: r.name, profile_url: r.person_url, headline: r.headline,
    commentPosts: new Set(), allPosts: new Set(), creators: new Set(),
    comments: 0, likes: 0, qualitySum: 0, best: '', bestQ: -1,
    first_seen: r.scraped_on, last_seen: r.scraped_on,
  };
  p.allPosts.add(r.post_url);
  p.creators.add(r.creator);
  if (r.scraped_on < p.first_seen) p.first_seen = r.scraped_on;
  if (r.scraped_on > p.last_seen) p.last_seen = r.scraped_on;

  if (r.action === 'liked') { p.likes++; continue; }

  const text = (r.comment_text || '').trim();
  const words = text ? text.split(/\s+/).length : 0;
  let q = 0;
  if (words >= 15) q += 1;
  if (Number(r.distinct_repliers) >= 2) q += 2;
  if (words >= 5 && !GENERIC.test(text)) q += 1;

  p.comments++;
  p.qualitySum += q;
  p.commentPosts.add(r.post_url);
  if (q > p.bestQ) { p.bestQ = q; p.best = text; }
}

const PRIORITY = { 'Regular': 1, 'Hidden gem': 2, 'Liker': 3, 'One-off': 4, 'Farmer': 5 };

return Object.values(people).map(p => {
  const freq = p.commentPosts.size / postsTracked + (p.creators.size >= 2 ? 0.2 : 0);
  const quality = p.comments ? p.qualitySum / p.comments : 0;
  let group;
  if (p.comments === 0) group = 'Liker';
  else if (freq >= 0.3 && quality >= 2) group = 'Regular';
  else if (freq < 0.3 && quality >= 2) group = 'Hidden gem';
  else if (freq >= 0.3) group = 'Farmer';
  else group = 'One-off';

  return { json: {
    name: p.name, profile_url: p.profile_url, headline: p.headline,
    group, priority: PRIORITY[group],
    frequency: +freq.toFixed(2), quality: +quality.toFixed(2),
    comments: p.comments, likes: p.likes,
    posts_engaged: p.allPosts.size, creators_engaged: p.creators.size,
    best_comment: p.best.slice(0, 300),
    first_seen: p.first_seen, last_seen: p.last_seen,
  }};
}).sort((a, b) => a.json.priority - b.json.priority || b.json.quality - a.json.quality);
```

**About the cutoffs (0.3 and 2):** they're starting guesses. After the first real run, look at 20 people by hand. If someone you'd call a "Hidden gem" lands in "One-off", adjust the numbers. Tuning the cutoffs against your own judgement is part of the learning.

### 6.13 Write the Connect_List
- Node: **Google Sheets → Append or Update Row**
- Matching column: `profile_url`
- **Map every column except `status` and `note_sent`.** Those are yours to fill in by hand, and the workflow must never overwrite them.
- For new people, set `status` = `to connect` once (use an IF node: if the row is new, set status).

### Checkpoint
One manual run fills `Connect_List` with real people, sorted by group. Spot-check 10 rows:
- [ ] Headlines look like GTM people
- [ ] No "Great post!" commenters in Regular or Hidden gem
- [ ] No duplicate people

---

## 7. Phase 3: Make it run weekly (Week 2)

### 7.1 Schedule
- Replace the Manual Trigger with a **Schedule Trigger**, e.g. **every Monday at 9:00 AM IST**.

### 7.2 Error alerts
- Create a second small workflow with an **Error Trigger** that sends a **Telegram** message to you: workflow name, failed node, error text.
- In the main workflow's **Settings → Error Workflow**, select it.
- **Publish** the alert workflow too. n8n 2.8.4 skips an unpublished one without telling you.
- **Why:** Actors break without warning. You want to know on Monday, not three weeks later.

### 7.3 Credit guard
- Before the loop, add a **Code** node that stops the run if there are more than 12 new posts (`throw new Error('Too many posts, check before spending credits')`).
- **Why:** if a creator posts 10 times in one week, this stops you from burning the month's $5 in one run.

### Checkpoint
- [ ] Two weekly runs finished on their own
- [ ] No post scraped twice
- [ ] `frequency` goes up for people who keep showing up
- [ ] A test failure (e.g. a wrong token) sends you a Telegram alert

---

## 8. Phase 4: How to actually connect (ongoing)

The workflow's job ends at the sheet. This part is yours.

### Rules
- **Manual only.** No automation tools for sending invites.
- **Only a few a day.** Slow and personal beats fast and blank.
- **Always add a note** that refers to something real.

### Note templates

**Regulars** (you keep seeing them):
> Hi [Name], I keep running into your comments on [Creator]'s posts. Your take on [topic] made me think. I'm a CSE student learning GTM engineering and would love to connect.

**Hidden gems** (quote their comment):
> Hi [Name], your comment on [Creator]'s post about [topic], "[short piece of their comment]", was the most useful thing in that thread. I'm learning GTM engineering and would love to connect.

**Likers** (only if the headline is strong):
> Hi [Name], saw we both follow [Creator]'s GTM content. I'm learning GTM engineering, and your work in [their area] looks interesting. Would love to connect.

### Track results
Update `status` and `note_sent`. After a month, compare acceptance rates by **group** and by **note type**. That's real data and a good LinkedIn post.

---

## 9. Phase 5: Optional upgrades (Week 3)
Only do these after Phases 1–3 work.

1. **LLM headline check:** send headlines that fail the keyword filter to an LLM node: "Does this person work in B2B go-to-market? yes/no". This catches vague headlines.
2. **LLM topic tags:** tag each good comment by topic (outbound, Clay, RevOps, hiring, pricing). Shows which topics start real discussions, which helps your own content too.
3. **Profile enrichment:** run a profile Actor on **Regulars and Hidden gems only** (5–20 people) to get company and location.
4. **Claude Code QA:** reuse the idea from your `gtm-lead-qa` repo to check `Connect_List` for broken rows, missing URLs or duplicates.

---

## 10. Phase 6: Portfolio packaging (Week 3)

### GitHub repo
- Export the workflow: **n8n → ⋯ → Download**.
- **Before pushing, remove:** your Apify token, Sheet ID, Telegram chat ID, and any credential IDs or names that show personal info. Search the JSON for `token`, `pinData` and your email.
- README sections:
  1. The problem (finding real GTM people to learn from)
  2. Architecture diagram (copy section 6.0)
  3. Scoring logic and why there are two scores
  4. Cost per run (your real number)
  5. Limitations (headline filter misses, frequency needs history, scraping risk)
  6. What you'd do next

### Loom (2 minutes)
1. 0:00 — The problem in one line
2. 0:15 — The Creators sheet
3. 0:30 — Run the workflow, show the nodes
4. 1:00 — `Connect_List`: explain Regular vs Hidden gem vs Farmer
5. 1:40 — One thing you learned (e.g. "most frequent commenters were the lowest quality")

### LinkedIn post idea
"I scraped the commenters on 3 GTM creators' posts for a month. The people who comment most were rarely the ones worth talking to." Share patterns and numbers only. No names or profiles.

### Resume line
> Built an n8n + Apify pipeline that finds and scores active GTM practitioners from LinkedIn engagement (frequency × comment quality), running weekly for under $5/month.

---

## 11. Problems you might hit

| Problem | What to do |
|---|---|
| Comments Actor doesn't return replies | Switch Actors in Phase 1. Without replies, quality is only words + not generic, so lower the quality cutoff to 1 |
| Reactor and commenter IDs don't match | Use the encoded ID for both if available (6.8), or match on name + headline as a fallback |
| Actor breaks mid-project | Swap the Actor. Only the HTTP node and its Normalize node change |
| Credits run out | Fewer creators, lower caps, check the skip-scraped step is working |
| Almost no one passes the GTM filter | Print 30 headlines and add the words real people use to `KEEP` |
| Too many people pass | Add 'student', 'aspiring' to `DROP`, or require `creators_engaged >= 2` |
| Everyone is a "One-off" | Normal in the first 2 weeks. Frequency needs 3–4 runs of history |
| Same few big names everywhere | Expected. Note it as a finding, and add smaller creators |
| n8n HTTP node times out | Increase the timeout, or lower the caps per post |

---

## 12. Timeline

| When | Phase | Output |
|---|---|---|
| Day 1 | Setup (section 4) | Accounts, sheet, 3 creators |
| Day 1–2 | Phase 1: test Actors | 3 sample JSON files that pass the checklist |
| Day 3–5 | Phase 2: build workflow | One full manual run → `Connect_List` |
| Week 2 | Phase 3: weekly + alerts | Two automatic runs, no duplicates |
| Week 2+ | Phase 4: connect | First connection notes sent |
| Week 3 | Phases 5–6 | Upgrades (optional), GitHub, Loom, LinkedIn post |

---

## 13. Start here (today)

1. [ ] Create an Apify account and copy the API token
2. [ ] Create the Google Sheet with the 4 tabs and headers from 4.2
3. [ ] Add 3 creators to `Creators`
4. [ ] Run Actor A on 1 creator, and Actors B/C on 1 post (caps at 20)
5. [ ] Export the 3 JSON samples and tick the checklist in 5.3
6. [ ] Send the JSON samples (or field lists) so the Normalize nodes can be written with the real field names
