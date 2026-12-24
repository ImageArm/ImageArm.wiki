🇫🇷 [Version française](Utilisation)

---

# Usage

## Quick start

1. Launch **ImageArm**
2. Choose an **optimization level** from the toolbar (or the **Optimization** menu)
3. **Drag and drop** your images (or an entire folder) into the window, or press `⌘O`
4. Optimization starts right away — files are replaced in place with their optimized versions

**Optimize** (`⌘↩`) restarts any files still waiting, for example after a **Stop**.

---

## The interface

### Drop zone

On launch, the window shows a drop zone. Drag your images onto it, or press `⌘O` (**File → Add images…**) or the toolbar's **Add** button to open the file picker.

ImageArm accepts: PNG, JPEG, HEIF/HEIC, GIF, TIFF, AVIF, SVG, WebP and ICNS. You can drop an **entire folder** — all compatible images will be found automatically, subfolders included (hidden files are skipped).

- **Packages** — macOS packages (`.app`, photo libraries, `.xcodeproj`…) are never searched: rewriting their images would, for instance, break an app's code signature. A package dropped directly is ignored.
- **Duplicates** — a file already in the list is not added a second time, even when it comes in through a parent folder or a symbolic link. It is therefore never processed twice in parallel.
- **Symbolic links** — a link is followed: the target file is optimized, and the link itself stays intact.

### File list

Once images are added, the list shows for each file:

- Name and color-coded format badge (PNG, JPEG, HEIF, GIF, TIFF, AVIF, SVG, WEBP, ICNS)
- Original size
- Real-time progress — current tool and step `x/y`
- Optimized size and gain in green (e.g. `87.7% (-1.9 MB)`), or **optimal** if the file could not be reduced

The list **auto-scrolls** to the file currently being processed. Clicking another file disables auto-scroll.

Right-click a selection: **Delete** (removes it from the list, the file itself is untouched), **Re-optimize**, **Show in Finder**. Double-clicking also shows the file in Finder.

### Toolbar

| Control | Shortcut | Description |
|---------|----------|-------------|
| Level picker | — | Quick / Standard / Maximum / Ultra, showing the active level's name |
| **Console** | `⇧⌘L` | Show/hide the log console |
| **Support** | — | Opens ImageArm's Ko-fi page |
| **Add** | `⌘O` | Add images via the file picker |
| **Optimize** / **Stop** | `⌘↩` / `⌘.` | A single toggling button: starts optimization, then turns into **Stop** while processing |
| **Clear** | `⇧⌘⌫` | Clears the file list |
| **Clear completed** ¹ | — | Removes already-processed images from the list |
| **Settings…** ¹ | `⌘,` | Opens Settings |

¹ Not shown by default: add them via **View → Customize Toolbar…**

The toolbar is **customizable**: **View → Customize Toolbar…** lets you drag and drop, remove or reorder buttons and choose the display mode (icon, text, or both). macOS remembers the layout. **View → Hide Toolbar** (`⌥⌘T`) hides it completely; that choice is kept across relaunches.

Shortcuts belong to the menu, not to the buttons: they keep working even when the toolbar is hidden or the matching button has been removed from it.

### Menu bar

Every toolbar action also exists in the menu bar — the app stays fully usable with the toolbar hidden.

| Menu | Command | Shortcut |
|------|---------|----------|
| **File** | Add images… | `⌘O` |
| **Optimization** | Optimize all | `⌘↩` |
| | Stop optimization | `⌘.` |
| | Optimization level (Quick — lossless … Ultra — extreme compression) | — |
| | Clear list | `⇧⌘⌫` |
| | Clear completed | — |
| **View** | Hide / Show Toolbar | `⌥⌘T` |
| | Customize Toolbar… | — |
| | Show console / Hide console | `⇧⌘L` |
| **ImageArm** | Settings… | `⌘,` |
| | Support ImageArm ♥ | — |

### Status bar

At the bottom: total files processed, overall savings, and a **Copy** button to copy the summary to the clipboard.

---

## Log console

Click **Console** in the toolbar (or `⇧⌘L`) to show the real-time activity log. The console header lets you copy the whole log, clear it, and has a **✕** button to close it.

![ImageArm — file list with console open](capture-optimisation.png)

The console shows:

- Each tool launched and the current step: `[1/2] landscape.png : pngquant...`
- Intermediate comparisons: `best result: 282 KB (vs 1.2 MB)`
- Final result: `vacation.jpg : 5.4 MB -> 1.1 MB (-4.3 MB, 79.9%)`

---

## Settings

Open **Settings** (`⌘,`) for advanced settings.

### Optimization tab

- **Optimization level** — visual selector with the PNG and JPEG tools enabled for the selected level
- **Custom quality** — override the preset level with manual settings:
  - PNG: enable lossy compression + quality slider (30–100%)
  - JPEG: enable lossy compression + quality slider (30–100%)
- **Concurrent optimizations** — number of files processed in parallel: 2 / 4 / 8 / 16

**Files section**

- **Preserve original file dates** — restores source file timestamps after replacement
- **Preserve metadata (EXIF, color profile)** — keeps EXIF data, ICC color profiles and SVG comments in optimized files. Enabled by default. Disable to strip metadata (historical behavior for Standard and above); photo orientation is kept in all cases.

**Sound section**

- **Play a sound when processing finishes** — plays a sound when a batch is done. Enabled by default; uncheck it to work in silence.

### Tools tab

Lists all detected CLI tools with their status and path. For each missing tool, a **Copy install** button copies the install command to the clipboard.

---

## Stopping and restarting

**Stop** (`⌘.`) immediately interrupts the running tools. An interrupted file is not marked as failed: it goes back to **Waiting** and its original stays intact.

You can hit **Optimize** again right after a Stop: ImageArm waits for the cancelled tasks to finish cleaning up their temporary files before picking up the waiting files.

---

## File safety

ImageArm **never** modifies an original file directly. Replacement happens in three atomic steps:

1. Rename original to `.imagearm.backup`
2. Move the optimized file to take the original's place
3. Send the backup to the **Trash** (recoverable)

If an error occurs between steps 1 and 2, the backup is automatically restored. Your images are always safe.

A few special cases:

- **Symbolic link** — the target goes through the same steps (backup, replacement, original to the Trash); the link itself is not modified.
- **Multi-image JPEG / HEIC / AVIF** — an animated file, or a photo carrying an HDR gain map, depth data or a video, is left untouched: re-encoding would keep only the main image. The plain preview a camera attaches to its JPEGs is removed.
- **Permissions and tags** — the optimized image keeps the original's access permissions, sharing settings and Finder tags.
- **Locked or damaged file** — it is shown as failed and is not modified.
- **Legacy ICNS** — an `.icns` without PNG resources cannot be recompressed; it is left as is.
