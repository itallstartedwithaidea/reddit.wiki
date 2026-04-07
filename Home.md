# Reddit PPC Blog Engine — Wiki

Welcome to the comprehensive wiki for the Reddit-Sourced PPC Blog Engine. This wiki covers everything you need to set up, configure, customize, and operate the engine.

> **Last updated:** April 7, 2026 — Added sanitizeBodyHtml defense layer, CI pipeline integration, 4 new Reddit Q&A posts, updated troubleshooting with html-validate fixes.

## Table of Contents

1. [Getting Started](Getting-Started) — Prerequisites, installation, first run
2. [Architecture Deep Dive](Architecture) — How every component works
3. [Configuration Guide](Configuration) — All settings, secrets, and tuning options
4. [Template Customization](Template-Customization) — How to match your site's design
5. [Topic Classification](Topic-Classification) — The 12 PPC clusters and how to add more
6. [Deployment Guide](Deployment) — Cloudflare resource setup, step by step
7. [Monitoring & Alerts](Monitoring) — Notifications, budget alerts, error handling
8. [SEO Best Practices](SEO-Best-Practices) — JSON-LD, sitemaps, IndexNow, E-E-A-T
9. [Troubleshooting](Troubleshooting) — Common issues and fixes
10. [FAQ](FAQ) — Frequently asked questions

## Quick Links

- [Live Blog](https://googleadsagent.ai/blog/) — See the engine in production
- [Source Code](https://github.com/itallstartedwithaidea/reddit) — This repository
- [googleadsagent.ai](https://googleadsagent.ai/) — The main site
- [r/PPC](https://www.reddit.com/r/PPC/) — Primary Reddit source community

## Published Blog Content

### Reddit Community Q&A (Automated — Blog Engine)

| Post | Topic Cluster | Date |
|------|--------------|------|
| [Can Someone Explain Performance Max Like I'm 5](https://googleadsagent.ai/blog/reddit/can-someone-explain-performance-max-like-im-5) | Shopping & PMax | Apr 6, 2026 |
| [Is Performance Max Useless?](https://googleadsagent.ai/blog/reddit/is-performance-max-useless) | Shopping & PMax | Apr 6, 2026 |
| [Google Ads Conversion Tracking](https://googleadsagent.ai/blog/reddit/google-ads-conversion-tracking) | Tracking & Measurement | Apr 7, 2026 |
| [How Important Is Conversion Tracking (Google)](https://googleadsagent.ai/blog/reddit/how-important-is-conversion-tracking-google) | Tracking & Measurement | Apr 7, 2026 |
| [Performance Max vs Search Campaigns: When to Use Which](https://googleadsagent.ai/blog/reddit/performance-max-vs-search-campaigns-when-to-use-which) | Shopping & PMax | — |
| [Broad Match vs Exact Match Google Ads 2026](https://googleadsagent.ai/blog/reddit/broad-match-vs-exact-match-google-ads-2026) | Audiences & Targeting | — |
| [How Much Should I Spend on Google Ads Small Business](https://googleadsagent.ai/blog/reddit/how-much-should-i-spend-on-google-ads-small-business) | Budget & ROI | — |
| [Is Google Ads Still Worth the Investment for Small…](https://googleadsagent.ai/blog/reddit/is-google-ads-still-worth-the-investment-for-small) | Budget & ROI | — |
| [Beginner Google Ads User for Small Business — Where Do I…](https://googleadsagent.ai/blog/reddit/beginner-google-ads-user-for-small-business-where-do-i) | Google Ads Strategy | — |

### Expert Articles (Manual)

| # | Title |
|---|-------|
| 1 | [Google's AI Essentials 2.0 — What It Actually Means for Your Account](https://googleadsagent.ai/blog/articles/1-googles-ai-essentials-20-what-it-actually-means-for-your-account) |
| 2 | [AI Max for Search Campaigns — A Practitioner's First Take](https://googleadsagent.ai/blog/articles/2-ai-max-for-search-campaigns-a-practitioners-first-take) |
| 3 | [Ads in AI Overviews — The Channel That Did Not Exist 12 Months Ago](https://googleadsagent.ai/blog/articles/3-ads-in-ai-overviews-the-channel-that-did-not-exist-12-months-ago) |
| 4 | [Campaign Types Decoded — The Practitioner's Decision Framework](https://googleadsagent.ai/blog/articles/4-campaign-types-decoded-the-practitioners-decision-framework) |
| 5 | [Automated Bidding — What Google Will Not Tell You About Smart Bidding](https://googleadsagent.ai/blog/articles/5-automated-bidding-what-google-will-not-tell-you-about-smart-bidding) |
| 6 | [Conversion Tracking Is Your Competitive Moat — Here's How to Build It](https://googleadsagent.ai/blog/articles/6-conversion-tracking-is-your-competitive-moat-heres-how-to-build-it) |
| 7 | [Ad Assets — The Free Clicks Most Advertisers Leave on the Table](https://googleadsagent.ai/blog/articles/7-ad-assets-the-free-clicks-most-advertisers-leave-on-the-table) |
| 8 | [Account Structure Still Matters — Even When Google Says It Does Not](https://googleadsagent.ai/blog/articles/8-account-structure-still-matters-even-when-google-says-it-does-not) |
| 9 | [Mobile-First Is Dead. Mobile-Only Is the Reality](https://googleadsagent.ai/blog/articles/9-mobile-first-is-dead-mobile-only-is-the-reality) |
| 10 | [Budget Pacing — Why Google Overspends Your Budget and What to Do About It](https://googleadsagent.ai/blog/articles/10-budget-pacing-why-google-overspends-your-budget-and-what-to-do-about-it) |
| 11 | [Targeting in 2026 — The Shift from Manual to AI-Driven Audiences](https://googleadsagent.ai/blog/articles/11-targeting-in-2026-the-shift-from-manual-to-ai-driven-audiences) |
| 12 | [Web-to-App Connect — The 21% ROI Lift Most Advertisers Ignore](https://googleadsagent.ai/blog/articles/12-web-to-app-connect-the-21-roi-lift-most-advertisers-ignore) |
| 13 | [Smart Campaigns — When They Work, When They Waste, and How to Graduate](https://googleadsagent.ai/blog/articles/13-smart-campaigns-when-they-work-when-they-waste-and-how-to-graduate) |
| 14 | [Google's Best Practices — What I Agree With and What I Don't After $48M in Spend](https://googleadsagent.ai/blog/articles/14-googles-best-practices-what-i-agree-with-and-what-i-dont-after-48m-in-spend) |
| 15 | [Open Source Google Ads AI Tools — MCP, Gemini, Claude Skills](https://googleadsagent.ai/blog/articles/15-open-source-google-ads-ai-tools-mcp-gemini-claude-skills) |
| 16 | [MiniAgent — Train Your Own Advertising AI from Zero](https://googleadsagent.ai/blog/articles/16-miniagent-train-your-own-advertising-ai-from-zero) |
| 17 | [How We Responded to Google's March 2026 Core Update — A Case Study](https://googleadsagent.ai/blog/articles/17-how-we-responded-to-googles-march-2026-core-update-a-case-study-in-doing-it-right) |
| — | [Ghost Writer — AI Content Engine](https://googleadsagent.ai/blog/articles/ghost-writer-ai-content-engine) |

### Tutorials (18-Part Series)

| # | Title |
|---|-------|
| 1 | [AI Foundations — Setting Up Your First AI-Powered Marketing Stack](https://googleadsagent.ai/blog/tutorials/tutorial-1-ai-foundations-setting-up-your-first-ai-powered-marketing-stack) |
| 2 | [Prompt Engineering for Paid Media — The Skill That Pays for Itself](https://googleadsagent.ai/blog/tutorials/tutorial-2-prompt-engineering-for-paid-media-the-skill-that-pays-for-itself) |
| 3 | [Connecting to APIs — How to Wire AI into Your Advertising Platforms](https://googleadsagent.ai/blog/tutorials/tutorial-3-connecting-to-apis-how-to-wire-ai-into-your-advertising-platforms) |
| 4 | [Google Ads Scripts — Automate Your Account Without an Engineering Team](https://googleadsagent.ai/blog/tutorials/tutorial-4-google-ads-scripts-automate-your-account-without-an-engineering-team) |
| 5 | [Building Your First AI Agent — From Script to Autonomous System](https://googleadsagent.ai/blog/tutorials/tutorial-5-building-your-first-ai-agent-from-script-to-autonomous-system) |
| 6 | [Deploying AI Solutions — From Your Laptop to Production](https://googleadsagent.ai/blog/tutorials/tutorial-6-deploying-ai-solutions-from-your-laptop-to-production) |
| 7 | [E-E-A-T Content That AI Cannot Replicate — A Practitioner's Guide](https://googleadsagent.ai/blog/tutorials/tutorial-7-e-e-a-t-content-that-ai-cannot-replicate-a-practitioners-guide) |
| 8 | [Paid Media Automation — Building an AI-Powered Campaign Management System](https://googleadsagent.ai/blog/tutorials/tutorial-8-paid-media-automation-building-an-ai-powered-campaign-management-system) |
| 9 | [AI-Powered Measurement — From Dashboards to Intelligence](https://googleadsagent.ai/blog/tutorials/tutorial-9-ai-powered-measurement-from-dashboards-to-intelligence) |
| 10 | [The Future of AI Marketing — Your Complete Tool Reference](https://googleadsagent.ai/blog/tutorials/tutorial-10-the-future-of-ai-marketing-your-complete-tool-reference) |
| 11 | [Python Fundamentals for Marketers — No CS Degree Required](https://googleadsagent.ai/blog/tutorials/tutorial-11-python-fundamentals-for-marketers-no-cs-degree-required) |
| 12 | [JavaScript & Google Apps Script — Automate Everything](https://googleadsagent.ai/blog/tutorials/tutorial-12-javascript-google-apps-script-automate-everything-in-googles-ecosystem) |
| 13 | [SearchAPI & Competitive Intelligence — Monitor Competitors in Real Time](https://googleadsagent.ai/blog/tutorials/tutorial-13-searchapi-competitive-intelligence-monitor-competitors-in-real-time) |
| 14 | [Meta Ads AI Automation](https://googleadsagent.ai/blog/tutorials/tutorial-14-meta-ads-ai-automation-advantage-setup-api-integration-and-creative-systems) |
| 15 | [Amazon Advertising AI — Sponsored Products & Bid Agents](https://googleadsagent.ai/blog/tutorials/tutorial-15-amazon-advertising-ai-sponsored-products-listing-optimization-and-bid-agents) |
| 16 | [E-Commerce AI — When Your Customer Is an Algorithm](https://googleadsagent.ai/blog/tutorials/tutorial-16-e-commerce-ai-when-your-customer-is-an-algorithm) |
| 17 | [Cross-Channel AI Strategy — Budget Allocation & Unified Reporting](https://googleadsagent.ai/blog/tutorials/tutorial-17-cross-channel-ai-strategy-budget-allocation-attribution-and-unified-reporting) |
| 18 | [Marketing Mix Modeling with AI — Robyn, Meridian & Privacy-Safe Measurement](https://googleadsagent.ai/blog/tutorials/tutorial-18-marketing-mix-modeling-with-ai-robyn-meridian-and-privacy-safe-measurement) |

### How-To Guides (10-Part Series)

| # | Title |
|---|-------|
| 1 | [Cluster Keywords with AI](https://googleadsagent.ai/blog/guides/how-to-guide-1-cluster-keywords-with-ai) |
| 2 | [Generate Schema Markup with AI](https://googleadsagent.ai/blog/guides/how-to-guide-2-generate-schema-markup-with-ai) |
| 3 | [Build Programmatic SEO at Scale](https://googleadsagent.ai/blog/guides/how-to-guide-3-build-programmatic-seo-at-scale) |
| 4 | [Containerize Your Marketing AI with Docker](https://googleadsagent.ai/blog/guides/how-to-guide-4-containerize-your-marketing-ai-with-docker) |
| 5 | [Build a Streamlit Dashboard for Campaign Data](https://googleadsagent.ai/blog/guides/how-to-guide-5-build-a-streamlit-dashboard-for-campaign-data) |
| 6 | [Connect GA4 to AI for Automated Insights](https://googleadsagent.ai/blog/guides/how-to-guide-6-connect-ga4-to-ai-for-automated-insights) |
| 7 | [Build a Chrome Extension for PPC Workflows](https://googleadsagent.ai/blog/guides/how-to-guide-7-build-a-chrome-extension-for-ppc-workflows) |
| 8 | [Complete API Setup Reference Card](https://googleadsagent.ai/blog/guides/how-to-guide-8-complete-api-setup-reference-card) |
| 9 | [AI Content That Passes E-E-A-T — Quick Checklist](https://googleadsagent.ai/blog/guides/how-to-guide-9-ai-content-that-passes-e-e-a-t-quick-checklist) |
| 10 | [Your Week-by-Week Learning Curriculum](https://googleadsagent.ai/blog/guides/how-to-guide-10-your-week-by-week-learning-curriculum) |
