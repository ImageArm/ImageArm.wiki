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

---

## Rapide

Optimisation lossless uniquement. Aucun pixel n'est modifié — seule la structure interne des fichiers est recompressée plus efficacement.

| Format | Outils | Métadonnées |
|--------|--------|-------------|
| PNG | `oxipng -o2` | Conservées |
| JPEG | `mozjpeg` (sans progressive) | Conservées |
| WebP | `cwebp` lossless | Conservées |
| SVG | `svgo` (passe unique) | — |

Idéal pour compresser rapidement des assets en cours de développement sans risquer la moindre dégradation visuelle.

---

## Standard

Meilleur équilibre entre vitesse et résultats. Toujours lossless, mais avec des passes d'optimisation plus poussées.

| Format | Outils | Métadonnées |
|--------|--------|-------------|
| PNG | `oxipng -o4` | Conservées par défaut¹ |
| JPEG | `mozjpeg` progressive | Conservées par défaut¹ |
| WebP | `cwebp` lossless | Conservées par défaut¹ |
| SVG | `svgo --multipass` | — |

Recommandé pour la grande majorité des usages : sites web, applications, envois par email.

---

## Maximum

Active la compression avec perte et l'accélération GPU Metal pour des réductions significatives tout en maintenant une excellente qualité visuelle.

| Format | Outils | Qualité |
|--------|--------|---------|
| PNG | Metal GPU quantize + `pngquant` + `oxipng -o6` + `pngcrush` | 60–85 % |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 80 % |
| HEIF | GPU lossy + GPU qualité max | 80 % |
| WebP | `cwebp` lossy | 78 % |
| SVG | `svgo --multipass` | — |

Parfait pour les images destinées au web. Réductions typiques : **50–90 %** avec une qualité imperceptiblement différente à l'œil nu.

---

## Ultra

Toutes les passes activées, paramètres les plus agressifs. À réserver aux situations où le poids du fichier prime sur tout le reste.

| Format | Outils | Qualité |
|--------|--------|---------|
| PNG | Metal GPU quantize + `pngquant` + `oxipng -o6` + `pngcrush -brute` | 45–75 % |
| JPEG | Metal HW encoder + `mozjpeg` progressive | 70 % |
| HEIF | GPU lossy + GPU qualité max | 70 % |
| WebP | `cwebp` lossy | 68 % |
| SVG | `svgo --multipass` | — |

> `pngcrush -brute` teste toutes les combinaisons de filtres PNG possibles. Sur des images complexes, ce mode peut être significativement plus lent — mais produit les fichiers les plus petits possibles.

---

## Qualité personnalisée

Si les niveaux prédéfinis ne correspondent pas exactement à vos besoins, les **Préférences** (`⌘,`) permettent de définir des réglages manuels indépendants du niveau sélectionné :

- Activation de la compression avec perte pour PNG et/ou JPEG séparément
- Curseur de qualité de 30 à 100 % pour chaque format

Les réglages personnalisés **remplacent entièrement** le niveau sélectionné pour les formats concernés.

---

## Métadonnées (EXIF, profils couleur, commentaires)

Depuis la v1.4.0, un toggle **"Préserver les métadonnées"** dans Préférences → Fichiers contrôle la conservation des métadonnées sur tous les niveaux et tous les formats. **Activé par défaut.**

¹ Niveaux Standard, Maximum et Ultra supprimaient les métadonnées avant la v1.4.0. Avec le toggle activé (défaut), elles sont désormais conservées. Désactivez le toggle pour retrouver l'ancien comportement.

> **Limitation** : `pngquant` (utilisé en PNG lossy) inclut `--strip` de manière permanente. Si son résultat est le meilleur, les métadonnées seront supprimées même avec le toggle activé.
