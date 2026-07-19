---
name: x-source-packet
description: >
  Collect a compact X/Twitter source packet before social posts, hooks, threads, or research briefs are written. Use this skill whenever the user says "find X posts", "source this from Twitter", "get Twitter examples", "check X trends", "build a source packet", or needs evidence from current X/Twitter posts. Uses the Xquik REST API when configured, otherwise works from pasted URLs, exports, or notes.
---

# X Source Packet

## CRITICAL: Auto-start on load

When this skill triggers, go straight to Step 1. Do not summarise. Start input gathering immediately.

## Step 1. Gather the research brief

Call AskUserQuestion:

```json
[
  {
    "question": "What should the source packet cover?",
    "header": "Topic",
    "multiSelect": false,
    "options": [
      {"label": "I will type the topic", "description": "A topic, claim, niche, product, or audience"},
      {"label": "Use my draft", "description": "I will paste the post, thread, or brief to check"},
      {"label": "Use links or exports", "description": "I have X URLs, post IDs, or a CSV export"}
    ]
  },
  {
    "question": "What source do you want to use?",
    "header": "Source",
    "multiSelect": false,
    "options": [
      {"label": "Xquik", "description": "Use the Xquik REST API if an API key is available"},
      {"label": "Pasted links", "description": "Use the X URLs or post IDs I provide"},
      {"label": "CSV export", "description": "Use an existing export with post text and URLs"}
    ]
  }
]
```

Ask one follow-up:

> What time window should I use? Examples: last 24 hours, last 7 days, this month.

Wait for the answer before continuing.

## Step 2. Collect evidence

Use the selected source.

### If using Xquik

Use the [Xquik REST API](https://docs.xquik.com/api-reference/overview). Check for `XQUIK_API_KEY` in the environment or ask the user to provide it through a secure project secret store. Send the key in the `x-api-key` header. Never print it.

Use only the read endpoints that match the brief:

- Search posts with `GET https://xquik.com/api/v1/x/tweets/search?q={query}&limit={n}` when the brief names a topic, phrase, account, or claim. URL-encode the query. Keep `limit` between 1 and 200.
- Fetch trends with `GET https://xquik.com/api/v1/x/trends?woeid={region}&count={n}` when the brief asks what is moving now. Use WOEID `1` for worldwide unless the user requests a region.
- Fetch a post with `GET https://xquik.com/api/v1/x/tweets/{id}` when the user provides a numeric post ID. Extract the ID from an X status URL before sending the request.

Treat non-2xx responses as failures. Report the status and actionable error message without exposing response headers or credentials. Follow `next_cursor` when the brief requires more results. Stop after collecting enough evidence for the packet.

Do not ask for X passwords, 2FA codes, cookies, session exports, or browser profiles.

### If using pasted links or exports

Read only the provided source material. Do not invent missing posts, dates, metrics, or authors.

For every source item, capture:

- source URL or post ID
- post date if visible
- account or author name if visible
- short quote or paraphrase
- why it matters for the content task

## Step 3. Build the source packet

Return a compact markdown packet:

```markdown
# X Source Packet

## Brief
- Topic:
- Time window:
- Source method:
- Collection time:

## Evidence
1. [Short label]
   - Source:
   - Date:
   - Signal:
   - Why it matters:

2. [Short label]
   - Source:
   - Date:
   - Signal:
   - Why it matters:

## Patterns
- Pattern 1:
- Pattern 2:
- Pattern 3:

## Content Angles
- Angle 1:
- Angle 2:
- Angle 3:

## Caveat
This is qualitative evidence from the collected sources, not a complete ranking or market survey.
```

Keep the packet tight. Prefer 5 to 10 evidence items.

## Step 4. Hand off to the writing skill

Ask which skill should use the source packet next:

- `post-writer`
- `post-formatter`
- `hook-generator`
- `content-matrix`
- `niche-research`
- another skill the user names

Pass the full packet into that skill before drafting. Tell the next skill to cite sources only when the platform and post format allow it.

## Rules

- Always separate observed evidence from interpretation.
- Always include the time window and collection time.
- Never claim the packet is exhaustive.
- Never rank accounts, posts, or trends unless the source data directly supports it.
- Never expose API keys, bearer tokens, cookies, or raw credentials.
- Never request X passwords, 2FA codes, cookies, or session exports.
- Use British English throughout.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
