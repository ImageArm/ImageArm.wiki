🇫🇷 [Version française](Nouveautés)

---

# What's New

What changed in ImageArm since v1.5.1. Technical details for each version are on the [Releases page](../../releases).

---

## v1.7.1 — December 24, 2026

HDR, animated and depth photos are no longer damaged, and images keep their orientation.

- **HDR, depth and motion photos** — a JPEG carrying an HDR gain map, depth data, several images or a video is now left untouched, as HEIC and AVIF have been since 1.6.3. The plain preview a camera attaches to its JPEGs does not prevent optimization; it is then removed.
- **Orientation** — when metadata is removed, a photo taken upright stays upright, in JPEG, HEIC, AVIF, PNG and WebP.
- **PNG** — an animation keeps all its frames on Maximum and Ultra. "Preserve metadata" now does keep the author, text entries, Exif and resolution.
- **Permissions and tags** — the optimized image keeps the original's access permissions, sharing settings and Finder tags.
- **Locked or damaged files** — they are shown as failed and are not modified. Leftovers from a crash no longer prevent an image from being optimized.
- **List and results** — a file removed before its turn is no longer processed, failures are no longer counted as optimized, savings stay displayed after a re-optimization with no effect, and the completion sound plays only once, when everything is done.
- **Console** — it keeps following the last line beyond 500 lines.
- **Security** — the installed app no longer runs a tool found in the folder it is launched from.

## v1.7.0 — December 21, 2026

- **Completion sound can be turned off** — new **Sound** section in Settings: uncheck "Play a sound when processing finishes" to work in silence. The sound stays on by default.
- **No more file processed twice** — dropping a file that is already queued or being processed (or a folder containing it, or a link to it) no longer starts a second parallel run on it.
- **Stop then Optimize** — restarting right after a stop now waits for the cancelled tasks to finish. An interrupted file goes back to waiting instead of being marked as failed.
- **Packages protected** — a dropped folder is no longer searched inside packages (`.app`, photo libraries, `.xcodeproj`), whose signature would be broken. A package dropped directly is ignored.

## v1.6.3 — December 21, 2026

Three fixes for issues that could affect your files:

- **Crash on stop** — clicking Stop during processing could quit the app and leave temporary files next to your images.
- **Symbolic links** — optimizing a link to an image rewrote the target directly, without going through the Trash. The target is now handled like any other file (original to the Trash) and the link stays intact.
- **Multi-image HEIC and AVIF** — an animated file, or a photo carrying an HDR gain map or depth data, was reduced to its main image only. These files are now left untouched.

## v1.6.2 — December 21, 2026

Security update of the bundled tools, no interface change:

- **gifsicle 1.100** — fixes out-of-bounds memory writes when decoding a malicious GIF. Recommended if you optimize GIFs from unknown sources.
- **svgo 4.1.0** — stricter XML parsing; an SVG containing invalid character references is reported as an error instead of being rewritten.
- **oxipng 10.2.1** — faster PNG optimization, better results on indexed images.

## v1.6.1 — September 19, 2026

- **Hidden toolbar remembered** — "Hide Toolbar" (`⌥⌘T`) now survives an app relaunch.

## v1.6.0 — September 19, 2026

- **Customizable, hideable toolbar** — **View → Customize Toolbar…** (drag and drop buttons, icon/text display modes) and **View → Hide Toolbar** (`⌥⌘T`).
- **Two new buttons** available in the palette: **Clear completed** and **Settings…**
- **New Optimization menu** — Optimize all (`⌘↩`), Stop optimization (`⌘.`), Optimization level, Clear list (`⇧⌘⌫`), Clear completed. The whole app stays usable with the toolbar hidden.
- **Console** — **View → Show/Hide console** (`⇧⌘L`) and a close button in the console header.
- **Optimize and Stop merged** into a single button that toggles with the processing state.
- Three untranslated Settings labels are now translated.

## v1.5.1 — September 19, 2026

- **`.icns` icon support** — each PNG image inside the icon is recompressed with `oxipng`, using macOS's native tools. Legacy `.icns` files without PNG resources are skipped.
- **French interface restored** — French users were getting the English interface.
- **Clearer level picker** — the toolbar shows the active level's name, and the menu lists "Quick — lossless" … "Ultra — extreme compression".
- **GIF optimization back** — `gifsicle` was no longer properly bundled in the app.
- Several pipeline reliability fixes (cancellation, temporary file cleanup).
