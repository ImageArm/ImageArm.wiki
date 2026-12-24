🇬🇧 [English version](Technical-Pipeline)

---

# Pipeline technique

Cette page décrit le fonctionnement interne d'ImageArm pour les utilisateurs curieux et les contributeurs.

---

## Principe : le pipeline compétitif

ImageArm ne se contente pas d'appliquer un seul outil par image. Pour chaque format, **plusieurs outils travaillent sur des copies du fichier**, et seul le résultat le plus petit est conservé à chaque étape.

```
Fichier original
      │
      ├─▶ Outil A ──▶ candidat A (1,4 Mo)  ─┐
      ├─▶ Outil B ──▶ candidat B (282 Ko)  ─┤─▶ keepBest() ──▶ 282 Ko ✓
      └─▶ Outil C ──▶ candidat C (420 Ko)  ─┘
```

Si aucun candidat ne fait mieux que l'original, le fichier est marqué **optimal** et n'est pas modifié.

La console d'ImageArm affiche ces comparaisons en temps réel :

```
[1/2] paysage-nature.png : pngquant...
  meilleur résultat : 282 ko (vs 1,2 Mo)
[2/2] paysage-nature.png : oxipng...
  meilleur résultat : 268 ko (vs 282 ko)
```

---

## Pipeline par format

### PNG

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ pngquant (quantification lossy, qualité 60–85 / 45–75)
  └─ [tous niveaux]  ──▶ oxipng sur le meilleur candidat (-o2 / -o4 / -o6 / -o6)
           │
           └──▶ keepBest() à chaque étape → fichier le plus petit gagne
```

> Depuis la v1.3.0, la quantification GPU Metal et `pngcrush` ne font plus partie du pipeline PNG : sur un benchmark de 50 images, ni `pngcrush` ni la quantification GPU n'ont produit le plus petit fichier (0/50), cette dernière donnant des fichiers 68 % plus lourds.

> Un PNG animé (APNG) ne passe pas par `pngquant`, qui n'en garderait que la première image. Après `pngquant`, l'auteur, les textes, l'Exif et la résolution sont recopiés si « Préserver les métadonnées » est activé.

### JPEG

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ Metal hardware encoder (Apple Silicon media engine)
  └─ [tous niveaux]  ──▶ mozjpeg / jpegtran (recompression lossless ou progressive)
           │
           └──▶ keepBest()
```

### HEIF / HEIC

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ GPU hardware lossy (qualité configurable)
  └─ [tous niveaux]  ──▶ GPU hardware qualité maximale
           │
           └──▶ keepBest()
```

### GIF

```
Original ──▶ gifsicle (--optimize=1/2/3, --lossy=80 en Maximum, --lossy=120 en Ultra)
         ──▶ résultat si plus petit
```

### TIFF

```
Original ──▶ tiffutil -lzw (recompression LZW lossless, intégré macOS)
         ──▶ résultat si plus petit
```

### AVIF

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ ImageIO lossy (qualité 65 / 45)
  └─ [tous niveaux]  ──▶ ImageIO qualité maximale
           │
           └──▶ keepBest()
```

AVIF est encodé nativement par ImageIO (`CGImageDestination`, macOS 14+), sans outil externe.

> JPEG, HEIF/HEIC et AVIF : un fichier à plusieurs images (animation, rafale) ou portant des données auxiliaires (gain map HDR, profondeur, masques Portrait, vidéo d'une photo animée) est **laissé intact** — le ré-encodage n'écrirait que l'image principale. Seule exception : le simple aperçu qu'un appareil photo joint à ses JPEG, qui est retiré.

### SVG

```
Original ──▶ svgo (--multipass en Standard+) ──▶ résultat si plus petit
```

### WebP

```
Original ──▶ cwebp (lossless en Rapide/Standard, lossy en Maximum/Ultra)
         ──▶ résultat si plus petit
```

### ICNS

```
Original.icns
  │
  ├─ iconutil -c iconset  ──▶ dossier .iconset (un PNG par taille)
  ├─ oxipng sur chaque PNG (-o2 / -o4 / -o6 / -o6)
  └─ iconutil -c icns     ──▶ nouvel .icns
           │
           └──▶ résultat si plus petit
```

Outils natifs macOS + `oxipng`. Un `.icns` legacy sans ressource PNG est ignoré.

---

## GPU Metal

`GPUProcessor` ne sert plus qu'au **ré-encodage JPEG, HEIF et AVIF**, via ImageIO (`CGImageDestination`). Sur Apple Silicon, le media engine encode JPEG et HEIF directement en hardware.

| Format | Passe avec perte | Passe qualité max |
|--------|------------------|-------------------|
| JPEG | Maximum/Ultra (80 / 70), ou qualité personnalisée | — |
| HEIF | Maximum/Ultra (80 / 70) | Tous niveaux |
| AVIF | Maximum/Ultra (65 / 45) | Tous niveaux |

La quantification PNG par compute shader Metal a été retirée en v1.3.0 (voir plus haut).

> Si aucun GPU Metal n'est disponible, `GPUProcessor` est désactivé : JPEG se limite à `mozjpeg`, et HEIF/AVIF ne sont pas modifiés.

---

## Concurrence

ImageArm traite plusieurs images simultanément via un pool de concurrence configurable (2 / 4 / 8 / 16 fichiers). L'implémentation utilise un pattern **producteur-consommateur** avec Swift `TaskGroup` : les nouvelles tâches ne sont soumises que lorsqu'un slot se libère, évitant la surcharge mémoire sur de gros lots.

L'annulation se propage instantanément à toutes les tâches via la coopération Swift Concurrency (`Task.isCancelled` vérifié entre chaque étape du pipeline) ; le processus de l'outil en cours est arrêté. Un fichier interrompu repasse **En attente**.

Chaque fichier est réservé par le lot qui le traite : un dépôt pendant un traitement, ou un **Ré-optimiser**, ne relance jamais un fichier déjà en file ou en cours. Après un **Stop**, un nouveau lot attend la fin des tâches annulées avant de démarrer.

---

## Sécurité des fichiers

```
1. copyFile(original → .imagearm.tmp)     ← travail toujours sur une copie
2. [pipeline compétitif sur .tmp]
3. moveItem(original → .imagearm.backup)  ← mise de côté de l'original
4. moveItem(meilleur → original)          ← remplacement atomique
5. trashItem(.imagearm.backup)            ← corbeille (récupérable)
```

Pour les formats à outil unique (GIF, TIFF, SVG, WebP, ICNS), l'outil lit l'original et écrit dans un fichier temporaire distinct (`*.imagearm.<ext>`) ; les étapes 3 à 5 sont identiques.

Si l'étape 4 échoue et que l'original n'est plus à sa place, le backup est automatiquement restauré. Les fichiers temporaires (`*.imagearm.*`) sont nettoyés à la fin de chaque traitement, qu'il y ait succès ou échec.

Si le fichier déposé est un **lien symbolique**, ImageArm travaille sur sa cible : elle suit les étapes ci-dessus (original à la Corbeille) et le lien reste intact.

Le fichier optimisé reprend les droits d'accès, les partages (ACL) et les étiquettes du Finder de l'original. Un fichier verrouillé est signalé en échec et n'est pas modifié.

---

## Détection des outils CLI

`ToolManager` cherche chaque outil dans l'ordre suivant :

1. `Contents/MacOS/` du bundle (outils embarqués dans l'app)
2. `tools/bin` du répertoire courant (développement uniquement : l'app installée l'ignore depuis la v1.7.1)
3. `/opt/homebrew/bin` (Apple Silicon Homebrew)
4. `/usr/local/bin` (Intel Homebrew)
5. `/opt/local/bin` (MacPorts)
6. `/usr/bin` (`tiffutil`, `iconutil`)
7. `/opt/homebrew/opt/mozjpeg/bin`, `/usr/local/opt/mozjpeg/bin`, `/opt/local/opt/mozjpeg/bin` (mozjpeg keg-only)

Les outils absents sont silencieusement ignorés — le pipeline s'adapte au sous-ensemble disponible sans jamais planter.
