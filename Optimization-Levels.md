🇫🇷 [Version française](Niveaux-d'optimisation)

---

# Optimization Levels

ImageArm offers four preset levels that balance speed, quality and compression ratio. **Standard** is the right choice for most use cases.

---

## Overview

| Level | Estimated time | Lossy compression | Metal GPU | Recommended for |
|-------|---------------|-------------------|-----------|-----------------|
| **Quick** | ~1 s/image | No | No | Development, rapid iteration |
| **Standard** | ~3 s/image | No | No | Everyday use, optimal balance |
| **Maximum** | ~8 s/image | Yes | Yes | Web production, final exports |
| **Ultra** | ~20 s/image | Yes | Yes | Every byte counts |

> The **Metal GPU** column refers to the hardware JPEG encoder and the lossy HEIF/AVIF passes. At every level, HEIF and AVIF are also re-encoded at maximum quality via ImageIO, and the smallest result is kept.

---

## Quick

Lossless optimization only. Only the internal file structure is recompressed more efficiently; HEIF and AVIF are re-encoded at maximum quality (negligible loss) and only replace the original if they are smaller.

| Format | Tools | Metadata |
|--------|-------|----------|
| PNG | `oxipng -o2` | Preserved |
| JPEG | `mozjpeg` (non-progressive) | Preserved |
| HEIF | GPU max quality | Preserved |
| GIF | `gifsicle --optimize=1` | Preserved |
| TIFF | `tiffutil -lzw` | — |
| AVIF | ImageIO max quality | Preserved |
| WebP | `cwebp` lossless | Preserved |
| SVG | `svgo` (single pass) | — |
| ICNS | `iconutil` + `oxipng -o2` on each PNG | Preserved |

Perfect for quickly compressing development assets with zero risk of visual degradation.

---

## Standard

Best balance between speed and results. Still lossless, but with more aggressive optimization passes.

| Format | Tools | Metadata |
|--------|-------|----------|
| PNG | `oxipng -o4` | Preserved by default¹ |
| JPEG | `mozjpeg` progressive | Preserved by default¹ |
| HEIF | GPU max quality | Preserved by default¹ |
| GIF | `gifsicle --optimize=2` | Preserved by default¹ |
| TIFF | `tiffutil -lzw` | — |
| AVIF | ImageIO max quality | Preserved by default¹ |
| WebP | `cwebp` lossless | Preserved by default¹ |
| SVG | `svgo --multipass` | — |
| ICNS | `iconutil` + `oxipng -o4` on each PNG | Preserved by default¹ |

Recommended for the vast majority of use cases: websites, apps, email attachments.

---

## Maximum

Enables lossy compression and Metal GPU acceleration for significant size reductions while maintaining excellent visual quality.

| Format | Tools | Quality |
|--------|-------|---------|
| PNG | `pngquant` + `oxipng -o6` | 60–85% |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 80% |
| HEIF | GPU lossy + GPU max quality | 80% |
| GIF | `gifsicle --optimize=3 --lossy=80` | — |
| TIFF | `tiffutil -lzw` | Lossless |
| AVIF | ImageIO lossy + ImageIO max quality | 65% |
| WebP | `cwebp` lossy | 78% |
| SVG | `svgo --multipass` | — |
| ICNS | `iconutil` + `oxipng -o6` on each PNG | Lossless |

Ideal for web images. Typical reductions: **50–90%** with imperceptible quality difference.

---

## Ultra

All passes enabled, most aggressive settings. Reserved for situations where file size trumps everything else.

| Format | Tools | Quality |
|--------|-------|---------|
| PNG | `pngquant` + `oxipng -o6` | 45–75% |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 70% |
| HEIF | GPU lossy + GPU max quality | 70% |
| GIF | `gifsicle --optimize=3 --lossy=120` | — |
| TIFF | `tiffutil -lzw` | Lossless |
| AVIF | ImageIO lossy + ImageIO max quality | 45% |
| WebP | `cwebp` lossy | 68% |
| SVG | `svgo --multipass` | — |
| ICNS | `iconutil` + `oxipng -o6` on each PNG | Lossless |

> `oxipng` tops out at `-o6`: Ultra differs from Maximum through lower qualities (PNG, JPEG, HEIF, AVIF, WebP) and a stronger GIF `--lossy`.

---

## Custom quality

If presets don't match your exact needs, **Settings** (`⌘,`) let you define manual settings that override the selected level:

- Enable lossy compression independently for PNG and/or JPEG
- Quality slider from 30 to 100% for each format (for PNG, `pngquant` targets the range *quality − 20* to *quality*)

Custom settings **replace** the level's lossy setting and quality for PNG and JPEG: with "PNG: lossy compression" unchecked, `pngquant` does not run, even in Ultra. Everything else still comes from the selected level (`oxipng` effort, progressive JPEG, other formats).

---

## Metadata (EXIF, color profiles, comments)

Since v1.4.0, a **"Preserve metadata"** toggle in Settings → Files controls metadata preservation across all levels and all formats. **Enabled by default.**

¹ Standard, Maximum, and Ultra stripped metadata before v1.4.0. With the toggle on (default), metadata is now preserved. Disable the toggle to restore the old behavior.

Since v1.7.1, PNGs reduced by `pngquant` also keep the author, text entries, Exif and resolution; their colors may be converted to sRGB. With the toggle off, photo orientation is still kept.
