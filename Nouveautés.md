🇬🇧 [English version](What's-New)

---

# Nouveautés

Ce qui a changé dans ImageArm depuis la v1.5.1. Le détail technique de chaque version est sur la [page Releases](../../releases).

---

## v1.7.1 — 24 décembre 2026

Les photos HDR, animées ou avec profondeur ne sont plus abîmées, et les images gardent leur orientation.

- **Photos HDR, profondeur, photos animées** : un JPEG qui porte une carte HDR, des données de profondeur, plusieurs images ou une vidéo est désormais laissé intact, comme les HEIC et AVIF depuis la 1.6.3. Le simple aperçu qu'un appareil photo joint à ses JPEG n'empêche pas de les alléger ; il est alors retiré.
- **Orientation** : quand les métadonnées sont supprimées, une photo prise à la verticale reste droite, en JPEG, HEIC, AVIF, PNG et WebP.
- **PNG** : une animation garde toutes ses images en Maximum et Ultra. « Préserver les métadonnées » conserve bien l'auteur, les textes, l'Exif et la résolution.
- **Droits et étiquettes** : l'image optimisée garde les droits d'accès, les partages et les étiquettes du Finder de l'original.
- **Fichiers verrouillés ou abîmés** : ils sont affichés en échec et ne sont pas modifiés. Les restes d'un arrêt brutal n'empêchent plus d'optimiser une image.
- **Liste et résultats** : un fichier retiré avant son tour n'est plus traité, les échecs ne sont plus comptés comme optimisés, le gain reste affiché après une ré-optimisation sans effet, et le son de fin ne retentit qu'une fois, quand tout est terminé.
- **Console** : elle continue de suivre la dernière ligne au-delà de 500 lignes.
- **Sécurité** : l'application installée ne lance plus d'outil trouvé dans le dossier depuis lequel elle est démarrée.

## v1.7.0 — 21 décembre 2026

- **Son de fin de traitement désactivable** — nouvelle section **Son** dans les Réglages : décochez « Jouer un son à la fin du traitement » pour travailler en silence. Le son reste actif par défaut.
- **Plus de fichier traité deux fois** — déposer un fichier déjà en file ou en cours de traitement (ou un dossier qui le contient, ou un lien vers lui) ne lance plus un second traitement en parallèle.
- **Stop puis Optimiser** — relancer juste après un arrêt attend la fin des tâches annulées. Un fichier interrompu repasse en attente au lieu d'être marqué en échec.
- **Paquets protégés** — un dossier déposé n'est plus parcouru à l'intérieur des paquets (`.app`, photothèque, `.xcodeproj`), dont la signature serait invalidée. Un paquet déposé directement est ignoré.

## v1.6.3 — 21 décembre 2026

Trois corrections qui pouvaient toucher à vos fichiers :

- **Plantage à l'arrêt** — cliquer sur Stop pendant un traitement pouvait faire quitter l'application et laisser des fichiers temporaires à côté des images.
- **Liens symboliques** — optimiser un lien vers une image réécrivait la cible directement, sans passer par la Corbeille. La cible est désormais traitée comme n'importe quel fichier (original à la Corbeille) et le lien reste intact.
- **HEIC et AVIF à plusieurs images** — un fichier animé, ou une photo portant une gain map HDR ou des données de profondeur, était réduit à sa seule image principale. Ces fichiers sont maintenant laissés intacts.

## v1.6.2 — 21 décembre 2026

Mise à jour de sécurité des outils embarqués, sans changement d'interface :

- **gifsicle 1.100** — corrige des écritures hors limites en mémoire au décodage d'un GIF malveillant. Recommandé si vous optimisez des GIF de provenance inconnue.
- **svgo 4.1.0** — analyse XML plus stricte ; un SVG contenant des références de caractères invalides est signalé en erreur au lieu d'être réécrit.
- **oxipng 10.2.1** — optimisation PNG plus rapide, meilleurs résultats sur les images indexées.

## v1.6.1 — 19 septembre 2026

- **Barre d'outils masquée mémorisée** — « Masquer la barre d'outils » (`⌥⌘T`) survit désormais au relancement de l'app.

## v1.6.0 — 19 septembre 2026

- **Barre d'outils personnalisable et masquable** — **Présentation → Personnaliser la barre d'outils…** (glisser-déposer des boutons, modes d'affichage icône/texte) et **Présentation → Masquer la barre d'outils** (`⌥⌘T`).
- **Deux nouveaux boutons** disponibles dans la palette : **Vider les terminés** et **Réglages…**
- **Nouveau menu Optimisation** — Optimiser tout (`⌘↩`), Arrêter l'optimisation (`⌘.`), Niveau d'optimisation, Vider la liste (`⇧⌘⌫`), Vider les terminés. Toute l'app reste pilotable barre d'outils masquée.
- **Console** — **Présentation → Afficher/Masquer la console** (`⇧⌘L`) et un bouton de fermeture dans l'en-tête de la console.
- **Optimiser et Stop fusionnés** en un seul bouton qui bascule selon l'état du traitement.
- Trois libellés des Réglages qui n'étaient pas traduits le sont désormais.

## v1.5.1 — 19 septembre 2026

- **Support des icônes `.icns`** — chaque image PNG de l'icône est recompressée avec `oxipng`, avec les outils natifs de macOS. Les `.icns` legacy sans ressource PNG sont ignorés.
- **Interface française restaurée** — les utilisateurs français recevaient l'interface en anglais.
- **Sélecteur de niveau plus lisible** — la barre d'outils affiche le nom du niveau actif, et le menu propose « Rapide — sans perte » … « Ultra — compression extrême ».
- **Optimisation GIF rétablie** — `gifsicle` n'était plus correctement embarqué dans l'app.
- Plusieurs correctifs de fiabilité du pipeline (annulation, nettoyage des fichiers temporaires).
