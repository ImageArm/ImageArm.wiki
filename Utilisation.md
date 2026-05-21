🇬🇧 [English version](Usage)

---

# Utilisation

## Démarrage rapide

1. Lancez **ImageArm**
2. **Glissez-déposez** vos images (ou un dossier entier) dans la fenêtre
3. Choisissez un **niveau d'optimisation** dans la barre d'outils
4. Appuyez sur **Optimiser** (ou `⌘↩`)
5. C'est tout — les fichiers sont remplacés en place par leurs versions optimisées

---

## L'interface

### Zone de dépôt

Au lancement, la fenêtre affiche une zone de dépôt. Glissez-y vos images ou cliquez sur **+** pour ouvrir le sélecteur de fichiers.

ImageArm accepte : PNG, JPEG, HEIF/HEIC, SVG, WebP. Vous pouvez glisser un **dossier entier** — toutes les images compatibles seront trouvées automatiquement.

### Liste des fichiers

Une fois des images ajoutées, la liste affiche pour chaque fichier :

- Le nom et le badge de format coloré (PNG, JPEG, HEIF, WEBP, SVG)
- La taille originale
- La progression en temps réel — outil en cours et étape `x/y`
- La taille optimisée et le gain obtenu en vert (ex : `87.7% (-1,9 Mo)`)

L'affichage **défile automatiquement** sur le fichier en cours de traitement. Cliquer sur un autre fichier désactive le défilement automatique.

### Barre d'outils

| Contrôle | Raccourci | Description |
|----------|-----------|-------------|
| Sélecteur de niveau | — | Rapide / Standard / Maximum / Ultra |
| Bouton console | — | Afficher/masquer les logs |
| **+** | — | Ajouter des fichiers via le sélecteur |
| **⚡ Optimiser** | `⌘↩` | Lance l'optimisation |
| **■ Stop** | — | Annule l'optimisation en cours |
| **Corbeille** | — | Vide la liste |

### Barre de statut

En bas de fenêtre : total des fichiers traités, économies globales et bouton **Copier** pour copier le résumé dans le presse-papier.

---

## Console de logs

Cliquez sur l'icône **Console** pour afficher le journal d'activité en temps réel.

![ImageArm — liste et console ouverte](capture-optimisation.png)

La console montre :

- Chaque outil lancé et l'étape en cours : `[2/4] paysage-nature.png : pngquant...`
- Les comparaisons intermédiaires : `meilleur résultat : 282 ko (vs 1,2 Mo)`
- Le bilan final : `vacances-ete.jpg : 5,4 Mo → 1,1 Mo (-4,3 Mo, 79.9%)`

---

## Réglages

Ouvrez les **Préférences** (`⌘,`) pour accéder aux réglages avancés.

### Onglet Optimisation

- **Niveau d'optimisation** — sélection visuelle avec détail des outils activés par format
- **Qualité personnalisée** — ignorez le niveau prédéfini et réglez manuellement :
  - PNG : compression avec perte + curseur de qualité (30–100 %)
  - JPEG : compression avec perte + curseur de qualité (30–100 %)
- **Optimisations simultanées** — nombre de fichiers traités en parallèle : 2 / 4 / 8 / 16

**Section Fichiers**

- **Préserver les dates originales** — restaure les timestamps du fichier source après remplacement
- **Préserver les métadonnées (EXIF, profil couleur)** — conserve les données EXIF, profils couleur ICC et commentaires SVG dans les fichiers optimisés. Activé par défaut. Désactivez-le si vous souhaitez le comportement historique (suppression des métadonnées pour les niveaux Standard et supérieurs).

### Onglet Outils

Liste tous les outils CLI détectés sur votre système avec leur statut et chemin. Pour chaque outil absent, un bouton **Copier install** copie la commande d'installation dans le presse-papier.

---

## Sécurité des fichiers

ImageArm ne modifie **jamais** directement un fichier original. Le remplacement se fait en trois étapes atomiques :

1. Renommer l'original en `.imagearm.backup`
2. Déplacer le fichier optimisé à la place de l'original
3. Envoyer le backup dans la **Corbeille** (récupérable)

Si une erreur survient entre les étapes 1 et 2, le backup est automatiquement restauré. Vos images sont toujours en sécurité.
