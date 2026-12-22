🇬🇧 [English version](Setup)

---

# Installation

## Prérequis

- **macOS 14 Sonoma** ou supérieur
- **Mac avec Apple Silicon** recommandé (M1/M2/M3/M4/M5) pour l'encodage matériel JPEG/HEIF

---

## Via Homebrew (recommandé)

La façon la plus simple d'installer et de maintenir ImageArm à jour :

```bash
brew install --cask imagearm/tap/imagearm
```

Pour mettre à jour vers une nouvelle version :

```bash
brew upgrade --cask imagearm
```

---

## Téléchargement manuel

Téléchargez le DMG depuis la [page Releases](../../releases), ouvrez-le et glissez `ImageArm.app` dans votre dossier **Applications**.

> L'application est signée, mais le DMG n'est pas notarisé : au premier lancement, macOS peut afficher un avertissement Gatekeeper.
> - **macOS 14 Sonoma** : clic droit sur l'app → **Ouvrir**, puis confirmez **Ouvrir**.
> - **macOS 15 et suivants** : si l'avertissement ne propose pas d'ouvrir l'app, allez dans **Réglages Système → Confidentialité et sécurité** et cliquez sur **Ouvrir quand même**.
>
> Cette étape n'est nécessaire qu'une fois. Homebrew reste la méthode recommandée.

---

## Outils CLI (inclus dans l'application)

Les outils d'optimisation sont **directement embarqués** dans le bundle de l'application. Aucune installation manuelle n'est nécessaire.

L'onglet **Réglages → Outils** affiche quels outils sont actifs et leurs chemins exacts sur votre système. `tiffutil` (TIFF) et `iconutil` (ICNS) sont fournis par macOS ; HEIF et AVIF sont traités nativement par ImageIO, sans outil externe.

### Si vous développez depuis les sources

En mode développement, ImageArm recherche les outils dans les chemins Homebrew standards. Installez ceux que vous souhaitez activer :

```bash
# PNG (et ICNS)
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

Tous les outils sont **optionnels** — ceux qui sont absents sont silencieusement ignorés. L'application fonctionne avec n'importe quelle combinaison installée.

---

## Action rapide Finder (optionnel)

ImageArm peut s'intégrer dans le menu contextuel du Finder pour optimiser des images en un clic droit.

```bash
./install-finder-action.sh
```

Après installation : clic droit sur une image ou un dossier dans le Finder → **Actions rapides → Optimiser avec ImageArm**.

---

## Construire depuis les sources

```bash
git clone https://github.com/ImageArm/ImageArm.git
cd ImageArm

# Ouvrir dans Xcode
open ImageArm.xcodeproj

# Ou build en ligne de commande
xcodebuild -project ImageArm.xcodeproj -scheme ImageArm build

# Build release
xcodebuild -project ImageArm.xcodeproj -scheme ImageArm -configuration Release build
```

> Le projet Xcode est généré via [xcodegen](https://github.com/yonaskolb/XcodeGen).
> Après modification de `project.yml` : `xcodegen generate`
