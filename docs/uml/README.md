# Conception UML — Pepsy / Althea Systems

## Objet

Ce dossier rassemble une proposition de conception fonctionnelle et métier pour la plateforme e-commerce Althea Systems. Il sert de support de revue, de correction et de discussion avec l'équipe pédagogique.

Le fichier `Diagrammes-UML-Pepsy.drawio` est éditable avec [diagrams.net](https://app.diagrams.net/). Les diagrammes sont conceptuels : ils décrivent le périmètre et les règles qui ressortent du cahier des charges, sans imposer une technologie ni remplacer la conception détaillée de l'architecture logicielle.

## Index des diagrammes

| N° | Diagramme | Objet |
|---:|---|---|
| 01 | Vue globale | Acteurs et grands domaines fonctionnels |
| 02 | Cas d'utilisation front-office | Parcours du visiteur, du client, e-mail et paiement |
| 03 | Cas d'utilisation back-office | Administration, gestion du catalogue, support, suivi des ventes et 2FA |
| 04 | Modèle de classes métier | Concepts métier et associations principales |
| 05 | Activité inscription et authentification | Validation, confirmation e-mail, accès privé et réinitialisation |
| 06 | Activité espace client | Profil, adresses, moyens de paiement, commandes et factures |
| 07 | Activité catalogue et recherche | Facettes, correspondance textuelle, tri, disponibilité et pagination |
| 08 | Activité panier et checkout | Panier invité, disponibilité, adresses et confirmation d'achat |
| 09 | Séquence paiement sécurisé | Échanges conceptuels avec le prestataire de paiement |
| 10 | Activité support et chatbot | Formulaire, réponses automatiques, escalade et back-office |
| 11 | Architecture logique | Front-office, back-office, API, données et services externes |
| 12 | Flux de données et frontières de confiance | Circulation des données et contrôles de sécurité |
| 13 | Règles métier et décisions à valider | Synthèse des exigences et arbitrages restant à prendre |

## Principes de lecture

- Les acteurs sont placés hors des fonctionnalités qu'ils déclenchent.
- Les associations entre acteurs et cas d'utilisation indiquent une interaction, pas nécessairement un appel réseau.
- Les cardinalités du diagramme de classes sont des propositions conceptuelles à confirmer avec les règles de gestion et le futur schéma de données.
- Les services de paiement et d'e-mail sont représentés comme systèmes externes.
- Les éléments qui ne sont pas explicitement définis dans le sujet sont signalés dans `REGLES-METIER.md` comme décisions à valider.

## Référentiel métier

Le fichier [REGLES-METIER.md](./REGLES-METIER.md) reprend les règles provenant du sujet, en les classant par domaine. Il distingue les exigences explicites des recommandations de conception et des questions encore ouvertes.

## Périmètre et limites connues

1. Le cahier des charges décrit principalement un site web responsive, mais mentionne également une application mobile dans les livrables et le DCT. Le périmètre réel de l'application mobile doit être confirmé.
2. Les statuts détaillés des commandes et paiements, les remboursements, les annulations et les nouvelles tentatives après échec ne sont pas entièrement spécifiés.
3. Le calcul des taxes, la livraison, la devise et la réservation concurrente du stock nécessitent des décisions métier.
4. Le sujet impose une authentification forte avec 2FA pour le back-office, mais ne décrit pas une matrice complète de rôles et permissions.
5. Le sujet fixe une cible de recherche inférieure à 100 ms sans préciser le volume de données, l'environnement ni le percentile de mesure.

Ces limites ne sont pas des oublis à masquer : elles doivent être résolues en revue de conception avant de figer les règles d'implémentation.

## Source

Sujet « Projet fil rouge Bachelor 3 — CPI Développement — Althea Systems — 2026-2027 », notamment le sitemap et le layout, le catalogue et la recherche, le panier et le checkout, les comptes et commandes, le support, le back-office, les exigences transverses et le DCT.
