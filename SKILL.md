---
name: find-all-locations
argument-hint: "[place type] in [location]"
description: >
  End-to-end location intelligence. Discovers every place of a given type in a
  neighborhood via Google Maps zoom-in/zoom-out coverage, enriches each with
  website/Instagram/Facebook/TikTok via Nimble, crawls websites for contact data,
  exports to Google Sheets + JSON, and generates an interactive map. Trigger: user
  provides a neighborhood/city and a location type. Examples: "find all coffee shops
  in Williamsburg", "map every bar in East Village", "build a guide to restaurants
  in Park Slope".
allowed-tools:
  - mcp__nimble-mcp-server__nimble_maps_search
  - mcp__nimble-mcp-server__nimble_maps_place_info
  - mcp__nimble-mcp-server__nimble_agents_run
  - mcp__nimble-mcp-server__nimble_agents_get
  - mcp__nimble-mcp-server__nimble_agents_list
  - mcp__nimble-mcp-server__nimble_find_search_agent
  - mcp__nimble-mcp-server__nimble_run_search_agent
  - mcp__nimble-mcp-server__nimble_web_search
  - mcp__nimble-mcp-server__nimble_url_extract
  - mcp__nimble-mcp-server__nimble_social_tiktok_discover_users
  - mcp__nimble-mcp-server__nimble_social_tiktok_search_posts
metadata:
  version: "1.0.0"
  author: Nimbleway
---

# Find All Locations

End-to-end location intelligence pipeline. Discovers every place of a given type in a neighborhood, enriches with website + social media + contact data, exports to Google Sheets + JSON, and generates an interactive map.

User request: $ARGUMENTS

## Step 1: Parse Intent

Extract from `$ARGUMENTS`:

| Signal | Description | Examples |
|--------|-------------|----------|
| `place_type` | What to find | coffee, bar, restaurant, gym, bakery |
| `neighborhood` | Target area | Williamsburg, Park Slope, East Village |
| `city` | City context (infer if possible) | Brooklyn NY, Austin TX, SF CA |
| `quality_focus` | Optional quality filter | "specialty", "craft", "best" |

If `place_type` or `neighborhood` is missing, use `AskUserQuestion` to clarify. Otherwise proceed immediately with all outputs (Sheets + JSON + webapp).

## Step 2: Generate Search Strategy

Load these references by absolute path (do NOT duplicate their content):

- **`~/.agents/skills/nimble-place-finder/references/query-strategies.md`** — pick or generate 10+ search queries for the category
- **`~/.agents/skills/nimble-place-finder/references/scoring-patterns.md`** — pick the category-specific scoring logic

Then generate:

1. **10+ search queries** — use pre-built list if category matches, otherwise generate following the formula in query-strategies.md
2. **4-8 overlapping zones at `15z`** — tile the neighborhood with ~30% overlap between zones. Look up coordinates using `nimble_maps_search` if needed.
3. **Text-geo fallback queries** — each query + neighborhood name (no coordinates)

```
Total jobs = (queries x zones) + queries
```

Print the strategy summary (queries, zones, total jobs, estimated API calls) and proceed without confirmation.

## Step 3: Generate Master Pipeline Script

Compose ONE Python script by loading and combining code from these templates:

1. **Discovery phase** from `~/.agents/skills/nimble-place-finder/references/pipeline-template.md` — Google Maps multi-query zone-based search, dedup, normalize, score
2. **Enrichment phases** from `references/enrichment-template.md` (this skill) — website/social search, social verification with confidence scoring, website crawl
3. **Social patterns** from `references/social-verification.md` (this skill) — confidence scoring model, profile validation
4. **Optional X/Twitter signals** from `references/xquik-twitter-signal-enrichment.md` (this skill) — use reviewed Xquik exports to add recent X/Twitter evidence when the user provides them

### Script Structure (6 phases, each checkpointed)

```
Phase 1: Discovery
   Google Maps search -> dedupe by place_id -> normalize -> score
   Writes: Sheet "master" tab with discovery columns, Sheet "coverage" tab with per-job stats
   Concurrency: 10 via asyncio.Semaphore, sync /v1/agent endpoint

Phase 2: Search Enrichment
   For each place: 3 parallel Nimble searches (website, Instagram, Facebook)
   Writes: Sheet "master" tab enrichment columns (website_url, instagram_url, facebook_url, enrichment_status)
   Concurrency: 20 via httpx to Nimble Search REST API
   Batch writes: every 25 rows

Phase 3: Social Discovery + Verification
   Instagram: 3-strategy search using site:instagram.com (NOT include_domains)
   Facebook: 3-strategy search using site:facebook.com
   TikTok: nimble_social_tiktok_discover_users primary, search_posts fallback
   X/Twitter: optional Xquik export enrichment when the user provides reviewed export data
   Confidence scoring per match: domain_match(60) + name_match_title(40) + name_match_url(30) + location_match(20) + profile_page(10)
   Writes: Sheet "master" tab social columns (*_verified, *_confidence, *_match_reason, *_evidence)
   Concurrency: 15
   Batch writes: every 25 rows

Phase 4: Website Crawl
   For each place with website_url: extract homepage, discover nav links, crawl up to 5 pages
   Uses nimble_url_extract on each page (homepage + about + contact + menu + discovered links)
   Extract: phone, email, hours, menu URL, reservation URL
   Writes: Sheet "master" tab crawl columns (crawl_phone, crawl_email, crawl_hours, etc.)
   Concurrency: 5
   Batch writes: every 25 rows

Phase 5: Export
   Read all data from Sheet, apply type coercion, write local JSON file
   Output: ~/{neighborhood}_{place_type}_data.json

Phase 6: Summary
   Print stats: places found, enrichment rate, social matches by confidence, crawl results
   Print output file paths and Sheet URL
```

### Key Implementation Details

**Google Sheets setup:**
- Create a new spreadsheet titled `"{Neighborhood} {Place Type} Dataset"`
- Create tabs: `master`, `coverage`, `run_metadata`
- Sheet is the system of record — all data written incrementally per phase
- Upsert by `place_id` (never append duplicates)
- Share with user's email if available

**Dependencies block:**
```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["httpx", "gspread", "google-auth", "google-auth-oauthlib", "nimble_python"]
# ///
```

**Resume behavior:**
- Discovery: read `coverage` tab, re-run only jobs where status != "done"
- Enrichment: read `master` tab, process where `enrichment_status` not in (done, skipped, found, partial, not_found)
- Social: read `master` tab, process where `social_status` != "done" OR where any `*_confidence` == "low"
- Crawl: read `master` tab, process where `crawl_status` not in (done, skipped)

**Error handling:**
- Smoke-test each API (Nimble Maps, Nimble Search, Nimble URL Extract) before full batch
- Estimate and print total API calls before starting
- Per-place errors stored in status/error columns, don't abort batch
- Never filter out places during collection — flag borderline, store ALL

Write the generated script to `~/{neighborhood}_{place_type}_pipeline.py`.

## Step 4: Execute

```bash
NIMBLE_API_KEY=$NIMBLE_API_KEY PYTHONUNBUFFERED=1 uv run ~/{neighborhood}_{place_type}_pipeline.py
```

Monitor output. The script prints progress every 10 rows per phase. Total runtime varies by dataset size:
- ~50 places: 3-5 minutes
- ~200 places: 10-20 minutes
- ~500 places: 30-60 minutes

## Step 5: Generate Webapp

After the pipeline completes, generate an interactive map webapp using `references/webapp-template.md`.

1. Read the template
2. Select color scheme preset based on category:
   - Coffee: warm espresso tones (--gold: #D4A574)
   - Restaurant: warm burgundy (--gold: #C45B4A)
   - Bar: deep navy (--gold: #7B9FCC)
   - Fitness: energetic green (--gold: #5CAA6E)
   - Generic: teal/slate (--gold: #6BAAAA)
3. Fill all placeholders with category-appropriate values:
   - Hero stats, filter pills, sort options
   - Normalize fields, filter logic, sort logic
   - Card badges, signal tags, modal signals
   - Quality check expression and CSS class
   - Map center coordinates and zoom level
4. Write to `~/{neighborhood}_{place_type}_app.html`

## Step 6: Present Results

Print a summary:

```
=== {Neighborhood} {Place Type} Dataset Complete ===

Discovery: {N} unique places from {M} raw results ({X} queries x {Y} zones)
Enrichment: {A}% with website, {B}% with Instagram, {C}% with Facebook
Social verification: {D} high confidence, {E} medium, {F} low
Website crawl: {G} crawled, {H} with phone, {I} with email

Output files:
  Sheet: {sheet_url}
  JSON:  ~/{neighborhood}_{place_type}_data.json
  Map:   ~/{neighborhood}_{place_type}_app.html
```

## Step 7: Offer Follow-up

Suggest:
- "Run again to pick up any gaps?" (resume-safe)
- "Want to add reviews data?"
- "Adjust scoring thresholds?"
- "Export to a different format?"

## Key Optimizations

- **Discovery:** concurrency 10, sync `/v1/agent` endpoint (faster than async for <100 jobs)
- **Enrichment:** concurrency 20 via httpx to Nimble Search REST API
- **Social:** concurrency 15, `site:instagram.com` in query text (NOT `include_domains`)
- **Crawl:** concurrency 5 (heavier per-request), `nimble_url_extract` on up to 5 pages per site
- **Batch Sheets writes:** every 25 rows to minimize API calls while keeping Sheet live-updated
- **Sheet is canonical:** script reads Sheet to resume. No separate checkpoint file needed.

## Guardrails

- Smoke-test each API endpoint before full batch
- Estimate total API calls and print before starting
- Never filter out places during collection — flag borderline, store ALL
- Generate category-appropriate scoring (don't use coffee scoring for restaurants)
- Resume from Sheet state on rerun (skip already-completed place_ids per phase)
- Social search: use `site:instagram.com` in query, NOT `focus: social` + `include_domains`
- Confidence scoring: store evidence for auditability, retry low-confidence matches on rerun

## Additional References

These files are loaded by absolute path during script generation:

| File | Purpose |
|------|---------|
| `~/.agents/skills/nimble-place-finder/references/pipeline-template.md` | Discovery phase code template |
| `~/.agents/skills/nimble-place-finder/references/query-strategies.md` | Pre-built query lists per category |
| `~/.agents/skills/nimble-place-finder/references/scoring-patterns.md` | Category-specific scoring formulas |
| `references/enrichment-template.md` | Phases 2-4 code template (enrichment, social, crawl) |
| `references/social-verification.md` | Social discovery + confidence scoring guide |
| `references/xquik-twitter-signal-enrichment.md` | Optional X/Twitter signal enrichment from reviewed Xquik exports |
| `references/webapp-template.md` | Interactive map HTML template |
