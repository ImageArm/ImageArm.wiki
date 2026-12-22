🇫🇷 [Version française](Installation)

---

# Setup

## Requirements

- **macOS 14 Sonoma** or later
- **Apple Silicon Mac** recommended (M1/M2/M3/M4/M5) for hardware JPEG/HEIF encoding

---

## Via Homebrew (recommended)

The easiest way to install and keep ImageArm up to date:

```bash
brew install --cask imagearm/tap/imagearm
```

To update to a new version:

```bash
brew upgrade --cask imagearm
```

---

## Manual download

Download the DMG from the [Releases page](../../releases), open it and drag `ImageArm.app` into your **Applications** folder.

> The app is signed, but the DMG is not notarized: on first launch, macOS may show a Gatekeeper warning.
> - **macOS 14 Sonoma**: right-click the app → **Open**, then confirm **Open**.
> - **macOS 15 and later**: if the warning doesn't offer to open the app, go to **System Settings → Privacy & Security** and click **Open Anyway**.
>
> You only need to do this once. Homebrew remains the recommended method.

---

## CLI tools (bundled in the app)

Optimization tools are **bundled directly** inside the application. No manual installation needed.

The **Settings → Tools** tab shows which tools are active and their exact paths on your system. `tiffutil` (TIFF) and `iconutil` (ICNS) ship with macOS; HEIF and AVIF are handled natively by ImageIO, with no external tool.

### If you're building from source

In development mode, ImageArm searches for tools in standard Homebrew paths. Install whichever you want to enable:

```bash
# PNG (and ICNS)
brew install pngquant oxipng

# JPEG
brew install mozjpeg

# GIF
brew install gifsicle

# SVG
npm install -g svgo

# WebP
brew install webp
```

All tools are **optional** — missing ones are silently skipped. The app works with any combination installed.

---

## Finder Quick Action (optional)

ImageArm can integrate directly into the Finder context menu, letting you optimize images with a right-click.

```bash
./install-finder-action.sh
```

After installation: right-click any image or folder in Finder → **Quick Actions → Optimiser avec ImageArm** (the action keeps its French name whatever your system language).

---

## Build from source

```bash
git clone https://github.com/ImageArm/ImageArm.git
cd ImageArm

# Open in Xcode
open ImageArm.xcodeproj

# Or build via command line
xcodebuild -project ImageArm.xcodeproj -scheme ImageArm build

# Release build
xcodebuild -project ImageArm.xcodeproj -scheme ImageArm -configuration Release build
```

> The Xcode project is generated via [xcodegen](https://github.com/yonaskolb/XcodeGen).
> After modifying `project.yml`, run: `xcodegen generate`
