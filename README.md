# Stock Quincaillerie — déploiement en application installable

Ce dossier contient tout ce qu'il faut pour héberger l'application sur un
vrai site web (GitHub Pages, gratuit) afin qu'elle devienne réellement
installable sur téléphone — icône sur l'écran d'accueil, ouverture en
plein écran sans barre de navigateur, fonctionnement hors-ligne une fois
ouverte au moins une fois.

## Fichiers

- `index.html` — l'application elle-même
- `manifest.json` — décrit l'app (nom, icône, couleurs) pour le
  navigateur
- `sw.js` — le service worker, permet le fonctionnement hors-ligne
- `icons/` — les icônes de l'app (192px, 512px, version "maskable" pour
  Android, et une version 180px pour iPhone)

## Étapes pour publier sur GitHub Pages

1. **Créer un compte GitHub** (gratuit) sur [github.com](https://github.com)
   si vous n'en avez pas déjà un.

2. **Créer un nouveau dépôt (repository)** :
   - Cliquez sur le bouton **+** en haut à droite → **New repository**
   - Donnez-lui un nom, par exemple `stock-quincaillerie`
   - Laissez-le **Public** (nécessaire pour GitHub Pages gratuit)
   - Cliquez sur **Create repository**

3. **Uploader les fichiers** :
   - Sur la page du dépôt fraîchement créé, cliquez sur
     **uploading an existing file** (ou **Add file → Upload files**)
   - Glissez-déposez **tous les fichiers de ce dossier**, en gardant le
     sous-dossier `icons/` tel quel (glissez le dossier `icons` en entier)
   - Cliquez sur **Commit changes** en bas de page

4. **Activer GitHub Pages** :
   - Allez dans **Settings** (onglet en haut du dépôt) → **Pages** (menu
     de gauche)
   - Sous **Branch**, choisissez `main` et le dossier `/ (root)`
   - Cliquez sur **Save**
   - Attendez 1 à 2 minutes — GitHub vous donnera une adresse du type :
     `https://votre-nom-utilisateur.github.io/stock-quincaillerie/`

5. **Ouvrir cette adresse sur le téléphone** (dans Chrome ou Safari) :
   - Sur Android/Chrome : un bandeau **« Installer l'application »**
     devrait apparaître automatiquement, ou utilisez le bouton
     **📲 Installer** dans l'app elle-même
   - Sur iPhone/Safari : bouton Partager → **« Sur l'écran d'accueil »**

## Mettre à jour l'application plus tard

Si l'app est modifiée (nouvelles fonctionnalités, corrections), il suffit
de remplacer `index.html` par la nouvelle version sur GitHub (**Add file
→ Upload files**, puis **Commit changes**) — pensez aussi à changer le
numéro `CACHE_NAME` dans `sw.js` (ex. `stock-quincaillerie-v2`) pour que
les téléphones qui ont déjà l'app installée téléchargent bien la
nouvelle version au lieu de garder l'ancienne en cache.

## Important — vos données restent sur l'appareil

Cette application stocke tout (articles, factures, stock) directement
dans le navigateur du téléphone qui l'utilise (stockage local). Elle ne
partage rien avec un serveur. Cela veut dire :

- Chaque téléphone qui installe l'app a **ses propres données**, séparées
  des autres.
- Si vous désinstallez l'app ou effacez les données du navigateur, les
  données du stock sont perdues — pensez à utiliser régulièrement
  **Exporter Excel** pour garder une sauvegarde.
