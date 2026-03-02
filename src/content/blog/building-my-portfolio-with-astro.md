---
title: 'Building a Portfolio Site with Astro: From Blog Template to Full Portfolio'
description: 'How I turned the default Astro blog starter into a personal portfolio with project showcases, dark mode, responsive navigation, and content collections — shipping near-zero JavaScript.'
pubDate: 'Feb 15 2026'
heroImage: '../../assets/blog-placeholder-4.jpg'
---

I recently rebuilt my personal site from the ground up using [Astro](https://astro.build/). The goal was straightforward: a fast, clean portfolio that I could maintain by editing Markdown files, without wrestling with a CMS or shipping a JavaScript framework to the browser. Here's how it came together and what I changed from the default starter.

## Why Astro

I'd used React-based frameworks for portfolio sites before and always felt like I was over-engineering it. A portfolio is fundamentally static content — text, images, links. Astro's model clicked immediately: every page ships as plain HTML by default, and you only opt into JavaScript where you genuinely need it. For a site where the most complex interaction is a dark mode toggle and a hamburger menu, that's the right trade-off.

The other draw was **content collections**. Astro lets you define Zod schemas for your Markdown frontmatter, and if a field is missing or has the wrong type, the build fails. That kind of guardrail matters when you're adding blog posts and projects months apart and don't remember what fields are required.

## Starting from the Blog Template

I used `create astro` with the blog starter, which gives you a functional blog out of the box: an index page, blog listing, individual post pages, RSS feed, and sitemap. But it's intentionally minimal — a single-column layout with the Atkinson Hyperlegible font, no responsive nav, no dark mode, and no concept of "projects."

Here's what I changed.

## A Universal Layout

The starter duplicates the HTML shell (`<html>`, `<head>`, `<body>`, Header, Footer) across several files. That's fine for a template, but a real site needs a single source of truth. I created a `BaseLayout.astro` component that owns the full document structure:

- `<!doctype html>` and `<html lang="en">`
- `<head>` with the existing `BaseHead` component (meta tags, OG tags, RSS link)
- A small inline script that applies a `dark` class to `<html>` before the first paint, preventing the dreaded flash of unstyled content
- `<body>` with the Header, a flex-1 content slot, and the Footer

Every page — the homepage, about, projects, blog index, individual posts — imports `BaseLayout` and passes a title and description. The blog post layout wraps `BaseLayout` rather than owning its own HTML shell, so changes to the header or footer propagate everywhere.

## Tailwind CSS v4

The starter ships with basic scoped CSS. I replaced it with Tailwind CSS v4, configured through the Vite plugin. The setup is minimal:

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

The existing global styles (typography scale, code block styling, blockquote formatting) are wrapped in `@layer base` so Tailwind utilities can override them when needed. This avoids the specificity wars you sometimes get when mixing utility classes with global resets.

I chose class-based dark mode (`@custom-variant dark`) rather than media-query-based so users can toggle it manually. A small inline script in the `<head>` reads `localStorage` before the first paint and adds the `.dark` class, while a `ThemeToggle` component handles the click interaction.

## Google Fonts

The starter uses the Atkinson Hyperlegible font loaded from local `.woff` files. I swapped it for a Google Fonts pairing:

- **Inter** for body text — clean, highly legible, excellent at small sizes
- **Space Grotesk** for headings — geometric, slightly distinctive, pairs well with Inter

Both load via a standard `<link>` tag with `display=swap`. The headings get their font through a base-layer rule on `h1`–`h6`, so it applies everywhere without repeating Tailwind classes.

## Responsive Navigation

The starter's header is a simple flex row that hides the social links on mobile. I rebuilt it as a sticky header with `backdrop-blur`, a hamburger menu for screens below the `md` breakpoint, and proper ARIA attributes (`aria-expanded`, `aria-controls`) for accessibility. The mobile menu is toggled by a small inline script — no framework needed.

## Content Collections for Projects

This was the biggest structural addition. The starter only has a `blog` collection. I added a `projects` collection with its own Zod schema:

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

Adding a new project means creating a single Markdown file in `src/content/projects/` with the right frontmatter. The build validates it, and the project automatically shows up on the projects page and (if `featured: true`) on the homepage.

The projects listing page includes client-side tag filtering — click a tag pill to filter the grid. It's a small inline script that reads `data-tags` attributes on each card and toggles `display`. No React, no state management library, just DOM manipulation.

## The Homepage

The starter's homepage is a wall of explanatory text about Astro. I replaced it with three sections:

1. **Hero** — name, one-liner, and two CTA buttons (View Projects, Read Blog) with a subtle fade-in-up animation
2. **Featured Projects** — queries the projects collection, filters by `featured === true`, and renders them in a responsive card grid
3. **About teaser** — a sentence and a "Learn more" link

The `ProjectCard` component shows the title, description, tags as pills, and small GitHub/external-link icons. The cards lift slightly on hover.

## What I'd Do Differently

If I were starting over, I'd set up Tailwind and the universal layout before writing any page content. I spent time migrating pages to the new layout that I could have avoided by scaffolding the architecture first. I'd also define the color palette as CSS custom properties from the start — retrofitting dark mode onto existing hardcoded colors is tedious.

## The Stack

| Layer | Choice |
|-------|--------|
| Framework | Astro 5 |
| Styling | Tailwind CSS v4 |
| Fonts | Inter + Space Grotesk (Google Fonts) |
| Content | Astro Content Collections with Zod validation |
| Type safety | TypeScript |
| Deployment | GitHub Pages |

The site builds in under a second, ships near-zero JavaScript (just the theme toggle and hamburger menu scripts), and adding new content is a matter of dropping a Markdown file in the right directory. That's exactly what I wanted.
