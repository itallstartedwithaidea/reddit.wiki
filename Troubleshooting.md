# Troubleshooting

> **Updated April 7, 2026** — Added html-validate `<30` bug, validate.ts deployment gap, CI secrets sync issue.

## Known Bugs (Fixed)

### BUG: html-validate fails on AI-generated `<30` in prose text (April 7, 2026)

**Root cause:** Claude generates text like `<30 monthly conversions` where `<30` is parsed by `html-validate` as an HTML tag opening, causing `parser-error`. This blocked all 4 blog post deployments on April 6-7.

**Symptoms:** CI passes tests but fails at the `html-validate` step with:
```
305:65  error  failed to tokenize "</li>\n<li>...", expected attribute, ">" or "/>"  parser-error
```

**Impact:** Blog engine commits posts to GitHub, but CI fails and Cloudflare Pages never deploys. All posts return 404.

**Fix (3-layer defense):**

1. **Prompt hardening** — Added explicit instructions to Claude:
   ```
   IMPORTANT HTML RULES:
   - Use &lt; and &gt; instead of < and > in prose text
   - Use &amp; instead of bare & in text
   - All HTML tags must be properly closed
   ```

2. **Post-process sanitizer** in `generate.ts`:
   ```typescript
   function sanitizeBodyHtml(html: string): string {
     return html
       .replace(/<(\d)/g, '&lt;$1')
       .replace(/<(=\s)/g, '&lt;$1');
   }
   ```

3. **Pre-publish validation** in `validate.ts`:
   ```typescript
   const badAngleBrackets = stripped.match(/<\d|<=\s/g);
   if (badAngleBrackets) {
     errors.push(`Unescaped "<" in text content...`);
   }
   ```

**Prevention:** The sanitizer in Layer 2 auto-fixes the pattern even if Claude ignores the prompt instruction. The validator in Layer 3 rejects the article if both fail. CI's `html-validate` is the final gate.

---

### BUG: validate.ts structural checks never deployed to worker (April 6-7, 2026)

**Root cause:** The `validateHtmlStructure()` and `validateHtmlStructureWarnings()` functions were added to `validate.ts` and committed to GitHub on April 6, but the blog-engine worker was not redeployed with the new code. The last code deployment was at 01:51 UTC, but the validate.ts changes were committed at ~20:44 UTC. Only a secret change (not a code redeploy) happened afterward.

**Symptoms:** The blog engine publishes HTML that the validate.ts checks _should_ catch, but doesn't — because the deployed worker is running old code without those checks.

**Fix:** Manually redeploy the worker after code changes:
```bash
npx wrangler deploy -c workers/blog-engine/wrangler.toml
```

**Prevention:** Always run `wrangler deploy` after modifying worker source code. CI deploys the static site (Cloudflare Pages) but does NOT redeploy Workers. Worker deployments are separate.

---

### BUG: CI pipeline blocked for 2+ days by unescaped `<` in manual blog post

**Root cause:** In `blog/articles/16-miniagent-linkedin-post.html`, the text `<200 unique texts` contained an unescaped `<` that `html-validate` parsed as a tag.

**Fix:** Escaped to `&lt;200 unique texts`. Also added the structural validation in `validate.ts` and `sanitizeBodyHtml()` in `generate.ts` to prevent this class of error in automated posts.

---

### BUG: CI deploy fails — "Project not found" (April 6, 2026)

**Root cause:** The `wrangler pages deploy` command used `--project-name=googleadsagent-site` but the actual Cloudflare Pages project is named `googleadsagent`.

**Fix:** Updated both `ci.yml` and `package.json` deploy scripts:
```bash
npx wrangler pages deploy . --project-name=googleadsagent
```

**Discovery:** Run `npx wrangler pages project list` to find the correct project name.

---

### BUG: CI deploy fails — CLOUDFLARE_API_TOKEN not set as GitHub secret

**Root cause:** The `CLOUDFLARE_API_TOKEN` existed in the local `.env` file but was never configured as a GitHub Actions secret.

**Fix:**
```bash
gh secret set CLOUDFLARE_API_TOKEN < .env  # or paste the token
```

---

### BUG: CRON_SECRET mismatch across GitHub, Pages, and Workers (April 6, 2026)

**Root cause:** The `CRON_SECRET` was set independently in each location (GitHub Actions, Cloudflare Pages, blog-engine worker, cron-scheduler worker) with potentially different values. Secrets set via `wrangler secret put` cannot be read back.

**Fix:** Generated a single new secret and set it everywhere:
```bash
NEW_SECRET=$(openssl rand -hex 32)
gh secret set CRON_SECRET --body "$NEW_SECRET"
echo "$NEW_SECRET" | npx wrangler pages secret put CRON_SECRET --project-name=googleadsagent
echo "$NEW_SECRET" | npx wrangler secret put CRON_SECRET -c workers/blog-engine/wrangler.toml
echo "$NEW_SECRET" | npx wrangler secret put CRON_SECRET -c workers/cron-scheduler/wrangler.toml
```

---

### BUG: initDb crashes with "incomplete input: SQLITE_ERROR"

**Root cause:** D1's `db.exec()` fails when bundled TypeScript passes multi-statement SQL.

**Fix:** Split into three separate `db.prepare().run()` calls — one per table.

---

### BUG: SearchAPI key mismatch — "Invalid API key"

**Root cause:** Stale `SEARCHAPI_KEY` copied from Pages to the blog-engine worker.

**Fix:** Retrieved the working key from `buddy-agent` and set it on both the worker and Pages project.

---

### BUG: Notifications using Resend (not configured)

**Root cause:** Original `notify.ts` used Resend API, but the platform uses Gmail API via Google OAuth.

**Fix:** Rewrote to call `/api/blog-notify` which uses existing Gmail connection.

---

## Common Issues

### Posts returning 404 after publish

**Cause:** CI pipeline failed (usually `html-validate`) or Cloudflare Pages hasn't deployed yet.

**Solution:**

1. Check CI status: `gh run list --limit 5`
2. If CI failed, check which step: `gh run view <RUN_ID> --log-failed`
3. Common failures: unescaped `<` in generated HTML (see Bug #1 above)
4. The engine's verification step retries 5 times over ~3 minutes
5. If all retries fail, the post is marked `failed` and you get an error email

### Budget cap reached

**Cause:** Daily (4/day) or monthly ($50) limit hit.

**Solution:**
```bash
curl "https://blog-engine.john-fae.workers.dev/status" \
  -H "X-Cron-Secret: YOUR_SECRET"
```

Reset daily count (start of next UTC day) or monthly spend:
```sql
UPDATE budget SET total_cost_usd = 0 WHERE month = '2026-04'
```

### Email/SMS not arriving

**Cause:** Gmail OAuth token expired or `CRON_SECRET` mismatch.

**Solution:**
```bash
curl -X POST "https://googleadsagent.ai/api/blog-notify" \
  -H "X-Cron-Secret: YOUR_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"type":"published","title":"Test Notification","url":"https://googleadsagent.ai/blog/test"}'
```

### Worker not running latest code

**Cause:** Code was committed and pushed to GitHub, but the Worker was not redeployed. CI only deploys Pages, not Workers.

**Solution:**
```bash
npx wrangler deploy -c workers/blog-engine/wrangler.toml
```

Verify:
```bash
npx wrangler deployments list -c workers/blog-engine/wrangler.toml
```

### Posts stuck in "generating" status

**Cause:** Worker crashed or timed out during generation.

**Solution:** The engine automatically resets stale "generating" posts (older than 2 hours) to "queued" on each run.

## Useful D1 Queries

```bash
# All published posts
wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT title, slug, published_at FROM posts WHERE status = 'published' ORDER BY published_at DESC"

# Failed posts with errors
wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT reddit_id, title, error_message FROM posts WHERE status = 'failed'"

# Monthly spend
wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT * FROM budget ORDER BY month DESC LIMIT 3"

# Recent runs
wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT run_id, trigger_type, posts_seen, posts_published, posts_failed, error FROM run_log ORDER BY id DESC LIMIT 10"

# Topic distribution
wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT topic_cluster, COUNT(*) as cnt FROM posts WHERE status = 'published' GROUP BY topic_cluster ORDER BY cnt DESC"
```
