# Template Customization

The blog engine renders full HTML documents via `template.ts`. This page explains how to customize the design, layout, and metadata.

## File: `src/template.ts`

The `renderArticle()` function takes a `TemplateData` object and returns a complete HTML string:

```typescript
interface TemplateData {
  title: string;
  slug: string;
  description: string;
  datePublished: string;    // YYYY-MM-DD
  dateModified: string;     // YYYY-MM-DD
  keywords: string[];
  topicCluster: TopicCluster;
  redditUrl: string;
  subreddit: string;
  heroImageUrl: string;
  bodyHtml: string;         // AI-generated, already sanitized
  relatedPosts: RelatedPost[];
}
```

## CSS Custom Properties

The template uses CSS custom properties for theming. Modify these in the `<style>` block:

```css
:root {
  --bg: #08080d;            /* Page background */
  --bg2: #0e0e16;           /* Topbar, secondary backgrounds */
  --bg3: #14141f;           /* AI disclosure background */
  --surface: #1a1a2a;       /* Cards, buttons */
  --border: #2a2a3a;        /* Border color */
  --text: #e8e6e3;          /* Primary text */
  --text2: #9a9aaa;         /* Secondary text (body paragraphs) */
  --text3: #6a6a7a;         /* Tertiary text (dates, captions) */
  --amber: #f0a830;         /* Brand accent color */
  --amber-dim: rgba(240,168,48,0.12); /* Cluster tag background */
  --green: #4ade80;         /* Success / best practice callouts */
  --blue: #60a5fa;          /* Info accent */
  --red: #f87171;           /* Error / common mistake callouts */
  --purple: #a78bfa;        /* Purple accent */
  --font-mono: 'JetBrains Mono', monospace;
  --font-body: 'IBM Plex Sans', sans-serif;
  --font-serif: 'Playfair Display', Georgia, serif;
}
```

## Layout Components

### Topbar
Navigation bar with site logo, blog link, and page links. Includes a hamburger menu for mobile.

### Hero Section
Gradient background with article title (H1), author byline, and Reddit source attribution.

### Article Wrap
Max-width 760px container for the body content. Typography is optimized for long-form reading.

### Callout Boxes
Three styles available in AI-generated content:

| Class | Color | Usage |
|-------|-------|-------|
| `.callout` | Amber | Key insights |
| `.callout-green.callout` | Green | Best practices |
| `.callout-red.callout` | Red | Common mistakes |

### Related Posts Grid
Auto-fill grid of related post cards, rendered from Vectorize similarity results.

### AI Disclosure
Fixed disclosure block after article content. Always visible, not collapsed.

### Footer
Author bio, site links, copyright with dynamic year.

## Adding Navigation Links

Edit the topbar HTML in `renderArticle()`:

```html
<div class="topbar-right" id="topbarRight">
  <a href="/" class="tb">Home</a>
  <a href="/blog/" class="tb">Blog</a>
  <a href="/contact/" class="tb">Contact</a>
  <!-- Add new links here -->
</div>
```

## Shared Scripts

The template includes three shared scripts at the bottom of `<body>`:

```html
<script src="/shared/site-search.js" defer></script>
<script src="/shared/cookie-consent.js" defer></script>
<script src="/shared/chat-widget.js" defer></script>
```

Remove or add scripts as needed for your site.

## Escaping Functions

Two utility functions handle dynamic content:

```typescript
function escapeHtml(s: string): string {
  return s.replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

function escapeAttr(s: string): string {
  return s.replace(/&/g, '&amp;')
    .replace(/"/g, '&quot;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');
}
```

These are used for all metadata fields (`title`, `description`, `clusterLabel`). The AI-generated `bodyHtml` is sanitized separately by `sanitizeBodyHtml()` in `generate.ts`.

## Modifying the Prompt

The AI prompt in `generate.ts` controls what HTML the AI generates inside the article body. Key prompt elements:

- Requires 4-6 major sections with `<h2>` and `<h3>`
- Requires callout boxes (`.callout`, `.callout-green`, `.callout-red`)
- Requires specific numbers and benchmarks
- Prohibits H1 tags (template handles the title)
- Requires 1,500-3,000 words
- Must end with actionable "Bottom Line" section
- Must include HTML escaping rules (`&lt;`, `&amp;`)
