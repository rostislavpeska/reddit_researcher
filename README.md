# Reddit Community Research Monitor

An [n8n](https://n8n.io) workflow that monitors AI and machine learning subreddits for high-quality external resources shared by the community. Built for newsletter editors, researchers, and content curators who want to stay on top of what practitioners in the field are reading and discussing.

## What It Does

The workflow connects to Reddit's official OAuth2 API and reads recent posts from selected AI/ML communities. It filters for link posts (posts sharing external articles, papers, or tools) that meet a minimum community engagement threshold, then outputs a normalized, deduplicated list sorted by relevance score.

**Monitored communities (configurable):**
- `r/MachineLearning` — research papers, technical discussions, industry news
- `r/LocalLLaMA` — open-source LLM development, self-hosted AI tools
- `r/artificial` — general AI news and community highlights

**Output per item:**
- Title, URL, date, author
- Source subreddit
- Engagement signal (upvotes + weighted comment count)
- Reddit post URL for context

## How It Works

```
Manual Trigger
    └── Reddit Config (set time window + quality threshold)
            └── Compute Date Range
                    ├── Fetch MachineLearning Posts  ──┐
                    ├── Fetch LocalLLaMA Posts        ──┤── Merge ── Normalize & Dedupe
                    └── Fetch Artificial Posts        ──┘
```

1. **Config** — set `redditDays` (lookback window) and `redditMinScore` (minimum upvote threshold)
2. **Fetch** — reads up to 100 recent posts per subreddit in parallel via Reddit's official API
3. **Normalize** — filters to link posts only, applies date and score thresholds, deduplicates by post ID, sorts by engagement

## Prerequisites

- [n8n](https://n8n.io) v1.0 or later (self-hosted or cloud)
- A Reddit account
- A Reddit API application (free, takes 2 minutes to create)

## Setup

### 1. Create a Reddit API Application

1. Go to [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps)
2. Click **"create another app"**
3. Fill in:
   - **Name:** choose any name (e.g. `MyResearchMonitor`)
   - **Type:** select **script**
   - **Redirect URI:** `http://localhost:8080` (not used for script-type apps)
4. Click **"create app"**
5. Note your **Client ID** (the string under your app name) and **Client Secret**

### 2. Configure n8n Credentials

In n8n, go to **Settings → Credentials → New** and search for **Reddit OAuth2 API**.

Enter:
| Field | Value |
|---|---|
| Client ID | From step 1 |
| Client Secret | From step 1 |
| Username | Your Reddit username |
| Password | Your Reddit password |

### 3. Import the Workflow

1. In n8n, go to **Workflows → Import from file**
2. Select `workflow.json` from this repository
3. Open each of the three **Fetch** nodes and assign your Reddit credential
4. Save and run

## Configuration

Edit the **Reddit Config** node to adjust:

| Parameter | Default | Description |
|---|---|---|
| `redditDays` | `3` | How many days back to look |
| `redditMinScore` | `50` | Minimum upvotes required |
| `category` | `GLOBAL` | Label passed to downstream workflows |

To add or change subreddits, duplicate any Fetch node, update the `subreddit` field, and connect it to the Merge node.

## API Usage and Rate Limits

This workflow uses Reddit's **official OAuth2 API** via n8n's built-in Reddit integration. It:

- Authenticates with OAuth2 (not anonymous access)
- Reads only **public post listings** — no user data, no private content, no comments
- Makes **3 API calls per run** (one per subreddit), well within Reddit's standard rate limits (600 requests per 10 minutes for OAuth clients)
- Is intended to run **on demand or on a scheduled basis** (e.g. once per day), not continuously

This is consistent with Reddit's [API Terms of Service](https://www.redditinc.com/policies/data-api-terms) for personal and research use.

## Extending the Workflow

**Add more subreddits:** duplicate a Fetch node, change the `subreddit` parameter, add a new input to the Merge node.

**Convert to subworkflow:** replace the Manual Trigger with an Execute Workflow Trigger and pass `category`, `redditDays`, and `redditMinScore` as inputs from a parent workflow.

**Connect to a database:** add an Airtable, Notion, or PostgreSQL node after Normalize and Dedupe to store results.

## License

MIT — see [LICENSE](LICENSE)
