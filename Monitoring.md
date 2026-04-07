# Monitoring & Alerts

## Notification Flow

```
Blog Engine Worker
       │
       ▼
/api/blog-notify (Cloudflare Pages Function)
       │
       ├── Gmail API → Email to admin
       └── Gmail API → SMS via carrier gateway
```

All notifications go through the site's `/api/blog-notify` endpoint, authenticated with `X-Cron-Secret`. The endpoint uses the admin's existing Google OAuth session to send via Gmail API.

## Notification Types

| Type | Trigger | Contains |
|------|---------|----------|
| `published` | Post successfully live | Title, URL |
| `error` | Pipeline error | Error message, run ID |
| `budget` | Monthly spend ≥ 80% | Percentage, current cost, limit |

### CI Failure Notifications

The GitHub Actions workflow sends a notification when any build step fails on `main`:

```yaml
- name: Notify on build failure
  if: failure() && github.event_name == 'push' && github.ref == 'refs/heads/main'
  run: |
    curl -sf -X POST "$SITE_URL/api/blog-notify" \
      -H "Content-Type: application/json" \
      -H "X-Cron-Secret: $CRON_SECRET" \
      -d '{"type":"error","title":"CI Build Failed","message":"Deploy blocked — html-validate failed on main."}'
```

## Health Monitoring

### Health Endpoint

```bash
curl https://blog-engine.your-subdomain.workers.dev/health
```

Returns:
```json
{
  "service": "blog-engine",
  "status": "healthy",
  "ts": "2026-04-07T15:37:40.587Z"
}
```

### Budget Status

```bash
curl https://blog-engine.your-subdomain.workers.dev/status \
  -H "X-Cron-Secret: YOUR_SECRET"
```

Returns:
```json
{
  "budget": {
    "allowed": true,
    "monthlyUsed": 0.32,
    "monthlyLimit": 50,
    "dailyUsed": 2,
    "dailyLimit": 4
  }
}
```

### Dry Run Test

Non-destructive pipeline test (no generation, no publish):

```bash
curl -X POST "https://blog-engine.your-subdomain.workers.dev/run?dry_run=true" \
  -H "Content-Type: application/json" \
  -H "X-Cron-Secret: YOUR_SECRET"
```

Returns stats showing how many threads would be discovered and filtered.

## Budget Alerts

| Threshold | Action |
|-----------|--------|
| < 80% | Normal operation |
| ≥ 80% | Email + SMS alert sent |
| ≥ 100% | Pipeline paused, alert sent |

Budget resets monthly (tracked by YYYY-MM key in D1).

Daily limits reset at UTC midnight.

## Run Log

Every pipeline execution is logged in the `run_log` table:

```bash
npx wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT run_id, trigger_type, posts_seen, posts_published, posts_failed, started_at FROM run_log ORDER BY id DESC LIMIT 10"
```

## Worker Logs

### Real-time Tail

```bash
npx wrangler tail blog-engine -c workers/blog-engine/wrangler.toml --format json
```

Then trigger a run in another terminal to see live output.

### Deployment History

```bash
npx wrangler deployments list -c workers/blog-engine/wrangler.toml
```

## CI Run Monitoring

```bash
# Recent CI runs
gh run list --limit 10

# Failed run details
gh run view <RUN_ID> --log-failed

# Watch a run in progress
gh run watch <RUN_ID>
```

## SMS Gateway Reference

Notifications include SMS via carrier email-to-text gateways:

| Carrier | Gateway |
|---------|---------|
| AT&T | `number@txt.att.net` |
| T-Mobile | `number@tmomail.net` |
| Verizon | `number@vtext.com` |
| Sprint | `number@messaging.sprintpcs.com` |

Configure via the `SMS_GATEWAY_TO` secret or the admin's KV settings.
