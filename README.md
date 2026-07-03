# Chroniques des Lumières — Le Jeu

Jeu réalisé avec **React 19**, **TypeScript**, **Vite** et **Tailwind CSS**.
Le build produit un fichier HTML unique (via `vite-plugin-singlefile`), donc le jeu se lance sans serveur, directement dans un navigateur.

## Prérequis

- [Node.js](https://nodejs.org/) 18 ou plus récent (testé avec Node 22)

## Développement en local

```bash
npm install      # installe les dépendances
npm run dev      # lance le serveur de dev sur http://localhost:5173
```

## Build de production

```bash
npm run build    # génère dist/index.html (fichier unique autonome)
npm run preview  # prévisualise le build de production
```

Le fichier `dist/index.html` peut être ouvert directement ou partagé tel quel.

## Déploiement

Le dépôt est configuré pour un déploiement automatique sur **GitHub Pages** :
à chaque `push` sur la branche `main`, GitHub Actions build le projet et publie
le jeu. L'URL est de la forme :

```
https://<utilisateur>.github.io/<nom-du-repo>/
```

Pour l'activer : dans **Settings → Pages** du dépôt GitHub, mettre **Source**
sur **GitHub Actions**.
