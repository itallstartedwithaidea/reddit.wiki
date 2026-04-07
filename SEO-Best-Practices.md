# SEO Best Practices

> **Updated April 7, 2026** — Added CI integration details, expanded core update section, added blog content inventory.

This engine was designed after responding to Google's March 2026 core update and spam update. Every SEO decision is informed by real data from managing 2.8M programmatic pages and 39.8K impressions in 3 months.

## Structured Data

Every article includes three JSON-LD blocks:

### 1. BlogPosting

```json
{
  "@type": "BlogPosting",
  "headline": "Article title",
  "author": {
    "@type": "Person",
    "name": "John Williams",
    "jobTitle": "Senior Paid Media Specialist",
    "sameAs": [
      "https://github.com/itallstartedwithaidea",
      "https://twitter.com/_johnmwilliams",
      "https://itallstartedwithaidea.substack.com"
    ]
  },
  "datePublished": "2026-04-07",
  "dateModified": "2026-04-07",
  "publisher": {
    "@type": "Organization",
    "name": "googleadsagent.ai",
    "url": "https://googleadsagent.ai"
  },
  "mainEntityOfPage": "canonical URL",
  "description": "SEO meta description",
  "keywords": ["relevant", "keywords"],
  "articleSection": "Topic Cluster Name"
}
```

### 2. QAPage

Targets Google's People Also Ask and featured snippets:

```json
{
  "@type": "QAPage",
  "mainEntity": {
    "@type": "Question",
    "name": "The Reddit question",
    "text": "Meta description",
    "answerCount": 1,
    "dateCreated": "2026-04-07",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "Meta description",
      "dateCreated": "2026-04-07",
      "author": {
        "@type": "Person",
        "name": "John Williams",
        "url": "https://googleadsagent.ai"
      }
    }
  }
}
```

### 3. BreadcrumbList

```json
{
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "position": 1, "name": "Home", "item": "https://googleadsagent.ai/" },
    { "position": 2, "name": "Blog", "item": "https://googleadsagent.ai/blog/" },
    { "position": 3, "name": "Community Q&A", "item": "https://googleadsagent.ai/blog/#community-qa" },
    { "position": 4, "name": "Article Title" }
  ]
}
```

## E-E-A-T Signals

Google's Experience, Expertise, Authoritativeness, and Trustworthiness signals built into every post:

| Signal | Implementation | Where |
|--------|---------------|-------|
| **Experience** | Author bio references $350M+ managed spend, 15+ years | Hero section, Person schema, footer |
| **Expertise** | Content includes specific benchmarks, CPC ranges, strategy frameworks from real campaigns | Body content (Claude prompt requires this) |
| **Authoritativeness** | `sameAs` links to GitHub, Twitter, Substack; `Person` entity with `jobTitle`; `Organization` publisher | JSON-LD BlogPosting schema |
| **Trustworthiness** | AI disclosure visible on every page; Reddit source attribution with permalink; no fabricated quotes | AI Disclosure div, source line in hero |

### Author Entity Consistency

The same author entity appears across:
- Blog engine generated posts (template.ts)
- Manual blog articles
- Service landing pages (E-E-A-T credentials)
- Ecommerce landing pages
- `llms.txt` (LLM-readable entity definitions)
- Course content

This consistency reinforces the entity graph for Google's Knowledge Graph and E-E-A-T evaluation.

### AI Disclosure

Every automated post includes a visible disclosure:

> **AI Disclosure:** This article was generated with AI assistance based on a community discussion on Reddit r/PPC. Expert analysis and practitioner perspective by John Williams, Senior Paid Media Specialist with $350M+ in managed Google Ads spend. AI was used to draft and structure the content; all strategic recommendations reflect real campaign experience.

This is positioned after the article body, before the footer, and is always visible (not collapsed or hidden).

## URL Structure

- Canonical URLs use no `.html` extension: `/blog/reddit/your-slug`
- Cloudflare Pages serves `.html` files at extensionless URLs automatically
- Slugs are lowercase, hyphenated, max 80 characters
- URL pattern: `https://googleadsagent.ai/blog/reddit/{slug}`
- Validation rejects slugs shorter than 5 characters

## IndexNow

After each publish, the engine calls the site's `/api/indexnow` endpoint which notifies:

- api.indexnow.org (Bing, DuckDuckGo)
- yandex.com
- search.naver.com
- search.seznam.cz

Posts typically appear in Bing within 1-4 hours. Google does not support IndexNow but discovers content via sitemap.

## Dynamic Sitemap

The engine includes a dynamic sitemap endpoint (`/api/blog-sitemap`) that:

- Lists all static blog URLs (articles, tutorials, guides)
- Includes all published Reddit Q&A posts from D1/KV
- Uses proper `lastmod`, `changefreq`, and `priority` values

Register it in your `sitemap.xml` index:

```xml
<sitemap>
  <loc>https://googleadsagent.ai/api/blog-sitemap</loc>
</sitemap>
```

## Content Quality Rules (March 2026 Core Update Lessons)

These rules are direct responses to patterns Google's March 2026 core update and spam update targeted:

### What We Changed After the Update

1. **Stripped programmatic filler:** Removed templated content that added no unique value. Every article is 1,500-3,000 words of unique expert analysis generated per-thread.
2. **QAPage not FAQPage:** Single authoritative Q&A per post (correct schema for the content type). FAQPage is for multiple Q&A pairs on one page.
3. **Real benchmarks:** CPC ranges, conversion rates, ROAS targets from real campaigns — not generic advice. The Claude prompt explicitly requires specific numbers.
4. **Source transparency:** Reddit permalink + AI disclosure on every post. No ambiguity about content origin.
5. **Semantic dedup:** Vectorize prevents thin duplicate content across posts (0.85 cosine similarity threshold). Two posts about "Performance Max" won't cover the same angle.
6. **Unique per page:** Every article answers a different question with different data. Topic classification across 12 clusters ensures variety.

### What the Core Update Targeted (Our Observations)

From [Article 17: How We Responded to Google's March 2026 Core Update](https://googleadsagent.ai/blog/articles/17-how-we-responded-to-googles-march-2026-core-update-a-case-study-in-doing-it-right):

- **Programmatic pages with thin content** — Our site had 2.8M service pages. Pages with minimal unique value per city/service combination were at risk.
- **AI-generated content without editorial oversight** — Mass-produced AI content without human expertise signals.
- **Template-heavy patterns** — Same structure, different keyword insertion.

### How the Blog Engine Addresses Each Risk

| Core Update Target | Blog Engine Mitigation |
|-------------------|----------------------|
| Thin content | 1,500-3,000 word minimum with word count validation |
| AI without expertise | Real author (John Williams), real credentials ($350M+), AI disclosure |
| Template repetition | Each article generated independently from a unique Reddit thread |
| Duplicate topics | Vectorize cosine similarity (0.85 threshold) blocks near-duplicates |
| Missing structured data | 3 JSON-LD blocks per page, validated before publish |
| No source attribution | Reddit permalink always present, validated before publish |

## HTML Validation in CI

The CI pipeline runs `html-validate` on every HTML file before deployment. This catches:

- Unescaped `<` and `&` characters in text
- Unclosed or malformed tags
- Missing doctypes
- Invalid attribute values

The blog engine has 3 layers of defense to prevent its generated content from failing this check (see [Architecture](Architecture#3-layer-html-sanitization-defense)).

## Related Blog Content About E-E-A-T

- [Tutorial 7: E-E-A-T Content That AI Cannot Replicate — A Practitioner's Guide](https://googleadsagent.ai/blog/tutorials/tutorial-7-e-e-a-t-content-that-ai-cannot-replicate-a-practitioners-guide)
- [How-To Guide 9: AI Content That Passes E-E-A-T — Quick Checklist](https://googleadsagent.ai/blog/guides/how-to-guide-9-ai-content-that-passes-e-e-a-t-quick-checklist)
- [Article 17: How We Responded to Google's March 2026 Core Update — A Case Study in Doing It Right](https://googleadsagent.ai/blog/articles/17-how-we-responded-to-googles-march-2026-core-update-a-case-study-in-doing-it-right)
