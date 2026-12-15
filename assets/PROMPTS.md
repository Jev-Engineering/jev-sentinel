# Asset Provenance

## assets/icon.png
- Date: 2026-12-15
- Tool and model: Codex CLI 0.177.4 / not exposed
- Seed: not supported
- Reference images: none
- Prompt:
```text
NEON NIGHT REPO ICON · Jev-Engineering/jev-sentinel

Create one square 1024 × 1024 px image of a single repository glyph.
Use a crisp, flat geometric technical silhouette inspired by TypeSafe AI's precision typed-decision engineering, with clean high-contrast vector strokes and one distinct solid accent spark.
Keep the background one perfectly flat, untextured #1E1E1E dark charcoal fill with zero vignette, texture, gradient, drop shadow, bloom, or edge glow, and keep the entire glyph comfortably inside the central 688 × 688 px square.
Size class TALL: spans close to the full 688 px height and is about 400 to 600 px wide.

GLYPH: Observatory Boundary Dome. A crisp geometric semicircular dome silhouette resting on a flat baseline with two clean concentric outward boundary arcs radiating above.
SPARK PLACEMENT: One solid filled circular spark centered cleanly inside the dome aperture.
PALETTE: crisp bold uniform-width geometric outline strictly in TypeSafe Rose Pink #F386A1 (no muddy glow halos); one solid filled accent spark strictly in Crisp TypeSafe White #FEFEFE.
The spark is the only filled shape and the only element in #FEFEFE; keep all outline strokes strictly in #F386A1 so the glyph and spark remain razor-sharp at 20 px and 48 px sizes. Zero cyan, zero teal, zero blue.

No text, letters, numbers, words, logos, brand marks, TypeSafe AI double-cube mark, human figures, or third-party IP.

Produce one image.
Do not render the repository name or any lettering in the image.

Fill the entire background with one perfectly flat #1E1E1E colour: no vignette, texture, gradient, shadow or glow in the background.
```
- Images requested: 1 per invocation (4 candidate slots); selected: slot 1 (reason: first passing candidate in generation order; passed strict family-ink, >= 4.5:1 contrast, live-area, and OCR checks with crisp 48 px legibility)
- Post-processing: showcase.py 1.0.0 (`content icon normalize --ground auto --strict --min-contrast 4.5` + `content icon check --strict --min-contrast 4.5 --ocr`); output sha256 `84cf4d7afb7f5d22b782f81bde7c40831b4b9b7191ea197b9b45ef95178940f3`; size 157.6 KB

Codex session `01a27958-253a-7430-a9ca-410f5b71a526`; raw candidate `$CODEX_HOME/generated_images/01a27958-253a-7430-a9ca-410f5b71a526/exec-7e7b0e83-5b3d-41d9-8e35-f81d72645693.png` (copied to scratch before normalization).
