# Configuration Guide

All configuration is managed through `wrangler.toml` environment variables and Cloudflare secrets.

## wrangler.toml Settings

```toml
name = "blog-engine"
main = "src/index.ts"
compatibility_date = "2025-12-01"
compatibility_flags = ["nodejs_compat"]

[triggers]
crons = ["0 11 * * *", "0 23 * * *"]  # 7 AM ET + 7 PM ET

[ai]
binding = "AI"

[[kv_namespaces]]
binding = "BLOG_DATA"
id = "your-kv-namespace-id"

[[r2_buckets]]
binding = "BLOG_ASSETS"
bucket_name = "blog-assets"

[[d1_databases]]
binding = "DB"
database_name = "blog-tracker"
database_id = "your-d1-database-id"

[[vectorize]]
binding = "VECTORIZE"
index_name = "blog-topics"

[vars]
ENVIRONMENT = "production"
MAX_POSTS_PER_RUN = "2"
MAX_DAILY_GENERATIONS = "4"
MAX_MONTHLY_USD = "50"
SITE_URL = "https://googleadsagent.ai"
GITHUB_REPO = "itallstartedwithaidea/googleadsagent-site"
GITHUB_BRANCH = "main"
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ENVIRONMENT` | `"production"` | Runtime environment label |
| `MAX_POSTS_PER_RUN` | `"2"` | Maximum articles to generate per cron/manual run |
| `MAX_DAILY_GENERATIONS` | `"4"` | Hard cap on articles per UTC day |
| `MAX_MONTHLY_USD` | `"50"` | Monthly budget cap (pauses pipeline when reached) |
| `SITE_URL` | — | Your site's canonical URL (used for verification and notifications) |
| `GITHUB_REPO` | — | GitHub repo in `owner/name` format (where blog HTML is committed) |
| `GITHUB_BRANCH` | `"main"` | Branch to commit to |

## Secrets

Set via `wrangler secret put <NAME> -c workers/blog-engine/wrangler.toml`:

| Secret | Required | Description |
|--------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Claude API key for article generation |
| `SEARCHAPI_KEY` | Yes | SearchAPI.io key for Reddit thread discovery |
| `GITHUB_TOKEN` | Yes | GitHub Personal Access Token with `repo` scope |
| `CRON_SECRET` | Yes | Shared secret for worker-to-worker auth and notifications |
| `RESEND_API_KEY` | No | Not used (notifications go through Gmail API) |
| `EMAIL_TO` | No | Admin email for notifications (sent via Gmail) |
| `SMS_GATEWAY_TO` | No | SMS gateway address (e.g., `number@txt.att.net`) |

### CRON_SECRET Synchronization

The `CRON_SECRET` must be identical across four locations:

1. **Blog-engine worker** — Validates incoming `/run` and `/status` requests
2. **Cron-scheduler worker** — Sends the secret when triggering runs
3. **Cloudflare Pages** — The `/api/blog-notify` endpoint validates it
4. **GitHub Actions** — CI failure notification sends it to `/api/blog-notify`

To reset and sync:
```bash
NEW_SECRET=$(openssl rand -hex 32)
echo "$NEW_SECRET" | npx wrangler secret put CRON_SECRET -c workers/blog-engine/wrangler.toml
echo "$NEW_SECRET" | npx wrangler secret put CRON_SECRET -c workers/cron-scheduler/wrangler.toml
echo "$NEW_SECRET" | npx wrangler pages secret put CRON_SECRET --project-name=googleadsagent
gh secret set CRON_SECRET --body "$NEW_SECRET"
```

## Cron Schedule

Two runs per day:

| Cron Expression | UTC Time | US Eastern |
|----------------|----------|------------|
| `0 11 * * *` | 11:00 AM | 7:00 AM ET |
| `0 23 * * *` | 11:00 PM | 7:00 PM ET |

Each run generates up to `MAX_POSTS_PER_RUN` (default 2) articles, subject to the daily cap.

## Budget Tuning

| Scenario | MAX_POSTS_PER_RUN | MAX_DAILY_GENERATIONS | MAX_MONTHLY_USD | Est. Monthly Cost |
|----------|------------------|-----------------------|-----------------|-------------------|
| Conservative | 1 | 2 | 20 | ~$5 |
| Default | 2 | 4 | 50 | ~$10-15 |
| Aggressive | 3 | 6 | 100 | ~$20-30 |

Cost per article: ~$0.08 (Claude Sonnet input + output tokens).
SearchAPI: Free tier covers 100 queries/month (each run uses 3 queries).
