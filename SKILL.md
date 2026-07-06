---
name: figma-to-astro-build
description: Use this skill whenever the user wants to convert Figma designs into an Astro site or component library, especially via the Figma Dev Mode MCP server. Triggers on requests like "build this Figma design in Astro," "convert these frames to code," "set up a build queue for my design system," or any workflow involving Figma frames feeding an AI build step before a senior dev review. Also use when the user is creating or updating a TODO.md build manifest, deciding component vs. page build order, or asking how to handle multiple breakpoints (mobile/tablet/desktop) from Figma. Push to use this even if the user just says "build my site from Figma" without mentioning Astro or MCP explicitly.
---

# Figma → Astro Build Pipeline

A repeatable methodology for converting Figma designs into Astro sites via an AI build step, ending in senior developer review. This skill encodes the *process* — project-specific details (actual component names, folder structure, styling tokens) belong in that project's own CLAUDE.md, not here.

## When to use this skill vs. project CLAUDE.md

- **This skill**: ordering rules, breakpoint handling, TODO.md manifest format, when to flag vs. invent, Code Connect usage
- **Project CLAUDE.md**: this project's actual components, props, file paths, Tailwind config, content schema

If a project doesn't yet have a CLAUDE.md, offer to draft one alongside this skill — see `references/claude-md-template.md`.

## Core principles

1. **Components before pages.** Always build and register shared components first. Pages should reference components by name, not reinvent markup inline. If a page's frame needs a component that doesn't exist yet, stop and flag it — don't invent a one-off inline version. Silent invention is the #1 source of design-system drift in this pipeline.

2. **Group breakpoints, don't fragment them.** A page typically has Mobile/Tablet/Desktop frames in Figma. List them in that order (mobile first) to match Tailwind's mobile-first breakpoint system. These are **one responsive component**, not three separate builds. Always list them together and instruct explicitly: "these N frames are the same page — build one responsive component using breakpoints, don't create N components."

3. **Prefer links over pasted data.** When referencing Figma frames in a build manifest, use the Figma frame URL (which encodes the node-id), not a pasted dump of MCP JSON output. Links stay live if the design changes; pasted data goes stale and bloats the file. Claude Code will call the Figma MCP tool against the link live when it reaches that step.

4. **Use Code Connect for component reuse.** If the project has (or is building) a component library, map Figma components to source files via Code Connect before the build step. This is what actually prevents the AI from regenerating near-duplicate components across frames — the single biggest failure mode at enterprise scale (many similar frames, high visual overlap, few distinct actual components).

5. **Multi-frame flows need explicit sequencing.** The Figma MCP server reads one node at a time. For a flow that spans several frames (onboarding, wizard, carousel), don't assume the AI infers the relationship — state it directly ("this is step 2 of the signup flow, reuse the layout pattern from step 1").

6. **Sequential checklist, not one giant prompt.** Long lists of frames degrade accuracy if front-loaded into a single prompt. Use a TODO.md manifest (see below) and have Claude Code work through it top-to-bottom, checking off items as it completes them.

## The TODO.md build manifest

Create (or update) a `TODO.md` in the project root as the live build queue — separate from CLAUDE.md, which holds permanent conventions.

Structure:
- **Components section first** — one entry per shared component, with its Figma link and a one-line prop signature
- **Pages section second** — one entry per page, with Mobile/Tablet/Desktop links grouped together (mobile first, matching Tailwind), and an explicit "Uses:" line naming which components it should reuse
- **Rules footer** — restate the breakpoint-grouping rule and the "flag, don't invent" rule inline so they travel with the file even outside this skill's context

See `references/todo-template.md` for the full template with enterprise-marketing-site example (Navbar/Footer/Hero/FeatureGrid/TestimonialCard/PricingCard + Home/Features/Pricing/About/Blog Index).

## Recommended sequence end-to-end

1. Confirm Figma file uses consistent components across frames (fix in Figma first if not — garbage in, garbage out)
2. Set up Code Connect mappings for repeating components, if a component library exists
3. Draft/update TODO.md: components first, then pages, breakpoints grouped
4. Have Claude Code work the TODO.md top-to-bottom, checking boxes as it goes
5. For content-driven sites, prefer Astro Content Collections with typed schemas over hardcoding copy inline, unless a real CMS is already wired up
6. Senior dev review checks: (a) were components actually reused or duplicated, (b) do breakpoints share one component, (c) does content match the schema, (d) any flagged/missing components from step 3

## Common failure modes to watch for

- **Duplicate near-identical components** appearing because Code Connect wasn't set up or frames weren't visually consistent in Figma
- **Three separate components for one responsive page** because breakpoints weren't explicitly grouped in the manifest
- **Inline hardcoded copy** instead of Content Collections, making the mock harder to extend later
- **Silent invention** of a missing component instead of flagging it — check TODO.md for unflagged gaps before considering a page "done"
