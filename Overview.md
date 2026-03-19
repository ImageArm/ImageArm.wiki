🇫🇷 [Version française](Home)

---

# ImageArm

**Batch image optimizer for macOS** — fast, powerful, no fuss.

ImageArm compresses images in bulk within seconds, leveraging best-in-class open-source tools and Apple Silicon's Metal GPU acceleration. No account, no subscription, no cloud — everything runs locally on your Mac.

![ImageArm in action — 9 files, 5 formats, console open](capture-optimisation.png)

*Ultra mode — 9 files across 5 different formats processed simultaneously. Real-time logs show every tool at work.*

---

## Supported formats

| Format | Tools used | Lossy compression |
|--------|-----------|-------------------|
| **PNG** | Metal GPU · pngquant · oxipng · pngcrush | Optional |
| **JPEG** | Metal HW encoder · mozjpeg | Optional |
| **HEIF / HEIC** | Metal HW encoder | Optional |
| **SVG** | svgo | No (vector optimization) |
| **WebP** | cwebp | Optional |

---

## Key features

- **Drag & drop** — drop an entire folder or a Finder selection
- **Competitive pipeline** — multiple tools compete, smallest result wins
- **4 optimization levels** — from Quick (lossless, ~1 s/image) to Ultra (extreme compression, ~20 s/image)
- **Metal GPU** — PNG quantization and hardware JPEG/HEIF encoding on Apple Silicon
- **Custom quality** — per-format fine-tuning in Preferences
- **Safe in-place replacement** — automatic backup, never overwrites directly
- **Live log console** — real-time view of every pipeline step
- **Instant cancellation** — stop optimization at any time with `Stop`

---

## Wiki pages

| Page | Description |
|------|-------------|
| [Setup](Setup) | Requirements and installation |
| [Usage](Usage) | Full interface guide |
| [Optimization Levels](Optimization-Levels) | The 4 levels explained |
| [Technical Pipeline](Technical-Pipeline) | How the competitive pipeline works |

---

*ImageArm is free and open-source. If it saves you time, [a small donation on Ko-fi](https://ko-fi.com/imagearm) is always appreciated ♥*
