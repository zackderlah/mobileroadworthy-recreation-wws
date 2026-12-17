# Mobile Roadworthy Toowoomba — WWS recreation

Static Astro recreation of https://mobileroadworthytoowoomba.au for import into Working Websites Studio (New Website → Import from GitHub).

- Routes: /, /about-us, /contact, /vehicle-safety-inspection-services (one page file per URL in `src/pages`).
- Editable copy, links, image paths, menu and form labels: `src/cms/content.json` (route-keyed `pageContent`).
- Layout: `src/styles/layout.css`, generated from the live site's measured geometry at 1440 / 1024 / 768 / 390 px.
- Images and icons: `public/assets/` (no hotlinks). Forms do not submit (no endpoint wired).

Build: Node >= 22.23.4, `npm ci && npm run build`.
