🇫🇷 [Version française](Installation)

---

# Setup

## Requirements

- **macOS 14 Sonoma** or later
- **Apple Silicon Mac** recommended (M1/M2/M3/M4/M5) for Metal GPU acceleration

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

> On first launch, macOS may show a Gatekeeper warning.
> Right-click the app → **Open** to allow it.

---

## CLI tools (bundled in the app)

Optimization tools are **bundled directly** inside the application. No manual installation needed.

The **Settings → Tools** tab shows which tools are active and their exact paths on your system.

### If you're building from source

In development mode, ImageArm searches for tools in standard Homebrew paths. Install whichever you want to enable:

```bash
# PNG
brew install pngquant oxipng pngcrush

# JPEG
brew install mozjpeg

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

After installation: right-click any image or folder in Finder → **Quick Actions → Optimize with ImageArm**.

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
