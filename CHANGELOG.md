# Changelog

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
