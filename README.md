# Intrants VITI Sens

Outil de fertilisation pour la vigne en Champagne :

- **Classement** des intrants organiques et minéraux : teneurs, C/N, pouvoir humigène (ISMO), vitesse de minéralisation, N efficace an 1, intérêt agronomique.
- **Analyser un engrais** : par matières premières ou par étiquette ; calcul dans les deux sens (N efficace visé → dose, ou dose → N efficace) et apports à l'hectare.
- **Ajouter un intrant** : saisie manuelle, ou demande prête à coller dans Claude puis import de sa réponse.
- **Comparatif** de formulations pour un client : même N efficace ou même dose, coût €/ha, €/kg N efficace, €/kg MO stable ; impression PDF et export CSV.

Les données saisies (intrants ajoutés, comparatif) restent sur l'appareil (stockage du navigateur). Utiliser « Exporter la sauvegarde » pour les transférer ou les sauvegarder.

Les valeurs de référence sont des repères bibliographiques, à confronter aux bulletins d'analyse des lots.

## Mise en ligne avec GitHub Pages

1. Créer un dépôt (par exemple `intrants`) et y pousser le contenu de ce dossier à la racine.
2. Dans le dépôt : **Settings → Pages → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. L'outil est accessible à `https://<utilisateur>.github.io/intrants/` après une ou deux minutes.

## Installation sur l'écran d'accueil

- **iPhone / iPad (Safari)** : bouton Partager → « Sur l'écran d'accueil ».
- **Android (Chrome)** : menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».
- **Ordinateur (Chrome / Edge)** : icône d'installation dans la barre d'adresse.

L'outil fonctionne ensuite hors connexion.

## Mise à jour

Après modification de `index.html`, incrémenter `CACHE` dans `sw.js` (`intrants-v2`, …) pour que les appareils récupèrent la nouvelle version.
