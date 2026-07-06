# TODO.md Template (live build queue)

Worked example for an enterprise marketing site. Replace links/props with the real project's.

```markdown
# Build Queue

## Style Guide

- [] **Figma Style Guide** — [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-10780&m=dev]
- All assets can be foud in src/assets folder. Please use these and move them to work with the astro framework.

## Pages (reuse components above — don't inline markup)

- [ ] **Home**
      URL: /
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2068&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4707&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-10144&m=dev] | Desktop (hover): [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-7573&m=dev]
      Uses:
- [ ] **Web Design**
      URL: /services/web-design
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-1916&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4532&m=dev] | Desktop (hover): [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-7399&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-9980&m=dev]
      Uses:
- [ ] **App Design**
      URL: /services/app-design
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4373&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4373&m=dev] | Desktop (hover): [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-9836&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-9836&m=dev]
      Uses:
- [ ] **Graphic Design**
      URL: /services/graphic-design
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-1649&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4228&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-4228&m=dev]
      Uses:
- [ ] **About**
      URL: /about
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-909&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-3477&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-8978&m=dev]
      Uses:
- [ ] **Locations**
      URL: /locations
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-799&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-3349&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-8869&m=dev]
      Uses:
- [ ] **Contact**
      URL: /contact
      Mobile: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-103&m=dev] | Tablet: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2634&m=dev] | Desktop: [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-8172&m=dev]
      Uses:
- [ ] **Mobile Menu** — [@https://www.figma.com/design/1pciep7fiOojPIXLraK2X3/designo-multi-page-website?node-id=0-2&m=dev]

## Rules for every item

- One page = one set of 3 frames (Mobile/Tablet/Desktop) → one responsive Astro component, not three.
- Check the box only after build + self-review against the frame.
- If a frame needs a component not listed above, stop and flag it don't invent one inline.
```

## Notes on adapting this

- Add/remove component rows to match the actual design system in Figma
- Add/remove pages to match the actual sitemap
- For non-marketing sites (docs, dashboards), swap the page list but keep the same shape: components section first, pages second, rules footer last
- Delete completed items periodically or archive to a CHANGELOG rather than letting the file grow indefinitely across many build cycles
