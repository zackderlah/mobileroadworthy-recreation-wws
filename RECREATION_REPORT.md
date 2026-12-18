# Recreation report — mobileroadworthy

Source: https://mobileroadworthy.com.au · Routes: /about-us, /contact, /, /vehicle-safety-inspection-services

## Proof: original vs the site imported into WWS
The repo was imported into WWS (Import from GitHub, public repo, no token), the draft's saved pages were rendered with WWS's own exporter
(the same build Publish runs) and compared with the live original at 1440, 1280, 768, 390 px. Cells are the share of differing pixels
(and the full-page height difference). Side-by-side images (original | WWS | difference) are kept with the migration runner under
`runner/state/proof/`.

| Route | 1440px | 1280px | 768px | 390px |
|---|---|---|---|---|
| /about-us | 1.2% (h +0.1%) | 1.3% (h +0.1%) | 0.4% (h +0%) | 0.8% (h +0%) |
| /contact | 0.9% (h +0%) | 1% (h +0%) | 1.2% (h +0%) | 2.2% (h +0%) |
| / | 0.4% (h +0.1%) | 0.5% (h +0.1%) | 1% (h +0%) | 0.6% (h +0%) |
| /vehicle-safety-inspection-services | 1.5% (h +0%) | 4.6% (h +0%) | 1% (h +0%) | 1.1% (h +0%) |

Largest height difference: 0.1%. Worst pixel difference: 4.6% (/vehicle-safety-inspection-services at 1280px).

## Checks beyond pixels
- Every link and button clickable over its box and its text, with the pointer cursor; menu items navigate: pass
- Every link on the original exists in WWS: **3 failing** (tel:0438212388 /about-us@390; tel:0438212388 /@390; tel:0438212388 /vehicle-safety-inspection-services@390)
- Every text block on the original is present in WWS: pass
- Hover states match the original: pass
- Editor view (12 page/breakpoint views): **13 hidden, 16 out of bounds** (About Us Desktop; About Us Tablet; About Us Mobile; Contact Desktop; Contact Tablet); 9 sections show the editor's dark stage (transparent section on a transparent page)

## Settings applied to the imported draft (not yet set by the importer)
- Page background: transparent (full-width backdrops sit at negative z and an opaque page background hides them). The editor shows its dark stage through a transparent page, so the generator also paints the page colour as the lowest backdrop object of every section.
- Desktop scale-up: 1.25 (the generator emits the 1440 design at 0.8x so WWS's 1024-px column scales back to the original size).
- Menu: hamburger set per breakpoint where the original shows one.
- Hover states (button fill/text swaps) are rebuilt as a transparent hover button laid over the element, taken from the hover capture in the dump.

## Known differences (WWS limitations, not content problems)
- Buttons with a border are rebuilt as a bordered box with the label as linked text (WWS's Button has no border), so they are no longer WWS Button objects.
- The hamburger icon is WWS's own: set to a dark 3-bar icon at about the original size and position, but the bars are thinner.
- Between 1024 and 1199 px WWS shows the desktop design where the original has its own layout.
- Form submission is not wired (no endpoint).
