🇫🇷 [Version française](Home)

---

# ImageArm

**Batch image optimizer for macOS** — fast, powerful, no fuss.

ImageArm compresses images in bulk within seconds, leveraging best-in-class open-source tools and Apple Silicon's Metal GPU acceleration. No account, no subscription, no cloud — everything runs locally on your Mac.

![ImageArm in action — 9 files, 5 formats, console open](capture-optimisation.png)

*Ultra mode — 9 files processed simultaneously. Real-time logs show every tool at work.*

---

## Supported formats

| Format | Tools used | Lossy compression |
|--------|-----------|-------------------|
| **PNG** | pngquant · oxipng | Optional |
| **JPEG** | Metal HW encoder · mozjpeg | Optional |
| **HEIF / HEIC** | Metal HW encoder (native ImageIO) | Optional |
| **GIF** | gifsicle | Optional |
| **TIFF** | tiffutil -lzw (built-in macOS) | No (LZW lossless) |
| **AVIF** | Native macOS 14+ ImageIO | Optional |
| **SVG** | svgo | No (vector optimization) |
| **WebP** | cwebp | Optional |
| **ICNS** | iconutil (built-in macOS) · oxipng | No (lossless) |

---

## Key features

- **Drag & drop** — drop an entire folder or a Finder selection
- **Competitive pipeline** — multiple tools compete, smallest result wins
- **4 optimization levels** — from Quick (lossless, ~1 s/image) to Ultra (extreme compression, ~20 s/image)
- **Native macOS encoding** — JPEG, HEIF and AVIF re-encoded via ImageIO (Apple Silicon hardware encoder for JPEG and HEIF)
- **Custom quality** — PNG and JPEG fine-tuning in Settings
- **Metadata preservation** — toggle to keep EXIF, ICC color profiles and SVG comments (enabled by default)
- **Permissions and tags kept** — access permissions, sharing and Finder tags copied to the optimized image
- **Safe in-place replacement** — automatic backup, original sent to the Trash, never overwrites directly
- **Live log console** — real-time view of every pipeline step
- **Instant cancellation** — stop optimization at any time with `Stop` (`⌘.`); interrupted files go back to waiting
- **Customizable toolbar** — rearrange it or hide it (`⌥⌘T`): every action also lives in the **Optimization** menu
- **Completion sound** — can be turned off in Settings
- **Multi-language** — interface available in French, English, German, Dutch and Italian, following your macOS preferred languages

---

## Wiki pages

| Page | Description |
|------|-------------|
| [What's New](What's-New) | Changes since v1.5.1 |
| [Setup](Setup) | Requirements and installation |
| [Usage](Usage) | Full interface guide |
| [Optimization Levels](Optimization-Levels) | The 4 levels explained |
| [Technical Pipeline](Technical-Pipeline) | How the competitive pipeline works |

---

*ImageArm is free and open-source. If it saves you time, [a small donation on Ko-fi](https://ko-fi.com/imagearm) is always appreciated ♥*
