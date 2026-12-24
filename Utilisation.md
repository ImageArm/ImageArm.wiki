🇬🇧 [English version](Usage)

---

# Utilisation

## Démarrage rapide

1. Lancez **ImageArm**
2. Choisissez un **niveau d'optimisation** dans la barre d'outils (ou le menu **Optimisation**)
3. **Glissez-déposez** vos images (ou un dossier entier) dans la fenêtre, ou appuyez sur `⌘O`
4. L'optimisation démarre aussitôt — les fichiers sont remplacés en place par leurs versions optimisées

**Optimiser** (`⌘↩`) relance les fichiers restés en attente, par exemple après un **Stop**.

---

## L'interface

### Zone de dépôt

Au lancement, la fenêtre affiche une zone de dépôt. Glissez-y vos images, ou appuyez sur `⌘O` (**Fichier → Ajouter des images…**) ou sur le bouton **Ajouter** de la barre d'outils pour ouvrir le sélecteur de fichiers.

ImageArm accepte : PNG, JPEG, HEIF/HEIC, GIF, TIFF, AVIF, SVG, WebP et ICNS. Vous pouvez glisser un **dossier entier** — toutes les images compatibles seront trouvées automatiquement, sous-dossiers compris (les fichiers cachés sont ignorés).

- **Paquets** — les paquets macOS (`.app`, photothèque, `.xcodeproj`…) ne sont jamais parcourus : réécrire leurs images invaliderait par exemple la signature d'une application. Un paquet déposé directement est ignoré.
- **Doublons** — un fichier déjà présent dans la liste n'est pas ajouté une seconde fois, même s'il arrive par un dossier parent ou par un lien symbolique. Il n'est donc jamais traité deux fois en parallèle.
- **Liens symboliques** — un lien est suivi : c'est le fichier cible qui est optimisé, et le lien reste intact.

### Liste des fichiers

Une fois des images ajoutées, la liste affiche pour chaque fichier :

- Le nom et le badge de format coloré (PNG, JPEG, HEIF, GIF, TIFF, AVIF, SVG, WEBP, ICNS)
- La taille originale
- La progression en temps réel — outil en cours et étape `x/y`
- La taille optimisée et le gain obtenu en vert (ex : `87.7% (-1,9 Mo)`), ou **optimal** si le fichier ne pouvait pas être réduit

L'affichage **défile automatiquement** sur le fichier en cours de traitement. Cliquer sur un autre fichier désactive le défilement automatique.

Clic droit sur une sélection : **Supprimer** (retire de la liste, le fichier n'est pas touché), **Ré-optimiser**, **Afficher dans le Finder**. Un double-clic affiche aussi le fichier dans le Finder.

### Barre d'outils

| Contrôle | Raccourci | Description |
|----------|-----------|-------------|
| Sélecteur de niveau | — | Rapide / Standard / Maximum / Ultra, affiché avec le nom du niveau actif |
| **Console** | `⇧⌘L` | Afficher/masquer les logs |
| **Soutenir** | — | Ouvre la page Ko-fi d'ImageArm |
| **Ajouter** | `⌘O` | Ajouter des images via le sélecteur |
| **Optimiser** / **Stop** | `⌘↩` / `⌘.` | Un seul bouton qui bascule : lance l'optimisation, puis devient **Stop** pendant le traitement |
| **Vider** | `⇧⌘⌫` | Vide la liste |
| **Vider les terminés** ¹ | — | Retire de la liste les images déjà traitées |
| **Réglages…** ¹ | `⌘,` | Ouvre les réglages |

¹ Absents par défaut : ajoutez-les via **Présentation → Personnaliser la barre d'outils…**

La barre d'outils est **personnalisable** : **Présentation → Personnaliser la barre d'outils…** permet de glisser-déposer, retirer ou réordonner les boutons et de choisir le mode d'affichage (icône, texte, ou les deux). macOS mémorise la disposition. **Présentation → Masquer la barre d'outils** (`⌥⌘T`) la masque complètement ; ce choix est conservé au relancement.

Les raccourcis appartiennent au menu, pas aux boutons : ils restent actifs même si la barre est masquée ou si le bouton correspondant en a été retiré.

### Barre des menus

Toutes les actions de la barre d'outils existent aussi dans la barre des menus — l'app reste entièrement pilotable barre masquée.

| Menu | Commande | Raccourci |
|------|----------|-----------|
| **Fichier** | Ajouter des images… | `⌘O` |
| **Optimisation** | Optimiser tout | `⌘↩` |
| | Arrêter l'optimisation | `⌘.` |
| | Niveau d'optimisation (Rapide — sans perte … Ultra — compression extrême) | — |
| | Vider la liste | `⇧⌘⌫` |
| | Vider les terminés | — |
| **Présentation** | Masquer / Afficher la barre d'outils | `⌥⌘T` |
| | Personnaliser la barre d'outils… | — |
| | Afficher la console / Masquer la console | `⇧⌘L` |
| **ImageArm** | Réglages… | `⌘,` |
| | Soutenir ImageArm ♥ | — |

### Barre de statut

En bas de fenêtre : total des fichiers traités, économies globales et bouton **Copier** pour copier le résumé dans le presse-papiers.

---

## Console de logs

Cliquez sur **Console** dans la barre d'outils (ou `⇧⌘L`) pour afficher le journal d'activité en temps réel. L'en-tête de la console propose de copier tout le journal, de l'effacer, et un bouton **✕** pour la fermer.

![ImageArm — liste et console ouverte](capture-optimisation.png)

La console montre :

- Chaque outil lancé et l'étape en cours : `[1/2] paysage-nature.png : pngquant...`
- Les comparaisons intermédiaires : `meilleur résultat : 282 ko (vs 1,2 Mo)`
- Le bilan final : `vacances-ete.jpg : 5,4 Mo -> 1,1 Mo (-4,3 Mo, 79.9%)`

---

## Réglages

Ouvrez les **Réglages** (`⌘,`) pour accéder aux réglages avancés.

### Onglet Optimisation

- **Niveau d'optimisation** — sélection visuelle avec détail des outils PNG et JPEG activés pour le niveau
- **Qualité personnalisée** — ignorez le niveau prédéfini et réglez manuellement :
  - PNG : compression avec perte + curseur de qualité (30–100 %)
  - JPEG : compression avec perte + curseur de qualité (30–100 %)
- **Optimisations simultanées** — nombre de fichiers traités en parallèle : 2 / 4 / 8 / 16

**Section Fichiers**

- **Préserver les dates originales** — restaure les timestamps du fichier source après remplacement
- **Préserver les métadonnées (EXIF, profil couleur)** — conserve les données EXIF, profils couleur ICC et commentaires SVG dans les fichiers optimisés. Activé par défaut. Désactivez-le si vous souhaitez le comportement historique (suppression des métadonnées pour les niveaux Standard et supérieurs) ; l'orientation des photos est gardée dans tous les cas.

**Section Son**

- **Jouer un son à la fin du traitement** — joue un son quand un lot est terminé. Activé par défaut ; décochez-le pour travailler en silence.

### Onglet Outils

Liste tous les outils CLI détectés sur votre système avec leur statut et chemin. Pour chaque outil absent, un bouton **Copier install** copie la commande d'installation dans le presse-papiers.

---

## Arrêter et relancer

**Stop** (`⌘.`) interrompt immédiatement les outils en cours. Un fichier interrompu n'est pas marqué en échec : il repasse **En attente** et son original reste intact.

Vous pouvez relancer **Optimiser** juste après un Stop : ImageArm attend que les tâches annulées aient fini de nettoyer leurs fichiers temporaires avant de reprendre les fichiers en attente.

---

## Sécurité des fichiers

ImageArm ne modifie **jamais** directement un fichier original. Le remplacement se fait en trois étapes atomiques :

1. Renommer l'original en `.imagearm.backup`
2. Déplacer le fichier optimisé à la place de l'original
3. Envoyer le backup dans la **Corbeille** (récupérable)

Si une erreur survient entre les étapes 1 et 2, le backup est automatiquement restauré. Vos images sont toujours en sécurité.

Quelques cas particuliers :

- **Lien symbolique** — la cible suit le même parcours (backup, remplacement, original à la Corbeille) ; le lien lui-même n'est pas modifié.
- **JPEG / HEIC / AVIF à plusieurs images** — un fichier animé, ou une photo portant une gain map HDR, des données de profondeur ou une vidéo, est laissé intact : le ré-encodage n'en conserverait que l'image principale. Le simple aperçu joint par un appareil photo à ses JPEG est, lui, retiré.
- **Droits et étiquettes** — l'image optimisée garde les droits d'accès, les partages et les étiquettes du Finder de l'original.
- **Fichier verrouillé ou abîmé** — il est affiché en échec et n'est pas modifié.
- **ICNS legacy** — un `.icns` sans ressource PNG ne peut pas être recompressé ; il est laissé tel quel.
