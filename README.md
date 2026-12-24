# BRODYN

Business Intelligence & Digital Solutions — **[brodynhq.com](https://brodynhq.com)**

Personal and business website for BRODYN. It covers services (BI and analytics, automation, business systems, websites, research and reporting), selected projects, skills and contact details.

## Tech

- Static HTML and CSS. No build step, no JavaScript, no runtime dependencies.
- Installable as an app from the browser (web app manifest, no offline mode).
- Hosted on GitHub Pages, served directly from the `main` branch.
- Custom domain `brodynhq.com` (see `CNAME`).
- Accessibility: skip link, semantic landmarks, visible focus states, reduced-motion support.
- Security: strict Content-Security-Policy meta tag, no third-party scripts.

## Structure

| Path | Purpose |
|---|---|
| `index.html` | Homepage: hero, services, selected work, skills, about, contact |
| `malaysia-labour-market.html` | Case study: Malaysia Labour Market Intelligence (web app, started in Power BI) |
| `semakfaedah.html` | Case study: SemakFaedah |
| `mebooks.html` | Case study: MeBooks reading tracker |
| `financial-tracker.html` | Case study: Local-First Financial Tracker |
| `business-financial-review.html` | Case study: private business financial review (demo data) |
| `assets/media/` | Demo videos and screenshots |
| `assets/tokens.css`, `assets/base.css` | Design tokens and base reset |
| `assets/site.css` | Shared site stylesheet |
| `assets/fonts/`, `assets/covers/` | Self-hosted DM Sans (see `NOTICE.md`) and project cover art |
| `404.html` | Not-found page served by GitHub Pages |
| `assets/icons/`, `favicon.ico` | Favicon, touch icon and link preview card |
| `manifest.webmanifest` | App name and icons for installing |
| `CNAME`, `robots.txt`, `sitemap.xml` | Domain and search configuration |

## Run locally

```powershell
git clone https://github.com/brodyn-dev/brodyn-dev.github.io.git
cd brodyn-dev.github.io
py -m http.server 8000
```

Open <http://localhost:8000>. A local server does not publish anything.

## Contributing and publishing

`main` is live production: a merge to `main` goes live on GitHub Pages.

1. Create a branch and make the change.
2. Open a pull request into `main`.
3. Merge once the pages render correctly at desktop and phone widths.

Never change `CNAME` unless the domain itself is changing.

## Notes

- Dashboards, videos and screenshots use public, sample or invented data only.

## Project log

Working notes and decisions are in [PROGRESS.md](PROGRESS.md). Instructions for AI assistants working in this repo are in [CLAUDE.md](CLAUDE.md).

## Copyright

© 2026 BRODYN. All rights reserved. See [LICENSE](LICENSE). The code and content are published for viewing as a portfolio; please do not copy them as your own.
