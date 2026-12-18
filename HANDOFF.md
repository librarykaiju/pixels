# HANDOFF: Pixels (pixels.brandonj.ink)

Handoff for an engineer (human or AI) picking up the pixel art editor and Minecraft skin maker. Written 2026-12-18 against `main` at `89c85fd` ("Pixel perfect off by default", 2026-12-02), which is also what's live.

**There is no `CLAUDE.md` in this repo.** The two docs that exist:

- `README.md` (repo): short public overview, run and deploy commands. Accurate.
- `/mnt/project-files/pixels/SETUP.md` (Claude project files, not in git): the long feature-by-feature reference, written as features shipped. Use it to find where a feature lives in the UI. Two parts are stale: it says pixel perfect is "on by default" in one place (it's off now), and its Deploy section describes the old token/copy-folder method (see section 2 for how deploys work now).

---

## 1. Project goal & architecture

**Goal.** A free, public, no-login pixel art editor and Minecraft skin maker at https://pixels.brandonj.ink, usable on desktop and especially on iPad with Apple Pencil. Brandon wanted an Aseprite-class pixel editor plus a skin editor where you paint straight onto a 3D model. Public repo, MIT license, so others can self-host.

```
 Browser (all editing happens here)
   public/index.html ── <script type="module" src="/js/app.js">
        │  app.js imports every other module (no bundler)
        │
        ├── localStorage   drawings (one PNG per layer + index with thumbnails), prefs, recent colours
        └── IndexedDB      imported asset packs (packs.js)
        │
        │ only network call the app makes:
        ▼
 Cloudflare Worker "pixels" (worker.js)  ── custom domain pixels.brandonj.ink, no workers.dev
   /api/*  → Worker runs first:  GET /api/skin/<java-username>
                                   → api.minecraftservices.com (fallback api.mojang.com) → UUID
                                   → sessionserver.mojang.com → textures.minecraft.net PNG
                                   → cached 10 min in caches.default
   everything else → static assets from ./public (SPA fallback to index.html)
```

There is no database, no R2, no secrets, no accounts. Drawings never leave the browser. Moving a drawing between devices means exporting a project file or `.aseprite`.

**Modules (`public/js/`)**

| File | Lines | What it does |
|---|---|---|
| `app.js` | ~3,600 | Everything UI: tools, panels, focus mode, dialogs, pointer/Pencil handling, export, character starter UI, asset browser. The one big file. |
| `doc.js` | ~480 | `Doc` class: layers of RGBA `Uint8ClampedArray`, frames, tags, linked cels, undo/redo, blend modes, line/rect/ellipse rasterisers, colour helpers. |
| `storage.js` | ~200 | localStorage save/load (serialize/deserialize), prefs, downloads incl. iPad share-sheet fallback. |
| `skin.js` | ~220 | Minecraft 64×64 layout: `PARTS` boxes, box-UV faces, mirror texel, copy limb, legacy 64×32 upgrade, slim/classic guess. |
| `preview3d.js` | ~390 | Hand-written WebGL renderer for the skin model: orbit/zoom, walk cycle, picking (which texel is under the pointer) so you can paint in 3D, 3D export renders. |
| `character.js` | ~410 | Character starter: skin tones, eyes, 18 hair styles, facial hair, clothes → separate layers. |
| `rpg.js` | ~350 | Original 16×16 RPG tiles/items/characters/map drawn in code. Free to use. |
| `aseprite.js` | ~280 | Read/write `.aseprite`/`.ase` (layers, groups, tags, slices, palettes, tilemaps). |
| `tilemap.js` | ~80 | Tilemap layers (tileset + cell map). |
| `packs.js` | ~120 | Zip reader (stored/deflate, no libs), PNG decode, sheet slicing, IndexedDB store. |
| `gif.js` | ~130 | Minimal animated GIF encoder. |
| `wheel.js` | ~120 | Colour wheel (hue ring + S/V square). |
| `icons.js` | ~40 | Outline SVG tool icons. |

## 2. Tech stack & dependencies

- **Plain HTML, CSS and ES modules.** No framework, no bundler, no `package.json`, no npm dependencies, no build step. `public/` is served as-is.
- **WebGL 1** (hand-rolled, no three.js) for the 3D skin model. **Canvas 2D** for everything else.
- **Browser APIs relied on:** Pointer Events (pen vs touch for palm rejection, pressure), localStorage (~5 MB cap), IndexedDB, `DecompressionStream` (zip/PNG inflate), Web Share API (iPad/phone export), Fullscreen API, `matchMedia('(pointer: coarse)')` for auto focus mode.
- **Cloudflare Workers** with static assets (`[assets]` in `wrangler.toml`, `run_worker_first = ["/api/*"]`). Free plan: static files don't count against requests, only `/api/skin` does.
- **Security headers** in `public/_headers`: strict CSP (`default-src 'self'`, Cloudflare Insights allowed), `X-Frame-Options: DENY`, nosniff. Any new external script, font or fetch needs the CSP updated.
- **PWA:** `manifest.webmanifest` + icons (`favicon-32`, `icon-180/192/512`, `icon-maskable-512`, all scaled from a 32×32 design; links carry `?v=2` to bust caches).
- **External services:** Mojang APIs only (see Next steps: they block Cloudflare egress).

**Commands**

```sh
cd public && python3 -m http.server 8787   # editor only
npx wrangler dev                           # with the Worker (/api/skin)
npx wrangler deploy                        # deploy (Brandon's wrangler login on Cerebro)
```

**How deploys actually happen.** Pushing to GitHub does **not** deploy; there is no CI. The live site is deployed from a clone on Cerebro (Brandon's Windows PC, where wrangler is logged in to his Cloudflare account):

```
cd C:\Users\Brandon\pixels-gh
git pull
npx -y wrangler@latest deploy
```

Claude sessions on Cerebro have been blocked from running `wrangler deploy` by the permission check, so Brandon usually runs those two lines himself. Ask him before any deploy. Ignore the older `C:\Users\Brandon\pixels` folder and the copy-the-project-folder steps in `/mnt/project-files/pixels/DEPLOY-FROM-CEREBRO.md`; both predate the repo.

**Tests.** None in the repo and no CI. Every change was checked in headless Chrome (often with emulated iPad/iPhone viewports and simulated pointer events), plus `.aseprite` round trips against Aseprite's sample files. Never verified on real hardware: iPad Safari with Pencil, importing an exported skin into the game.

## 3. Key decisions made & rejected alternatives

| Decision | Rejected | Why |
|---|---|---|
| **Save drawings in the browser only** (localStorage) | Family gallery in R2 behind Access login; public share links with abuse limits | Brandon picked "just this browser for now" (2026-11-25). Gets the editor live without a backend; cloud saving can come later. |
| **Public site, no login** | Cloudflare Access like other brandonj.ink apps | Brandon asked for it to be public. |
| **No framework, no build step, no libraries** (own zip, GIF, WebGL, Aseprite code) | three.js, JSZip, gif.js, a bundler | Matches Brandon's other Workers; nothing to install or update; static files deploy as-is; strict CSP stays simple. |
| **Worker only for `/api/skin`** | Calling Mojang from the browser | Mojang sends no CORS headers. |
| **Mojang lookup: minecraftservices first, api.mojang.com fallback, sends a named User-Agent** | Old endpoint only | The old one refused Cloudflare egress. Didn't fix it: both still fail from the Worker (see Next steps). |
| **Asset packs imported from files the user downloads** (PNG sheets or .zip) | App fetching Kenney/OpenGameArt/itch directly | Each site hosts differently, licences vary per pack, and it keeps third-party servers out of the app. Pack licence text is shown when present. |
| **Original RPG art drawn in code** (`rpg.js`) | Bundling someone else's free pack | No licensing questions; free to use anywhere. |
| **Canvas max 512×512** (was 256) | Bigger | localStorage is ~5 MB; autosave fails before the editor slows down. Canvases >256 keep 40 undo steps, not 80, for iPad memory. |
| **Focus mode = one Procreate-style bar across the top**, with category drop-downs, colour as its own button, tool name in the middle | Floating left tool dock (first focus mode) | Brandon didn't like the dock on iPad. Drop-downs reuse the desktop panels (moved in while open), so nothing is missing. |
| **Touch devices open in focus mode automatically** (`pointer: coarse` + touch-point check, since iPads report as Mac) | Manual toggle only | Brandon's request. Leaving focus mode on touch is remembered; `?nofocus` skips it. |
| **Export on iPad/phones via the Web Share sheet**, file built inside the tap; "Save your file" window as fallback | Plain `<a download>` | iPad browsers ignore it or hide the file in Files › Downloads. Share sheet only opens directly after a user gesture. |
| **Pixel perfect off by default** (remembered once toggled), and keeps deliberate L corners (≥2 px in and out) | On by default; deleting every stair corner | Brandon reported L corners vanishing, then asked for it off by default (2026-12-02). |
| **Outline SVG icons, right-angle undo/redo, plain eye icon** | Pixel-art icons, emoji | Brandon found the pixel icons hard to read. |
| **Skin limits accepted**: hair spikes can't stick out past the hat layer | — | A skin only paints a fixed cube plus a hat layer half a pixel out. Faked depth with shading instead. |
| **MIT license, public repo** | No licence | Brandon chose MIT when creating the repo. |
| **3D export renders lit from the camera side** for front, ¾ and back | One light | Otherwise the back view is in shadow. |

## 4. Current file/folder structure

```
pixels/                         github.com/librarykaiju/pixels (public, MIT)
├── README.md                   public overview, run/deploy
├── LICENSE                     MIT
├── worker.js                   /api/skin/<name> + static assets
├── wrangler.toml               Worker "pixels", custom domain pixels.brandonj.ink, assets from ./public
├── .gitignore                  node_modules, .wrangler, .dev.vars, .env
├── HANDOFF.md                  this file
└── public/                     the whole editor, served as-is
    ├── index.html              markup for every panel and dialog; loads js/app.js as a module
    ├── _headers                CSP and security headers
    ├── manifest.webmanifest    PWA manifest
    ├── favicon.svg, favicon-32.png, icon-180/192/512.png, icon-maskable-512.png
    ├── css/app.css             all styles (desktop, focus bar, phone strip)
    └── js/                     modules listed in section 1
```

Outside the repo, in the Claude project files at `/mnt/project-files/pixels/`: `SETUP.md` (feature reference), `DEPLOY-FROM-CEREBRO.md` (stale), a duplicate of `public/`, `worker.js`, `wrangler.toml` (same code; icon PNGs differ only in compression), ~35 feature screenshots, `app-icon-mk2-512.png` (current icon source), and `repo/pixels-main.bundle` (an old git bundle). Treat GitHub as the source of truth; the project-files copy was the pre-repo working folder.

## 5. Immediate next steps

1. **Fix or drop "load skin by Java username".** It has been broken since launch: both Mojang lookups return errors from Cloudflare Workers (they work from Cerebro), so the Worker answers 502 "Mojang didn't answer". On 2026-11-25 Brandon was offered three choices: use mc-heads.net as a fallback (typed usernames go to that third-party service; arm type guessed from pixels), drop the username box, or leave it. **He never picked.** A mc-heads fallback was built and stub-tested in that thread but never committed. Ask him before adding a third-party service. Logging the upstream status codes in `skinFor()` would confirm the block first.
2. **Test on real hardware.** iPad Safari with Apple Pencil (palm rejection, pressure, focus bar, share-sheet export into Photos/Files) and importing an exported skin into Java and Bedrock. Brandon reported export issues on iPad before the share-sheet fix; whether "Save Image" now lands in Photos was never confirmed back.
3. **Automate deploys** (optional, Brandon's call). A GitHub Action running `wrangler deploy` on push to `main` would remove the dependency on Cerebro. Needs a Cloudflare API token that Brandon adds as a repo secret himself. Offered on 2026-12-02, not taken up.
4. **Split `app.js`.** At ~3,600 lines it holds every panel and tool. Pulling out tools, focus mode, export and the character/asset dialogs into modules would make changes safer. No behaviour change, so it needs a careful before/after click-through since there are no tests.
5. **Add a smoke test.** Even a Playwright script that loads the page, draws, switches to skin mode, rotates the model and exports would catch regressions that so far have only been checked by hand.
6. **Known rough edges** from the build thread: braids look busy on very light hair colours; on the shaggy mohawk the shaved sides pick up hair colour (grey with black hair); tilemap layers are the same in every frame and are saved to `.aseprite` as plain pixels; Tile mode lost its shortcut when W became the magic wand.
7. **Later, if Brandon wants it:** cloud saving or share links (the rejected options in section 3; would need R2/D1 and abuse limits since the site is public), and drawings that follow him between devices.
8. **Refresh `/mnt/project-files/pixels/SETUP.md`** (pixel-perfect default, deploy section) or point it at this file.
