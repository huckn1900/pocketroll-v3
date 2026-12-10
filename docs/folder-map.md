# FOLDER MAP — film filter app

Where everything lives, so a delivery is always one folder away.

## Root = the app source (tracked by git)

| Path | What it is |
|------|------------|
| `index.html` `app.js` `sw.js` `manifest.webmanifest` | the PWA itself |
| `ui/` | presentation layers: `mobile.css` (V2 darkroom), `v3.css` (V3 analog) |
| `camera/` `film/` `storage/` `licensing/` | engine modules |
| `assets/` | fonts, films.json, cameras.json, brand/ |
| `scripts/` `test/` | build/patch + check suites |
| `docs/` | reports, design systems, this map |
| `payhip/` `reels/` `pocketroll-src/` | commercial + source bundles |

## Deliveries — one folder per update (never overwritten)

`releases/vN/` — `pocketroll35-ui-preview-vN.zip` + `MANIFEST.txt`.
**Every new update gets the next free vN folder and is presented from there.**
v1 initial · v2 second iteration · v3 pre-reconstruction V2 (rollback era @26bebbb) ·
v4 V2 reconstruction complete (deployed pocketroll-v2 @a4a850e) · v5 V3 first pass ·
v6 V3 complete (deployed pocketroll-v3 @8e08e1d). See `releases/README.txt`.

## Archive (gitignored, kept for the record)

| Path | What it is |
|------|------------|
| `archive/zips/` | 15 historical production / source / github-test snapshot zips |
| `archive/shots/` | 23 old root-level `shot-*.png` calibration & UI shots |
| `archive/list.txt` | old bundle list |

## Working areas (gitignored)

| Path | What it is |
|------|------------|
| `scratch/` | probes, one-off scripts, Chrome profiles, zip staging (`scratch/zip/`) |
| `scratch/shots-old/` | old one-off UI screenshots (ui-*.png) |
| `scratch/logs-old/` | old probe/matrix text logs |
| `test/out/` | committed evidence screenshots + suite artifacts |

## Rules that keep this map true

- New delivery → `releases/vN/` + MANIFEST + present; never touch old vN folders.
- New evidence screenshot → `test/out/` (committed) and copied into the release's zip.
- Big binaries (zips, profiles, shots) stay in gitignored areas; the repo stays light.
- Source changes land on the working branch; production lines are never merged into.