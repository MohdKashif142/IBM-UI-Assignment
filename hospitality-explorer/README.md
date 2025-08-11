# Hospitality Experience Explorer

A responsive Next.js 14 + Tailwind CSS app for the Hospitality Experience Explorer assignment.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Run the dev server:

```bash
npm run dev
```

3. Build for production:

```bash
npm run build && npm run start
```

## Tech
- Next.js App Router (TypeScript)
- Tailwind CSS
- ESLint (Next core-web-vitals)

## Structure & Approach
- `src/app` uses the App Router with `layout.tsx` and page-level routes corresponding to Figma pages.
- Reusable UI primitives and domain components will live in `src/components`.
- We'll match Figma spacing, grid, and typography using Tailwind utilities and a small set of tokens in `tailwind.config.ts`.
- All pages will be responsive (mobile-first), and accessibility will be considered (semantic HTML, focus states, contrast).