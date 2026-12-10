# KultKloud

**A free, curated learning platform for Cloud, DevOps and AI Infrastructure.**
Live: **https://abhi-kultkloud.vercel.app**

KultKloud helps beginners and career switchers answer two questions: *which domain should I start with?* and *which free resources should I learn from, in what order?* It does not host courses or labs. It sequences the best free videos and documentation into job-focused paths. The curation follows my own 2025–2026 learning record.

## Features

- **Careers.** Six cloud and DevOps roles, each with typical time to job-ready, pay bands and sources.
- **Learning paths.** Seven step-by-step paths. Each module links to free resources that have been checked.
- **Certification roadmaps.** Thirteen certifications in three stages, with facts checked against official pages and a date on each check.
- **Portfolio projects.** Six project briefs for building a job-ready portfolio.
- **Live updates feed.** Fresh videos and news from seven public feeds (Kubernetes Blog, AWS What's New, CNCF, HashiCorp, and others). It refreshes every 6 hours through Next.js Incremental Static Regeneration, with no backend and no API keys.
- **Interactive tools.** A subnet calculator, chmod calculator, cron expression explainer and cloud-service translator (AWS ↔ Azure ↔ GCP).
- **Cheat sheets and global search.** Search across all content, opened with ⌘K.
- **Gamified progress.** XP, levels, badges and daily streaks. Progress is stored only in the visitor's browser (localStorage); there are no accounts and nothing is sent to a server.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript 5 |
| Rendering | Static generation, plus ISR for feed pages (`revalidate = 21600`) |
| Styling | One hand-written design system in `app/kultkloud.css` (pixel display font, night-plum palette) |
| Motion | `motion` |
| Hosting | Vercel |
| CI/CD | GitHub Actions |

## How it is built

```
app/
  _data/         Typed content modules: careers, paths, certs, projects, cheatsheets, resources
  _lib/feeds.ts  Server-side RSS/Atom reader with topic tagging (ISR)
  _lib/game.ts   Client-side XP, levels, badges and streaks (localStorage)
  _components/   Shared UI: page chrome, banners, quest lists, search, mobile nav
  careers/ learning-paths/ certifications/ projects/   Index pages and [slug] detail pages
  tools/ cheatsheets/ updates/ quest/ search/ start-here/ resources/ about/
scripts/check-links.mjs   Checks every external resource link
docs/                     Architecture notes, audit and status
```

All content lives in typed TypeScript modules, so pages, search and the sitemap are generated from one source. There is no CMS or database.

### Automation

- **`build.yml`** runs `npm ci` and `npm run build` on every push and pull request to `main`.
- **`content-check.yml`** runs every Monday. It checks every resource link (YouTube links are checked through oEmbed) and, if any are broken, **automatically opens a GitHub issue** listing them.

## Run locally

```bash
npm ci
npm run dev        # http://localhost:3000
npm run build      # production build
npm run lint
node scripts/check-links.mjs   # link health check
```

Requires Node.js 20 or later.

## Roadmap

- Playwright smoke tests (home, a learning path, search, mobile navigation) and a lint step in CI
- Move learning content to MDX, one file per path or guide
- A weekly automated review of certification and exam changes that opens pull requests
- Move large downloadable PDFs out of Git

## Author

Built and curated by **Abhishek Sunil Tiwari**, Computer Science and Engineering graduate (University of Mumbai, 2025).
GitHub: [@abhishek572003](https://github.com/abhishek572003)
