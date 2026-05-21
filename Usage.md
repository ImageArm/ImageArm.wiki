🇫🇷 [Version française](Utilisation)

---

# Usage

## Quick start

1. Launch **ImageArm**
2. **Drag and drop** your images (or an entire folder) into the window
3. Choose an **optimization level** from the toolbar
4. Press **Optimize** (or `⌘↩`)
5. Done — files are replaced in place with their optimized versions

---

## The interface

### Drop zone

On launch, the window shows a drop zone. Drag your images onto it, or click **+** to open the file picker.

ImageArm accepts: PNG, JPEG, HEIF/HEIC, SVG, WebP. You can drop an **entire folder** — all compatible images will be found automatically.

### File list

Once images are added, the list shows for each file:

- Name and color-coded format badge (PNG, JPEG, HEIF, WEBP, SVG)
- Original size
- Real-time progress — current tool and step `x/y`
- Optimized size and gain in green (e.g. `87.7% (-1.9 MB)`)

The list **auto-scrolls** to the file currently being processed. Clicking another file disables auto-scroll.

### Toolbar

| Control | Shortcut | Description |
|---------|----------|-------------|
| Level picker | — | Quick / Standard / High / Ultra |
| Console button | — | Show/hide the log console |
| **+** | — | Add files via file picker |
| **⚡ Optimize** | `⌘↩` | Start optimization |
| **■ Stop** | — | Cancel ongoing optimization |
| **Trash** | — | Clear the file list |

### Status bar

At the bottom: total files processed, overall savings, and a **Copy** button to copy the summary to the clipboard.

---

## Log console

Click the **Console** icon to show the real-time activity log.

![ImageArm — file list with console open](capture-optimisation.png)

The console shows:

- Each tool launched and the current step: `[2/4] landscape.png : pngquant...`
- Intermediate comparisons: `best result so far: 282 KB (vs 1.2 MB)`
- Final result: `vacation.jpg: 5.4 MB → 1.1 MB (-4.3 MB, 79.9%)`

---

## Settings

Open **Preferences** (`⌘,`) for advanced settings.

### Optimization tab

- **Optimization level** — visual selector with per-format tool details for the selected level
- **Custom quality** — override the preset level with manual settings:
  - PNG: enable lossy compression + quality slider (30–100%)
  - JPEG: enable lossy compression + quality slider (30–100%)
- **Concurrent optimizations** — number of files processed in parallel: 2 / 4 / 8 / 16

**Files section**

- **Preserve original file dates** — restores source file timestamps after replacement
- **Preserve metadata (EXIF, color profile)** — keeps EXIF data, ICC color profiles and SVG comments in optimized files. Enabled by default. Disable to strip metadata (historical behavior for Standard and above).

### Tools tab

Lists all detected CLI tools with their status and path. For each missing tool, a **Copy install** button copies the install command to the clipboard.

---

## File safety

ImageArm **never** modifies an original file directly. Replacement happens in three atomic steps:

1. Rename original to `.imagearm.backup`
2. Move the optimized file to take the original's place
3. Send the backup to the **Trash** (recoverable)

If an error occurs between steps 1 and 2, the backup is automatically restored. Your images are always safe.
