# Topic Classification

The blog engine classifies every Reddit thread into one of 12 PPC topic clusters. This determines the `articleSection` in JSON-LD and the visible cluster tag on the post.

## The 12 Clusters

| Cluster Key | Display Label | Keywords (sample) |
|------------|---------------|-------------------|
| `bidding` | Bidding & Smart Bidding | bid, tcpa, troas, target cpa, smart bidding, manual cpc, ecpc, maximize conversions, portfolio bid |
| `creative` | Ad Copy & Creative | rsa, responsive search, headline, ad copy, ad strength, pinning, sitelink, callout, image extension |
| `audiences` | Audiences & Targeting | audience, remarketing, retargeting, custom segment, in-market, affinity, customer match, broad match |
| `measurement` | Tracking & Measurement | conversion, tracking, ga4, analytics, attribution, gtag, enhanced conversion, consent mode, server-side |
| `automation` | Automation & Scripts | script, automation, rule, ai max, auto-apply, recommendation, optimization score, api |
| `policy` | Policy & Compliance | disapproved, policy, suspended, banned, trademark, appeal, violation, restricted |
| `shopping` | Shopping & PMax | shopping, merchant center, product feed, pmax, performance max, product listing, free listing |
| `video` | YouTube & Video | youtube, video, demand gen, discovery, bumper, trueview, video action, shorts |
| `local` | Local & Maps | local, google business, gmb, local campaign, location extension, call ad, store visit |
| `budget` | Budget & ROI | budget, spend, cost, cpc, cpm, cpa, roas, roi, overspend, daily budget, waste, affordable |
| `account-structure` | Account Structure | account structure, campaign structure, ad group, naming convention, skag, hagakure, consolidate |
| `general` | Google Ads Strategy | (fallback — no keywords, used when no other cluster scores above 0) |

## How Classification Works

The `classifyTopic()` function in `topics.ts`:

1. Combines the thread title and snippet into a single lowercase string
2. Iterates over all clusters (except `general`)
3. Counts how many keywords from each cluster appear in the text
4. The cluster with the highest count wins
5. If no cluster scores above 0, defaults to `general`

```typescript
export function classifyTopic(title: string, snippet: string): TopicCluster {
  const text = `${title} ${snippet}`.toLowerCase();
  let bestCluster: TopicCluster = 'general';
  let bestScore = 0;

  for (const [cluster, keywords] of Object.entries(TOPIC_KEYWORDS)) {
    if (cluster === 'general') continue;
    let score = 0;
    for (const kw of keywords) {
      if (text.includes(kw)) score++;
    }
    if (score > bestScore) {
      bestScore = score;
      bestCluster = cluster;
    }
  }

  return bestCluster;
}
```

## Adding a New Cluster

1. Add the cluster key to the `TopicCluster` type in `types.ts`:
   ```typescript
   export type TopicCluster = 'bidding' | 'creative' | ... | 'your-new-cluster';
   ```

2. Add keywords in `topics.ts`:
   ```typescript
   'your-new-cluster': [
     'keyword1', 'keyword2', 'keyword3',
   ],
   ```

3. Add the display label:
   ```typescript
   'your-new-cluster': 'Your Display Label',
   ```

4. Redeploy the worker:
   ```bash
   npx wrangler deploy -c workers/blog-engine/wrangler.toml
   ```

## Current Topic Distribution

Check the distribution of published posts across clusters:

```bash
npx wrangler d1 execute blog-tracker --remote -c workers/blog-engine/wrangler.toml \
  --command "SELECT topic_cluster, COUNT(*) as cnt FROM posts WHERE status = 'published' GROUP BY topic_cluster ORDER BY cnt DESC"
```

## SEO Impact

The cluster label appears in three places:

1. **`<meta property="article:section">`** — Tells Google the article's category
2. **`"articleSection"` in BlogPosting JSON-LD** — Structured data for topic
3. **Visible cluster tag** — `<span class="cluster-tag">Shopping & PMax</span>` on the page

This helps Google understand topical organization and can improve visibility in topic-based search features.
