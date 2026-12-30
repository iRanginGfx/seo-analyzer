# RanginGfx SEO Analyzer

**Free, privacy-friendly HTML SEO audit tool** from [RanginGfx](https://rangingfx.com).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![License](https://img.shields.io/badge/License-MIT-8b78ff)

## What it does

Paste a page's HTML source to inspect 13 on-page checks, including titles, descriptions, headings, language, viewport, canonical tags, image alt attributes, meta robots, body text, link labels, Open Graph title and JSON-LD syntax. Results include a **heuristic** score, pass/review categories, explanations and a downloadable text report.

## Quick start

1. Download or clone the repository.
2. Open `index.html` in any modern browser. No dependencies or server needed.
3. Paste the HTML source of a page (right-click a website and select **View page source**).
4. Click **Analyze SEO** or try **Load demo**.
5. Download the report if desired.

## Privacy

All analysis runs locally in the browser. The tool does not send the pasted HTML to a server or store it. External font loading is optional; fallback fonts are available. The page contains links to RanginGfx.

## Important limitations

**This is not a live URL crawler.** Entering a URL only labels the report. The tool does not fetch the website, test HTTP headers, crawl robots.txt or sitemaps, evaluate Core Web Vitals, confirm indexing, check backlinks, or predict Google rankings. Some checks use approximate guidelines and are not universal SEO rules. JSON-LD checking verifies JSON syntax only, not schema correctness.

## Publish on GitHub Pages

Upload the project files to a public repository. Under **Settings → Pages**, choose **Deploy from a branch**, `main` and `/(root)`, then save. GitHub will show the public URL after deployment.

## Files

- `index.html`: accessible page layout
- `style.css`: responsive dark UI
- `app.js`: local audit engine, filters and report export
- `LICENSE`: MIT license

## License

MIT. See [LICENSE](LICENSE).

Built by **RanginGfx**, Your Digital Partner. [Website](https://rangingfx.com) · [Services](https://rangingfx.com/services)
