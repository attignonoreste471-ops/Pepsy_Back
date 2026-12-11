# Pepsy — Architecture logique et contrats d'intégration

## 1. Vue logique

Pepsy est organisé autour d'un backend métier unique exposant une API sécurisée. Le front-office web, l'application mobile et le back-office sont des clients distincts de cette API. Le back-office utilise le même domaine métier, avec authentification renforcée et autorisations dédiées.

```
Web SPA ─────┐
Mobile App ──┼── HTTPS / API ── Identity & Access
Back-office ┘                ├─ Catalog / Search
                             ├─ Cart / Checkout
                             ├─ Order / Payment
                             ├─ Inventory / Reservation
                             ├─ Customer / Invoice
                             ├─ Support / Chatbot
                             ├─ CMS / Homepage
                             └─ Reporting / Audit
                                   │
                              PostgreSQL
                                   │
                   Queue / Workers / Webhook endpoint
                         ├─ PSP (payment provider)
                         ├─ E-mail provider
                         └─ FAQ / chatbot provider
```

Le choix exact des frameworks, bibliothèques, hébergement, moteur de recherche et fournisseur de paiement reste soumis à validation technique. Le sujet demande une architecture évolutive, maintenable, sécurisée et documentée, mais ne fixe pas une pile unique.

## 2. Responsabilités par couche

| Couche | Responsabilité | Règle d'architecture |
|---|---|---|
| Front-office Web | Navigation, catalogue, panier, checkout, espace client | Ne calcule jamais le montant final faisant autorité |
| Application mobile | Parcours client natif/mobile | Utilise les mêmes contrats métier et contrôles d'accès |
| Back-office | Gestion ressources, commandes, support, reporting | 2FA et permissions côté serveur |
| API / contrôleurs | Validation d'entrée, authentification, orchestration | Pas de logique métier dupliquée dans les interfaces |
| Services métier | Catalogue, prix, panier, commande, stock, paiement, compte, support | Transactions et invariants centralisés |
| Persistance | Entités métier, états, historiques et snapshots | Contraintes d'intégrité et transactions |
| Workers / webhooks | Notifications, factures, réconciliation paiement | Idempotence, retries contrôlés et journalisation |
| Services externes | PSP, e-mail, chatbot | Secrets isolés ; aucune confiance dans le retour navigateur |

## 3. Modules et frontières

- **Identity** : utilisateur, profil, vérification e-mail, sessions, réinitialisation, rôles et permissions.
- **Catalog** : produits, catégories, médias, attributs, sections d'accueil, produits mis en avant, index de recherche.
- **Cart** : paniers visiteurs et clients, lignes, fusion des paniers, calcul provisoire.
- **Checkout / Order** : récapitulatif, adresses, snapshots, transitions de commande et historique.
- **Inventory** : stock physique, stock réservé, réservations temporisées et mouvements.
- **Payment** : tentatives, idempotency keys, références PSP, webhooks, rapprochement et résultats inconnus.
- **Customer / Invoice** : adresses, moyens tokenisés, factures PDF et accès propriétaire.
- **Support** : demandes de contact, conversations, messages et escalades.
- **CMS / Reporting / Audit** : contenu administrable, agrégats de vente et journal d'actions.

Les services échangent par contrats explicites ; aucun module ne doit modifier directement les tables d'un autre module en contournant ses invariants.

## 4. Contrats API indicatifs

Les chemins ci-dessous sont une proposition de découpage REST, à adapter à la pile retenue. Tous les endpoints sensibles doivent vérifier l'identité, l'autorisation, la validation des données et la protection anti-abus.

| Domaine | Méthode / route indicative | But |
|---|---|---|
| Catalogue | GET /api/v1/products | Liste filtrée, triée et paginée |
| Catalogue | GET /api/v1/products/{slug} | Fiche et disponibilité |
| Recherche | GET /api/v1/search | Facettes, correspondance et pagination |
| Compte | POST /api/v1/auth/register | Créer compte en attente de confirmation |
| Compte | POST /api/v1/auth/verify-email | Consommer jeton et activer compte |
| Compte | POST /api/v1/auth/login | Authentifier compte confirmé |
| Compte | POST /api/v1/auth/password-reset | Demander réinitialisation |
| Panier | GET/POST/PATCH/DELETE /api/v1/cart | Lire et modifier panier courant |
| Checkout | POST /api/v1/checkout/quote | Recalculer prix, taxes et stock |
| Checkout | POST /api/v1/checkout/orders | Réserver stock et créer commande A_PAYER |
| Paiement | POST /api/v1/orders/{id}/payment-attempts | Créer tentative idempotente |
| Paiement | POST /api/v1/webhooks/payment-provider | Recevoir événement authentifié du PSP |
| Client | GET/PATCH /api/v1/me | Profil du client connecté |
| Client | GET /api/v1/me/orders | Historique propriétaire |
| Facture | GET /api/v1/me/orders/{id}/invoice | Télécharger PDF après contrôle propriété |
| Support | POST /api/v1/contact | Envoyer demande de contact |
| Support | POST /api/v1/chat/sessions | Démarrer conversation |
| Back-office | /api/v1/admin/* | CRUD, commandes, stock, support, reporting ; 2FA + permissions |

Les endpoints ne doivent jamais accepter du client un statut de paiement, un prix final, un total, un rôle administrateur ou une quantité de stock comme valeur faisant autorité.

## 5. Flux de paiement sécurisé

1. Le backend calcule un devis à partir du panier, du catalogue, des taxes et de la disponibilité.
2. Après confirmation explicite du client, il réserve le stock atomiquement et crée la commande `A_PAYER`.
3. Le service paiement crée une tentative avec une clé d'idempotence unique et initialise le paiement auprès du PSP.
4. Les données carte sont collectées directement par le composant sécurisé du PSP. Pepsy ne stocke ni PAN complet ni CVV.
5. Le paiement n'est confirmé que par webhook authentifié ou réconciliation serveur auprès du PSP.
6. La transition en payé, la consommation de réservation, la facture et l'e-mail transactionnel sont idempotents.
7. Si la réponse PSP est incertaine, la tentative est réconciliée avant tout retry. Si un succès arrive après libération du stock, la commande passe en revue manuelle `A_CONTROLER`.

## 6. Sécurité et données

- TLS pour les communications ; secrets PSP et e-mail dans un gestionnaire de secrets.
- Hash de mot de passe, jetons de confirmation/réinitialisation stockés sous forme de hash, expiration et usage unique.
- Contrôles de permission côté serveur ; 2FA obligatoire pour le back-office.
- Validation serveur, requêtes paramétrées/ORM, encodage de sortie, CSP si applicable, protection CSRF adaptée au mécanisme de session.
- Aucun secret, token d'accès, PAN ou CVV dans les logs.
- Journal d'audit append-only pour les actions administratives et événements de paiement.
- Accès facture limité au propriétaire de commande ou à un rôle back-office autorisé.
- Stratégies de rétention, suppression/anonymisation et consentement à préciser selon la politique RGPD du client.

## 7. Exigences non fonctionnelles à mesurer

- Recherche : objectif inférieur à 100 ms tel qu'indiqué dans le sujet, à mesurer sur dataset, charge, environnement et percentile définis.
- Mobile-first, responsive, pagination, langues RTL et sélection de langue.
- WCAG 2.1 : navigation clavier, lecteurs d'écran, contrastes et focus visibles.
- Tests unitaires, intégration et fonctionnels ; tests de charge et sécurité avant/après livraison.
- Observabilité : correlation ID, métriques, logs structurés, suivi des webhooks et des jobs.
