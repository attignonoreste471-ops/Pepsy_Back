# Pepsy — Référentiel de règles métier et décisions de conception

> Source fonctionnelle : *Projet fil rouge Bachelor 3 — CPI Développement, Althea Systems, 2026–2027*, notamment le cahier des charges détaillé (annexe). Les règles ci-dessous sont distinguées des décisions techniques restant à valider.

## 1. Catalogue et recherche

| ID | Règle métier | Origine dans le sujet |
|---|---|---|
| CAT-01 | Le catalogue est accessible depuis l’accueil, les catégories, la recherche et les fiches produits. | Sitemap et pages catalogue |
| CAT-02 | Une fiche produit présente au minimum nom, description, caractéristiques techniques, prix, disponibilité et images ; elle propose jusqu’à six produits similaires de la même catégorie, en privilégiant ceux disponibles. | Page produit |
| CAT-03 | Une catégorie affiche une image, un nom et une description ; les produits sont en liste sur mobile et en grille sur desktop. | Page catégorie |
| CAT-04 | Les produits priorisés par les administrateurs sont mis en avant ; les produits épuisés sont placés en fin de liste. | Tri des produits |
| SRCH-01 | Les facettes couvrent titre, description, caractéristiques techniques, prix minimum/maximum, catégorie et disponibilité seule. | Page recherche |
| SRCH-02 | L’ordre de pertinence textuelle est : correspondance exacte, différence d’un caractère, commence par, contient. | Règles de correspondance |
| SRCH-03 | Le tri des résultats peut porter sur le prix, la nouveauté (date d’ajout / mise à jour) et la disponibilité ; chaque tri est ascendant ou descendant. | Tri des résultats |
| SRCH-04 | Les filtres et tris reposent sur les propriétés produit définies dans le back-office ; les changements doivent se refléter immédiatement. | Propriétés dynamiques |
| SRCH-05 | L’objectif annoncé pour l’affichage des résultats est inférieur à 100 ms. | Performance recherche |
| HOME-01 | L’accueil comporte un carrousel initialement présenté en trois parties ; les administrateurs peuvent modifier les textes/images, réordonner, ajouter ou supprimer des parties. | Page d’accueil |
| HOME-02 | Les catégories mises en avant et les Top Produits sont administrables : sélection et ordre modifiables. | Page d’accueil |

## 2. Panier et checkout

| ID | Règle métier | Origine dans le sujet |
|---|---|---|
| CART-01 | Un panier est accessible à un visiteur non connecté comme à un client connecté. | Page panier |
| CART-02 | L’utilisateur peut ajouter une ligne, supprimer une ligne et modifier une quantité. | Page panier |
| CART-03 | Le total est recalculé après chaque modification et inclut les taxes applicables et promotions éventuelles. | Page panier |
| CART-04 | Un produit devenu indisponible est signalé ; le total est ajusté et l’utilisateur peut le retirer ou le remplacer. | Produits indisponibles |
| CART-05 | Le checkout est bloqué tant qu’un produit du panier est temporairement indisponible. | CTA panier |
| CHECK-01 | Le parcours de checkout offre connexion, inscription ou poursuite en invité. | Étapes du checkout |
| CHECK-02 | L’adresse de facturation / livraison peut être saisie ou choisie parmi les adresses enregistrées. | Étapes du checkout |
| CHECK-03 | Le récapitulatif présente les produits, prix, taxes, adresse et informations de paiement avant l’action « Confirmer l’achat ». | Confirmation checkout |
| CHECK-04 | Le paiement est traité par une solution sécurisée ; Stripe et PayPal sont cités comme exemples, pas comme choix définitif. | Informations de paiement |
| CHECK-05 | Après l’achat, un e-mail de confirmation contenant les informations pertinentes est envoyé. | Confirmation checkout |

## 3. Compte, authentification et données client

| ID | Règle métier | Origine dans le sujet |
|---|---|---|
| ACC-01 | L’inscription demande nom complet, e-mail valide et mot de passe. | Inscription |
| ACC-02 | Le mot de passe comporte au minimum 8 caractères, avec majuscule, minuscule, chiffre et caractère spécial. | Best practices sécurité |
| ACC-03 | Les données sont validées côté client et côté serveur ; les erreurs doivent être claires. | Validation des informations |
| ACC-04 | Un e-mail de confirmation avec lien unique et limité dans le temps est envoyé ; 24 h est donné comme exemple de durée. | Confirmation e-mail |
| ACC-05 | Avant confirmation, l’utilisateur peut naviguer sur le site mais ne peut pas utiliser les fonctions privées de gestion du compte. | Accès au compte |
| ACC-06 | Après validation du lien, le compte est activé et l’utilisateur est connecté automatiquement. | Accès après confirmation |
| ACC-07 | Seuls les comptes confirmés peuvent se connecter. Une session expirée ou une déconnexion impose une nouvelle connexion pour les pages privées. | Connexion / session |
| ACC-08 | Une page privée demandée sans connexion redirige vers la connexion, puis l’utilisateur revient vers la page initialement demandée après authentification. | Redirection pages privées |
| ACC-09 | « Se souvenir de moi » est proposé. Un lien sécurisé et limité dans le temps permet la réinitialisation du mot de passe ; 24 h est un exemple. | Session / mot de passe oublié |
| ACC-10 | La modification de l’adresse e-mail exige une confirmation envoyée à la nouvelle adresse. | Modification du compte |
| ACC-11 | La modification du mot de passe exige la saisie du mot de passe actuel et l’application des règles de complexité. | Modification du compte |
| ACC-12 | Le carnet d’adresses autorise plusieurs adresses et les opérations ajout, modification et suppression. | Carnet d’adresses |
| ACC-13 | Les moyens de paiement peuvent être ajoutés, supprimés et l’un d’eux défini par défaut ; leur traitement doit respecter PCI-DSS. | Méthodes de paiement |
| ORD-01 | L’historique est regroupé par année et chaque groupe est trié de la commande la plus récente à la plus ancienne. | Historique commandes |
| ORD-02 | L’historique expose nom de produit, date, montant et statut ; recherche par produit ou date ; filtre par année et type de produit ; filtre actif/résilié mentionné comme option supplémentaire. | Historique commandes |
| ORD-03 | Le détail d’une commande présente le produit, le mode de paiement sans les données complètes de carte (seuls les quatre derniers chiffres), l’adresse de facturation utilisée et un lien de facture PDF. | Détail commande |
| ORD-04 | Les factures et informations de commande sont accessibles uniquement aux utilisateurs connectés et doivent être stockées de manière sécurisée. | Sécurité historique |

## 4. Support et relation client

| ID | Règle métier | Origine dans le sujet |
|---|---|---|
| SUP-01 | Le formulaire de contact est accessible avec ou sans connexion ; e-mail valide, sujet et message sont requis. | Page outils |
| SUP-02 | Après soumission valide, une confirmation visuelle est affichée et le message devient accessible dans le back-office. | Formulaire contact |
| SUP-03 | Le chatbot fournit des réponses instantanées aux questions fréquentes et une aide de base. | Chatbot |
| SUP-04 | Si le chatbot ne répond pas ou si l’utilisateur souhaite un humain, il propose une escalade et notifie l’équipe via le back-office. | Escalade |
| SUP-05 | Le chatbot peut recueillir e-mail et sujet ; les conversations sont enregistrées et consultables dans le back-office. | Interaction back-office |
| SUP-06 | Le chatbot propose un lien vers le formulaire de contact pour une demande plus détaillée. | Interaction back-office |

## 5. Back-office

| ID | Règle métier | Origine dans le sujet |
|---|---|---|
| BO-01 | Le back-office est réservé aux administrateurs et requiert une authentification forte avec 2FA. | Back-office |
| BO-02 | Les ressources sont listables, triables sur les colonnes, sélectionnables en masse, consultables, créables, modifiables et supprimables. | Gestion ressources |
| BO-03 | La suppression d’un élément nécessite une confirmation ; la suppression groupée doit également être confirmée. | Gestion ressources |
| BO-04 | Le back-office gère notamment produits, catégories, stocks, contenus d’accueil et demandes du support. | Demande client 4 |
| BO-05 | Le tableau de bord comprend ventes par jour sur 7 jours ou par semaine sur 5 semaines, panier moyen par catégorie et répartition des ventes par catégorie. | Tableau de bord |

## 6. Exigences transverses

| ID | Règle / contrainte | Origine dans le sujet |
|---|---|---|
| NFR-01 | Mobile-first et expérience desktop complète ; menu burger adapté à l’état connecté / non connecté. | Contraintes permanentes / menu |
| NFR-02 | Front-office multilingue, avec prise en charge des langues RTL ; sélecteur de langue. Back-office éventuellement uniquement en anglais. | i18n |
| NFR-03 | Accessibilité WCAG 2.1, navigation clavier, lecteurs d’écran et contrastes adaptés. | a11y |
| SEC-01 | Chiffrement des données utilisateur sensibles et communications SSL/TLS. | Sécurité |
| SEC-02 | Gestion sécurisée des sessions, authentification et autorisations. | Sécurité |
| SEC-03 | Protections contre injection SQL, XSS et CSRF ; tests de sécurité réguliers. | Sécurité |
| SEC-04 | Traitement des cartes conforme PCI-DSS. Le cahier des charges interdit l’affichage des données complètes de carte dans l’historique. | Paiement / compte |
| DOC-01 | Le DCT doit présenter architecture globale, flux de données, communications API/front-back, choix technologiques, maintenance et évolutivité. | Livrables DCT |
| DOC-02 | Le code doit être modulaire, maintenable, documenté et respecter les principes SOLID ; les choix techniques doivent être justifiés. | Livrables |

## 7. Baseline de décisions métier retenue pour la conception

Les règles explicites ci-dessus sont complétées par les décisions ci-dessous pour obtenir un comportement déterministe. Elles constituent la proposition de conception de l'équipe ; elles ne doivent pas être présentées comme des citations du client. Leur justification complète est dans `DECISIONS-CONCEPTION.md`.

| ID | Décision proposée | Justification / garde-fou |
|---|---|---|
| DEC-01 | Le backend est la seule source de vérité pour prix, taxes, stock, permissions et paiement. | Empêche qu'une interface client puisse imposer un montant ou un état non vérifié. |
| DEC-02 | Une commande mémorise un instantané de ses lignes, libellés, SKU, catégorie, prix, taxes, devise et adresses au moment de l'achat. | Préserve l'historique et les factures si le catalogue évolue. |
| DEC-03 | Un panier invité est identifié par un identifiant opaque côté serveur ; après connexion, ses lignes sont fusionnées avec le panier client, en revalidant stock et quantités. | Conserve le panier sans permettre une confiance dans des données fournies par le navigateur. |
| DEC-04 | Une commande invitée est retrouvée depuis l'espace client uniquement après création/connexion d'un compte dont l'adresse e-mail correspond et dont la possession a été confirmée. | Évite d'exposer une commande à la seule connaissance d'une adresse e-mail. |
| DEC-05 | Le stock disponible est `quantitePhysique - quantiteReservee`. La vérification et la réservation sont atomiques. | Empêche la vente concurrente de la dernière unité. |
| DEC-06 | Une réservation démarre lorsque la commande `A_PAYER` est créée ; durée initiale de 15 minutes, configurable. | Laisse un délai de paiement borné sans bloquer le stock indéfiniment. |
| DEC-07 | Un paiement refusé ne libère pas immédiatement la réservation. La commande reste `A_PAYER` et un nouvel essai séquentiel est possible tant que la réservation est active. | Permet un retry contrôlé ; la réservation est libérée à l'annulation ou à l'expiration. |
| DEC-08 | Une seule tentative de paiement `EN_ATTENTE` est autorisée par commande. Après timeout réseau, le backend interroge le PSP avant de relancer. | Évite deux captures suite à un résultat incertain. |
| DEC-09 | Seul un webhook authentifié ou un rapprochement serveur auprès du PSP confirme le paiement. Événements et traitements sont idempotents. | Le retour navigateur ne constitue pas une preuve de paiement. |
| DEC-10 | Une confirmation tardive après libération du stock met la commande `A_CONTROLER` ; aucune préparation automatique. | Nécessite un rapprochement manuel pour éviter de vendre un stock déjà libéré. |
| DEC-11 | Une facture PDF est créée une seule fois après paiement confirmé ; ses valeurs reprennent l'instantané historique de la commande. | Garantit cohérence et non-duplication. |
| DEC-12 | Une ressource référencée par une commande historique est archivée plutôt que supprimée physiquement. | Préserve les relations, preuves d'achat et factures. |
| DEC-13 | « Renouveler un achat » reconstitue un nouveau panier aux prix, taxes et disponibilités actuels. Aucun abonnement ni renouvellement automatique n'est créé. | Respecte la fonction de réachat sans inventer une récurrence. |
| DEC-14 | Recherche : « un caractère différent » est interprété par une distance de Levenshtein égale à 1 ; facettes combinées par ET entre dimensions et OU dans une sélection multiple d'une dimension. | Rend le classement testable ; accents, translittération et synonymes restent à spécifier. |
| DEC-15 | Ordre par défaut des listes catalogue : disponibilité achetable avant rupture, puis priorité administrateur décroissante, date de mise à jour et nom comme départages. | Respecte à la fois la priorité éditoriale et l'exigence de reléguer les ruptures en dernier. |
| DEC-16 | Les rôles internes restent limités à `ADMINISTRATEUR` dans cette baseline ; aucun rôle `SUPPORT` distinct n'est créé sans matrice de permissions validée. | Le cahier impose un back-office administrateur, mais ne définit pas la délégation interne. |
| DEC-17 | Les métriques de vente ne comptent que les commandes payées ; le panier moyen par catégorie est calculé sur les commandes payées contenant cette catégorie. | Donne des indicateurs explicables et cohérents avec les montants réellement encaissés. |

## 8. Paramètres et décisions externes encore à fournir

Ces points dépendent d'Althea Systems, du prestataire ou de contraintes commerciales. Ils sont laissés configurables ou en attente ; les diagrammes n'inventent pas leurs valeurs.

1. **Marchés et prix** : pays desservis, devise(s) par marché, prix locaux, éventuelle politique de conversion et arrondis.
2. **Fiscalité** : taux, règles d'assujettissement, lieu d'imposition et présentation des taxes selon la destination.
3. **Livraison** : pays/régions livrables, frais, transporteurs, options, délais, conditions de gratuité et règles selon le type de produit.
4. **Paiement** : PSP retenu, moyens acceptés, autorisation/capture, délais techniques, clés, URLs et contrat de webhook.
5. **Après-vente** : politique de retour, annulation après paiement, remboursement, garantie et procédure de régularisation des paiements tardifs.
6. **Stock** : stock de sécurité éventuel et durée exacte de réservation (15 minutes est la valeur initiale de conception, configurable).
7. **Recherche** : langues et règles linguistiques avancées, taille du catalogue et charge de référence du test de performance inférieur à 100 ms.
8. **Communication / support** : fournisseur e-mail, modèles et textes transactionnels, FAQ approuvée, horaires et organisation de l'escalade humaine.
9. **Internationalisation** : langues réellement traduites, règles de formatage et traductions des contenus administrables.
10. **Protection des données** : durées de conservation, politique de confidentialité, gestion des demandes RGPD et procédures d'effacement/archivage.
11. **Périmètre mobile** : l'application mobile distincte apparaît dans les livrables du DCT ; sa cible OS, ses fonctions hors ligne éventuelles et son périmètre exact sont à confirmer.
12. **Technologies** : choix du framework, base de données, hébergement, moteur d'indexation, stockage de fichiers, monitoring et intégration continue à justifier puis valider.

## 9. Hors périmètre de la baseline

Les abonnements et renouvellements automatiques, remboursements automatisés, gestion complète des retours, suivi transporteur, campagnes/codes promotionnels avancés, conversion monétaire dynamique, rôles internes détaillés et disponibilité de l'application mobile hors ligne ne sont pas suffisamment spécifiés. Ils ne sont pas présentés comme des fonctionnalités garanties.

## 10. Convention de lecture des diagrammes

- **EXIGENCE** : comportement explicitement demandé par le cahier des charges.
- **DÉCISION** : règle cohérente retenue par l'équipe pour rendre le système implémentable.
- **PARAMÈTRE** : valeur commerciale ou opérationnelle à fournir par le client ou un prestataire.
- Les diagrammes décrivent le modèle fonctionnel et logique ; ils n'imposent pas de framework, langage, SGBD ou prestataire non validé.
- Les statuts et transitions détaillés sont des propositions de conception documentées dans `DECISIONS-CONCEPTION.md` et représentées dans la page 13.