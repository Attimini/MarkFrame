# Changelog

## 0.8.0 — 2026-12-02
- Phone header shows the MarkFrame wordmark instead of the arrow logo (it looked like the Annotate tab); "New" moved to the start card only.
- Hand tool now drops the selection: an object no longer looks selected while you pan.
- Banner image (README and link previews), copyright notice and LICENSE (all rights reserved).

## 0.7.0 — 2026-12-02
- **Website**: the app is now `index.html`, ready for GitHub Pages; installable on phones and desktops (manifest, icons) and usable offline (service worker).
- **New look**: redesigned start screen (features, shortcut to Collage), filled sliders, clearer active tab and tool, deeper canvas background, softer panels and dialogs.
- Fix: the Annotate start card no longer shows on top of the collage.

## 0.6.0 — 2026-12-02
- **Phone layout** (screens up to 760 px) for Annotate and Collage: tools in a bottom bar, icon-only header, style / layout / photo panels open as sheets under the picture ("Style", "Layout", "Photos" buttons), bigger touch targets, no page zoom when typing.
- **Two-finger gestures**: pinch and drag to zoom / pan the image in Annotate; in Collage, pinch zooms the photo of the selected cell. A second finger cancels what the first one had started drawing.
- Convert and Resize stay desktop only.

## 0.5.0 — 2026-12-02
- **Crop** tool in Annotate (X): drag any edge or corner to cut just that side, drag inside to move the frame; shapes Free / Image / 1:1 / 4:5 / 16:9 / 9:16, exact size in px, Enter to apply. Annotations move with the image and Ctrl+Z restores the uncropped picture.
- **Collage and Annotate are linked**: switching from Collage to Annotate brings the collage in automatically (also when Annotate is empty), and later collage changes come along while the drawings stay. "Edit collage" goes back. Ctrl+Z steps back to the previous collage version.
- **Blur slider is progressive**: the first half of the track covers the small values (0–17), where fine control is needed.
- **Text background can follow the letters** (Background → Shape: Letters): frosted blur and / or colour only behind the glyphs, with soft edges and adjustable spread, instead of a box.

## 0.4.0 — 2026-11-17
### Resize tab
- New **Resize** tab: shrink pictures *without* changing their format (PNG stays PNG, JPEG stays JPEG, WebP stays WebP; GIF / BMP / AVIF / SVG are saved as PNG).
- Same size options and **Max file size** as Convert (defaults to 2 MB). A picture that already fits is returned untouched, byte for byte.
- Convert and Resize each keep their own file list and settings.

## 0.3.0 — 2026-11-17
### Convert tab
- New **Convert** tab: batch converter between PNG / JPEG / WebP (also reads GIF, BMP, AVIF, SVG).
- Quality, resize (max side, width × height box, scale %), background colour for transparent → JPEG, name suffix.
- **Max file size** (KB / MB): lowers the quality first (never below 50%), then shrinks the picture until it fits; aims 5% under the limit.
- Download one by one, as a ZIP (built in the page, no library), or straight into a folder (Chrome / Edge).
- Convert settings are remembered per browser.

## 0.2.0 — 2026-11-08
- Curve and zone tools, richer arrow options, fading ends, layer duplicate.

## 0.1.0 — 2026-11-01
- Initial MarkFrame: Annotate and Collage.
