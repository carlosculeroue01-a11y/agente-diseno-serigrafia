---
name: stickers
description: Make stickers — turn any photo, logo, drawing, screenshot or AI-generated image into a die-cut sticker (background removed, thick white border, optional drop shadow), export it for iMessage, WhatsApp, Telegram, Discord, Slack or print, and lay several out on a printable sticker sheet. Use this whenever the user wants a sticker, sticker pack, emoji-style cutout, die-cut, "make this a sticker", "put a white border around it", a sticker sheet to print, stickers for a chat app, or merch-style stickers from a prompt — even if they don't say "skill".
---

> **Nota de integración de este paquete:** los scripts `scripts/make_sticker.py`, `scripts/sticker_sheet.py` y `scripts/vision_cutout.swift` del repositorio de origen no vienen en este paquete. No te detengas por eso: haz el trabajo con las herramientas de imagen que tengas (quitar fondo, borde blanco, hoja imprimible) siguiendo el flujo de esta skill, o escribe un script equivalente si lo necesitas.

# Stickers

Make clean die-cut stickers from any image, or from a text idea, with one script.

The look: the subject cut out of its background, a thick rounded white border hugging its shape, a soft drop shadow, transparent everywhere else. That is what people mean by "a sticker" 95% of the time.

## Quick start

```bash
# photo → sticker (background removed, white border, shadow)
python3 scripts/make_sticker.py dog.jpg -o dog-sticker.png

# straight to a chat-app format
python3 scripts/make_sticker.py logo.png --preset whatsapp -o logo.webp

# several stickers → one printable sheet (US Letter, 300 DPI)
python3 scripts/sticker_sheet.py stickers/*.png -o sheet.png
```

Only dependency: **Pillow** (`pip install pillow`). Everything else is optional.

## Workflow

1. **Get the source image.**
   - User gave a file → use it.
   - User gave an idea ("a cactus wearing sunglasses") → generate the art with whatever image tool you have (see *Generating sticker art* below), then continue.
2. **Cut it out.** `make_sticker.py` picks the best background remover it can find (`--remove-bg auto`):
   1. already transparent → keeps the existing alpha
   2. [`rembg`](https://github.com/danielgatis/rembg) installed → uses it (best for photos)
   3. macOS → Apple Vision subject lift via `scripts/vision_cutout.swift` (same engine as "Copy Subject" in Photos)
   4. otherwise → flood-fills a solid background from the corners (great for AI art on plain backgrounds, logos, scans)
   Force one with `--remove-bg rembg|vision|flood|none`.
3. **Add the border + shadow.** Defaults look good; tune with the flags below.
4. **Export** for where it's going (`--preset`), or build a sheet.
5. **Look at the result** before handing it over — open the PNG and check: subject fully kept, no background halo, border even, nothing clipped at the edges. If the cutout ate part of the subject or left background behind, retry with a different `--remove-bg` mode or `--flood-tolerance`.

## make_sticker.py options

| Flag | Default | What it does |
|---|---|---|
| `-o, --output` | `<input>-sticker.png` | Output path; `.png` or `.webp` |
| `--remove-bg` | `auto` | `auto`, `rembg`, `vision`, `flood`, `none` |
| `--flood-tolerance` | `40` | How different a pixel can be from the corner color and still count as background (flood mode) |
| `--border` | auto (~4% of size) | Border thickness in px; `0` for no border |
| `--border-color` | `white` | Any color name or `#hex` |
| `--no-shadow` | shadow on | Drop shadow off |
| `--shadow-offset` / `--shadow-blur` / `--shadow-opacity` | auto / auto / `0.35` | Shadow tuning |
| `--keep-holes` | off | Keep transparent holes inside the shape (default fills them so the sticker is one solid piece, like a real die-cut) |
| `--size` | none | Fit inside this many px (square canvas) |
| `--padding` | auto | Transparent margin around the sticker |
| `--preset` | none | `imessage`, `whatsapp`, `telegram`, `discord`, `slack`, `print` |
| `--cutline` | off | Also save `<output>-cutline.png`: a black-on-white mask of the cut path for Cricut / Silhouette print-then-cut |

## Presets

| Preset | Output |
|---|---|
| `imessage` | 618×618 PNG, ≤500 KB (large size; iMessage scales down) |
| `whatsapp` | 512×512 WebP, ≤100 KB, 16 px margin |
| `telegram` | 512 px on the longest side, PNG |
| `discord` | 320×320 PNG, ≤512 KB |
| `slack` | 128×128 PNG (custom emoji) |
| `print` | 300 DPI PNG, 3 in on the longest side, white border always on |

When a preset has a file-size cap, the script steps down quality (WebP) or colors (PNG quantize) until it fits, and prints the final size.

## sticker_sheet.py

Packs stickers onto a printable page.

```bash
python3 scripts/sticker_sheet.py a.png b.png c.png -o sheet.png \
  --page letter --dpi 300 --sticker-in 2 --gap-in 0.25 --repeat 3
```

- `--page letter|a4|4x6` or `--page 8.5x11` (inches)
- `--sticker-in` max sticker size in inches (default 2)
- `--repeat N` puts each sticker N times
- `-o sheet.pdf` writes a PDF instead of PNG
- `--background white|transparent`

## Generating sticker art

If the user describes a sticker instead of supplying an image, generate it with whatever image model is available (an image-generation MCP/tool, an API, etc.). Prompt for art that cuts out cleanly:

> **[subject]**, sticker design, bold clean outlines, flat vibrant colors, simple shading, centered, full subject visible with space around it, **plain solid light-gray background**, no text unless asked, no border

Tips:
- Ask for a **plain solid background** (not white if the subject has white in it — light gray or pastel green cuts out more safely). Then `--remove-bg flood` is near-perfect.
- Don't ask the model for the white border — the script makes a cleaner, even one.
- Text on stickers: keep it to 1–3 words and check spelling in the output.
- For a pack, keep one style line identical across prompts so the set matches (e.g. "kawaii, thick outlines, pastel palette").
- Generate square, at least 1024 px.

## Style variations

- **Classic die-cut:** defaults.
- **Holographic / colored edge:** `--border-color "#c8f7ff"` or any brand color.
- **Thin edge, no shadow (emoji / Slack):** `--border 6 --no-shadow`.
- **Kiss-cut on a square:** make the sticker, then `sticker_sheet.py one.png --page 3x3 --background white`.
- **No border, just a cutout:** `--border 0 --no-shadow`.

## Troubleshooting

- **Halo of old background around the subject** → raise `--flood-tolerance` (flood), or use `rembg`/`vision`.
- **Parts of the subject disappeared** (white shirt on white background) → lower `--flood-tolerance`, or use `vision`/`rembg`, or regenerate art on a contrasting background.
- **Vision says no subject found** → it needs a clear foreground subject; use `flood` or `rembg` for logos and flat art.
- **Border looks lumpy** → the cutout has noise; add `--smooth 2` (default 1) to soften the mask first.

---

## Origen y licencia

Skill de terceros integrado al agente de diseño y serigrafía/sublimado.
Origen: https://github.com/dtj0108/sticker-skill — ruta `stickers`.
Licencia: MIT — Copyright (c) 2026 Andrew Baskin. Contenido reproducido con atribución; ver CREDITS.md del repositorio agente-diseno-serigrafia.
