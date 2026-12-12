# Pocket Printer – handover notes

State as of **v0.40** (12 Dec 2026). Everything lives in a single file, `index.html`, served by GitHub Pages at <https://wombatbat.github.io/pocket-printer/>.

## Purpose

A Christmas 2026 gift for Kacper's sister: a web app for printing photos (taken with a Kodak Charmera, transferred to her iPhone/iPad) on an **MXW01** Bluetooth thermal printer, sold as an AgoDeo set; its official app is Fun Print. It runs in **Bluefy** on iOS, because iOS Safari has no Web Bluetooth. Chrome/Edge on desktop work too.

## Hardware facts (measured on the real printer)

| Fact | Value / finding |
|---|---|
| BLE name | `MXW01` (no service UUID in the advertisement, so the picker uses a name-prefix filter, with a "show all devices" fallback) |
| Service / characteristics | `AE30`: `AE01` control (write), `AE02` notify, `AE03` data (write without response) |
| Packet | `22 21 <cmd> 00 <lenLo> <lenHi> <payload> <crc8(payload), poly 0x07> FF` |
| Print width | 384 dots, 8 dots/mm (48 mm), aspect 1:1 (20×20 mm square measured within 1 mm) |
| 1-bit data | 48 bytes/line, **bit 0 = leftmost pixel**, 1 = black |
| HD (4-bit) data | 192 bytes/line, **high nibble = left pixel**, value 0 = white … 15 = black; print request mode byte `0x02` (1-bit = `0x00`) |
| Print request | `A9` payload `[lines lo, lines hi, 0x30, mode]`, reply payload `00` = OK; minimum 90 lines |
| End of data | `AD 00`, then the printer sends `AA` when finished |
| Intensity `A2` | **Ignored**: 0, 93, 140, 201 and 255 all print identically. Not sent any more. |
| Status `A1` | Reply payload: `[0]` state (1 = printing), `[3]` battery %, `[4]` head °C, `[6]` error flag, `[7]` error code. Also sent unprompted about every 5–7 s while printing. Bytes `[8..9]` vary (0x00b8 … 0x011a), meaning unknown. |
| `AE 10` | Unprompted "buffer filling" hint. Fires when about **20 KB** is waiting (well before data is lost) and repeats about once a second. |
| Buffer | Holds about 32 KB. The printer starts printing while data is still arriving. If it runs dry for a moment it **ends the job silently** (sends `AA` early). |
| Speed | 1-bit: about 35–40 lines/s. HD: about **14–15 lines/s regardless of darkness** (a darkness-based model was tried in v0.19 and was wrong). Blank lines print almost instantly. |
| Head heat | HD heats the head from about 25 to 47 °C within one print. Battery drops about 8% per HD print even while charging. |
| iOS / Bluefy | Writes with 0 ms delay get **silently dropped**. 182-byte chunks with 15 ms delay are reliable. If the page goes to the background or the screen locks, sending stalls and the print gets cut off. |

## Image findings

- **1-bit dot gain:** dots spread a lot, so mid-tones print much darker than a naive dither. Fixed by a gamma of 1/n on lightness before dithering, with **n = 2.5** (the "Dot-gain fix"). Paper-look preview: each dot is drawn at **1.5×** size, taller along the feed.
- **HD printed darkness per level**, measured from a photographed wedge (`HD_PRINT`): `0,0,0,.10,.22,.33,.39,.49,.56,.63,.71,.87,.96,.96,.96,.96`. Levels **1–2 print white**, so they're skipped. **5 ≈ 6**, and **12–15 are the same black**.
- **HD heat build-up:** in large dark areas everything prints darker than on the wedge. It's modelled with a running average of the energy of recent lines (`HEAT_START .4, GAIN 3, MAX .6`), used by both the quantizer and the preview.
- **HD defaults:** Green colour filter, local contrast 1.0, Tone 1.5. **1-bit defaults:** Orange filter, local contrast 0.6, dot-gain fix 2.5.
- **Colour filters** (B&W channel mix) matter a lot: skin and blue sky have nearly the same luminance.
- The preview is now trustworthy for choosing settings. The remaining small difference is paper texture and head streaks.

## Transfer / pacing (current design)

- The page tracks how many lines the printer has probably finished. Blank lines take 1/80 s, HD lines 1/15 s, 1-bit lines 1/30 s. It keeps about **16 KB** waiting, below the 20 KB hint threshold.
- On `AE 10` it brakes for 0.7 s and continues about 3% slower. A permanent slowdown made light photos run dry.
- Near the end, once everything left fits (≤ 24 KB and no hint seen yet), it sends the rest in one go.
- **Cool-down queue:** waits until the head is ≤ 35 °C before starting. Since v0.29 this applies to **every print** by default ("Also wait in 1-bit mode" is checked by default and saved in `pp-coolAll`), because fast, dark 1-bit prints overheat too. Before that, only HD and poster tiles waited.
- **While printing:** a full-screen overlay, a screen wake lock, and a log warning if the page goes to the background.
- Verified in a simulator (printer at 11–17.5 lines/s: no data lost, complete prints) and on the real printer ("solved").

## Features in v0.21

- Test sheets for 1-bit and HD, and a Photo tab with auto-rotation (landscape turned to fill the strip), ↺ ↻, brightness, contrast, colour filter, local contrast, dot-gain fix / tone.
- Print modes: Standard 1-bit and HD 4-bit.
- 1-bit **styles** ported from the "Termolab" artifact: Standard, Engraving, Soft photo, Newspaper, Game Boy, Comic, Negative (CLAHE, bilateral denoise, levels, clarity/sharpening, posterisation, contours, 11 dithering kernels). Clustered and solid styles use a weaker dot-gain fix (`dg`). **Not yet checked on paper.**
- A "What's new" banner and version label, and a log with a Copy button.

## v0.22: simple layout for the sister

- Main view: Connect printer (always the full device list, pick MXW01; battery shown in the pill), sticky preview, Choose photo, ↻, style chips, Brightness, Contrast, Sharpening (= local contrast; for Termolab styles a multiplier on the style's clarity/sharpening, remembered per style), Colour filter, Print.
- Advanced (link at the bottom): Experimental HD, dithering, dot-gain fix / Tone, exact dots + dot size, test sheet, status/battery, all print settings, log with "Copy log for Kacper", reset to defaults.
- Errors are shown as messages above Print (no paper, refused, cut off, disconnected, no Web Bluetooth screen).
- Decided: HD looks worse than the lo-fi 1-bit styles, so it's experimental. "What's new" stays until v1.0. Looks, themes and language come in a later stage.

## v0.23: poster layouts

- Layout chips: Single, Poster 2×2 / 3×3 / 4×4. The whole picture is processed at full poster size (so dithering runs continuously), then sliced into 384-dot-wide tiles, printed row by row from the top left, one job per tile.
- **Window** mode: frame between tiles = 2 × paper margin (Advanced → "Paper margin per side", default 4.5 mm = 36 dots, **still to be measured**). The image part behind the frames isn't printed. Each tile job has M blank lines above and below the picture, so the frame is the same width on all sides. **Puzzle** mode: no gaps.
- Cut marks: 2-line, 16-dot ticks at both edges of the print area at the start of each job; the last tile gets a closing mark.
- Between tiles: 2.5 s pause (`TILE_PAUSE_MS`) and a head-temperature check (cool-down applies to 1-bit too for posters). Feed only after the last tile. "Stop after this tile" in the overlay (it also stops a cool-down wait right away).
- Verified with a simulated printer; not yet printed on paper.

## v0.24: text mode

- Photo / Text tabs above the controls. Text: textarea, 7 system-font chips (Sans, Rounded, Serif, Elegant, Typewriter, Handwriting, Marker – the named fonts exist on iOS, other systems fall back), size 14–160 dots (shown in mm), bold, left/centre/right. Settings and text are remembered (`pp-text`).
- Greedy word wrap at spaces, typed line breaks kept; a word wider than a full line is split between characters (grapheme-aware via `Intl.Segmenter`, so emoji sequences aren't torn apart).
- Two layers: letters are drawn black and thresholded (crisp); emojis are drawn in colour on their own transparent layer and run through the same pipeline as photos (`toneAndDither`, shared with `buildPhoto`). Ink is kept only where the emoji layer's alpha ≥ 24, so styles like Negative don't paint the background.
- v0.25: "Emoji look" box (only visible when the text contains an emoji) with style chips, brightness, contrast, sharpening and colour filter; own settings (`pp-emoji`), Reset button. Defaults reproduce the v0.24 look: Standard, brightness −40, contrast 60, sharpening 0, neutral filter, Atkinson, dot-gain 1.4. Tested with Noto emoji; Apple emoji may need retuning.
- v0.26: Paper-look preview is stamped into pixels (ImageData) instead of one canvas path with an ellipse per dot. Tall prints (portrait, ~100k+ dots) made WebKit/Bluefy leave the whole preview blank while printing still worked. buildPhoto also frees its work canvas right away (iOS caps total canvas memory).
- Text is always 1-bit and single (no poster).
- v0.32: **long texts print in parts** instead of being cut at 4000 dots (500 mm). `buildText` splits the laid-out lines into parts of ≤ `TEXT_PART_MAX` (4000 dots) at line breaks, renders each part separately (keeps iOS canvases small) and returns them as `tiles` with `textParts: true`, so `doPrint` prints them like poster tiles: 2.5 s pause and the head cool-down check between parts, "Stop after this part", feed only after the last. A yellow note under the B/I/U buttons says how many parts and that the printer cools between them. Hard limit `TEXT_MAX_PARTS` = 8 (≈ 4 m); beyond that the note says the rest is left out. The preview shows the whole strip with dashed lines between parts; the 3× paper-look preview is skipped above 4000 dots (memory).
- v0.30: **rich text** in both the Text tab and canvas text. B / I / U buttons wrap the selection in markers `**bold**`, `//italic//`, `__underline__` (tap again on a wrapped selection to remove them; no selection inserts a pair). The textarea shows the markers; `parseRich` toggles styles at each marker (state carries across line breaks), `richLayout` word-wraps with every piece measured in its own font, `richDraw` draws runs (emoji split as before) and underlines (thickness size/14, under spaces too, included in the outline). Both `buildText` and canvas text use this engine. The old whole-text Bold switch is gone; saved bold text is migrated by wrapping it in `**`.

## v0.27: Canvas tab (free layout)

- Third tab **Canvas**: a scene of objects in print dots: `photo` (background or sticker), `text` (also emoji stickers: a text box holding only an emoji) and `stroke` (pen lines, black or white). Always 1-bit, single print.
- Editor (`#ed`) shows the print area plus a **64-dot margin** (`CVB`) around it; objects can hang over the edge, the margin part is drawn faintly and doesn't print. Object centres are kept inside the margin. "Edit / Paper preview" toggle under it (preview = the usual `#preview` render).
- **Per-object look:** every photo has its own style/brightness/contrast/sharpening/filter (`o.look`), every text its own emoji look (`o.emo`). The panel under the editor follows the selection (photo / text / pen / nothing = canvas size). New pictures start from the last-used look (`pp-clook`).
- **Ink:** each object is rasterised on its own (`cvRaster`, after its transform, so dots stay on the print grid), dithered with its own look via `toneAndDither`, cached by a key of its settings (`cvKey`), then stacked in z-order (`cvComposite`). Coverage masks: photos alpha ≥ 128 (transparent PNGs stay see-through), letters/lines ≥ 128, emojis ≥ 64. White text/lines paint white.
- **Gestures** (Pointer Events, `touch-action:none`): one finger drags, two fingers pinch-resize + rotate the selected object (even if the fingers aren't on it), orange corner handle = turn + resize, black corner = delete. Rotation snaps to 90° within 4°. The background photo must be tapped once before it can be dragged. While moving, the rest is shown as ink and the moving object live (grey); the print is recomputed on release.
- Imported pictures are scaled to ≤ 900 px. The first non-transparent picture becomes the background (`fill`), others are stickers (60% width). Canvas size: Match photo (height from the background photo's aspect), Square, 3:4, 2:3, Long strip. "Fill canvas" and "↻ 90°" for photos.
- Text: size 8–600 dots (pinch and slider both change the font size; the wrap width scales with it), fonts, bold, alignment, black/white.
- v0.28: optional **outline** around the letters in the opposite colour (`o.ol` = width in dots, 1–20, default 3, last width remembered in `pp-cola`). Drawn as `strokeText` with lineWidth 2×ol under the letters; the text box padding grows by the outline width. Letters only, not emojis.
- v0.34: per-picture **Blend** chips (Normal / Multiply, `o.blend = 'mul'`). Multiply: only the picture's black dots go into the coverage mask, its white dots are transparent, so lower layers show through (double exposure). Part of `cvKey`; the live drag preview draws the grey image with `globalCompositeOperation = 'multiply'`.
- v0.35: **Top / Bottom** buttons next to Forward / Back (`cvMoveEnd`): move the selected object to the end / start of `cvObjs`.
- v0.36: Blend also for **text** (`cvTBlend` chips). Multiply is now a generic post-pass at the end of `cvRaster` (coverage cleared wherever ink is white), so white letters/outlines vanish and emoji whites turn see-through; black letters look the same as Normal. Live drag preview uses `multiply` for text too.
- v0.37: **Crop & zoom** (`#crop` full-screen overlay, `cropOpen(img, crop, k, done)`). Crop stored as `{x,y,w,h}` in 0..1 of the source image, `null` = whole. Photo tab: ✂︎ button next to ↻, `photoCrop` (reset on a new photo), shown turned by `rot` (frame mapped back with `crUnturn`), `buildPhoto` draws only the cropped part so it fills the width (= zoom). Canvas: "✂︎ Crop & zoom" in the picture pane, `o.crop`, `cvSrc(o)` gives the shown part in image px and replaces `o.iw/o.ih` in size, fit, scale, raster and live drawing; the object's centre shifts so the kept part stays in place. Overlay: drag corners or frame, pinch scales the frame (spread = zoom in), shapes Free/Original/Square/3:4/2:3/4:3/3:2, Reset/Cancel/Done.
- Undo/redo: snapshots of the whole scene (50 steps). The scene is saved in **IndexedDB** (`pocket-printer` / `kv`: `scene` + `img:<id>` PNG blobs), restored on load; unused images are removed at load.
- Paste: "Paste picture" button where `navigator.clipboard.read` exists (untested in Bluefy) and normal paste events.
- Tested in headless Chromium with simulated touch; **not yet tested on the iPhone/iPad or printed**.

## v0.38: themes

- 🎨 **Change the look** link (above Advanced) and a button in every header open `#themeSheet`, a grid of preview cards. Choice saved in `pp-theme`; Reset keeps `pp-theme`, `pp-prints` and `pp-pacc`.
- Themes: **Paper** (`classic`, the original look), **Rosemary** (pink MP3-player skin: LCD clock, spectrum, marquee), **Pocket LCD** (monochrome handheld radio: segment clock, plasma visualiser canvas, an original pixel cat walking past), **void.exe** (Y2K goth homepage: chrome title, sparkles, print counter, taskbar), **Harry** (photo skin in the style of a band media-player skin, built on `theme-harry.jpg` and its yellow / cream / teal colours), **Dear OS** (pastel 98 desktop: icons, Welcome / System Status windows, date LCD, taskbar with pink marquee), **Paint 98** (sage paint program; the palette swatches set the accent colour, saved in `pp-pacc`), **Max Verstappen** (F1 TV graphics: LIVE bar, driver card #3, timing tower with the printer as "MXW" – IN PIT / battery, sector colours). No logos or brand marks are drawn.
- How it works: base CSS reads variables (`--panel`, `--btn`, `--sec`, `--acc`, `--accfg`, `--input`, `--r`, `--rb`, `--font`, `--stage`, `--warn*`, slider `--tk*`/`--th*`). `body.t-<id>` sets them and dresses things up; `body.win` adds window title bars to every section from its `data-t` attribute (Advanced sections get it from their h2). `setTheme(id)` rebuilds `#thead` (header) and `#tbar` (taskbar for void / Dear OS). Live header bits use `data-l` keys refreshed every second by `themeLive()` (clock, connection, battery, print count `pp-prints`, incremented by `themePrinted()` after a successful print).
- Web fonts from Google Fonts (VT323, Silkscreen, Pixelify Sans, Titillium Web, DM Serif Display); without internet the themes fall back to system fonts.
- Checked in headless Chrome at iPhone size (no horizontal overflow, no script errors); **not yet seen in Bluefy**.

## v0.39: photo queue

- The file input takes **several photos** (`multiple`). "Choose photos" (later "New photos") replaces the queue, **＋** appends; at most `Q_MAX` = 30. `queue` = `[{img, url, crop, rot}]`, `qIdx` = the one shown; the globals `photo` / `photoCrop` / `rot` mirror it (`qStore()` writes them back after ↻ / crop, `qShow(i)` switches). Each photo keeps its own crop and rotation; all other settings are shared.
- With 2+ photos (Photo tab only) a strip under the preview shows ‹ thumbnails › (rotation shown, crop not), "Photo X of N" and **Remove**; swiping left/right on the preview also switches. The Print button says "Print N photos" (plus the tile count for posters).
- Printing works like a poster: one job per photo (or per tile, when a poster layout is chosen: every photo becomes its own poster), each built only when its turn comes (`buildQueued(i)`). Single photos in a queue get cut marks and 2 mm (`Q_PAD`) white above and below (`markJob`), the last one the closing mark. 2.5 s pause and the head cool-down check between jobs, "Stop after this photo/tile", feed only after the last.
- Checked in headless Chromium with a stubbed printer; **not yet on the iPhone/iPad or on paper** (multi-select in Bluefy's file picker still to be confirmed).

## v0.40: cool-down estimate

- From the second status poll of a cool-down wait (≥ 4 s in, polls are every 5 s), the overlay adds "about X left": average rate since the wait began, `(T0 − T) / elapsed`, extrapolated linearly to the target (`(T − coolTo) / rate`). While the reading hasn't dropped yet it says "estimating time left…". `fmtLeft` rounds to 5 s under a minute, 10 s above. The log line at the end now includes the start temperature, so the estimate can be compared with reality.
- Linear is a first guess: real cooling slows as the head nears room temperature, so the estimate will tend to run short near the end.

## Next steps (agreed plan)

1. Print-check the new 1-bit styles.
2. Crop and zoom.
3. Text, frames and photo-booth strips (personal touches for the sister). Canvas tab done in v0.27; test it on iOS (gestures, Apple emoji look, paste in Bluefy, transparent PNGs from Photos).
4. A simple interface for the sister, with the technical settings in a hidden developer menu.
5. Home-screen install and automatic reconnection to the printer.

## Workflow notes

- When an update is uploaded, bump `VERSION` and add a **new entry at the top of `CHANGELOG`** (one entry per version; don't edit or merge older ones). The "What's new" banner shows only entries newer than the version this device last confirmed (`pp-seen-version`), grouped with version labels if several were missed; a first visit shows only the newest entry. The banner also confirms that Bluefy has reloaded the new version.
- Upload `index.html` via GitHub web upload to `main`. Pages redeploys in about a minute.
- When something fails, ask for the **Copy log** output: it contains every byte exchanged with the printer and the pacing summary.
