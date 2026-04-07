# Architecture Deep Dive

> **Updated April 7, 2026** — Added 3-layer HTML sanitization defense, CI pipeline integration details.

## Pipeline Flow

The blog engine is a single Cloudflare Worker that runs a sequential pipeline on each cron trigger:

```
┌─────────────┐
│ 1. DISCOVER  │ SearchAPI SERP queries for Reddit PPC threads
└──────┬──────┘
       ▼
┌─────────────┐
│ 2. FILTER    │ Blocklist, min engagement, removed/deleted check
└──────┬──────┘
       ▼
┌─────────────┐
│ 3. DEDUPE    │ D1 unique constraint + Vectorize cosine similarity
└──────┬──────┘
       ▼
┌─────────────┐
│ 4. CLASSIFY  │ 12-cluster topic classification by keyword matching
└──────┬──────┘
       ▼
┌──────────────┐
│ 5. GENERATE   │ Claude API → body HTML (1,500-3,000 words)
└──────┬───────┘
       ▼
┌──────────────┐
│ 5b. SANITIZE  │ sanitizeBodyHtml() escapes <digit patterns (NEW)
└──────┬───────┘
       ▼
┌──────────────┐
│ 6. RENDER     │ template.ts → full HTML document with JSON-LD
└──────┬───────┘
       ▼
┌──────────────┐
│ 7. VALIDATE   │ 10+ semantic checks + structural HTML checks
└──────┬───────┘
       ▼
┌──────────────┐
│ 8. PUBLISH    │ GitHub API commit → triggers CI pipeline
└──────┬───────┘
       ▼
┌──────────────┐
│ 9. CI GATE    │ html-validate + lychee link check + deploy
└──────┬───────┘
       ▼
┌──────────────┐
│ 10. VERIFY    │ GET live URL, 5 retries, confirm 200 + content
└──────┬───────┘
       ▼
┌──────────────┐
│ 11. NOTIFY    │ Email (Gmail API) + SMS (AT&T gateway) + IndexNow
└──────────────┘
```

## 3-Layer HTML Sanitization Defense

AI-generated body content can contain patterns like `<30 conversions` that break `html-validate` in CI. Three layers prevent this:

| Layer | Where | What It Does |
|-------|-------|-------------|
| **Prompt instruction** | `generate.ts` buildPrompt() | Tells Claude to use `&lt;` and `&amp;` in prose text |
| **Post-process sanitizer** | `generate.ts` sanitizeBodyHtml() | Regex-escapes `<digit` and `<=` patterns in the raw body HTML |
| **Pre-publish validation** | `validate.ts` validateHtmlStructure() | Rejects the article if any unescaped `<digit`, `&` in attributes, unclosed meta tags, or duplicate IDs are found |

If all three layers fail, the CI pipeline's `html-validate` step catches it and blocks deployment. The CI failure notification alerts the admin.

```
Claude output: "accounts with <30 monthly conversions"
                        │
          Layer 1: Prompt says use &lt;  →  may or may not comply
                        │
          Layer 2: sanitizeBodyHtml()   →  "<30" becomes "&lt;30"  ✓
                        │
          Layer 3: validateHtmlStructure() →  would reject if still present
                        │
          Layer 4: CI html-validate     →  final gate before deploy
```

## CI Pipeline Integration

The blog engine publishes to GitHub, which triggers the CI pipeline (`.github/workflows/ci.yml`):

1. **npm audit** — Checks for dependency vulnerabilities
2. **npm test** — Runs 163 tests across 12 test files
3. **html-validate** — Validates all `*.html` files (excludes `node_modules`, `_deploy`)
4. **lychee link check** — Checks all internal and external links
5. **Cloudflare Pages deploy** — `wrangler pages deploy` to production

If any step fails, a notification is sent to `/api/blog-notify` identifying which step failed. The blog post is committed to GitHub but won't reach production until the issue is fixed.

Key CI configuration:
- `html-validate`: `find . -path '*/node_modules' -prune -o -path './_deploy' -prune -o -name '*.html' -print`
- `lychee`: `--root-dir . --exclude-path _deploy --exclude-path node_modules --exclude-path workers`
- `.lycheeignore`: Patterns for social media (bot-blocked), Google consoles (auth-gated), template placeholders, own-site URLs (pre-deploy chicken-and-egg)

## Module Responsibilities

### index.ts — Pipeline Orchestrator

- Handles `scheduled()` (cron) and `fetch()` (HTTP) events
- Exposes `/health`, `/run`, and `/status` endpoints
- Runs the full pipeline in sequence with budget checks
- Manages the run log (start/finish/stats)
- Catches fatal errors and sends error notifications

### ingest.ts — Thread Discovery

- Builds SearchAPI queries: `site:reddit.com/r/PPC "google ads"` etc.
- Picks 3 random queries from a pool of 10 per run (variety)
- Deduplicates by Reddit post ID before returning
- Handles 429 rate limits gracefully

### gates.ts — Quality Filters

Two layers of filtering:

1. **Rule-based**: Title/snippet length, blocklist, removed/deleted detection, D1 existence check
2. **Semantic**: Vectorize cosine similarity against all published posts (threshold: 0.85)

### topics.ts — Classification

Keyword-based scoring across 12 PPC clusters. Each cluster has 10-15 keywords. The cluster with the highest keyword match count wins. See [Topic Classification](Topic-Classification).

### generate.ts — Article Generation

- Builds a detailed prompt with thread context, topic cluster, and HTML escaping rules
- Calls Claude (`claude-sonnet-4-20250514`) with 8,000 max tokens
- Parses the response for body HTML and a `<!--META:{...}-->` JSON block
- **Post-processes via `sanitizeBodyHtml()`** to escape `<digit` and `<=` patterns
- Finds related posts via Vectorize similarity

### template.ts — HTML Rendering

- Receives article data and renders a complete HTML document
- Includes 3 JSON-LD blocks (BlogPosting, QAPage, BreadcrumbList)
- Full OG/Twitter meta tags, GTM tracking, author byline
- `escapeHtml()` and `escapeAttr()` for all dynamic metadata fields
- Matches the exact CSS, fonts, and layout of googleadsagent.ai

### validate.ts — Quality Gate

Two categories of checks:

**Semantic checks** (block publish):
- JSON-LD valid JSON
- GTM tracking present
- Reddit source URL present
- AI disclosure present
- Canonical URL format
- OG/Twitter image tags
- Word count (min 800, warn >5000)
- Slug validity

**Structural HTML checks** (block publish):
- Unescaped `<` followed by digits in text content
- Unescaped `&` in attribute values
- Unclosed `<meta>` tags
- Duplicate `id` attributes
- Stray `</script>` tags (warning)
- Excessively long lines in body (warning)

### publish.ts — GitHub + Deploy Verification

- Uses GitHub Contents API to create/update files in `blog/reddit/`
- Waits for Cloudflare Pages deploy (CI must pass first)
- Retries 5 times with increasing delays
- Uses GET (not HEAD) with `Cache-Control: no-cache` to bypass CDN cache

### notify.ts — Notifications + IndexNow

- Calls `/api/blog-notify` on the Pages site (authenticated via `CRON_SECRET`)
- The Pages endpoint sends email via Gmail API using the admin's Google OAuth session
- Sends SMS via AT&T email-to-text gateway (`number@txt.att.net`)
- No third-party email service (Resend, SendGrid, etc.) required
- Calls `/api/indexnow` for search engine notification (Bing, DuckDuckGo, Yandex, Naver, Seznam)

### budget.ts — Cost Management

- Checks daily generation count (default: 4/day) and monthly USD spend (default: $50/month)
- Sends budget alert at 80% monthly spend
- Pauses pipeline at 100%
- Estimated cost per article: ~$0.08 (Claude Sonnet)

## Data Model

### posts table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Auto-increment primary key |
| reddit_id | TEXT (UNIQUE) | Reddit post ID — prevents duplicates |
| reddit_url | TEXT | Full Reddit permalink |
| subreddit | TEXT | Source subreddit (PPC, googleads, etc.) |
| title | TEXT | Thread title (used as article title) |
| slug | TEXT (UNIQUE) | URL slug for the published post |
| status | TEXT | Pipeline state: queued → generating → draft_ready → published / failed / skipped |
| topic_cluster | TEXT | Classified PPC topic |
| word_count | INTEGER | Article word count |
| published_url | TEXT | Live URL after publish |
| generation_cost_usd | REAL | Estimated Claude API cost |
| published_at | TEXT | ISO timestamp of publish |
| error_message | TEXT | Error details (if failed) |

### budget table

| Column | Type | Description |
|--------|------|-------------|
| month | TEXT (UNIQUE) | YYYY-MM format |
| posts_generated | INTEGER | Count for the month |
| total_cost_usd | REAL | Running total |

### run_log table

| Column | Type | Description |
|--------|------|-------------|
| run_id | TEXT | Unique run identifier |
| trigger_type | TEXT | cron / manual / manual-dry |
| started_at | TEXT | ISO timestamp |
| finished_at | TEXT | ISO timestamp |
| posts_seen | INTEGER | Threads discovered |
| posts_filtered | INTEGER | Threads filtered out |
| posts_generated | INTEGER | Articles generated |
| posts_published | INTEGER | Successfully published |
| posts_failed | INTEGER | Failed generation or publish |
| error | TEXT | Fatal error message (if any) |
