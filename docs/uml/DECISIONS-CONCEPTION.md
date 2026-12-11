# Pepsy — Décisions de conception métier

**Baseline de conception proposée pour la revue — 11 décembre 2026**

Ce document transforme les exigences du sujet Althea Systems en règles exécutables et cohérentes. Les décisions marquées « baseline proposée » constituent le comportement de référence recommandé pour l'équipe ; elles ne sont pas présentées comme des paramètres explicitement fixés par le client.

## 1. Principes structurants

1. Le backend est l'autorité pour l'identité, les droits, le prix final, les taxes, la disponibilité, les réservations, le paiement et le statut des commandes.
2. Le front-office web, l'application mobile et le back-office consomment les mêmes services métier. Le back-office est un client privilégié, pas une seconde source de données.
3. Une commande validée est un instantané historique : libellés, SKU, quantités, prix unitaires, devise, remises, taxes et adresses utilisés sont copiés sur les lignes et les totaux de commande.
4. Les opérations sensibles sont atomiques et idempotentes lorsqu'elles peuvent être rejouées : création d'ordre, réservation de stock, création d'une tentative de paiement, réception d'un webhook, émission d'une facture.
5. Les données de carte sont déléguées au PSP. Pepsy ne stocke jamais le numéro complet de carte ni le CVV ; il conserve une référence/token PSP et les informations d'affichage minimales, dont les quatre derniers chiffres.

## 2. Identité, comptes et autorisations

- Un visiteur peut consulter le catalogue, rechercher, créer un panier, contacter le support et démarrer un checkout invité.
- Un compte client n'accède aux fonctions privées qu'après confirmation de son e-mail. Le lien de confirmation est unique, à usage unique et temporaire ; 24 heures est la durée de référence donnée en exemple dans le sujet.
- Le mot de passe est stocké sous forme de hash adapté à l'authentification, jamais en clair. Le minimum de 8 caractères et la combinaison majuscules/minuscules/chiffres/caractères spéciaux reprennent le cahier des charges.
- Une modification d'e-mail exige la confirmation de la nouvelle adresse. Une modification de mot de passe exige le mot de passe actuel. Les modifications de moyens de paiement requièrent une réauthentification.
- Le back-office est inaccessible aux clients. Une authentification à deux facteurs est obligatoire pour un administrateur. Les autorisations sont contrôlées côté serveur sur chaque action.
- Les sessions peuvent être révoquées ; les jetons de confirmation et de réinitialisation sont stockés sous forme de hash et ne sont utilisables qu'une fois.

## 3. Catalogue, catégories et recherche

- Seuls les produits publiés sont visibles dans le catalogue. Un produit archivé ou supprimé logiquement n'est plus achetable, mais reste référencé dans l'historique des commandes.
- Une catégorie peut regrouper plusieurs produits ; un produit peut être lié à une ou plusieurs catégories si le métier le permet. La catégorie principale affichée doit être déterminée par une règle unique de présentation.
- Les propriétés de recherche sont celles des produits et catégories administrés dans le back-office ; une modification confirmée doit mettre à jour l'index sans intervention manuelle.
- La priorité de correspondance textuelle suit exactement l'ordre du sujet : correspondance exacte, une seule différence de caractère, commence par, contient. La règle « distance 1 » doit être implémentée comme une différence d'un caractère et testée ; la stratégie d'indexation reste un choix technique.
- Lorsque plusieurs facettes sont combinées, les dimensions différentes sont cumulées en AND ; plusieurs valeurs sélectionnées dans une même dimension sont interprétées en OR.
- Pour les listes de catégories, l'ordre par défaut est : produits disponibles priorisés par l'administrateur, autres produits disponibles, puis produits indisponibles. L'indisponibilité ne supprime pas la fiche produit ; elle désactive l'achat.
- Si l'utilisateur sélectionne un tri explicite (prix, nouveauté, disponibilité), ce tri est appliqué avec un ordre ascendant ou descendant. Les égalités sont départagées de façon déterministe (priorité de présentation, puis identifiant stable).
- Les listes sont paginées. L'objectif inférieur à 100 ms est une exigence de performance à mesurer sur un jeu de données et une charge de référence ; ce n'est pas une garantie indépendante du volume et de l'infrastructure.

## 4. Panier et checkout

- Un panier anonyme est rattaché à une session/identifiant de panier opaque. Il est conservé côté serveur ; le navigateur ne fait pas autorité sur les prix et les totaux.
- À la connexion, les lignes du panier invité sont fusionnées au panier du client : les quantités sont regroupées par produit, puis plafonnées ou rejetées selon le stock disponible. Les lignes indisponibles sont signalées ; aucun dépassement de stock n'est permis.
- Toute modification du panier déclenche un recalcul serveur. Le prix affiché à l'ajout est indicatif jusqu'à la confirmation du récapitulatif.
- Si le prix, les taxes ou la disponibilité changent avant validation, le checkout présente le nouveau récapitulatif et demande une nouvelle confirmation explicite.
- Le checkout invité est autorisé par le sujet. Il requiert une adresse e-mail et les adresses nécessaires à la livraison/facturation. Un compte client n'est pas créé automatiquement.
- La commande est créée à l'état `A_PAYER` après validation du récapitulatif et réservation réussie du stock. La création et la réservation doivent être atomiques ou compensées de manière sûre.
- Pour des équipements physiques, une adresse de livraison est obligatoire. L'adresse de facturation peut être distincte. Les règles exactes de livraison, taxes et pays sont des paramètres à faire valider.

## 5. Stock, réservation et concurrence

- Pour chaque produit : `quantiteDisponible = quantitePhysique - quantiteReservee`. La quantité disponible ne peut jamais être négative.
- La réservation est atomique : deux checkouts concurrents ne peuvent pas réserver la dernière unité.
- **Baseline proposée :** une réservation dure 15 minutes, valeur configurable. Ce délai est un choix de conception à faire approuver.
- Une réservation active bloque la quantité pour les autres commandes ; une réservation expirée ou annulée la libère.
- Un refus de paiement ne libère pas immédiatement la réservation : le client peut réessayer pendant la durée restante. À expiration, la réservation est libérée et la commande non payée passe à `ANNULEE`.
- Une commande payée consomme la réservation. Une commande annulée ou expirée libère la réservation.
- Une mise à jour manuelle du stock ne peut pas faire passer la quantité disponible sous zéro ; les réservations actives doivent être prises en compte.

## 6. Paiement et commande

- Une commande ne devient `PAYEE` qu'après confirmation serveur fiable du PSP (webhook authentifié ou interrogation du PSP). Le retour navigateur seul n'est pas une preuve de paiement.
- Une seule tentative de paiement peut être en attente par commande. Chaque tentative possède une clé d'idempotence et une référence PSP.
- Un paiement refusé place la tentative à `ECHEC`, mais la commande reste `A_PAYER` pendant la durée de réservation ; une nouvelle tentative est autorisée sans dupliquer la commande.
- En cas de timeout ou de réponse incertaine, la tentative passe à `INCONNUE`. Le backend interroge le PSP et réconcilie le résultat avant d'autoriser une autre tentative. Cela évite les doubles débits.
- Les webhooks sont authentifiés, dédupliqués et traités de manière idempotente. Un événement répété ne génère ni double paiement, ni double facture, ni double mouvement de stock.
- Un succès reçu après libération du stock ou annulation de la commande place celle-ci en `A_CONTROLER`. Aucune préparation/expédition automatique ne démarre ; une décision humaine (confirmation de stock ou remboursement via PSP) est nécessaire.
- La facture PDF est émise une seule fois après confirmation du paiement. Son numéro et son contenu historique sont conservés.
- Les statuts de livraison sont séparés du statut de paiement. Les états de remboursement, d'annulation après paiement et de retour sont hors périmètre tant que les règles commerciales ne sont pas validées.

## 7. Historique, moyens de paiement et renouvellement

- L'historique est accessible uniquement au propriétaire authentifié. La facture est servie après contrôle d'autorisation sur la commande.
- Les détails de carte ne montrent jamais le PAN complet ou le CVV ; seuls le type/marque et les quatre derniers chiffres peuvent être affichés.
- Le renouvellement d'un achat crée un nouveau panier à partir des produits encore publiés et disponibles, avec les prix, taxes et conditions courants. Il ne modifie pas la commande d'origine et ne crée pas un abonnement.
- Une commande invitée n'est rattachée à un compte qu'après vérification de l'adresse e-mail correspondante et contrôle de propriété ; une simple saisie d'un e-mail identique ne suffit pas.

## 8. Support, back-office et reporting

- Les champs e-mail, sujet et message du formulaire de contact sont obligatoires. La confirmation visuelle prouve la réception, pas la résolution.
- Les échanges du chatbot sont journalisés et consultables dans le back-office. Une demande d'agent humain ou une réponse FAQ insuffisante crée une escalade et une notification.
- Le back-office permet le CRUD des ressources, le tri, la sélection multiple et les suppressions groupées avec confirmation. Les données historiques utilisées par les commandes/factures ne sont pas effacées physiquement.
- Les actions administratives sensibles sont journalisées (acteur, action, ressource, date, résultat) sans secrets ni données de carte.
- Les ventes du tableau de bord sont calculées sur les commandes payées uniquement. Les périodes demandées par le sujet sont les 7 derniers jours et les 5 dernières semaines.
- Baseline proposée pour les indicateurs : ventes = montant net payé de la période ; panier moyen = total payé / nombre de commandes payées ; répartition par catégorie = agrégation des lignes de commande historiques, pas des catégories courantes du catalogue. La devise doit être homogène par rapport au rapport, ou les conversions doivent être explicitement définies.

## 9. Paramètres non inventés — validation Althea Systems

Les éléments suivants ne sont pas fixés dans le sujet et doivent être fournis ou validés avant implémentation finale : pays desservis, devises et taux de change, règles fiscales et d'arrondi, transporteurs/frais/délais, PSP et moyens de paiement acceptés, délai exact de réservation (15 min proposé), politique de remboursement/retour/annulation après paiement, seuils et ajustements d'inventaire, langues et traductions, fournisseur e-mail, contenu FAQ et horaires/équipe support, rétention des données, périmètre exact de l'application mobile et pile technologique retenue.

## 10. Hors périmètre explicite à ce stade

Abonnements/récurrences automatiques, remboursements automatisés, gestion logistique multi-entrepôts, promotions/coupons complexes et comptes multi-rôles côté client ne sont pas introduits sans demande complémentaire. Le renouvellement demandé est interprété comme une nouvelle commande à partir d'un achat antérieur.
