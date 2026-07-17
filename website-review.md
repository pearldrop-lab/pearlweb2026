# Pearldrop.com — Website Review

**Date:** 17 July 2026
**Site:** https://www.pearldrop.com (WordPress + Elementor Pro)
**Reviewed for:** Simon Mercer, Pearldrop Ltd

## How this review was done

The site's firewall returns **403 Forbidden to automated (non-browser) requests**, so this
review is based on Pearldrop's pages as indexed by search engines rather than a direct crawl.
That limitation is itself the first finding (see issue 1). Items marked *[verify]* should be
confirmed once a direct crawl is possible.

---

## Priority issues

### 1. The firewall blocks automated fetchers — including AI crawlers
Requests from non-browser user agents get a 403. In 2026 a growing share of buyer research
happens through AI assistants and answer engines, and Pearldrop *sells AI video production* —
being invisible to those crawlers undercuts that positioning.

**Action:** review the WAF / security plugin (Wordfence, Cloudflare, or similar) bot rules.
Keep blocking abusive scrapers, but allow reputable search and AI crawlers (Googlebot,
Bingbot, GPTBot, ClaudeBot, PerplexityBot, etc.). Consider adding an `llms.txt`.

### 2. A page is live with another company's name in its title
`/services/2d-animation/animated-explainer-video-production/` is indexed with the title:

> **"Our Work | Sunrise animations studios| Animation|story telling"**

"Sunrise animations studios" is not Pearldrop — this is almost certainly a leftover from an
imported Elementor template kit or copied page. It's showing in Google results under
Pearldrop's domain: wrong brand, keyword-stuffed pipes, and a typo ("story telling").

**Action:** rewrite the SEO title/meta for this page (e.g. *"Animated explainer video
production | Pearldrop"*) and audit every page's `<title>` and meta description for other
template leftovers.

### 3. A duplicate old homepage (`/home-2/`) is indexed
`https://pearldrop.com/home-2/` appears in search results with the title *"Home - Pearldrop -
Video Production Hertfordshire"*. This is the classic Elementor redesign leftover: the old
homepage stays published after the new one goes live. It splits ranking signals with the real
homepage and visitors can land on an outdated page.

**Action:** 301-redirect `/home-2/` to `/` and delete (or at minimum noindex) the old page.
While there, check Pages in wp-admin for other strays (`home-3`, `copy-of-…`, `elementor-…`,
draft imports).

### 4. Inconsistent page titles and URLs
- Several hub pages use the default pattern *"Services - Pearldrop - Video Production
  Hertfordshire"* while service pages have crafted, benefit-led titles ("Emotive, powerful and
  impactful charity video production"). The crafted ones are much stronger — several are
  also missing the brand name entirely (e.g. the homepage title "Outstanding corporate and
  charity video production and animation" doesn't say "Pearldrop").
- Mixed URL forms are indexed: `/testimonials` (no trailing slash) alongside trailing-slash
  URLs, and both `www` and non-`www` appear in the wild. *[verify]* that one canonical form
  (scheme + host + trailing slash) 301s from all variants and that canonical tags agree.

**Action:** set a consistent title pattern — *Benefit-led phrase | Pearldrop* — across all
pages in the SEO plugin, and confirm canonical/redirect consistency.

---

## What's working well

- **Strong long-tail service architecture.** Dedicated pages for case-study video, charity
  video, training video, product video, ceremonies & conferences, 2D/3D animation, character
  animation, and AI video production — each targeting its own search intent. This is exactly
  the right structure for a regional agency.
- **Clear local SEO signal.** "Video Production Hertfordshire" is consistently present;
  the Stevenage studio address and phone are findable.
- **Credibility assets in place.** Testimonials page (with recent 2024–25 entries),
  named blue-chip clients (Johnson & Johnson, QinetiQ, Elsevier, Department for Education),
  a 20+ year history with a founder story, and a newsletter ("Pearls of Wisdom").
- **AI video production page exists** — early positioning that most regional competitors
  won't have.

---

## Checks to run when direct access is available *[verify]*

| Area | What to check |
|---|---|
| Performance | Core Web Vitals on mobile. Elementor Pro pages are typically heavy (multiple CSS/JS bundles, jQuery). Check LCP on the homepage hero, especially if it autoplays video. |
| Video embeds | Self-hosted vs YouTube/Vimeo embeds; lazy-load embeds (facade/click-to-play) so a portfolio page doesn't load 10 players up front. |
| Images | WebP/AVIF conversion, sizes served to mobile, lazy loading below the fold. |
| Accessibility | Alt text on portfolio thumbnails, contrast, keyboard navigation, captions/BSL on showcased videos (they offer subtitling/BSL as a service — the site should model it). |
| Freshness | Copyright year in footer, latest blog/news date, testimonial dates, plugin/theme/WP core update status. |
| Forms | Contact form spam protection and deliverability (SPF/DKIM on the sending domain). |
| Security | WP version disclosure, login hardening, backup regime, staging environment. |
| Analytics | GA4 / consent banner (UK GDPR/PECR compliance for embedded players and analytics). |

---

## Suggested next steps

1. **Quick wins this week (no rebuild needed):** fix issues 2–4 in wp-admin — they're
   SEO-plugin and page-management changes, maybe an hour of work total.
2. **WAF tuning (issue 1):** 30 minutes in the security plugin / Cloudflare dashboard.
3. **Then decide the 2026 direction.** This repo (`pearlweb2026`) is empty — if the plan is
   a rebuild, a full crawl + Core Web Vitals audit of the current site should be the baseline
   that the new build has to beat. Options range from a tuned-up Elementor stack (keep the
   CMS your team knows, replace heavy widgets) to a leaner theme or headless front end for
   the portfolio pages where speed sells.
