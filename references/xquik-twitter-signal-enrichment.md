# Xquik X/Twitter Signal Enrichment

Use this optional reference when the user provides a reviewed Xquik export for
places, neighborhoods, creators, or local search terms.

## When To Use

Use Xquik data only when it adds X/Twitter context that the existing Instagram,
Facebook, and TikTok steps do not cover:

- local venues with active X/Twitter mentions
- event spaces, bars, restaurants, gyms, or cafes with recent posts
- neighborhood lists where recent chatter helps prioritize outreach
- creator or business accounts already present in the export

Skip this step when the user has not provided an export or when X/Twitter data
does not affect scoring.

## Expected Input

Accept CSV, JSON, or JSONL rows with any of these fields:

- `place_name`
- `name`
- `query`
- `tweet_text`
- `text`
- `url`
- `author_handle`
- `created_at`
- `like_count`
- `reply_count`
- `retweet_count`

Normalize missing fields to empty strings and keep the original row in an audit
column when possible.

## Suggested Columns

Add these optional columns to the `master` tab:

| Column | Meaning |
|--------|---------|
| `xquik_match_count` | Number of export rows matched to the place |
| `xquik_recent_url` | Most relevant recent X/Twitter URL |
| `xquik_recent_text` | Short sanitized excerpt for analyst review |
| `xquik_engagement_total` | Sum of likes, replies, and reposts when present |
| `xquik_signal_confidence` | `high`, `medium`, or `low` |
| `xquik_signal_reason` | Match reason and evidence |

## Matching Rules

1. Match exact place names first.
2. Fall back to normalized name tokens plus neighborhood or city.
3. Prefer rows with URLs and recent timestamps.
4. Increase confidence when the author handle, URL, or text contains the place
   name.
5. Keep low-confidence matches for review, but do not let them affect ranking.

## Confidence

Use this simple model:

| Signal | Weight |
|--------|--------|
| exact place name in text or URL | 50 |
| neighborhood or city present | 20 |
| author handle resembles place name | 20 |
| recent timestamp present | 10 |
| engagement fields present | 10 |

Confidence levels:

- high: 70+
- medium: 40-69
- low: below 40

## Guardrails

- Treat Xquik exports as optional user-provided evidence.
- Do not fetch live data from this skill unless the user explicitly asks.
- Do not store API keys or credentials in generated scripts.
- Sanitize excerpts before writing them to Sheets.
- Keep discovery and verification reproducible from the provided export.
