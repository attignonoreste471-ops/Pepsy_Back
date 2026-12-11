# Pepsy — Scénarios d'acceptation et de recette

Les scénarios suivants traduisent les exigences et la baseline de conception en comportements vérifiables. Ils sont des cas de recette à exécuter ; leur présence ne signifie pas que les tests ont déjà été exécutés.

## A. Identité et compte

### AUTH-T01 — Inscription valide
**Étant donné** un visiteur avec un e-mail non utilisé et un mot de passe conforme  
**Quand** il soumet le formulaire  
**Alors** un compte `EN_ATTENTE_EMAIL` est créé, un jeton unique est envoyé et les fonctions privées restent interdites.

### AUTH-T02 — E-mail confirmé
**Étant donné** un compte en attente avec un jeton valide et non expiré  
**Quand** l'utilisateur suit le lien  
**Alors** le jeton est consommé, le compte devient `ACTIF` et une session peut être ouverte.

### AUTH-T03 — Jeton expiré ou réutilisé
**Étant donné** un lien expiré ou déjà consommé  
**Quand** l'utilisateur l'ouvre  
**Alors** le compte n'est pas activé par ce jeton et un parcours de renvoi de lien est proposé.

### AUTH-T04 — Mot de passe oublié
**Étant donné** une adresse saisie dans le formulaire  
**Quand** la demande est soumise  
**Alors** une réponse neutre évite de révéler si le compte existe ; un jeton temporaire à usage unique est envoyé si le compte existe.

### AUTH-T05 — Accès à une page privée
**Étant donné** un visiteur non authentifié  
**Quand** il demande une page privée  
**Alors** il est redirigé vers la connexion puis revient vers sa destination après authentification.

## B. Catalogue et recherche

### CAT-T01 — Produit en rupture
**Étant donné** un produit publié mais sans quantité disponible  
**Quand** sa fiche est consultée  
**Alors** la rupture est clairement affichée et le CTA d'ajout au panier est désactivé.

### SRCH-T01 — Ordre des correspondances
**Étant donné** une recherche texte  
**Quand** plusieurs produits correspondent  
**Alors** les résultats sont ordonnés : exact, une seule différence de caractère, commence par, contient.

### SRCH-T02 — Facettes combinées
**Étant donné** un catalogue avec catégories, prix et attributs techniques  
**Quand** un utilisateur applique plusieurs facettes  
**Alors** les dimensions sont combinées en AND et les valeurs multiples d'une même dimension en OR.

### SRCH-T03 — Tri explicite
**Étant donné** une liste de résultats  
**Quand** l'utilisateur choisit prix, nouveauté ou disponibilité avec un sens ascendant/descendant  
**Alors** le tri choisi est respecté et les égalités restent déterministes.

### SRCH-T04 — Mise à jour back-office
**Étant donné** un produit dont le prix ou un attribut indexé est modifié  
**Quand** l'enregistrement administratif est confirmé  
**Alors** la nouvelle valeur devient recherchable sans reconstruction manuelle de l'index.

### SRCH-T05 — Performance
**Étant donné** le dataset et la charge de référence validés  
**Quand** des requêtes représentatives sont exécutées  
**Alors** le rapport mesure l'objectif inférieur à 100 ms avec environnement, volume et percentiles.

## C. Panier, checkout et stock

### CART-T01 — Panier invité
**Étant donné** un visiteur sans compte  
**Quand** il ajoute deux produits disponibles et change une quantité  
**Alors** le panier est conservé côté serveur et son total est recalculé.

### CART-T02 — Fusion à la connexion
**Étant donné** un panier invité et un panier client existant  
**Quand** l'utilisateur se connecte  
**Alors** les lignes sont fusionnées par produit, puis les quantités sont validées contre le stock ; aucun dépassement n'est conservé.

### CART-T03 — Produit devenu indisponible
**Étant donné** un panier contenant un produit passé en rupture  
**Quand** le panier est recalculé  
**Alors** la ligne est marquée indisponible, le montant payable est recalculé et le checkout reste bloqué jusqu'au retrait/remplacement.

### CHECK-T01 — Checkout invité
**Étant donné** un panier achetable  
**Quand** le visiteur choisit de continuer en invité  
**Alors** il fournit l'e-mail et les adresses nécessaires, confirme le récapitulatif et peut payer sans création automatique de compte.

### CHECK-T02 — Changement de prix
**Étant donné** un prix modifié depuis l'ajout au panier  
**Quand** le checkout recalcule les montants  
**Alors** le nouveau récapitulatif est présenté et aucune commande n'est confirmée sans validation explicite.

### STOCK-T01 — Dernière unité en concurrence
**Étant donné** une unité disponible  
**Quand** deux commandes tentent simultanément de la réserver  
**Alors** une seule réservation réussit et la quantité disponible ne devient jamais négative.

## D. Paiement et commande

### PAY-T01 — Paiement réussi
**Étant donné** une commande `A_PAYER` avec réservation active  
**Quand** un webhook PSP authentifié confirme le bon montant et la bonne référence  
**Alors** la commande devient `PAYEE`, le stock est consommé, une facture est émise une fois et l'e-mail de confirmation est envoyé.

### PAY-T02 — Paiement refusé
**Étant donné** une commande avec réservation active  
**Quand** le PSP refuse la tentative  
**Alors** la tentative devient `ECHEC`, la commande reste `A_PAYER` et le client peut réessayer pendant la durée restante.

### PAY-T03 — Webhook dupliqué
**Étant donné** un webhook de succès déjà traité  
**Quand** le même événement est renvoyé  
**Alors** aucun double débit logique, double facture, double e-mail ou double mouvement de stock n'est créé.

### PAY-T04 — Réservation expirée
**Étant donné** une commande non payée après l'expiration de la réservation  
**Quand** le worker de délai traite l'expiration  
**Alors** le stock est libéré et la commande devient `ANNULEE`.

### PAY-T05 — Paiement tardif
**Étant donné** une réservation libérée et une commande annulée  
**Quand** un succès PSP tardif est confirmé  
**Alors** la commande passe à `A_CONTROLER` et aucune préparation/expédition automatique ne démarre.

### PAY-T06 — Résultat paiement inconnu
**Étant donné** un timeout pendant l'appel PSP  
**Quand** le client tente de relancer le paiement  
**Alors** le backend interroge d'abord le PSP et ne crée aucune nouvelle tentative tant que le résultat précédent n'est pas réconcilié.

### ORD-T01 — Snapshot de commande
**Étant donné** une commande payée  
**Quand** un administrateur modifie ensuite le nom ou le prix du produit  
**Alors** le détail historique et la facture affichent les valeurs de la commande, pas celles du catalogue courant.

### ORD-T02 — Renouvellement d'achat
**Étant donné** une commande ancienne consultée par un client authentifié  
**Quand** il choisit « Renouveler »  
**Alors** un nouveau panier est créé avec les produits encore publiés et disponibles et les prix courants ; l'ancienne commande reste inchangée.

### INV-T01 — Confidentialité du paiement
**Étant donné** un client qui consulte une commande  
**Quand** il ouvre le détail du paiement  
**Alors** seuls les éléments de référence autorisés et les quatre derniers chiffres au maximum sont affichés ; le PAN complet et le CVV ne sont jamais exposés.

## E. Support, back-office et non fonctionnel

### SUP-T01 — Formulaire de contact
**Étant donné** un formulaire avec e-mail, sujet et message valides  
**Quand** l'utilisateur soumet  
**Alors** une confirmation visuelle est affichée et la demande apparaît dans la boîte de réception back-office.

### SUP-T02 — Formulaire invalide
**Étant donné** un champ obligatoire vide ou un e-mail invalide  
**Quand** le formulaire est soumis  
**Alors** l'envoi est refusé avec les erreurs utiles et aucune demande incomplète n'est créée.

### SUP-T03 — Escalade chatbot
**Étant donné** une conversation sans réponse FAQ satisfaisante ou une demande explicite d'agent  
**Quand** l'escalade est acceptée  
**Alors** le transcript est conservé, une demande de support est créée et le back-office est notifié.

### BO-T01 — Suppression administrative
**Étant donné** un administrateur authentifié en 2FA  
**Quand** il demande une suppression  
**Alors** une confirmation est requise et les données référencées par les commandes historiques sont archivées plutôt que détruites.

### BO-T02 — Reporting
**Étant donné** des commandes payées, échouées et annulées  
**Quand** le tableau de bord est calculé  
**Alors** seules les commandes payées alimentent le chiffre d'affaires ; les métriques et périodes sont cohérentes et documentées.

### SEC-T01 — Autorisation
**Étant donné** un client authentifié  
**Quand** il demande l'API d'administration  
**Alors** le serveur refuse l'accès, même si l'interface masque le lien administratif.

### SEC-T02 — Webhook invalide
**Étant donné** un webhook dont la signature ou l'origine ne peut être vérifiée  
**Quand** il est reçu  
**Alors** il est rejeté, audité sans secret et n'altère ni commande ni stock.

### NFR-T01 — Accessibilité et internationalisation
**Étant donné** les parcours principaux du site web  
**Quand** ils sont testés au clavier, au lecteur d'écran et avec une langue RTL configurée  
**Alors** les composants restent accessibles, lisibles et correctement orientés selon WCAG 2.1.
