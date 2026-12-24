🇬🇧 [English version](Optimization-Levels)

---

# Niveaux d'optimisation

ImageArm propose quatre niveaux prédéfinis qui équilibrent vitesse, qualité et taux de compression. Le niveau **Standard** convient à la majorité des usages.

---

## Vue d'ensemble

| Niveau | Durée estimée | Compression avec perte | GPU Metal | Usage recommandé |
|--------|--------------|------------------------|-----------|------------------|
| **Rapide** | ~1 s/image | Non | Non | Développement, itération rapide |
| **Standard** | ~3 s/image | Non | Non | Usage quotidien, équilibre optimal |
| **Maximum** | ~8 s/image | Oui | Oui | Production web, exports finaux |
| **Ultra** | ~20 s/image | Oui | Oui | Chaque octet compte |

> La colonne **GPU Metal** désigne l'encodeur matériel JPEG et les passes HEIF/AVIF avec perte. À tous les niveaux, HEIF et AVIF sont aussi ré-encodés en qualité maximale via ImageIO, et le plus petit résultat est conservé.

---

## Rapide

Optimisation lossless uniquement. Seule la structure interne des fichiers est recompressée plus efficacement ; HEIF et AVIF sont ré-encodés en qualité maximale (perte négligeable) et ne remplacent l'original que s'ils sont plus petits.

| Format | Outils | Métadonnées |
|--------|--------|-------------|
| PNG | `oxipng -o2` | Conservées |
| JPEG | `mozjpeg` (sans progressive) | Conservées |
| HEIF | GPU qualité max | Conservées |
| GIF | `gifsicle --optimize=1` | Conservées |
| TIFF | `tiffutil -lzw` | — |
| AVIF | ImageIO qualité max | Conservées |
| WebP | `cwebp` lossless | Conservées |
| SVG | `svgo` (passe unique) | — |
| ICNS | `iconutil` + `oxipng -o2` sur chaque PNG | Conservées |

Idéal pour compresser rapidement des assets en cours de développement sans risquer la moindre dégradation visuelle.

---

## Standard

Meilleur équilibre entre vitesse et résultats. Toujours lossless, mais avec des passes d'optimisation plus poussées.

| Format | Outils | Métadonnées |
|--------|--------|-------------|
| PNG | `oxipng -o4` | Conservées par défaut¹ |
| JPEG | `mozjpeg` progressive | Conservées par défaut¹ |
| HEIF | GPU qualité max | Conservées par défaut¹ |
| GIF | `gifsicle --optimize=2` | Conservées par défaut¹ |
| TIFF | `tiffutil -lzw` | — |
| AVIF | ImageIO qualité max | Conservées par défaut¹ |
| WebP | `cwebp` lossless | Conservées par défaut¹ |
| SVG | `svgo --multipass` | — |
| ICNS | `iconutil` + `oxipng -o4` sur chaque PNG | Conservées par défaut¹ |

Recommandé pour la grande majorité des usages : sites web, applications, envois par email.

---

## Maximum

Active la compression avec perte et l'accélération GPU Metal pour des réductions significatives tout en maintenant une excellente qualité visuelle.

| Format | Outils | Qualité |
|--------|--------|---------|
| PNG | `pngquant` + `oxipng -o6` | 60–85 % |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 80 % |
| HEIF | GPU lossy + GPU qualité max | 80 % |
| GIF | `gifsicle --optimize=3 --lossy=80` | — |
| TIFF | `tiffutil -lzw` | Sans perte |
| AVIF | ImageIO lossy + ImageIO qualité max | 65 % |
| WebP | `cwebp` lossy | 78 % |
| SVG | `svgo --multipass` | — |
| ICNS | `iconutil` + `oxipng -o6` sur chaque PNG | Sans perte |

Parfait pour les images destinées au web. Réductions typiques : **50–90 %** avec une qualité imperceptiblement différente à l'œil nu.

---

## Ultra

Toutes les passes activées, paramètres les plus agressifs. À réserver aux situations où le poids du fichier prime sur tout le reste.

| Format | Outils | Qualité |
|--------|--------|---------|
| PNG | `pngquant` + `oxipng -o6` | 45–75 % |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 70 % |
| HEIF | GPU lossy + GPU qualité max | 70 % |
| GIF | `gifsicle --optimize=3 --lossy=120` | — |
| TIFF | `tiffutil -lzw` | Sans perte |
| AVIF | ImageIO lossy + ImageIO qualité max | 45 % |
| WebP | `cwebp` lossy | 68 % |
| SVG | `svgo --multipass` | — |
| ICNS | `iconutil` + `oxipng -o6` sur chaque PNG | Sans perte |

> `oxipng` plafonne à `-o6` : Ultra se distingue de Maximum par des qualités plus basses (PNG, JPEG, HEIF, AVIF, WebP) et un `--lossy` GIF plus fort.

---

## Qualité personnalisée

Si les niveaux prédéfinis ne correspondent pas exactement à vos besoins, les **Réglages** (`⌘,`) permettent de définir des réglages manuels indépendants du niveau sélectionné :

- Activation de la compression avec perte pour PNG et/ou JPEG séparément
- Curseur de qualité de 30 à 100 % pour chaque format (en PNG, `pngquant` vise la plage *qualité − 20* à *qualité*)

Les réglages personnalisés **remplacent** la compression avec perte et la qualité du niveau pour PNG et JPEG : avec « PNG : compression avec perte » décoché, `pngquant` ne tourne pas, même en Ultra. Le reste vient toujours du niveau sélectionné (effort `oxipng`, JPEG progressif, autres formats).

---

## Métadonnées (EXIF, profils couleur, commentaires)

Depuis la v1.4.0, un toggle **"Préserver les métadonnées"** dans Réglages → Fichiers contrôle la conservation des métadonnées sur tous les niveaux et tous les formats. **Activé par défaut.**

¹ Niveaux Standard, Maximum et Ultra supprimaient les métadonnées avant la v1.4.0. Avec le toggle activé (défaut), elles sont désormais conservées. Désactivez le toggle pour retrouver l'ancien comportement.

Depuis la v1.7.1, les PNG réduits par `pngquant` gardent aussi l'auteur, les textes, l'Exif et la résolution ; leurs couleurs peuvent être converties en sRGB. Toggle désactivé, l'orientation des photos est tout de même conservée.
