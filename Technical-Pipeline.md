🇫🇷 [Version française](Pipeline-technique)

---

# Technical Pipeline

This page describes ImageArm's internals for curious users and contributors.

---

## The competitive pipeline

ImageArm doesn't just run one tool per image. For each format, **multiple tools work on copies of the file**, and only the smallest result is kept at each step.

```
Original file
      │
      ├─▶ Tool A ──▶ candidate A (1.4 MB)  ─┐
      ├─▶ Tool B ──▶ candidate B (282 KB)  ─┤─▶ keepBest() ──▶ 282 KB ✓
      └─▶ Tool C ──▶ candidate C (420 KB)  ─┘
```

If no candidate beats the original, the file is marked **optimal** and left untouched.

The console shows these comparisons in real time:

```
[1/2] landscape.png : pngquant...
  best result: 282 KB (vs 1.2 MB)
[2/2] landscape.png : oxipng...
  best result: 268 KB (vs 282 KB)
```

---

## Per-format pipelines

### PNG

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ pngquant (lossy quantization, quality 60–85 / 45–75)
  └─ [all levels]    ──▶ oxipng on the best candidate (-o2 / -o4 / -o6 / -o6)
           │
           └──▶ keepBest() at each step → smallest file wins
```

> Since v1.3.0, Metal GPU quantization and `pngcrush` are no longer part of the PNG pipeline: on a 50-image benchmark, neither `pngcrush` nor GPU quantization ever produced the smallest file (0/50), the latter yielding files 68% larger.

> An animated PNG (APNG) skips `pngquant`, which would keep only its first frame. After `pngquant`, the author, text entries, Exif and resolution are copied back when "Preserve metadata" is on.

### JPEG

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ Metal hardware encoder (Apple Silicon media engine)
  └─ [all levels]    ──▶ mozjpeg / jpegtran (lossless or progressive recompression)
           │
           └──▶ keepBest()
```

### HEIF / HEIC

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ GPU hardware lossy (configurable quality)
  └─ [all levels]    ──▶ GPU hardware max quality
           │
           └──▶ keepBest()
```

### GIF

```
Original ──▶ gifsicle (--optimize=1/2/3, --lossy=80 on Maximum, --lossy=120 on Ultra)
         ──▶ result if smaller
```

### TIFF

```
Original ──▶ tiffutil -lzw (lossless LZW recompression, built into macOS)
         ──▶ result if smaller
```

### AVIF

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ ImageIO lossy (quality 65 / 45)
  └─ [all levels]    ──▶ ImageIO max quality
           │
           └──▶ keepBest()
```

AVIF is encoded natively by ImageIO (`CGImageDestination`, macOS 14+), with no external tool.

> JPEG, HEIF/HEIC and AVIF: a multi-image file (animation, burst) or one carrying auxiliary data (HDR gain map, depth, Portrait mattes, motion photo video) is **left untouched** — re-encoding would only write the main image. The only exception is the plain preview a camera attaches to its JPEGs, which is removed.

### SVG

```
Original ──▶ svgo (--multipass on Standard+) ──▶ result if smaller
```

### WebP

```
Original ──▶ cwebp (lossless on Quick/Standard, lossy on Maximum/Ultra)
         ──▶ result if smaller
```

### ICNS

```
Original.icns
  │
  ├─ iconutil -c iconset  ──▶ .iconset folder (one PNG per size)
  ├─ oxipng on each PNG (-o2 / -o4 / -o6 / -o6)
  └─ iconutil -c icns     ──▶ new .icns
           │
           └──▶ result if smaller
```

Native macOS tools + `oxipng`. A legacy `.icns` without PNG resources is skipped.

---

## Metal GPU

`GPUProcessor` is now only used for **JPEG, HEIF and AVIF re-encoding**, via ImageIO (`CGImageDestination`). On Apple Silicon, the media engine encodes JPEG and HEIF directly in hardware.

| Format | Lossy pass | Max quality pass |
|--------|------------|------------------|
| JPEG | Maximum/Ultra (80 / 70), or custom quality | — |
| HEIF | Maximum/Ultra (80 / 70) | All levels |
| AVIF | Maximum/Ultra (65 / 45) | All levels |

PNG quantization via a Metal compute shader was removed in v1.3.0 (see above).

> If no Metal GPU is available, `GPUProcessor` is disabled: JPEG falls back to `mozjpeg` alone, and HEIF/AVIF are left unchanged.

---

## Concurrency

ImageArm processes multiple images simultaneously via a configurable concurrency pool (2 / 4 / 8 / 16 files). The implementation uses a **producer-consumer pattern** with Swift `TaskGroup`: new tasks are only submitted when a slot becomes free, preventing memory overload on large batches.

Cancellation propagates instantly to all in-flight tasks via Swift Concurrency cooperation (`Task.isCancelled` checked between each pipeline step); the running tool's process is stopped. An interrupted file goes back to **Waiting**.

Each file is claimed by the batch processing it: a drop during processing, or a **Re-optimize**, never restarts a file that is already queued or running. After a **Stop**, a new batch waits for the cancelled tasks to finish before starting.

---

## File safety

```
1. copyFile(original → .imagearm.tmp)     ← always work on a copy
2. [competitive pipeline on .tmp]
3. moveItem(original → .imagearm.backup)  ← set original aside
4. moveItem(best → original)              ← atomic replacement
5. trashItem(.imagearm.backup)            ← Trash (recoverable)
```

For single-tool formats (GIF, TIFF, SVG, WebP, ICNS), the tool reads the original and writes to a separate temporary file (`*.imagearm.<ext>`); steps 3 to 5 are the same.

If step 4 fails and the original is no longer in place, the backup is automatically restored. Temporary files (`*.imagearm.*`) are cleaned up at the end of each file's processing, whether successful or not.

If the dropped file is a **symbolic link**, ImageArm works on its target: the target goes through the steps above (original to the Trash) and the link stays intact.

The optimized file takes over the original's access permissions, sharing (ACLs) and Finder tags. A locked file is reported as failed and is not modified.

---

## CLI tool detection

`ToolManager` searches for each tool in the following order:

1. `Contents/MacOS/` of the app bundle (tools bundled with the app)
2. `tools/bin` in the current directory (development only: ignored by the installed app since v1.7.1)
3. `/opt/homebrew/bin` (Apple Silicon Homebrew)
4. `/usr/local/bin` (Intel Homebrew)
5. `/opt/local/bin` (MacPorts)
6. `/usr/bin` (`tiffutil`, `iconutil`)
7. `/opt/homebrew/opt/mozjpeg/bin`, `/usr/local/opt/mozjpeg/bin`, `/opt/local/opt/mozjpeg/bin` (mozjpeg keg-only)

Missing tools are silently skipped — the pipeline adapts to whatever subset is available without ever crashing.
