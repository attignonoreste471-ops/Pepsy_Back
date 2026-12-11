# Dossier de conception UML — Pepsy / Althea Systems

**Version de travail :** 11 décembre 2026  
**Référence fonctionnelle :** Projet fil rouge Bachelor 3 — CPI Développement, Althea Systems, année 2026–2027.

Ce dossier formalise la conception fonctionnelle et logique de la plateforme e-commerce Pepsy. Il est destiné à servir de référence commune à l'équipe pour le front-office, l'application mobile prévue dans les livrables du DCT, le back-office, le backend et les tests.

## Contenu du dossier

- `Diagrammes-UML-Pepsy.drawio` — 17 pages de diagrammes éditables dans diagrams.net.
- `REGLES-METIER.md` — registre des exigences fonctionnelles et non fonctionnelles, avec identifiants stables.
- `DECISIONS-CONCEPTION.md` — baseline des décisions métier retenues pour combler les précisions manquantes du sujet, sans les attribuer au client.
- `MATRICE-TRACABILITE.md` — correspondance entre demandes client, règles, diagrammes, scénarios de recette et pages du PDF.
- `ARCHITECTURE-LOGIQUE.md` — responsabilités des composants, frontières de confiance, contrats d'intégration et sécurité.
- `SCENARIOS-RECETTE.md` — scénarios d'acceptation vérifiables, y compris les cas d'échec et de concurrence.

## Cartographie des 17 pages Draw.io

| Page | Diagramme | Objectif |
|---:|---|---|
| 01 | Vue globale | Acteurs, clients applicatifs, backend, systèmes externes et périmètre. |
| 02 | Sitemap et navigation | Pages, sous-pages, navigation publique et privée. |
| 03 | Cas d'utilisation front-office | Visiteur, client et parcours de bout en bout. |
| 04 | Cas d'utilisation back-office | Administration du catalogue, stocks, commandes, support et reporting. |
| 05 | Modèle métier — identité et comptes | Comptes client/admin, sessions, adresses et moyens de paiement tokenisés. |
| 06 | Modèle métier — catalogue et accueil | Produits, catégories, médias, attributs, contenus et mise en avant. |
| 07 | Modèle métier — commerce, stock et support | Panier, commande, lignes historiques, réservation, paiement, facture et support. |
| 08 | Activité — inscription et authentification | Validation, confirmation e-mail, connexion et réinitialisation. |
| 09 | Activité — espace client | Profil, adresses, méthodes de paiement, commandes et factures. |
| 10 | Activité — catalogue et recherche | Facettes, pertinence, disponibilité, priorités et pagination. |
| 11 | Activité — panier et checkout | Invité/client, révalidation du prix, réservation atomique et création de commande. |
| 12 | Séquence — paiement sécurisé | PSP, API, webhooks, idempotence, refus, timeout et succès tardif. |
| 13 | États et cycles de vie | États autorisés des comptes, commandes, paiements, réservations, paniers et conversations. |
| 14 | Activité — support et chatbot | FAQ, transfert humain, formulaire et back-office. |
| 15 | Architecture logique | Web SPA, application mobile, back-office, API, persistance et services externes. |
| 16 | Flux de données et frontières de confiance | Données sensibles, PSP, navigateur, backend, webhooks et contrôle d'accès. |
| 17 | Règles métier et décisions | Synthèse des règles centrales, décisions de conception et paramètres à fournir. |

## Principes de lecture

1. **Exigence du sujet** : règle explicitement demandée dans le PDF.
2. **Décision de conception** : comportement proposé pour rendre le système déterministe et implémentable lorsqu'un détail n'est pas défini par le sujet.
3. **Paramètre client** : donnée commerciale, contractuelle ou opérationnelle qu'une équipe technique ne doit pas inventer (pays, taxes, livraison, PSP, politique de retour, etc.).

La baseline prend des décisions cohérentes pour les flux métier, mais ne prétend pas que ces choix ont déjà été homologués par Althea Systems. Les validations externes encore nécessaires sont listées dans `DECISIONS-CONCEPTION.md`.

## Décisions structurantes retenues

- Le backend est l'unique source de vérité pour le prix, les taxes, les autorisations, le stock et l'état du paiement.
- Les commandes conservent un instantané des lignes, prix, adresses et montants utilisés à l'achat.
- Le stock est réservé atomiquement à la création de commande `A_PAYER`. Le délai de 15 minutes est une valeur initiale configurable.
- Un paiement refusé ne libère pas immédiatement la réservation : le client peut réessayer pendant la durée restante. Un timeout de paiement est rapproché auprès du prestataire avant tout nouvel essai.
- Le paiement n'est confirmé que par webhook authentifié ou rapprochement serveur auprès du prestataire ; le retour navigateur ne suffit pas.
- Le numéro complet de carte et le CVV ne sont ni reçus par l'API métier, ni stockés par Pepsy. Les moyens enregistrés sont représentés par des tokens du prestataire.
- Les commandes invitées ne sont rattachées à un compte qu'après preuve de possession de l'adresse e-mail utilisée à l'achat.
- Le renouvellement d'achat recrée un panier aux prix et disponibilités courants ; il ne crée ni abonnement ni duplication de l'ancienne commande.

## Vérification et limites

Le fichier Draw.io est contrôlé comme XML compressé diagrams.net : 17 pages, références de cellules et liens internes vérifiés, modèles décompressibles. Cette validation structurelle ne remplace pas une revue métier par l'équipe, ni une validation visuelle dans diagrams.net, ni une recette de l'application.

Les technologies et fournisseurs ne sont pas imposés dans les diagrammes. Le choix du framework, du SGBD, de l'hébergement, du PSP, de l'e-mail transactionnel et du moteur de chatbot reste à justifier et à faire valider.

## Ouvrir le fichier

Ouvrir `Diagrammes-UML-Pepsy.drawio` dans [diagrams.net](https://app.diagrams.net/). Les diagrammes sont constitués de formes et connecteurs éditables, pas de captures d'écran.