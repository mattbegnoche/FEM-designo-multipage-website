# Build Queue

## Style Guide

- [x] **Figma Style Guide** — [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-10780&m=dev]
      Colors: peach #E7816B, light peach #FFAD9B, black #1D1C1E, dark grey #333136, light grey #F1F3F5, white.
      Type: Jost (400/500). H1 48/48, H2 40/48 +2px, H3 20/26 +5px, body 16/26, nav/buttons 14–15px uppercase tracked.
      Breakpoints: mobile 375, tablet 768, desktop 1440 (built mobile-first with Tailwind).
- [x] Assets live in `src/assets/` (per-page folders with mobile/tablet/desktop variants) — import via `astro:assets`.

## Components (build these first, in order)

- [x] **Layout** — base HTML shell, fonts, Header + Footer, optional CTA slot.
      Props: title, description, showCta (bool, default true).
- [x] **Header** — logo-dark, nav (Our Company / Locations / Contact), hamburger + mobile menu ([@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2&m=dev]).
- [x] **Footer** — dark bg, logo-light, nav, Central Office address + contact, social icons.
- [x] **CallToAction** — peach card overlapping footer. "Let's talk about your project" + Get in touch button.
- [x] **Button** — light (white bg, on peach) and dark-on-light variants, hover light-peach.
- [x] **ServiceCard** — image card linking to a service page (used on Home + bottoms of service pages).
      Props: title, href, image(s), large (bool).
- [x] **ProjectCard** — project image + peach title + description, hover peach overlay.
      Props: title, description, image.
- [x] **FeatureCard** — circle illustration + title + body (Passionate/Resourceful/Friendly).
- [x] **LocationsStrip** — 3 country illustration circles + See Location buttons (About, Contact).
- [x] **PageIntro** — peach hero for the three service pages. Props: title, body.
- [x] **ContactForm** — name/email/phone/message + submit, inline "Can't be empty" validation.

## Pages (reuse components above — don't inline markup)

- [x] **Home**
      URL: /
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2068&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4707&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-10144&m=dev] | Desktop (hover): [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-7573&m=dev]
      Uses: Layout, Header, Footer, CallToAction, Button, ServiceCard, FeatureCard
- [x] **Web Design**
      URL: /services/web-design
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-1916&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4532&m=dev] | Desktop (hover): [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-7399&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-9980&m=dev]
      Uses: Layout, PageIntro, ProjectCard, ServiceCard, CallToAction
- [x] **App Design**
      URL: /services/app-design
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4373&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4373&m=dev] | Desktop (hover): [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-9836&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-9836&m=dev]
      Uses: Layout, PageIntro, ProjectCard, ServiceCard, CallToAction
- [x] **Graphic Design**
      URL: /services/graphic-design
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-1649&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4228&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4228&m=dev]
      Uses: Layout, PageIntro, ProjectCard, ServiceCard, CallToAction
- [x] **About**
      URL: /about
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-909&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-3477&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-8978&m=dev]
      Uses: Layout, LocationsStrip, CallToAction
- [x] **Locations**
      URL: /locations
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-799&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-3349&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-8869&m=dev]
      Uses: Layout, CallToAction
- [x] **Contact**
      URL: /contact
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-103&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2634&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-8172&m=dev]
      Uses: Layout (showCta=false), ContactForm, LocationsStrip
- [x] **Mobile Menu** — [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2&m=dev] (built into Header)

## Rules for every item

- One page = one set of 3 frames (Mobile/Tablet/Desktop) → one responsive Astro component, not three.
- Check the box only after build + self-review against the frame.
- If a frame needs a component not listed above, stop and flag it — don't invent one inline.
