# Changelog — JARVIS (lanceur PWA)

Format : versions les plus récentes en premier. Dates au format JJ-MM-AAAA.

## V1.7.0 — 11-12-2026 (en recette, non publiée)

- Module Météo (M5) dans le backend GAS (dépôt gas-jarvis : `Code.gs`, `Index.html`) : position du téléphone, Open-Meteo sans clé, aucun repli de localisation.
- Réglage « Météo » activable dans les Réglages, comme les autres modules.
- Lanceur : l'iframe GAS reçoit `allow="geolocation"`, pour que la position soit accordée dans la PWA.
- Lanceur : la page Météo GAS demande la position au lanceur (`window.top.postMessage`), le lanceur la lit en haut de page (autorisation github.io) et répond uniquement à la fenêtre demandeuse, après contrôle de son origine (`*-script.googleusercontent.com`) et de son appartenance à l'iframe JARVIS. Remplace l'envoi périodique vers https://script.google.com, qui n'atteignait jamais la page GAS (imbriquée par Google sur googleusercontent). Point à tester sur appareil.
- Bloc Météo : affiche le lieu (commune et code postal) par géocodage inverse de la Géoplateforme IGN (`data.geopf.fr/geocodage/reverse`, accès ouvert, sans clé, coordonnées arrondies à 0,01°). Lieu introuvable ou service indisponible : « Lieu non identifié », la météo reste affichée.

> Numéro de version proposé par Claude, à confirmer par Sylvain.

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
