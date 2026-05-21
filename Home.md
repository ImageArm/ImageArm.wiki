🇬🇧 [English version](Overview)

---

# ImageArm

**Optimiseur d'images batch pour macOS** — rapide, puissant, sans prise de tête.

ImageArm compresse vos images en lot en quelques secondes en s'appuyant sur les meilleurs outils open-source et l'accélération GPU Metal d'Apple Silicon. Aucun compte, aucun abonnement, aucun cloud : tout se passe en local sur votre Mac.

![ImageArm en action — 9 fichiers, 5 formats, console ouverte](capture-optimisation.png)

*Mode Ultra — 9 fichiers traités simultanément. Les logs en temps réel montrent chaque outil à l'œuvre.*

---

## Formats supportés

| Format | Outils utilisés | Compression avec perte |
|--------|-----------------|------------------------|
| **PNG** | Metal GPU · pngquant · oxipng · pngcrush | Optionnelle |
| **JPEG** | Metal HW encoder · mozjpeg | Optionnelle |
| **HEIF / HEIC** | Metal HW encoder (ImageIO natif) | Optionnelle |
| **GIF** | gifsicle | Optionnelle |
| **TIFF** | tiffutil -lzw (intégré macOS) | Non (LZW lossless) |
| **AVIF** | ImageIO natif macOS 14+ | Optionnelle |
| **SVG** | svgo | Non (optimisation vectorielle) |
| **WebP** | cwebp | Optionnelle |

---

## Fonctionnalités clés

- **Drag & drop** — glissez un dossier entier ou une sélection Finder
- **Pipeline compétitif** — plusieurs outils s'affrontent, le plus petit résultat gagne
- **4 niveaux d'optimisation** — de Rapide (lossless, ~1 s/image) à Ultra (compression extrême, ~20 s/image)
- **GPU Metal** — quantification PNG et encodage JPEG/HEIF hardware sur Apple Silicon
- **Qualité personnalisable** — réglages fins par format via les Préférences
- **Préservation des métadonnées** — toggle pour conserver EXIF, profils couleur ICC et commentaires SVG (activé par défaut)
- **Remplacement in-place sécurisé** — backup automatique, jamais d'écrasement direct
- **Console de logs** — suivi en temps réel de chaque étape du pipeline
- **Annulation instantanée** — arrêtez l'optimisation à tout moment avec `Stop`
- **Multi-langue** — interface disponible en français, anglais, allemand, néerlandais et italien ; anglais par défaut si votre langue n'est pas supportée

---

## Pages du wiki

| Page | Description |
|------|-------------|
| [Installation](Installation) | Prérequis et mise en place |
| [Utilisation](Utilisation) | Guide complet de l'interface |
| [Niveaux d'optimisation](Niveaux-d'optimisation) | Les 4 niveaux expliqués |
| [Pipeline technique](Pipeline-technique) | Comment fonctionne le pipeline compétitif |

---

*ImageArm est gratuit et open-source. Si il vous fait gagner du temps, [un petit don sur Ko-fi](https://ko-fi.com/imagearm) est toujours apprécié ♥*
