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

If no candidate beats the original, the file is marked **Already optimal** and left untouched.

The console shows these comparisons in real time:

```
[2/4] landscape.png : pngquant...
  best result so far: 282 KB (vs 1.2 MB)
[3/4] landscape.png : oxipng...
  best result so far: 420 KB (vs 445 KB)
```

---

## Per-format pipelines

### PNG

```
Original
  │
  ├─ [High/Ultra] ──▶ Metal GPU quantize (Bayer + blue noise compute shader)
  ├─ [High/Ultra] ──▶ pngquant (lossy quantization)
  ├─ [all levels] ──▶ oxipng (lossless recompression)
  └─ [High/Ultra] ──▶ pngcrush (filter selection, -brute in Ultra)
           │
           └──▶ keepBest() at each step → smallest file wins
```

### JPEG

```
Original
  │
  ├─ [High/Ultra] ──▶ Metal hardware encoder (Apple Silicon media engine)
  └─ [all levels] ──▶ mozjpeg / jpegtran (lossless or progressive recompression)
           │
           └──▶ keepBest()
```

### HEIF / HEIC

```
Original
  │
  ├─ [High/Ultra] ──▶ GPU hardware lossy (configurable quality)
  └─ [all levels] ──▶ GPU hardware max quality
           │
           └──▶ keepBest()
```

### SVG

```
Original ──▶ svgo (--multipass on Standard+) ──▶ result if smaller
```

### WebP

```
Original ──▶ cwebp (lossless on Quick/Standard, lossy on High/Ultra)
         ──▶ result if smaller
```

---

## Metal GPU

`GPUProcessor` leverages two hardware capabilities of Apple Silicon:

**For PNG** — a Metal compute shader implements color quantization with Bayer dithering combined with blue noise, in 16-bit floating point. The shader runs entirely on the GPU, freeing CPU cores for other files being processed in parallel.

**For JPEG and HEIF** — the Apple Silicon media engine encodes images directly in hardware via `CGImageDestination`, achieving encoding speeds far beyond software implementations.

> The GPU is only activated at **High** and **Ultra** levels. On Intel Macs, `GPUProcessor` falls back automatically to CPU-only tools.

---

## Concurrency

ImageArm processes multiple images simultaneously via a configurable concurrency pool (2 / 4 / 8 / 16 files). The implementation uses a **producer-consumer pattern** with Swift `TaskGroup`: new tasks are only submitted when a slot becomes free, preventing memory overload on large batches.

Cancellation propagates instantly to all in-flight tasks via Swift Concurrency cooperation (`Task.isCancelled` checked between each pipeline step).

---

## File safety

```
1. copyFile(original → .imagearm.tmp)     ← always work on a copy
2. [competitive pipeline on .tmp]
3. moveItem(original → .imagearm.backup)  ← set original aside
4. moveItem(best → original)              ← atomic replacement
5. trashItem(.imagearm.backup)            ← Trash (recoverable)
```

If step 4 fails and the original is no longer in place, the backup is automatically restored. Temporary files (`*.imagearm.*`) are cleaned up at the end of each file's processing, whether successful or not.

---

## CLI tool detection

`ToolManager` searches for each tool in the following order:

1. `Contents/MacOS/` of the app bundle (tools bundled with the app)
2. `/opt/homebrew/bin` (Apple Silicon Homebrew)
3. `/usr/local/bin` (Intel Homebrew)
4. `/opt/homebrew/opt/mozjpeg/bin` (mozjpeg keg-only)
5. `/usr/local/opt/mozjpeg/bin`

Missing tools are silently skipped — the pipeline adapts to whatever subset is available without ever crashing.
