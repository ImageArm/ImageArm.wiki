🇫🇷 [Version française](Nouveautés)

---

# What's New

What changed in ImageArm since v1.5.1. Technical details for each version are on the [Releases page](../../releases).

---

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
