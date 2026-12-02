# GTM Engager Finder

> 🚧 Work in progress — a learning project for GTM engineering.

A weekly n8n + Apify workflow that finds people who actively engage with go-to-market content on LinkedIn, scores them, and builds a short list to connect with **by hand**.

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

Likes only, no comments → **Liker**.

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
- [ ] Test Apify Actors
- [ ] Build n8n workflow
- [ ] Weekly schedule + error alerts
- [ ] Manual outreach and tuning

Full plan: [`docs/plan.md`](docs/plan.md)

## Setup

Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.
