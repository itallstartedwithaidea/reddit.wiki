# Deployment Guide

Step-by-step guide for deploying the blog engine and all required Cloudflare resources.

## Overview

The blog engine requires these Cloudflare resources:

| Resource | Binding | Purpose |
|----------|---------|---------|
| Worker | — | The blog engine itself |
| D1 Database | `DB` | Post tracking, budget, run logs |
| KV Namespace | `BLOG_DATA` | Blog manifest, cached data |
| R2 Bucket | `BLOG_ASSETS` | Asset storage (images, etc.) |
| Vectorize Index | `VECTORIZE` | Semantic deduplication |
| Workers AI | `AI` | Embedding generation for Vectorize |

## Step 1: Create D1 Database

```bash
npx wrangler d1 create blog-tracker
```

Copy the `database_id` from the output into `wrangler.toml`:

```toml
[[d1_databases]]
binding = "DB"
database_name = "blog-tracker"
database_id = "YOUR_DATABASE_ID"
```

Tables are created automatically on first run via `initDb()`.

## Step 2: Create KV Namespace

```bash
npx wrangler kv namespace create BLOG_DATA
```

Copy the `id` into `wrangler.toml`:

```toml
[[kv_namespaces]]
binding = "BLOG_DATA"
id = "YOUR_KV_ID"
```

## Step 3: Create R2 Bucket

```bash
npx wrangler r2 bucket create blog-assets
```

## Step 4: Create Vectorize Index

```bash
npx wrangler vectorize create blog-topics --dimensions=768 --metric=cosine
```

The index uses `@cf/baai/bge-base-en-v1.5` embeddings (768 dimensions) via Workers AI.

## Step 5: Set Secrets

```bash
npx wrangler secret put ANTHROPIC_API_KEY -c workers/blog-engine/wrangler.toml
npx wrangler secret put SEARCHAPI_KEY -c workers/blog-engine/wrangler.toml
npx wrangler secret put GITHUB_TOKEN -c workers/blog-engine/wrangler.toml
npx wrangler secret put CRON_SECRET -c workers/blog-engine/wrangler.toml
```

See [Configuration Guide](Configuration#cron_secret-synchronization) for syncing `CRON_SECRET` across all services.

## Step 6: Deploy the Worker

```bash
npx wrangler deploy -c workers/blog-engine/wrangler.toml
```

Expected output:
```
Uploaded blog-engine (3.49 sec)
Deployed blog-engine triggers (1.94 sec)
  https://blog-engine.your-subdomain.workers.dev
  schedule: 0 11 * * *
  schedule: 0 23 * * *
```

## Step 7: Verify

### Health Check
```bash
curl https://blog-engine.your-subdomain.workers.dev/health
# {"service":"blog-engine","status":"healthy","ts":"2026-04-07T..."}
```

### Budget Status
```bash
curl https://blog-engine.your-subdomain.workers.dev/status \
  -H "X-Cron-Secret: YOUR_SECRET"
# {"budget":{"allowed":true,"dailyUsed":0,"dailyLimit":4,...}}
```

### Dry Run
```bash
curl -X POST "https://blog-engine.your-subdomain.workers.dev/run?dry_run=true" \
  -H "Content-Type: application/json" \
  -H "X-Cron-Secret: YOUR_SECRET"
# {"dryRun":true,"stats":{"postsSeen":20,"postsFiltered":1,...}}
```

## CI/CD Pipeline Setup

The blog engine commits HTML to GitHub. The CI pipeline (GitHub Actions) validates and deploys:

### GitHub Secrets Required

| Secret | Purpose |
|--------|---------|
| `CLOUDFLARE_API_TOKEN` | Cloudflare Pages deployment via wrangler |
| `CRON_SECRET` | CI failure notification to `/api/blog-notify` |

Set them:
```bash
gh secret set CLOUDFLARE_API_TOKEN
gh secret set CRON_SECRET
```

### CI Workflow (`.github/workflows/ci.yml`)

The workflow runs on every push to `main`:

1. `npm ci` — Install dependencies
2. `npm audit` — Security check
3. `npm test` — Run test suite
4. `html-validate` — Validate all HTML files
5. `lychee` — Check all links
6. `wrangler pages deploy` — Deploy to Cloudflare Pages

If any build step fails, a notification is sent identifying which step failed.

### Important: Workers vs Pages Deployment

| What | How | When |
|------|-----|------|
| **Cloudflare Pages** (static site) | CI pipeline (`wrangler pages deploy`) | Every push to `main` |
| **Blog engine Worker** | Manual (`wrangler deploy -c workers/blog-engine/wrangler.toml`) | After modifying worker source code |

CI does NOT deploy Workers. After changing any file in `workers/blog-engine/src/`, you must run:
```bash
npx wrangler deploy -c workers/blog-engine/wrangler.toml
```

## Updating the Worker

After code changes:

```bash
# Deploy
npx wrangler deploy -c workers/blog-engine/wrangler.toml

# Verify deployment
npx wrangler deployments list -c workers/blog-engine/wrangler.toml
```

The latest deployment should show `Source: Unknown (deployment)` (not `Secret Change`).
