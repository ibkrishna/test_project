# 10000 Ideas — Landing Page

A single-page, dark-editorial-luxury website for **10000 Ideas**, an end-to-end
business ecosystem covering idea discovery, planning, manufacturing, and funding.

## Stack
Pure HTML + CSS + vanilla JS. No build step, no framework, no backend —
everything (idea filtering, funding calculator, testimonial slider, idea
roulette) runs client-side.

## Run locally
Just open `index.html` in a browser, or serve it:
```bash
npx serve .
```

## Deploy to Vercel
1. Push this folder to a GitHub repo.
2. Import the repo at vercel.com → New Project.
3. Framework preset: **Other** (static site). No build command needed,
   output directory is the project root.
4. Deploy.

## What's inside
- **Hero** with an animated ideas counter and floating capability tags
- **Stats bar** with scroll-triggered count-up animation + scrolling ticker
- **How It Works** 3-step flow
- **Idea Explorer** — 12 sample ideas, filterable by industry, investment
  level, and business type (client-side JS, fade-in on filter change)
- **Journey roadmap** — 8-stage horizontal scroller (Ideation → Scale & Exit)
  with expand-on-hover/tap detail
- **Manufacturing Hub** — 6 category cards
- **Funding Ecosystem** — 3-column route breakdown + a working funding
  calculator (business type × stage → recommended routes)
- **Featured Idea of the Week** — editorial spotlight with an animated risk
  meter
- **Industry Verticals** — 12-tile grid with hover stats
- **Success Stories** — auto-advancing testimonial carousel
- **Newsletter** section with a styled success state (no backend)
- **Footer**
- **Idea Roulette** — floating action button that opens a modal with a
  random idea (the signature "wow" element)

## Design notes
- Palette: obsidian (#0A0D13) background, warm gold (#E8A33D) and ember
  (#FF6A3D) accents, warm paper-white text — no purple gradients, no Inter.
- Type: DM Serif Display (headlines) + DM Sans (body) + JetBrains Mono
  (data, labels, eyebrows) for an editorial/data-driven feel.
- Motion: IntersectionObserver-driven scroll reveals, staggered section
  entrances, count-up stats, and a subtle noise texture overlay.
- Respects `prefers-reduced-motion`.

## AI tooling notes (for submission)
This build was generated and refined in a single pass using Claude, working
directly from the provided design brief. The brief already specified exact
sections, copy direction, and technical constraints, so the main iteration
was on: translating the "dark editorial luxury" direction into concrete
tokens (palette/type/layout), making the filter/calculator/roulette logic
work correctly client-side, and checking HTML tag balance + JS syntax before
delivery. No runtime dependencies means there's nothing to install — the
only "build issue" to watch for when deploying is making sure Vercel treats
it as a static site rather than trying to run a Node build.
