---
title: 'Developer Portfolio'
description: 'This portfolio site, built with Astro, Tailwind CSS, and content collections for zero-JS blog posts and project showcases.'
tags: ['Astro', 'TypeScript', 'Tailwind CSS', 'MDX']
repoUrl: 'https://github.com/maincsna/my-portfolio'
featured: true
publishDate: '2026-02-01'
---

## Overview

The site you're looking at right now. Built with Astro to ship near-zero JavaScript by default, while still enabling interactive islands where they add value. Content is managed through Astro's content collections, which provide end-to-end type safety for frontmatter without a CMS.

## Goals

- **Performance first** — target a perfect Lighthouse score on mobile
- **Low maintenance** — writing a new post or adding a project should require touching only a single Markdown file
- **Readable source** — someone cloning the repo should be able to understand the structure in under ten minutes

## Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Framework | Astro 5 | Ships zero JS by default; content collections built-in |
| Styling | Tailwind CSS v4 | Utility-first, no dead CSS in production |
| Type safety | TypeScript | Frontmatter validated at build time via Zod schemas |
| Deployment | GitHub Pages | Free hosting, automated builds via GitHub Actions |

## Content Collections

Blog posts live in `src/content/blog/` and projects in `src/content/projects/`. Each collection has a Zod schema in `src/content.config.ts` that validates frontmatter at build time — a missing required field breaks the build rather than silently producing a broken page.

```ts
const projects = defineCollection({
  loader: glob({ base: './src/content/projects', pattern: '**/*.{md,mdx}' }),
  schema: ({ image }) =>
    z.object({
      title: z.string(),
      description: z.string(),
      tags: z.array(z.string()),
      heroImage: image().optional(),
      liveUrl: z.string().optional(),
      repoUrl: z.string().optional(),
      featured: z.boolean(),
      publishDate: z.coerce.date(),
    }),
});
```

## Lessons Learned

Astro's partial hydration model takes a mindset shift — you think in terms of "what absolutely needs JavaScript" rather than "what can I make static". The result is a site that loads in under a second on a throttled 3G connection.
