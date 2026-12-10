# POCKETROLL 35 — V3 "THE ANALOG EXPERIENCE" · RESEARCH REPORT

Stage 2 input research, run before any V3 code. Four angles: real analog cameras, vintage film
packaging, photography editorial design, current premium camera-app UX + platform guidance.
Every external claim carries its source; design-history reading is labelled as analysis.

## 1. Real analog cameras — principles, not copies

Reading (design analysis of well-documented bodies; no source needed for the interpretation,
sources where the record is quoted):

- **Olympus Trip 35** — zone-focus dial + one shutter button: every control maps to exactly one
  function; nothing decorative survives. Principle: **one control, one function, engraved meaning**.
- **Contax T2** — compact titanium slab, engraved plate names: the body *states itself* once,
  quietly. Principle: **identity is engraved, not repeated**.
- **Canon AE-1** — top plate clusters controls by when the hand uses them (shutter advance right,
  dials left under the other hand). Principle: **controls group by frequency and hand, not by topic**.
- **Leica M** — framing preview lever, brightness frames in the finder: information appears only
  when the eye asks for it. Principle: **readouts earn their place; restraint is premium**.
- **Nikon FM series** — raised, oiled numerals on dials; shutter speed chosen by feel as much as
  sight. Principle: **mechanical feedback (detent, resistance, sound) is part of the interface**.

Transfer to V3: engraved plate for identity (once per screen family); instrument numerals in
mono; controls placed by thumb frequency (shutter dead-centre bottom); every mark must carry
function (this project already enforces it — the per-body viewfinder iron rule).

## 2. Vintage film packaging — the label system

Sources: [Japan Camera Hunter — Top 10 Film Packaging Designs](https://www.japancamerahunter.com/2018/05/top-10-film-packaging-designs-time/);
[Curio — Kodak Film 1935 design system](https://designbycurio.com/kodak-film-1935);
[Photrio — old film box discussion](https://www.photrio.com/forum/threads/old-film-box-swoon.12731/).

- Packaging reads as **paper first**: warm ivory/cream stock, one signal colour per family
  (Kodak: chrome yellow + signal red + filmstrip geometry), deep brown type.
- Label anatomy: **brand band → stock name in the largest type → ISO badge → format/length line**;
  differentiation between stocks happens through **colour blocking + era typography**, never
  through inventing new shapes.
- Authentic details that carry information: **edge print, frame numbering in mono, sprocket
  rhythm** — decoration only where it was printed for a reason.
- V3 rule derived: film cards = paper labels (ivory ground, one stock colour block, mono ISO
  badge); the shelf differentiates stocks by colour block + name typography, inside one system.

## 3. Photography editorial — hierarchy and margins

Sources: [Aperture — behind the scenes of the design refresh](https://aperture.org/editorial/behind-the-scenes-of-aperture-magazines-design-refresh/);
[HSM University — photobook grid, layout and typography](https://hsmuniversity.org/us/course/phot-430-exhibition-and-photobook-design/lesson-4-photobook-design-grid-layout-and-typography);
[Design Instruction — editorial type system & pacing](https://designinstruction.info/Editorial-Design/type-pacing.html).

- Three type roles, strictly: **display** (personality, only large/short — headlines, big numerals),
  **clean sans** (interface prose), **mono** (numerals, instruments, edge print). No fourth face.
- "Bold but never at the expense of functionality" (Aperture refresh interview).
- Margins are meaning: **generous margins = calm and value; tight/full-bleed = immediacy**
  (photobook lesson). Archive sheets breathe; the capture screen goes tight around the image.
- Captions sit on the image grid, small, aligned; section labels are restrained — not everything
  uppercase, wide-tracked and bold. V3 rule derived: uppercase reserved for engraved labels and
  instrument print; prose stays sentence case.

## 4. Current premium camera-app UX + platform guidance

Sources: [mobileappdesign.io — Camera app UI: how shipping apps design the capture screen (2026-08)](https://www.mobileappdesign.io/blog/camera-app-ui);
[ScreensDesign — NOMO CAM breakdown](https://screensdesign.com/showcase/nomo-cam-point-and-shoot);
[dezzayn — Halide UI study](https://dezzayn.com/apps/halide);
[Frame & Focal — Halide Mark III preview](https://frameandfocal.com/post-processing/halide-mark-iii-previewed-one-tap-color-grading-hdr-and-a-new-ui);
platform docs: [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/),
[Material Design 3](https://m3.material.io/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

- **The viewfinder is a layer; chrome floats on it**: full-bleed preview, dark semi-transparent
  thin chrome; "every point of it you cover with an opaque panel is framing information you have
  taken away" (mobileappdesign). V2 already obeys this in spirit; V3 keeps the capture screen
  image-dominant with instrument chrome *around* the glass, not over it.
- **Bottom-block convention**: shutter centre, last capture one side, flip other — "treat as a
  convention rather than a decision"; anything else lives in the top bar, a strip, or a sheet.
  Pocketroll V3: shutter centre; archive + camera entries flank; nothing else on the capture row.
- **NOMO CAM**: per-camera skeuomorphic interfaces, tactile shutter/wind sounds, delayed
  development as an event; its known friction = long vertical store list, "categories, search or
  filtering" named as the improvement — Pocketroll's category-tab shelf already answers this.
- **Halide**: viewfinder that gets out of the way; Mark III rebuild aligns to HIG with haptic
  feedback on every control — premium = restraint + feedback, not ornament.
- Platform floors: HIG ≥44pt targets; M3 48dp minimum; WCAG 2.2 §2.5.8 target size ≥24×24 CSS px
  (AA) and §2.4.11 focus not obscured. Pocketroll's existing 44px floor already exceeds all three.

## 5. What V3 must therefore do (bridge to the design system)

1. **Two materials, one identity**: espresso/charcoal camera face for the shooting instrument;
   warm ivory paper for film labels, contact sheet, archive journal. Orange stays the action
   colour; amber becomes the secondary instrument accent.
2. **Three type roles only**: editorial display (identity/headings), interface sans (prose,
   controls), mono (ISO, counts, frame numbers, edge print) — defined as a scale in the design system.
3. **Engraved, not printed**: model names and stock names sit on engraved plates/labels once per
   surface; no repeated brand stamps.
4. **Per-stock colour blocks** on paper labels inside one system (packaging lesson), fed by real
   film data only.
5. **Mechanical feedback**: keep the per-body shutter voices; add press-state depth (no glow).
6. **Capture screen**: image dominant, bottom convention, instrument chin *below* the glass.
7. **Contact sheet & archive as photographic objects**: paper ground, grid discipline, captions on
   the grid, generous margins on browsing sheets, tight margins on the capture screen.

Nothing here copies a named product's interface; each decision is extracted from a documented
principle above and re-expressed for Pocketroll 35.