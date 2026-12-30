# RanginGfx SEO Analyzer — live scanning

**Website:** https://seo.rangingfx.com  
**Source:** https://github.com/iRanginGfx/seo-analyzer

The public tool scans a single page's initial HTML using a Cloudflare Worker, then performs on-page checks in the browser. Users can also paste HTML manually.

## What it checks
Titles, descriptions, headings, language, viewport, canonical, image alt attributes, meta robots, body text, link labels, social metadata, and JSON-LD syntax.

## Limitations
This is not a full-site crawler or a Google ranking prediction. It does not render client-side JavaScript, verify indexing, test Core Web Vitals, or follow redirects. Some sites block automated scans. Scores are educational heuristics.

## Privacy and security
The Worker fetches public HTTPS HTML only; it does not forward browser credentials. The frontend performs the SEO checks. The Worker rejects IP literals, suspicious hostname formats, redirects and oversized responses. These checks do **not** guarantee SSRF prevention; enforce network-level public-IP restrictions and review Cloudflare security controls before public promotion. Rate limiting requires a Cloudflare binding and is approximate across locations.

## Setup
See `DEPLOY.md` in the security update package. The Worker is deployed separately from GitHub Pages.

© RanginGfx. MIT license applies to the original repository.
