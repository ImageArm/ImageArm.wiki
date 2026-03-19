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
| **High** | ~8 s/image | Yes | Yes | Web production, final exports |
| **Ultra** | ~20 s/image | Yes | Yes | Every byte counts |

---

## Quick

Lossless optimization only. No pixels are altered — only the internal file structure is recompressed more efficiently.

| Format | Tools | Metadata |
|--------|-------|----------|
| PNG | `oxipng -o2` | Preserved |
| JPEG | `mozjpeg` (non-progressive) | Preserved |
| WebP | `cwebp` lossless | Preserved |
| SVG | `svgo` (single pass) | — |

Perfect for quickly compressing development assets with zero risk of visual degradation.

---

## Standard

Best balance between speed and results. Still lossless, but with more aggressive optimization passes.

| Format | Tools | Metadata |
|--------|-------|----------|
| PNG | `oxipng -o4` | Stripped |
| JPEG | `mozjpeg` progressive | Stripped |
| WebP | `cwebp` lossless | Stripped |
| SVG | `svgo --multipass` | — |

Recommended for the vast majority of use cases: websites, apps, email attachments.

---

## High

Enables lossy compression and Metal GPU acceleration for significant size reductions while maintaining excellent visual quality.

| Format | Tools | Quality |
|--------|-------|---------|
| PNG | Metal GPU quantize + `pngquant` + `oxipng -o6` + `pngcrush` | 60–85% |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 80% |
| HEIF | GPU lossy + GPU max quality | 80% |
| WebP | `cwebp` lossy | 78% |
| SVG | `svgo --multipass` | — |

Ideal for web images. Typical reductions: **50–90%** with imperceptible quality difference.

---

## Ultra

All passes enabled, most aggressive settings. Reserved for situations where file size trumps everything else.

| Format | Tools | Quality |
|--------|-------|---------|
| PNG | Metal GPU quantize + `pngquant` + `oxipng -o6` + `pngcrush -brute` | 45–75% |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 70% |
| HEIF | GPU lossy + GPU max quality | 70% |
| WebP | `cwebp` lossy | 68% |
| SVG | `svgo --multipass` | — |

> `pngcrush -brute` tests every possible PNG filter combination. On complex images this can be significantly slower — but produces the absolute smallest files possible.

---

## Custom quality

If presets don't match your exact needs, **Preferences** (`⌘,`) let you define manual settings that override the selected level:

- Enable lossy compression independently for PNG and/or JPEG
- Quality slider from 30 to 100% for each format

Custom settings **completely replace** the selected level for the affected formats.
