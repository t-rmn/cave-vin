# Ma cave à vin

Démo d'application mobile de gestion de cave à vin (PWA) : ajout d'une bouteille en photographiant son étiquette, lecture de l'étiquette par l'API Claude, et frise de garde (trop jeune, prête, apogée, à boire vite, déclin) pour chaque bouteille.

## Installer sur Android

1. Ouvrir l'adresse GitHub Pages du dépôt dans Chrome.
2. Menu ⋮, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).

## Lecture des étiquettes

Dans **Réglages**, coller une clé API Anthropic. Elle est stockée uniquement dans le navigateur du téléphone (localStorage) et n'est envoyée qu'à `api.anthropic.com`. Elle n'est jamais dans ce dépôt.

## Données

La cave est enregistrée dans le navigateur du téléphone. Réglages, puis **Exporter** pour faire une sauvegarde JSON.

## Fichiers

- `index.html` : toute l'app (interface, logique, styles)
- `manifest.webmanifest` : nom, icônes, mode plein écran
- `sw.js` : fonctionnement hors connexion
- `icons/` : icônes de l'app
