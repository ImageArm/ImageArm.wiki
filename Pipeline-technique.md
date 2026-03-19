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

Si aucun candidat ne fait mieux que l'original, le fichier est marqué **Déjà optimal** et n'est pas modifié.

La console d'ImageArm affiche ces comparaisons en temps réel :

```
[2/4] paysage-nature.png : pngquant...
  meilleur résultat : 282 ko (vs 1,2 Mo)
[3/4] paysage-nature.png : oxipng...
  meilleur résultat : 420 ko (vs 445 ko)
```

---

## Pipeline par format

### PNG

```
Original
  │
  ├─ [Maximum/Ultra] ──▶ Metal GPU quantize (compute shader Bayer + bruit bleu)
  ├─ [Maximum/Ultra] ──▶ pngquant (quantification lossy)
  ├─ [tous niveaux]  ──▶ oxipng (recompression lossless)
  └─ [Maximum/Ultra] ──▶ pngcrush (sélection de filtre, -brute en Ultra)
           │
           └──▶ keepBest() à chaque étape → fichier le plus petit gagne
```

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

### SVG

```
Original ──▶ svgo (--multipass en Standard+) ──▶ résultat si plus petit
```

### WebP

```
Original ──▶ cwebp (lossless en Rapide/Standard, lossy en Maximum/Ultra)
         ──▶ résultat si plus petit
```

---

## GPU Metal

`GPUProcessor` exploite deux capacités hardware d'Apple Silicon :

**Pour PNG** — un compute shader Metal implémente la quantification de couleurs avec dithering Bayer combiné à du bruit bleu, en virgule flottante 16 bits. Le shader tourne entièrement sur le GPU, libérant les cœurs CPU pour les autres fichiers traités en parallèle.

**Pour JPEG et HEIF** — le media engine d'Apple Silicon encode les images directement en hardware via `CGImageDestination`, avec une vitesse d'encodage bien supérieure au logiciel.

> Le GPU n'est activé qu'aux niveaux **Maximum** et **Ultra**. Sur Mac Intel, `GPUProcessor` se replie automatiquement sur les outils CPU.

---

## Concurrence

ImageArm traite plusieurs images simultanément via un pool de concurrence configurable (2 / 4 / 8 / 16 fichiers). L'implémentation utilise un pattern **producteur-consommateur** avec Swift `TaskGroup` : les nouvelles tâches ne sont soumises que lorsqu'un slot se libère, évitant la surcharge mémoire sur de gros lots.

L'annulation se propage instantanément à toutes les tâches via la coopération Swift Concurrency (`Task.isCancelled` vérifié entre chaque étape du pipeline).

---

## Sécurité des fichiers

```
1. copyFile(original → .imagearm.tmp)     ← travail toujours sur une copie
2. [pipeline compétitif sur .tmp]
3. moveItem(original → .imagearm.backup)  ← mise de côté de l'original
4. moveItem(meilleur → original)          ← remplacement atomique
5. trashItem(.imagearm.backup)            ← corbeille (récupérable)
```

Si l'étape 4 échoue et que l'original n'est plus à sa place, le backup est automatiquement restauré. Les fichiers temporaires (`*.imagearm.*`) sont nettoyés à la fin de chaque traitement, qu'il y ait succès ou échec.

---

## Détection des outils CLI

`ToolManager` cherche chaque outil dans l'ordre suivant :

1. `Contents/MacOS/` du bundle (outils embarqués dans l'app)
2. `/opt/homebrew/bin` (Apple Silicon Homebrew)
3. `/usr/local/bin` (Intel Homebrew)
4. `/opt/homebrew/opt/mozjpeg/bin` (mozjpeg keg-only)
5. `/usr/local/opt/mozjpeg/bin`

Les outils absents sont silencieusement ignorés — le pipeline s'adapte au sous-ensemble disponible sans jamais planter.
