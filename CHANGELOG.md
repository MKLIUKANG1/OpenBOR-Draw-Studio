# Changelog

## 1.3 — 2026-12-26

First public release.

### Added
- Visual editor for `drawdot`, `drawline`, `drawbox` on a pixel-exact OpenBOR canvas.
- Seven tools: select/move, hand, dot, line, rectangle, eraser, eyedropper.
- Resolution presets (320×240, 480×272, 640×360, 640×480, 800×480, 960×540) and custom sizes up to 1920.
- Object list with drag reordering, visibility (exported as comments), type filters and bulk delete.
- Inspector, multi-select, marquee, group move/recolor, duplicate, arrow nudging, 120-step undo/redo.
- Live syntax-highlighted script panel with two-way shape ↔ line selection.
- Export: clipboard, `.c`, project `.json`, PNG at native resolution; autosave to localStorage.
- Engine compatibility controls: color format (rgbcolor / 0xRRGGBB / decimal / arithmetic / palette index),
  drawbox argument order, Z argument toggle, "outline = 4 box" mode, palette map color → index.
- Built-in diagnostics: `color_test.c` (7 variant rows) and `palette_test.c` (256-index viewer).
- Output targets `data/scripts/update.c` with `main()`, executed by the engine every frame.
- Interface languages: English (default), Russian, Chinese, Spanish, Portuguese.
- Grid, snapping, zoom ×1–×16, CRT overlay, optional 8-bit UI sounds with mute.