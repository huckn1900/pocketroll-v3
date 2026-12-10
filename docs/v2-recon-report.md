# POCKETROLL 35 — V2 COMPLETE RECONSTRUCTION · QA & DEPLOYMENT REPORT

Stage 1 of the two-version overhaul ("THE DARKROOM LANGUAGE", owner-approved direction —
refined, not redesigned). Branch `ui-overhaul-preview`. Deployed line:
**https://huckn1900.github.io/pocketroll-v2/** (owner-authorized preview only).
Production (`pocketroll35.pages.dev`, `huckn1900.github.io/pocketroll`, licensing, Payhip,
user data, capture/simulation engines) untouched; nothing merged.

## 0. Protection & rollback

- Pre-work inspection: single worktree, clean tracked tree at `26bebbb`, no remotes configured
  (pushes by explicit URL), production lines untouched.
- Rollback point: branch **`backup/v2-darkroom-pre-reconstruct` @ `26bebbb`** (pre-reconstruction
  V2). Rollback = `git push <v2-repo-url> backup/v2-darkroom-pre-reconstruct:main`, then
  trigger a Pages rebuild; the previous artifact also exists as zip v3.
- Commits this stage: `e7339d0` → `785d2a4` → `db04860` → `52bc962` → `a4a850e` (HEAD).

## 1. Corrections delivered (owner issue list)

| # | Area | Correction |
|---|------|------------|
| A | Viewfinder | bezel double-ring (1px+9px well+10px hair) removed → single hairline edge + soft drop; glass carries only body-functional marks (frame inset, readouts, AE-L); duplicate glass-corner ISO removed (ISO now lives once, in the panel); no new decorative markings added |
| B | Header/spacing | stagebar padding 10/8/16, glass anchored under the bar (no dead void above it), face band below glass became the face plate |
| C | Shutter & island | shutter 64→56px, halo ring + heavy drop removed, island margins 14→18px, gap 18px, softer island shadow; side entries stay 48px (≥44 floor) |
| D | Info panel | rebuilt as instrument rows CAMERA / FILM / ISO with real selected data (brand prefix from film record: `KODAK GOLD 200`; ISO bare number; can mark kept as a 13px glyph) |
| E | Counter | rebuilt: `36` primary · `FRAMES REMAINING` · `OF 36 EXPOSURES` · `FRAME 04` secondary stack; exposure math untouched |
| F | Film strip | sprocket rhythm added to the dark well (top/bottom perforation bands), selected frame keeps orange hairline, horizontal scroll unchanged |
| G | Settings | switch rows rebuilt as grid (independent label/switch areas, 48px rows, 36×20 switch, knob travel fixed); sections reordered Print Options → Camera → Camera Permissions → User Manual → Pro Purchase → License Activation; long button labels split into short button + hint text; coderow input/button aligned 48px; getpro full-width |
| H | Archive | filters rebuilt as one integrated 4-column row (BY ROLLS / ALL FRAMES / LAB SCANS / ★ FAVORITES) centered, equal, 44px; favourites no longer dangles on a second row; record-card hierarchy (title print-cream, metadata dim, thumbnails aligned 3/2); delete visually secondary (outline) with cream-inverted armed state |
| I | Global | inverted selected card prose switched to print-ink (#574f45 on cream, was dim-on-cream); back-door label split; face plate engraving `35 MM · POCKETROLL 35`; landscape rail restored (see §3) |

## 2. Mobile QA (headless-Chrome CDP emulation — NOT real devices)

- 37-viewport matrix (`test/device-matrix.mjs` vs local tree): **37/37 clean, 0 problems** —
  includes the five acceptance viewports 375×667 / 390×844 / 393×852 / 402×874 / 430×932.
- Touch floor: min tap 44px on every viewport (`tap44` true, `tapSmall` empty; deck/gallery/
  settings smallest tap 44).
- No page scroll (scrollH == innerH everywhere), no horizontal overflow, no inset clashes,
  no overlapping stage/status/dock pairs, no duplicate indicators (`dupes` all 1, flash 0),
  theme-color `#161009` on every row.
- Smallest printed text 9px = instrument engravings (face plate / film edge print), by design.
- Landscape: rail layout restored for all 10 landscape viewports incl. the ≤340h browser-bar
  variants (the previous stage's known limitation is fixed, not documented around).

## 3. Landscape rail fix (root causes, for the record)

- v2 had moved `.status` inside `.vfbox`; the rail grid expects it as a column-2 grid item →
  the face dissolved (`display:contents`) in landscape so finder/instruments/strip rejoin the
  grid as designed.
- `ui/mobile.css` loads after the page `<style>`, so its `body{}` padding shorthand cancelled
  the rail reservation; the landscape block re-asserts all four padding edges there.
- Selector strength: `.vfbox .status` (0-2-0) beats bare `.status` — landscape/360h overrides
  carry the `.vfbox` prefix.
- The portrait room-claim is skipped in landscape (`matchMedia` guard); the rail path clears
  the glass inline size once per rotation (`railMeasured`) and measures the column from CSS.
- Pitfall avoided twice: flex `auto` margins are measured by `getComputedStyle().marginTop` as
  resolved pixels — the claim math must never measure an auto margin (slack absorption lives on
  `.vf-stage` margin-bottom instead).

## 4. Functional regression (all actually run)

| Suite | Result |
|-------|--------|
| controls-check | 68 checks · 0 failed |
| features-check (`?autoshot=1&date=1&cam=af35m`) | PASS incl. date-stamp pixels + contact sheet 1056×522 |
| viewfinder-check | 18 bodies · failures [] · marks drawn == declared per body |
| roll-check | ALL GREEN (roll lifecycle, develop, archive, scans) |
| license-check | PASS (F1–F4 paths) |
| pwa-check | OFFLINE_NAV PASS with new SHELL |
| deploy-surface-check | ok · 28 shell entries · 14 page scripts |

Capture, flash, film switching, camera switching, exposure count, development, contact sheet,
archive, settings, pro purchase entry, license activation all exercised by the suites above.

## 5. Deployment (authorized preview only)

- O9 gate executed: `ui/mobile.css` added to `sw.js` SHELL (precache), CSS added to the
  network-first CODE list, `BUILD`/`CACHE` bumped together to `pocketroll-v65.4` in one commit
  (`a4a850e`) so stale cached CSS cannot override the new one.
- Pushed `ui-overhaul-preview @ a4a850e` → `huckn1900/pocketroll-v2:main`; Pages live.
- Public verification (cache-busted): `app.js` contains `pocketroll-v65.4`; `sw.js` carries
  CACHE v65.4 + SHELL `ui/mobile.css`; `ui/mobile.css` served 32,585 chars (no DOCTYPE
  fallback); manifest and index theme-color `#161009`; index links `ui/mobile.css`.
- Public mobile check at 390×844: scroll-locked 844, stage 336×252, screenshot
  `test/out/v2-live-390.png`.
- Rollback confirmed possible: backup branch + zip v3.

## 6. Modified files (26bebbb..HEAD)

`app.js` · `film/roll-manager.js` · `index.html` · `sw.js` · `ui/mobile.css`
(+ evidence screenshots under `test/out/`, `scratch/verify-v2-live.mjs`, this report)

## 7. Screenshots (this stage)

`v3-main-recon4-390.png` main · `v3-settings-390.png` settings · `v3-archive-390.png` archive ·
`v3-deck-roll-390.png` roll page · `v3-deck-bag-390.png` camera bag · `v3-filmselector-390.png`
film selector · `v3-darkroom-390.png` darkroom · `v2-live-390.png` public line.
Before/after pairs against the previous stage's `v2-*` shots live in the delivery zip.

## 8. Safety statement

No production resource was read-modified-written at any point: no deploy to CF Pages or the
production GH line, no merge into `master`, no change to licensing, Payhip, payment logic or
user data. Production integration remains gated on explicit owner approval.