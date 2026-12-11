# Référentiel des règles métier — Pepsy / Althea Systems

> **Statut du document :** extraction du cahier des charges complétée par une première formalisation de conception. Les règles marquées **Exigence du sujet** proviennent du document fourni. Les éléments marqués **À valider** ne doivent pas être considérés comme des décisions déjà prises par le client ou l'équipe.

## 1. Acteurs et périmètre

| Acteur | Responsabilités principales | Source |
|---|---|---|
| Visiteur / invité | Consulter le catalogue, rechercher, gérer un panier, contacter le support et éventuellement finaliser une commande comme invité | Sujet, pp. 5–14 et 21–22 |
| Client avec compte confirmé | Gérer son compte, adresses et moyens de paiement, consulter ses commandes et factures | Sujet, pp. 15–21 |
| Administrateur | Administrer les ressources du site et consulter le suivi des ventes ; accès protégé par 2FA | Sujet, pp. 22–24 |
| Service de paiement | Traiter le paiement en ligne via une solution sécurisée | Sujet, pp. 14–15 |
| Service e-mail | Envoyer confirmation d'inscription, réinitialisation et confirmation d'achat | Sujet, pp. 15–17 et 14–15 |
| Agent de support | Prendre en charge les messages et conversations remontés dans le back-office | Sujet, pp. 21–23 |

Le sujet vise une plateforme e-commerce internationale de matériel destiné aux cabinets médicaux, avec un front-office mobile-first et un back-office web. Il attend aussi la cohérence entre les deux espaces, la maintenabilité, la sécurité, l'accessibilité et l'évolutivité.

## 2. Navigation et expérience

| ID | Règle | Statut | Source |
|---|---|---|---|
| NAV-01 | Le sitemap comprend accueil, catégories, recherche, produit, panier, checkout, confirmation, compte, paramètres, commandes, inscription, connexion et mot de passe oublié. | Exigence du sujet | p. 5 |
| NAV-02 | L'en-tête commun contient logo, barre de recherche, accès au panier avec indicateur de présence d'articles et menu principal. | Exigence du sujet | pp. 6–7 |
| NAV-03 | Le pied de page desktop contient CGU, mentions légales, contact et liens sociaux ; son contenu est accessible depuis le menu en mode mobile. | Exigence du sujet | pp. 6–7 |
| NAV-04 | Le menu burger est disponible pour les utilisateurs connectés et non connectés ; son contenu dépend de l'état de connexion. | Exigence du sujet | p. 24 |
| NAV-05 | Les listes de produits sont paginées, sur mobile comme sur desktop. | Exigence du sujet | p. 24 |
| NAV-06 | L'expérience est mobile-first, avec une expérience desktop complète et responsive. | Exigence du sujet | pp. 1–3 et 6–8 |

## 3. Accueil, catalogue et produits

| ID | Règle | Statut | Source |
|---|---|---|---|
| CAT-01 | L'accueil comporte initialement un carrousel en trois parties. Les administrateurs peuvent modifier les images et textes, réordonner les parties, en ajouter et en supprimer. | Exigence du sujet | p. 7 |
| CAT-02 | Le texte éditorial fixe de l'accueil est modifiable depuis le back-office. | Exigence du sujet | p. 7 |
| CAT-03 | La grille de catégories affiche un nom et une image modifiables ; l'ordre d'affichage est administrable. | Exigence du sujet | pp. 7–8 |
| CAT-04 | La grille des « Top Produits du moment » affiche une sélection de produits administrable et réordonnable. | Exigence du sujet | pp. 7–8 |
| CAT-05 | Une page catégorie affiche l'image principale, le nom et la description de la catégorie. | Exigence du sujet | p. 8 |
| CAT-06 | Les produits d'une catégorie sont affichés en liste verticale sur mobile et en grille sur desktop. | Exigence du sujet | p. 8 |
| CAT-07 | Une carte produit de catégorie présente au minimum le nom, le prix et l'indication de rupture de stock si nécessaire. | Exigence du sujet | pp. 8–9 |
| CAT-08 | La page produit comprend un carrousel d'illustrations, le nom, la description complète, les caractéristiques techniques, le prix et la disponibilité. | Exigence du sujet | pp. 9–10 |
| CAT-09 | La page produit propose six produits similaires choisis aléatoirement dans la même catégorie, avec priorité aux produits disponibles. | Exigence du sujet | p. 10 |
| CAT-10 | Le CTA d'ajout au panier / achat est désactivé si le produit est en rupture de stock. | Exigence du sujet | p. 10 |
| CAT-11 | Sur une liste de catégorie, l'ordre attendu est : produits priorisés par l'administrateur, puis produits non priorisés disponibles, puis produits épuisés. | Exigence du sujet | pp. 8–9 |
| CAT-12 | Une modification des propriétés de produits dans le back-office doit être répercutée immédiatement dans les facettes et tris de recherche. | Exigence du sujet | pp. 11–12 |

## 4. Recherche avancée

| ID | Règle | Statut | Source |
|---|---|---|---|
| SRCH-01 | Les facettes incluent titre, description, caractéristiques techniques, prix minimum, prix maximum, catégories et disponibilité immédiate uniquement. | Exigence du sujet | pp. 10–11 |
| SRCH-02 | L'ordre de pertinence textuelle est : correspondance exacte, une différence d'un caractère, commence par, contient. | Exigence du sujet | p. 11 |
| SRCH-03 | Les résultats peuvent être triés par prix, nouveauté et disponibilité, en ordre ascendant ou descendant. | Exigence du sujet | p. 11 |
| SRCH-04 | Les facettes et options de tri sont fondées sur les propriétés des produits gérées dans le back-office. | Exigence du sujet | p. 11 |
| SRCH-05 | L'objectif de temps d'affichage des résultats est inférieur à 100 ms. | Exigence du sujet | pp. 11–12 |
| SRCH-06 | Les résultats de recherche sont paginés. | Exigence du sujet | p. 24 |

**À préciser avant développement :** le sujet ne décrit pas précisément la méthode de comparaison « une différence d'un caractère » (distance d'édition, accents, casse, espaces, mots composés) ni les conditions de mesure des 100 ms (volume de catalogue, infrastructure, percentile, cache).

## 5. Panier et checkout

| ID | Règle | Statut | Source |
|---|---|---|---|
| CART-01 | Le panier est accessible aux visiteurs non connectés et aux clients connectés. | Exigence du sujet | pp. 12–13 |
| CART-02 | Une ligne de panier présente le produit, la quantité, le prix unitaire et le prix total de la ligne. | Exigence du sujet | p. 12 |
| CART-03 | L'utilisateur peut ajouter un produit, modifier sa quantité et supprimer une ligne. | Exigence du sujet | p. 12 |
| CART-04 | Le total du panier est recalculé après chaque modification et inclut les taxes applicables et promotions éventuelles. | Exigence du sujet | p. 12 |
| CART-05 | Un visiteur peut constituer et consulter son panier ; un rappel l'encourage à se connecter ou créer un compte pour sauvegarder son panier. | Exigence du sujet | pp. 12–13 |
| CART-06 | Si un article devient indisponible, il est signalé, le total est ajusté et l'utilisateur peut le retirer ou le remplacer. | Exigence du sujet | p. 13 |
| CART-07 | Le checkout ne peut pas être finalisé tant qu'un produit du panier est indisponible. | Exigence du sujet | p. 13 |
| CHK-01 | Au checkout, l'utilisateur non connecté peut se connecter, s'inscrire ou continuer comme invité. | Exigence du sujet | pp. 13–14 |
| CHK-02 | Le parcours invité permet l'achat ; le sujet précise que la gestion des achats ultérieure nécessitera la création d'un compte. | Exigence du sujet | pp. 13–14 |
| CHK-03 | L'utilisateur peut saisir une adresse ou en choisir une déjà enregistrée. | Exigence du sujet | pp. 13–14 |
| CHK-04 | L'adresse comporte prénom, nom, adresse 1, adresse 2 optionnelle, ville, région, code postal, pays et téléphone mobile. | Exigence du sujet | p. 14 |
| CHK-05 | Le checkout présente un récapitulatif de commande avant confirmation finale, avec produits, prix, taxes, adresse de facturation et informations de paiement sélectionnées ou saisies. | Exigence du sujet | p. 14 |
| CHK-06 | Après confirmation et traitement de la transaction, un e-mail de confirmation d'achat est envoyé. | Exigence du sujet | p. 14 |

**À préciser avant développement :** le sujet ne définit pas la formule des frais de livraison, les juridictions et taux de taxes, les devises, l'ordre exact des étapes guest vs address, la durée de conservation d'un panier invité, ni le rattachement d'une commande invité à un compte créé ultérieurement.

## 6. Inscription, connexion et compte client

| ID | Règle | Statut | Source |
|---|---|---|---|
| ACC-01 | L'inscription demande le nom complet, une adresse e-mail valide et un mot de passe. | Exigence du sujet | p. 15 |
| ACC-02 | Le mot de passe a une longueur minimale de 8 caractères et contient majuscules, minuscules, chiffres et caractères spéciaux. | Exigence du sujet | pp. 15–16 |
| ACC-03 | La validation des champs est effectuée côté client et côté serveur ; les erreurs sont explicites. | Exigence du sujet | pp. 15–16 |
| ACC-04 | Après validation de l'inscription, un e-mail contenant un lien unique de confirmation est envoyé. | Exigence du sujet | p. 16 |
| ACC-05 | Tant que l'inscription n'est pas confirmée, l'utilisateur peut naviguer sur le site mais n'accède pas aux fonctions privées de gestion de compte. | Exigence du sujet | p. 16 |
| ACC-06 | Après clic sur le lien valide, le compte est confirmé et l'utilisateur est connecté automatiquement. | Exigence du sujet | p. 16 |
| ACC-07 | Seuls les comptes dont l'inscription a été confirmée par e-mail peuvent se connecter. | Exigence du sujet | p. 16 |
| ACC-08 | Les pages privées redirigent l'utilisateur non authentifié vers la connexion, puis doivent permettre de reprendre le parcours demandé. | Exigence du sujet | p. 17 |
| ACC-09 | La connexion propose notamment une option « se souvenir de moi ». | Exigence du sujet | p. 17 |
| ACC-10 | La réinitialisation du mot de passe utilise un lien sécurisé et à durée limitée. | Exigence du sujet | pp. 16–17 |
| ACC-11 | Le client peut modifier ses informations personnelles et son adresse e-mail ; le changement d'e-mail nécessite une nouvelle confirmation. | Exigence du sujet | pp. 17–18 |
| ACC-12 | Le changement de mot de passe demande le mot de passe actuel et applique les critères de sécurité définis. | Exigence du sujet | pp. 17–18 |
| ACC-13 | Le client peut ajouter, modifier et supprimer plusieurs adresses de facturation et/ou de livraison. | Exigence du sujet | pp. 18–19 |
| ACC-14 | Le client peut ajouter ou retirer des moyens de paiement enregistrés et définir un moyen par défaut. | Exigence du sujet | pp. 19–20 |

Les durées de 24 heures mentionnées pour certains liens sont données dans le sujet à titre d'exemple (« par exemple ») ; elles doivent être fixées par l'équipe et le client.

## 7. Commandes, paiements et factures

| ID | Règle | Statut | Source |
|---|---|---|---|
| ORD-01 | L'historique affiche les commandes groupées par année et triées de la plus récente à la plus ancienne. | Exigence du sujet | pp. 20–21 |
| ORD-02 | Une ligne d'historique indique au minimum le nom du produit commandé, la date, le montant total payé et le statut. | Exigence du sujet | p. 20 |
| ORD-03 | Le détail d'une commande donne accès aux produits, au mode de paiement, à l'adresse de facturation utilisée et à la facture correspondante. | Exigence du sujet | p. 20 |
| ORD-04 | Pour la carte, seuls les quatre derniers chiffres sont montrés dans le détail ; les données complètes ne sont pas affichées. | Exigence du sujet | p. 20 |
| ORD-05 | Chaque commande permet le téléchargement de sa facture au format PDF ; l'accès est réservé à un utilisateur connecté autorisé. | Exigence du sujet | pp. 20–21 |
| ORD-06 | L'utilisateur peut filtrer l'historique par année ou type de produit et rechercher par nom de produit ou date de commande. | Exigence du sujet | pp. 20–21 |
| PAY-01 | Le paiement est traité par une solution sécurisée (Stripe et PayPal sont des exemples cités, pas une obligation de choix). | Exigence du sujet | p. 14 |
| PAY-02 | Le parcours affiche un récapitulatif avant le bouton final « Confirmer l'achat ». | Exigence du sujet | p. 14 |
| PAY-03 | Les données de paiement sont traitées avec confidentialité et sécurité. | Exigence du sujet | pp. 14–15 et 25 |

**Recommandation de sécurité à faire valider :** utiliser les mécanismes de tokenisation du prestataire et ne pas persister le numéro complet de carte ni le CVV dans la base Pepsy. Le sujet impose la sécurisation des données et la visibilité limitée des quatre derniers chiffres, mais ne spécifie pas le modèle technique de tokenisation.

**À valider :** statuts complets de commande et de paiement, moment de création définitive de la commande, paiement refusé ou abandonné, nouvelles tentatives, remboursement, annulation, litige, facture après paiement partiel ou échoué, et gestion de l'idempotence des notifications du prestataire.

## 8. Support, formulaire et chatbot

| ID | Règle | Statut | Source |
|---|---|---|---|
| SUP-01 | Tous les utilisateurs, connectés ou non, peuvent contacter l'entreprise via le formulaire ou le chatbot. | Exigence du sujet | pp. 21–22 |
| SUP-02 | Le formulaire exige une adresse e-mail valide, un sujet et un message ; les champs obligatoires doivent être renseignés. | Exigence du sujet | p. 21 |
| SUP-03 | Après soumission, une confirmation visuelle indique que le message a été envoyé. | Exigence du sujet | p. 21 |
| SUP-04 | Les messages du formulaire sont accessibles dans le back-office pour traitement par l'équipe de support. | Exigence du sujet | p. 21 |
| SUP-05 | Le bouton « Contact Me » ouvre un chatbot en temps réel pour les questions fréquentes, l'assistance technique de base et le guidage. | Exigence du sujet | p. 21 |
| SUP-06 | Si le chatbot ne répond pas ou si l'utilisateur demande un humain, une escalade vers un membre du support est proposée. | Exigence du sujet | pp. 21–22 |
| SUP-07 | L'escalade envoie une notification à l'équipe via le back-office. | Exigence du sujet | p. 21 |
| SUP-08 | Les conversations sont enregistrées et accessibles depuis le back-office. | Exigence du sujet | p. 22 |
| SUP-09 | Le chatbot peut recueillir des informations de base, par exemple e-mail et sujet. | Exigence du sujet | p. 21 |
| SUP-10 | Le chatbot propose un lien vers le formulaire de contact pour une demande plus détaillée. | Exigence du sujet | p. 22 |

**À valider :** nature du chatbot (FAQ déterministe, service tiers ou IA), politique de conservation des conversations, heures et délais de traitement du support, attribution et cycle de vie d'un ticket.

## 9. Back-office et pilotage

| ID | Règle | Statut | Source |
|---|---|---|---|
| BO-01 | Le back-office est réservé aux administrateurs. | Exigence du sujet | pp. 22–24 |
| BO-02 | L'accès au back-office nécessite une authentification forte incluant la 2FA. | Exigence du sujet | p. 23 |
| BO-03 | Les ressources sont listables dans des tableaux triables par colonne. | Exigence du sujet | p. 22 |
| BO-04 | Les tableaux permettent une sélection multiple pour des opérations groupées, notamment la suppression de plusieurs éléments. | Exigence du sujet | p. 22 |
| BO-05 | L'administrateur peut consulter les détails, créer, modifier et supprimer les éléments ; une confirmation précède la suppression. | Exigence du sujet | pp. 22–23 |
| BO-06 | Le back-office administre les produits, catégories, stocks et contenus nécessaires au site. | Exigence du sujet | pp. 3 et 22–23 |
| BO-07 | Les éléments de l'accueil et du catalogue qui sont déclarés administrables doivent l'être depuis le back-office. | Exigence du sujet | pp. 7–9 et 22 |
| BO-08 | Les demandes du formulaire et les conversations chatbot sont centralisées et suivies dans le back-office. | Exigence du sujet | pp. 21–23 |
| BO-09 | Le tableau de bord présente les ventes par période, le panier moyen et la répartition des ventes par catégorie. | Exigence du sujet | pp. 3 et 23 |
| BO-10 | Les ventes sont visualisées par jour sur les 7 derniers jours ou par semaine sur les 5 dernières semaines. | Exigence du sujet | p. 23 |
| BO-11 | Le graphique de paniers moyens par catégorie suit les mêmes plages temporelles. | Exigence du sujet | p. 23 |
| BO-12 | Un graphique circulaire montre la répartition des ventes par catégorie sur les mêmes plages temporelles. | Exigence du sujet | p. 23 |

Le sujet ne définit qu'une catégorie d'accès « administrateur » au back-office. Des rôles supplémentaires (support, gestionnaire catalogue, gestionnaire commandes, etc.) sont envisageables mais sont à faire valider avant d'être ajoutés au modèle d'autorisation.

## 10. Sécurité, accessibilité et internationalisation

| ID | Règle | Statut | Source |
|---|---|---|---|
| SEC-01 | Les données utilisateur, en particulier les données sensibles et de paiement, doivent être protégées. | Exigence du sujet | pp. 16 et 25 |
| SEC-02 | Les sessions, l'authentification et les autorisations doivent être sécurisées. | Exigence du sujet | p. 25 |
| SEC-03 | L'application doit se protéger des injections SQL, XSS et CSRF. | Exigence du sujet | p. 25 |
| SEC-04 | Les communications doivent utiliser un certificat SSL/TLS. | Exigence du sujet | p. 25 |
| SEC-05 | Des tests de sécurité réguliers sont attendus avant et après livraison. | Exigence du sujet | p. 25 |
| A11Y-01 | Le site vise WCAG 2.1 ; les contrôles doivent être utilisables au clavier et avec lecteurs d'écran ; les contrastes doivent être adaptés. | Exigence du sujet | p. 24 |
| I18N-01 | Le site est multilingue et prend en charge les langues RTL, dont l'arabe et l'hébreu comme exemples. | Exigence du sujet | p. 24 |
| I18N-02 | L'utilisateur peut changer de langue depuis le menu ; le back-office peut rester en anglais uniquement. | Exigence du sujet | p. 24 |

La conformité réglementaire et la protection des données personnelles sont à documenter dans le DCT ; le sujet cite notamment la conformité RGPD dans les éléments attendus du plan de sécurité (p. 26).

## 11. Qualité, architecture et livrables

| ID | Règle | Statut | Source |
|---|---|---|---|
| QUA-01 | Le projet doit être modulaire, maintenable, évolutif et justifier ses choix techniques. | Exigence du sujet | pp. 1–4 et 25–27 |
| QUA-02 | Le code doit respecter les bonnes pratiques, notamment les principes SOLID. | Exigence du sujet | pp. 3–4 et 26 |
| QUA-03 | Le repository Git conserve un historique exploitable et des commits explicites. | Exigence du sujet | pp. 3–4 et 25 |
| QUA-04 | La documentation couvre installation, déploiement, API, structure du code, composants et choix techniques. | Exigence du sujet | pp. 25–26 |
| QUA-05 | Le DCT décrit l'architecture globale, les flux de données, les communications entre services, les choix technologiques, la sécurité, la maintenance et l'évolutivité. | Exigence du sujet | pp. 26–27 |
| QUA-06 | Le suivi des sprints, les rapports de progression, les mises à jour régulières et les revues de code doivent être traçables. | Exigence du sujet | pp. 3–4 et 27 |

## 12. Décisions métier à valider en équipe / client

Ces questions ne sont pas entièrement résolues par le sujet. Elles sont volontairement laissées ouvertes afin que le diagramme ne transforme pas des hypothèses en règles imposées.

| ID | Décision à prendre | Pourquoi c'est nécessaire |
|---|---|---|
| DEC-01 | Quelles devises, règles de conversion et règles d'arrondi ? | Projet international, affichage de prix et paiement |
| DEC-02 | Quelles taxes selon pays, adresse de facturation et livraison ? | Le total doit inclure les taxes, mais les règles fiscales ne sont pas précisées |
| DEC-03 | Les frais, modes, délais et restrictions de livraison sont-ils dans le périmètre ? | Le checkout parle d'adresse de livraison mais ne décrit pas le service logistique |
| DEC-04 | Le stock est-il réservé à l'ajout au panier, au début du checkout ou au paiement confirmé ? | Éviter la vente du dernier exemplaire par deux clients simultanément |
| DEC-05 | Quel est le cycle de vie complet d'une commande ? | Les états sont illustrés sans liste exhaustive ni transitions définies |
| DEC-06 | Quels états et événements de paiement sont gérés (pending, authorized, captured, failed, refunded, etc.) ? | Synchroniser transaction, commande et facture |
| DEC-07 | Que se passe-t-il après un refus, timeout ou abandon de paiement ? Combien de nouvelles tentatives ? | Le sujet ne décrit pas ces scénarios |
| DEC-08 | Le remboursement et l'annulation sont-ils autorisés, par qui et à quel stade ? | Aucun workflow complet n'est spécifié |
| DEC-09 | Comment rattacher une commande invitée à un compte créé ultérieurement ? | Le sujet autorise la commande invitée mais exige un compte pour gérer les achats plus tard |
| DEC-10 | Une priorité d'affichage administrateur peut-elle remonter un produit épuisé ? | La lecture du sujet suggère que les épuisés restent en dernier ; confirmer la règle de classement exacte |
| DEC-11 | Comment définir « une différence d'un caractère » ? | Choix de l'algorithme de recherche, accents, casse, espaces et distance d'édition |
| DEC-12 | Comment mesurer l'objectif de 100 ms (p95, p99, temps moyen, taille du catalogue, cache) ? | Transformer la cible de performance en critère vérifiable |
| DEC-13 | Quels rôles et permissions autres que l'administrateur sont nécessaires dans le back-office ? | Le sujet n'explicite que l'accès administrateur |
| DEC-14 | Quel chatbot est retenu et quelles données/conversations conserve-t-il ? | Choix du service, sécurité, confidentialité et support |
| DEC-15 | Quelle est la portée exacte de l'application mobile native ? | Le sujet mentionne l'application mobile dans les livrables et le DCT, sans détailler toutes ses fonctions |
| DEC-16 | Quelles données sont conservées, combien de temps, et comment les droits RGPD sont-ils exercés ? | Nécessaire pour la documentation de sécurité et de conformité |
| DEC-17 | Quels fournisseurs de paiement et modes de paiement sont réellement acceptés ? | Stripe et PayPal sont cités à titre d'exemple, pas comme choix arrêté |

## 13. Recommandations de modélisation à confirmer

Les éléments suivants sont des propositions utiles pour rendre l'implémentation cohérente, mais ne sont pas formulés comme règles détaillées dans le sujet :

1. Conserver des snapshots du libellé, du prix unitaire, de la taxe et de la quantité dans les lignes de commande, afin qu'une modification ultérieure du catalogue ne réécrive pas le passé.
2. Vérifier côté serveur les prix, stocks, autorisations et totaux ; ne jamais faire confiance aux valeurs calculées uniquement dans le navigateur.
3. Utiliser une référence de transaction et un mécanisme d'idempotence pour traiter les notifications du prestataire de paiement sans créer de doubles commandes ou paiements.
4. Utiliser une tokenisation fournie par le prestataire pour les moyens de paiement enregistrés ; ne pas conserver le CVV ni le numéro complet de carte dans Pepsy.
5. Contrôler côté serveur que la commande et la facture consultées appartiennent bien au compte connecté.
6. Journaliser les opérations administratives sensibles avec l'identité de l'acteur, la date, l'action et la ressource concernée.

Ces recommandations doivent être validées et complétées dans le DCT.

## 14. Traçabilité documentaire

- Sujet : « Projet fil rouge Bachelor 3 — CPI Développement — Althea Systems — 2026-2027 ».
- Navigation / layout : pp. 5–7.
- Accueil / catégories / produits / recherche : pp. 7–12.
- Panier et checkout : pp. 12–15.
- Inscription, connexion, compte client et commandes : pp. 15–21.
- Support, chatbot, back-office et dashboard : pp. 21–24.
- Exigences transverses, sécurité, documentation et DCT : pp. 24–27.
