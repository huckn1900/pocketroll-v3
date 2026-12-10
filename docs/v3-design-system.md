# POCKETROLL 35 — V3 "THE ANALOG EXPERIENCE" · DESIGN SYSTEM

Independent presentation layer (`ui/v3.css`, loaded after `ui/mobile.css`) over the shared
business logic. Derived from `docs/v3-research-report.md`; every rule traces to a researched
principle, not to V2's surface.

## 1. Two materials, one identity

| Material | Used on | Tokens |
|----------|---------|--------|
| Espresso instrument | capture screen housing (leatherette throat), dock island, film edge well, darkroom tank | `--v3-face #221A11`, `--v3-face-2 #191309`, `--v3-well #100B07` |
| Warm ivory paper | instrument band, all sheets (settings / archive / deck / manual), shelf cards, journal, contact sheet | `--v3-paper #F2E8D8`, `--v3-paper-2 #E9DCC3`, `--v3-paper-hi #FBF4E6` |

The camera is an object made of two materials joined at the label band: machined dark above
and around the glass, printed paper below it — the way a real compact carries an engraved
face and a printed label. Sheets leave the object entirely and become paper stock.

- Leatherette: the housing's leftover throat is pebble grain (two 4px radial-dot layers over a
  180° espresso gradient), because the room-claim contract makes that space the camera face.
  Material, never void.
- Paper carries a hairline warm border `--v3-line rgba(43,33,23,.16)`; dark carries
  `--v3-line-d rgba(242,232,216,.14)`. No shadows on paper except the single orange CTA.

## 2. Three type roles, strictly

| Role | Face | Used for |
|------|------|----------|
| Display / engraved | `PC Cond` (bundled subset) | masthead, section headings, engraved labels (FRAMES REMAINING, CAMERA/FILM/ISO, tabs), buttons |
| Interface prose | system sans | notes, hints, vibes, journal placeholders — sentence case |
| Numerals / instrument | `PC Mono` (bundled subset) | ISO, counts, frame numbers, edge print, darkroom step, license code |

Uppercase + wide tracking is reserved for engraved labels and instrument print. Prose never
goes uppercase. No fourth face.

## 3. Colour discipline

- `--v3-orange #E4570F` — action only: shutter, selected state, remaining count, ready,
  darkroom step, focus ring on inputs.
- `--v3-amber #B9893D` — secondary instrument accent: locked/pro chip, warnings.
- Ink on paper `--v3-ink #2B2117`; secondary ink `--v3-ink-2 #6F6252` (≥4.5:1 on paper).
- Selected inverts to espresso-on-paper or paper-on-espresso; never a tint of two hues.
- Per-stock identity lives in the film data (can SVG colours), not in new UI hues.

## 4. Capture screen composition (the signature)

1. Glass runs edge to edge, top of page; the live feed is the page.
2. Top chrome floats on it: translucent espresso gradient, brand plate left, settings chip
   right (44px, blurred). Portrait only — landscape keeps the in-flow stagebar in the rail.
3. Paper instrument band directly under the glass: counter (orange mono numeral, FRAMES
   REMAINING, OF n EXPOSURES / FRAME nn) left; CAMERA / FILM / ISO engraved rows right.
4. Leatherette throat = the camera face (material, not void).
5. Film edge well with sprocket rhythm; thumb island espresso with the orange shutter centre,
   archive left, camera bag right — the shipping convention, nothing else on the row.

No decorative rectangles, no duplicate readouts, no glow on the shutter.

## 5. Components

- **Switch row** `.optsw`: paper-2 slab, 48px min, grid label/switch; on = orange track,
  paper-hi slab. Label and switch never overlap (grid, not float).
- **Buttons**: primary = espresso fill / paper text (display face); secondary = hairline
  outline on paper; one orange CTA per sheet max (GET PRO). Long sentences live in `.btnhint`
  under the button, never inside it.
- **Tabs/filters**: one integrated row, equal 44px cells, centered; selected inverts
  espresso-on-paper; favourites is a chip in the same row, not a second row.
- **Cards**: paper hairline; selected card = espresso border + paper-hi fill (no shadow);
  delete is ghost-outline, arms to espresso invert — management stays quiet.
- **Shelf cards**: paper label with the stock's can SVG (real data colours), brand heading in
  display face, mono spec line, swatch row from the engine — packaging lesson: one system,
  colour-block identity.
- **Journal**: paper-2 notebook, paper-hi inputs, mono labels — the hand writes on paper.
- **Darkroom**: stays fully dark (`--v3-well`); orange mono step + progress. The tank is not
  a paper surface; the ritual keeps its darkness.
- **Contact sheet**: unchanged (already the paper object with lab edge print).

## 6. Invariants carried from V2 (unchanged by V3)

- Touch floor 44px everywhere; smallest printed text 9px = instrument engravings only.
- No page scroll on any viewport; no horizontal overflow; safe-area insets respected.
- BUILD == CACHE (`pocketroll-v3.1`); `ui/v3.css` in sw.js SHELL + CSS network-first.
- Per-body viewfinder iron rule, latent→develop→contact-sheet ritual, data-driven shelves:
  untouched business logic.
- Portrait room-claim contract: no auto margins on claim-measured housing children
  (computed margins resolve to pixels and starve the glass); leftover space falls to the
  housing foot and becomes leatherette.

## 7. Landscape

Rail layout preserved from V2 (face `display:contents`, instruments in column 2). V3 makes
the column-2 card paper with compacted instrument type (24px numeral; 20px + 6/10px padding
under 360px height) so the band fits 200px rails and browser-bar-class windows.

## 8. Owner revision 1 — main camera composition (v3.1)

Owner feedback after the first V3 review; incremental, not a restart:

1. **No header.** The stagebar (brand + settings), the film-name overlay (`.vfmeta`) and the
   faceplate engraving are gone from the DOM. Portrait keeps the top safe area empty and the
   glass runs to it, edge to edge; the reclaimed height belongs to the finder.
2. **One chin, two columns (portrait).** `.status` becomes the lower information section:
   LEFT = the unified camera instrument (`.panel`) — FRAMES LEFT label, the remaining-exposure
   numeral as the primary readout (clamp(38px,12.4vw,50px) PC Mono, orange), the roll's
   arithmetic as one mono line, then a hairline into the secondary register (CAMERA / FILM /
   ISO, label-left value-right, ellipsised); RIGHT = the original 35mm strip (sprockets,
   divisions, numbers, edge print, selection) adapted to the right column, frames centred in
   the well. Settings is not on the main screen: its entry is a round hairline chip beside the
   close button in the camera-deck sheet head (`#openSettings` keeps its id and wiring).
3. **Landscape keeps the rail proportions.** The chin dissolves (`display:contents`) so the
   instrument card sits beside the glass (row 2) and the strip well under it (row 3) — a
   stacked chin card would spend the rotated height and shrink the finder to the 100px floor.
   The rail track cap drops 300px→248px: the taller chin's max-content used to grow the track
   to its cap and squeeze the finder track below the 120px glass floor (rect overlap with the
   chin on inset-emulated 667×375-class rows).
4. Room-claim: the strip now lives inside the chin, so the portrait claim must not subtract it
   twice (`stripIn` guard); landscape room measures the strip alone, as before, because the
   panel is a side item in the rail.