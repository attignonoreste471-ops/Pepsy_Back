# Pepsy — Matrice de traçabilité

| ID exigence | Source du sujet | Règle / décision | Diagrammes | Scénarios de recette |
|---|---|---|---|---|
| REQ-01 | Demande client 1, p. 2 | Navigation mobile-first, sitemap et layout commun | 01, 02, 03 | NAV-T01 |
| REQ-02 | Accueil, p. 7–8 | Carrousel, texte éditorial, catégories et produits administrables | 04, 06 | CAT-T01 |
| REQ-03 | Catégories / fiches produit, p. 8–10 | Disponibilité visible, CTA inactif si rupture, 6 produits similaires disponibles en priorité | 06, 10 | CAT-T02 |
| REQ-04 | Recherche, p. 10–12 | Facettes, ordre de correspondance, tri et pagination | 06, 10, 17 | SRCH-T01 à SRCH-T05 |
| REQ-05 | Demande client 2, p. 2 | Panier invité/client, recalcul serveur, blocage ligne indisponible | 07, 11 | CART-T01 à CART-T03 |
| REQ-06 | Checkout, p. 13–14 | Invité ou compte, adresse, récapitulatif, paiement, confirmation | 02, 11, 12, 13 | CHECK-T01 à CHECK-T03 |
| REQ-07 | Inscription / connexion, p. 15–18 | Validation, e-mail, session, reset, redirection | 05, 08 | AUTH-T01 à AUTH-T05 |
| REQ-08 | Compte client, p. 18–19 | Profil, adresses, moyens de paiement sécurisés | 05, 09 | ACC-T01 à ACC-T04 |
| REQ-09 | Historique, p. 19–21 | Commandes par année, détail et facture PDF | 07, 09, 13 | ORD-T01 à ORD-T03 |
| REQ-10 | Contact / chatbot, p. 21–22 | Formulaire, journal de conversation, escalade humaine | 07, 14 | SUP-T01 à SUP-T03 |
| REQ-11 | Back-office, p. 22–24 | CRUD, tri, sélection multiple, confirmation de suppression, 2FA | 04, 05, 15, 17 | BO-T01 à BO-T04 |
| REQ-12 | Tableau de bord, p. 23–24 | Ventes période, panier moyen, distribution catégorie | 04, 07, 15 | BO-T05 |
| REQ-13 | Contraintes transverses, p. 24–25 | TLS, sessions, permissions, SQLi/XSS/CSRF, chiffrement | 01, 05, 12, 16 | SEC-T01 à SEC-T06 |
| REQ-14 | Compléments, p. 24–25 | Internationalisation, RTL, WCAG 2.1, navigation clavier | 01, 02, 15 | NFR-T01 |
| REQ-15 | DCT, p. 25–27 | Architecture web/mobile/back-office, données et communications | 01, 15, 16 | ARCH-T01 |

## Légende

- **Exigence du sujet** : comportement explicitement demandé par le document.
- **Règle de conception** : comportement nécessaire pour rendre le parcours cohérent et sûr ; à approuver par l'équipe.
- **Paramètre client** : valeur métier qui reste à fournir (pays, devises, taxes, transport, PSP, SLA, etc.).
- Les tests cités dans la dernière colonne sont des scénarios de recette proposés ; ils ne constituent pas une preuve d'exécution.
