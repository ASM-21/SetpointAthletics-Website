# Setpoint Athletics — Website

Marketing/info site for Setpoint Athletics, a startup building smart insoles for volleyball. Single-page Next.js app with a lightweight markdown-backed updates log.

## Stack

- Next.js 15 (App Router)
- React 18
- Tailwind CSS 4
- Markdown updates rendered with `markdown-to-jsx`

## Develop

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Edit content

`src/app/page.jsx` only puts the sections in order. The copy lives in each section's component:

- **Hero** → `src/components/Hero.jsx`
- **The problem** → `src/components/Features.jsx` (exports `Problem`)
- **How it works** → `src/components/HowItWorks.jsx`
- **What we measure** → `src/components/WhatWeMeasure.jsx`
- **Contact** → `src/components/Contact.jsx`
- **Navigation links** → `src/components/Nav.jsx`
- **Footer** → `src/components/Footer.jsx`

### Updates log (not on the page right now)

The Updates section was taken off the home page, so a new file in `content/updates/` does not show up anywhere. The component is still in `src/components/Updates.jsx`. To bring it back, import `Updates` in `src/app/page.jsx` and add `<Updates />` inside `<main>`. Entries then look like this, sorted newest-first by `date`:

  ```md
  ---
  title: Prototype v2 on the test bench
  date: 2026-05-12
  ---

  Short write-up in markdown.
  ```

## Deploy (Vercel)

1. Push this repo to GitHub.
2. Go to https://vercel.com/new and import the repo.
3. Framework auto-detects as Next.js — defaults are correct. Click Deploy.
4. Each push to `main` deploys to production; PRs get preview URLs.

No environment variables are required.

## Project layout

```
content/updates/      markdown log entries (one file per update)
src/app/              Next.js App Router (layout, home page)
src/components/       Nav, Hero, Features (Problem), HowItWorks, WhatWeMeasure, Contact, Footer, Updates (not rendered)
styles/globals.css    Tailwind + base styles
```
