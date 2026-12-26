# OpenBOR Draw Studio
![Главный экран](docs/screenshot.png)
> Draw your HUD with the mouse. Copy the script. Done.

[![Live demo](https://img.shields.io/badge/demo-live-27d7f5?style=flat-square)](https://mkliukang1.github.io/openbor-draw-studio/)
[![License: MIT](https://img.shields.io/badge/license-MIT-3dff9a?style=flat-square)](LICENSE)
[![Single file](https://img.shields.io/badge/single--file-HTML-ffb320?style=flat-square)](index.html)
[![No dependencies](https://img.shields.io/badge/dependencies-none-ff2e97?style=flat-square)]()
[![Made for OpenBOR](https://img.shields.io/badge/made%20for-OpenBOR-ff3b52?style=flat-square)](https://www.chronocrash.com/)

A free, single-file browser tool for laying out OpenBOR drawing primitives — `drawdot`, `drawline`, `drawbox` — visually, then copying production-ready OpenBOR script straight into your mod. No install, no build step, no dependencies: open one HTML file and draw.

**[Live demo](https://mkliukang1.github.io/openbor-draw-studio/)** · **[Русская версия](README.ru.md)** · **[ChronoCrash resource](https://www.chronocrash.com/)**

<!-- Add docs/screenshot.png and uncomment:
<p align="center"><img src="docs/screenshot.png" alt="OpenBOR Draw Studio" width="900"></p>
-->

## Why

Hand-coding a HUD means guessing coordinates, saving, launching the game, squinting at the screen and editing numbers again. Draw Studio shortens that loop to seconds: drag a rectangle on a pixel-exact 320×240 canvas and the matching `drawbox()` call appears live in the side panel.

## Features

### Drawing
- Seven tools: **Select/move**, **Hand** (pan), **Dot**, **Line**, **Rectangle**, **Eraser**, **Eyedropper**.
- Pixel-exact canvas at your game's resolution: 320×240, 480×272 (PSP), 640×360, 640×480, 800×480, 960×540, or custom up to 1920.
- `Shift` constrains lines to 0°/45°/90° and rectangles to squares; live size / length / angle readout while dragging.
- Zoom ×1–×16 (`Ctrl`+wheel zooms to the cursor), pixel grid, optional snapping to a 4/8/16/32 px step.
- Lines are rasterized pixel-by-pixel (Bresenham, no anti-aliasing), so what you see maps 1:1 to the engine's integer pixel grid.
- 16-color arcade palette, full color picker, HEX field and a recent-colors row.

### Objects & editing
- Object list in true draw order — drag rows (or use the ▲▼ buttons) to change layering.
- Per-object visibility: hidden shapes are exported *commented out*, not deleted.
- Inspector for X / Y / X1 / Y1 / X2 / Y2 / W / H, color, fill/outline mode and Z.
- Multi-select (`Shift`+click or marquee), group move, group recolor, duplicate, bulk delete.
- Undo/redo (120 steps), arrow-key nudging, filters by primitive type, one-click restore after deletions.
- Optional CRT/scanline overlay for that arcade feel — purely cosmetic, never exported.

### Script output
- Live, syntax-highlighted OpenBOR script with line numbers. Click a line to select the shape; select a shape to jump to its line.
- Optional function wrapper with your own name, color caching into `int cN = rgbcolor(...)` variables, and comments.
- Copy to clipboard, download `.c`, export/import the project as `.json`, or export a PNG mockup at native resolution.
- Autosave to browser storage, plus a seeded demo HUD so the tool is useful the second it opens.

### Engine compatibility
Different OpenBOR builds disagree about how primitives take color and arguments. Draw Studio does not force one guess on you:

| Option | Values | Notes |
|---|---|---|
| Color format | `rgbcolor(r,g,b)` · `0xRRGGBB` · decimal RGB · arithmetic RGB · palette index | default: `rgbcolor()` |
| `drawbox` argument order | `…, color, mode` / `…, mode, color` | for builds with swapped slots |
| Z argument | on / off | affects `drawdot` / `drawline` |
| Outline = 4 box | on / off | emits an outline as four filled boxes |
| Palette map | color → index 0–255 | used when the format is *palette index* |

Two generated diagnostic scripts are built in:
- **`color_test.c`** — 7 labelled rows covering every format/order variant. Run it in game, see which row is actually colored, click **Apply**; the whole script regenerates in that format.
- **`palette_test.c`** — all 256 palette indices as a 16×16 grid (`index = row*16 + column`), so you can fill the palette map with your mod's real numbers.

## Quick start

1. Open the [live demo](https://mkliukang1.github.io/openbor-draw-studio/) — or download `index.html` and open it locally.
2. Pick the Rectangle tool (`B`) and drag on the canvas; add lines and dots.
3. Set colors, fill/outline and Z in the Properties panel.
4. Press **Copy script** or download the `.c`.
5. Drop the file into your mod and run it every frame.

## Where the code goes

The tool targets **`data/scripts/update.c`**, which OpenBOR executes every frame, calling **`main()`**. Keep the function wrapper enabled and named `main` and the downloaded file is literally `update.c` — no entity header line required.

```c
// data/scripts/update.c — the engine runs main() every frame
void main()
{
    int c0 = rgbcolor(7, 10, 24);
    int c1 = rgbcolor(255, 59, 82);
    int c2 = rgbcolor(233, 237, 255);

    drawbox(58, 10, 124, 12, c0, 0);   // HP bar background
    drawbox(60, 12, 88, 8, c1, 0);     // HP bar fill
    drawbox(58, 10, 124, 12, c2, 1);   // frame
}
```

Already have an `update.c`? Name the function something else (for example `draw_hud`) and call it from your existing `main()`.

## If your primitives render black

That is almost always a format mismatch, not a broken script:

- a palette index fed into an RGB slot (or the other way round) reads as near-black;
- a color that lands in the `mode` / `z` slot reads as `0`;
- the level palette lacks that shade, so the nearest (often dark) one is used;
- `rgbcolor()` was evaluated once at load instead of per frame;
- an entity `remap` / `channel` is recoloring everything.

Press **Colors black?** in the script panel and follow the two-step diagnostic — it takes about a minute and removes the guesswork.

## Shortcuts

| Keys | Action |
|---|---|
| `V` `H` `D` `L` `B` `E` `I` | select · hand · dot · line · box · eraser · picker |
| `Shift` while drawing | square / 0°·45°·90° |
| Right mouse | quick eyedropper |
| `Space`+drag / middle mouse | pan the canvas |
| `Ctrl`+wheel · `+` / `−` · `F` | zoom to cursor · zoom · fit |
| `Ctrl+Z` / `Ctrl+Y` | undo / redo |
| `Ctrl+D` / `Del` | duplicate / delete |
| Arrows (+`Shift`) | nudge 1 px (×8) |
| `Ctrl+A` / `Esc` | select all / deselect |
| `Ctrl+Shift+C` | copy script |
| `Ctrl+S` / `Ctrl+O` | save / open project `.json` |
| `G` · `M` · `?` or `F1` | grid · mute · help |

Shortcuts use physical key codes, so they work on any keyboard layout.

## Interface languages

English (default), Русский, 中文, Español, Português — switchable in the header, remembered between sessions.

## Tech notes

- Vanilla JS + Canvas 2D. No frameworks, no bundler, no npm — the whole app is one HTML file.
- Pointer Events, so mouse, pen and touch all work (use the Hand tool to pan on touch).
- Autosave lives in browser `localStorage`; export a `.json` for real backups or to move between machines.
- Clipboard copy uses the async Clipboard API on HTTPS (GitHub Pages) with a fallback for `file://`.
- Subtle WebAudio UI blips with a mute toggle, because an arcade tool should sound like one.
- Everything runs locally — your work is never uploaded. The only network request is the web-font stylesheet; offline the tool falls back to system fonts and keeps working.

## Limitations

- Primitives only — no `drawsprite` / `drawstring` layout, no font metrics.
- No import of existing `.c` scripts; projects load from the tool's own `.json`.
- Palette indices depend on your mod — the tool cannot read your palette files, so use the 256-index viewer to fill the map.
- It is a layout editor, not an engine emulator: `remap`, alpha and channel effects are not simulated.

## Contributing

Issues and pull requests are welcome — especially build-specific color formats and argument orders. If your OpenBOR build needs another variant, post a screenshot of the diagnostic rows and it can be added as a preset.

## License

[MIT](LICENSE) — free to use, share and include in your project's toolchain. Credit appreciated.

## Credits

Made by **MKLIUKANG1**. Not affiliated with the OpenBOR development team — thanks to them and to the ChronoCrash community for keeping the engine alive.
