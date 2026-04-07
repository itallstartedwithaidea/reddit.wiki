# FAQ

## General

### How much does this cost to run?

~$15-25/month at the default settings (4 posts/day):
- Cloudflare Workers paid plan: $5/month
- Claude API: ~$0.08/article × 120 articles = ~$10/month
- SearchAPI: Free tier (100 queries/month, 3 per run)

### How many posts does it generate per day?

Default: up to 4 per day (2 per run, 2 runs). Configurable via `MAX_POSTS_PER_RUN` and `MAX_DAILY_GENERATIONS`.

### What subreddits does it monitor?

Primarily r/PPC and r/googleads. The search queries in `ingest.ts` target Google Ads related discussions.

### Does it post duplicate content?

No. Three layers prevent duplicates:
1. **D1 unique constraint** on `reddit_id` — same Reddit thread is never processed twice
2. **D1 unique constraint** on `slug` — same URL slug is never reused
3. **Vectorize cosine similarity** (0.85 threshold) — semantically similar topics are filtered out

### What AI model does it use?

Claude Sonnet (`claude-sonnet-4-20250514`) via the Anthropic API with 8,000 max output tokens.

## Content & SEO

### Is this considered spam by Google?

No. Each article is:
- 1,500-3,000 words of unique expert analysis
- Sourced from a real community discussion (with attribution)
- Includes transparent AI disclosure
- Authored by a real person with verifiable credentials
- Schema-validated with BlogPosting + QAPage structured data
- Deduplicated semantically (not just by URL)

See [SEO Best Practices](SEO-Best-Practices) for the full E-E-A-T implementation.

### How does this survive core updates?

The engine was designed in response to Google's March 2026 core update. Key principles:
- Every page provides unique value (not templated filler)
- Real expertise signals (author, credentials, benchmarks)
- Source transparency (Reddit permalink + AI disclosure)
- Semantic deduplication prevents thin content accumulation
- See [Article 17: How We Responded to Google's March 2026 Core Update](https://googleadsagent.ai/blog/articles/17-how-we-responded-to-googles-march-2026-core-update-a-case-study-in-doing-it-right)

### Can I customize the writing style?

Yes. Edit the prompt in `generate.ts` → `buildPrompt()`. The prompt defines the author voice, content requirements, formatting rules, and HTML structure.

### How are topics classified?

Keyword matching across 12 PPC clusters (bidding, creative, audiences, etc.). See [Topic Classification](Topic-Classification) for the full list.

## Operations

### How do I trigger a manual run?

```bash
# Dry run (safe, no generation)
curl -X POST "https://blog-engine.your-subdomain.workers.dev/run?dry_run=true" \
  -H "X-Cron-Secret: YOUR_SECRET"

# Full run
curl -X POST "https://blog-engine.your-subdomain.workers.dev/run" \
  -H "Content-Type: application/json" \
  -H "X-Cron-Secret: YOUR_SECRET"
```

### Why aren't my posts going live?

Most common causes:
1. **CI failing** — Check `gh run list --limit 5`. Usually `html-validate` catching unescaped characters.
2. **Budget reached** — Check `/status` endpoint. Daily resets at UTC midnight.
3. **Worker not redeployed** — CI deploys Pages, not Workers. Run `wrangler deploy` after code changes.
4. **Secrets mismatch** — `CRON_SECRET` must be identical across all 4 locations.

See [Troubleshooting](Troubleshooting) for detailed fixes.

### How do I check if the engine ran today?

```bash
# Budget endpoint shows daily usage
curl https://blog-engine.your-subdomain.workers.dev/status \
  -H "X-Cron-Secret: YOUR_SECRET"

# Check GitHub for automated commits
gh api repos/OWNER/REPO/commits --jq '.[0:5] | .[] | "\(.commit.author.date) \(.commit.message | split("\n")[0])"'

# Check CI runs
gh run list --limit 5
```

### How do I reset the daily/monthly budget?

Daily count resets automatically at UTC midnight. To manually reset monthly spend:

```bash
npx wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "UPDATE budget SET total_cost_usd = 0 WHERE month = '2026-04'"
```

### Where are the blog posts stored?

Published HTML files live in `blog/reddit/` in the GitHub repository. They're deployed to Cloudflare Pages and served at `https://googleadsagent.ai/blog/reddit/{slug}`.

Post metadata is tracked in the D1 `posts` table.

### How do I add a new search query for discovery?

Edit the `SEARCH_QUERIES` array in `src/ingest.ts`. Each run picks 3 random queries from the pool.

### Can I run this for a different niche?

Yes. You'd need to:
1. Update search queries in `ingest.ts` for your niche's subreddits
2. Update topic clusters in `topics.ts` for your domain
3. Modify the Claude prompt in `generate.ts` for your author voice and expertise
4. Update the HTML template in `template.ts` for your site's design
5. Update `SITE_URL` and `GITHUB_REPO` in `wrangler.toml`
