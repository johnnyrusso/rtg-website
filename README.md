# RTG Host

RTG Host is a Next.js + TypeScript site for publishing and browsing in-repo RTG entries authored in MDX.

## Product routes

- `/` - RTG library home (featured + latest + filter/search/sort)
- `/entries` - archive view
- `/entries/[slug]` - entry detail page
- `/login` - admin authentication
- `/admin` - admin dashboard (create/edit/delete)
- `/academy/*` - legacy route shim that redirects to `/`

## Admin setup

Set environment variables before using admin routes:

```bash
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-strong-password
ADMIN_SESSION_SECRET=your-long-random-secret
```

Notes:

- Admin sessions use signed, `httpOnly` cookies.
- Admin API routes are protected and return `401` when unauthenticated.
- Media uploads (image/video) are stored in `public/uploads/YYYY-MM`.
- Uploaded media returns Markdown-ready snippets for direct insertion.
- Admin events are written to `data/admin-audit.log`.

## Authoring entries

Add files in `content/entries/*.mdx` with frontmatter:

```md
---
title: "Entry title"
slug: "entry-slug"
date: "2026-02-27"
summary: "Short summary"
tags:
  - Topic
coverImage: "/art/backgrounds/mission-m01.svg"
status: "published" # draft | published
readingTime: "4 min read" # optional
---
```

Rules:

- `slug` must be unique
- Entries are sorted by descending `date`
- `draft` entries are shown in dev/test and hidden in production by default

## Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Testing

```bash
npm run test
npm run test:e2e
```

## Stack

- Next.js App Router + TypeScript
- Zod for frontmatter validation
- Filesystem MDX repository under `content/entries`
- Vitest + Testing Library for unit/integration
- Playwright for e2e
