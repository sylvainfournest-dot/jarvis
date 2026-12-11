# Changelog — JARVIS (lanceur PWA)

Format : versions les plus récentes en premier. Dates au format JJ-MM-AAAA.

## V1.6.4 — 05-12-2026 (version en production)

- Version affichée dans l'interface : V1.6.4 (page de connexion et barre de connexion).
- Jeton d'accès mémorisé en localStorage (clé `jarvis_app_token`), saisie et validation d'un jeton de 64 caractères hexadécimaux.
- Menu « Connexion » repliable avec bouton « Reconnexion / oublier le jeton ».
- Bouton « Installer JARVIS » affiché quand le navigateur propose l'installation.
- Enregistrement d'un service worker minimal (`service-worker.js`), sans cache applicatif.

> Note : les sources exactes de la V1.6.4 (Code.gs, Index.html GAS) ne sont pas dans ce dépôt. Ce lanceur est la couche PWA uniquement.

## V1.6.0 — 04-12-2026 (commit « JARVIS V1.6.0 - Mobile PWA »)

- Première version du lanceur mobile PWA : `index.html`, `manifest.json`, icônes, `README.md`.

## Versions antérieures

- V1.5.0 (ajout de l'encours CB du mois, J6), V1.1.0 à V1.4.1 : historique décrit dans la Roadmap du Drive, sources non présentes dans ce dépôt. À reconstituer.
