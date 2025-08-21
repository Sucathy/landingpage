# Notion-Style Landing (Next.js + TypeScript + Tailwind)

A single-page landing inspired by Notion's homepage with:
- Hero Section (headline, subtext, CTAs, subtle background animation)
- Dropdown Navigation (hover/click)
- Footer with links and social icons

Also demonstrates **SSR** (fresh server fetch) and **SSG/ISR** (static + revalidate) on the landing page.

## Tech
- Next.js (App Router, latest)
- TypeScript
- Tailwind CSS
- No external UI libraries

## Getting Started (Two ways to run)

### 1) Development
```bash
npm install
npm run dev
# then open http://localhost:3000
```

### 2) Production (build + start)
```bash
npm install
npm run build
npm run start
# then open http://localhost:3000
```

## Notes
- Backgrounds and visuals are recreated with Tailwind utilities (no copied assets).
- The `ServerTime` component uses SSR by disabling cache with `cache: "no-store"`.
- The `StaticQuote` component uses SSG with `revalidate = 60`.
# landing
