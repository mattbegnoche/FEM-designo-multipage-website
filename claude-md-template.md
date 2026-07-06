# CLAUDE.md Template (project-specific conventions)

Copy this into the project root as `CLAUDE.md`. Fill in the bracketed sections.
This file holds what's true of THIS codebase only — pair it with the
figma-to-astro-build skill, which holds the reusable process.

---

## Stack

- Astro [version]
- Styling: [Tailwind / vanilla CSS / CSS modules]
- Content: [Astro Content Collections / Storyblok / Sanity / other]
- Deploy target: [Netlify / Vercel / other]

## File structure

```
src/
  components/     # shared, reusable across pages
  layouts/        # page shells
  pages/          # route files
  content/        # Content Collections (if used)
```

## Component conventions

- One component = one file, PascalCase filenames
- Props defined via `interface Props` at top of `.astro` files
- [Any naming conventions, e.g. `PricingCard.astro` not `pricing-card.astro`]
- [State management approach if any islands are used, e.g. React/Vue/Svelte islands]

## Styling rules

- [Design tokens / Tailwind config location]
- [Breakpoint values if custom, e.g. sm/md/lg definitions]
- [Any banned patterns, e.g. "no inline styles," "no arbitrary Tailwind values without a comment"]

## Content model

- [If using Content Collections: schema location, e.g. `src/content/config.ts`]
- [If using a CMS: which one, API shape, where the client lives]

## What "done" means before senior review

- [ ] Component reuse verified (no near-duplicate components)
- [ ] Responsive breakpoints confirmed working, not three separate components
- [ ] Content pulled from schema/CMS, not hardcoded
- [ ] Accessibility basics (alt text, semantic headings, focus states)
- [ ] No console errors / build warnings
