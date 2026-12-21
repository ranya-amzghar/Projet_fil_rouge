# Product Backlog — Application de Salons & Foires

**Product Owner** : Ranya Amzghar — **Version** : 1.0 (fin Sprint 0) — **Date** : 20/12/2026

**Priorités (MoSCoW)** : M = Must have, S = Should have, C = Could have, W = Won't have (MVP)
**Estimation** : points de complexité (suite de Fibonacci : 1, 2, 3, 5, 8, 13)

## Epics

| Epic | Intitulé |
|---|---|
| E1 | Base de données et socle technique |
| E2 | Gestion des secteurs d'activité |
| E3 | Gestion des événements |
| E4 | Gestion des exposants |
| E5 | Gestion des stands |
| E6 | Authentification et rôles |
| E7 | Consultation publique et recherche |
| E8 | Qualité, tests et déploiement |

## User stories

| ID | Epic | User story | Critères d'acceptation | Priorité | Points | Sprint |
|---|---|---|---|---|---|---|
| US01 | E1 | En tant que développeuse, je veux créer le projet Laravel et la base MySQL afin de stocker les données. | Projet Laravel installé ; migrations exécutables ; connexion configurée dans `.env` | M | 3 | 1 |
| US02 | E1 | En tant que développeuse, je veux Tailwind CSS, Preline UI et un layout Blade (header/footer) communs afin d'avoir un design cohérent. | Layout `resources/views/layouts/app.blade.php` réutilisé ; classes du UI Kit appliquées | M | 2 | 1 |
| US03 | E2 | En tant qu'organisateur, je veux afficher la liste des secteurs afin de les consulter. | Tableau listant tous les secteurs ; message si vide | M | 2 | 1 |
| US04 | E2 | En tant qu'organisateur, je veux ajouter un secteur afin d'enrichir le catalogue. | Nom obligatoire et unique ; message de succès/erreur | M | 3 | 1 |
| US05 | E2 | En tant qu'organisateur, je veux modifier un secteur afin de corriger ses informations. | Formulaire prérempli ; mise à jour enregistrée | M | 3 | 1 |
| US06 | E2 | En tant qu'organisateur, je veux supprimer un secteur afin de retirer les doublons. | Confirmation avant suppression ; refus si le secteur est utilisé | M | 3 | 1 |
| US07 | E2 | En tant qu'organisateur, je veux consulter les détails d'un secteur afin de voir ses événements liés. | Page détails avec description et événements associés | S | 2 | 1 |
| US08 | E3 | En tant qu'organisateur, je veux afficher la liste des événements afin d'avoir une vue d'ensemble. | Liste avec titre, dates, ville, secteur, statut | M | 3 | 2 |
| US09 | E3 | En tant qu'organisateur, je veux ajouter un événement afin de le publier. | Champs obligatoires validés ; date fin ≥ date début | M | 5 | 2 |
| US10 | E3 | En tant qu'organisateur, je veux modifier un événement afin de mettre à jour ses informations. | Formulaire prérempli ; modifications enregistrées | M | 3 | 2 |
| US11 | E3 | En tant qu'organisateur, je veux supprimer un événement afin d'annuler une publication. | Confirmation ; suppression des stands liés ou refus | M | 3 | 2 |
| US12 | E3 | En tant qu'utilisateur, je veux consulter les détails d'un événement afin de connaître toutes ses informations. | Page détails : description, dates, lieu, stands disponibles | M | 3 | 2 |
| US13 | E3 | En tant qu'organisateur, je veux ajouter une image à l'événement afin de le rendre attractif. | Upload JPG/PNG ≤ 2 Mo | C | 3 | 5 |
| US14 | E4 | En tant qu'exposant, je veux m'inscrire afin de participer à des événements. | Formulaire validé ; e-mail unique | M | 5 | 3 |
| US15 | E4 | En tant qu'organisateur, je veux lister, modifier et supprimer les exposants afin de maintenir le fichier. | CRUD complet exposant | M | 5 | 3 |
| US16 | E4 | En tant qu'exposant, je veux modifier mon profil afin de garder mes informations à jour. | Accès limité à son propre profil | S | 3 | 3 |
| US17 | E5 | En tant qu'organisateur, je veux créer des stands pour un événement afin de définir l'offre. | Numéro, surface, prix ; numéro unique par événement | M | 5 | 3 |
| US18 | E5 | En tant qu'exposant, je veux réserver un stand libre afin de participer à l'événement. | Un stand ne peut être réservé qu'une fois ; statut passe à « réservé » | M | 8 | 3 |
| US19 | E5 | En tant qu'organisateur, je veux libérer ou réaffecter un stand afin de gérer les désistements. | Changement de statut tracé | S | 3 | 3 |
| US20 | E6 | En tant qu'utilisateur, je veux me connecter afin d'accéder à mon espace. | Mot de passe haché ; message d'erreur clair | M | 5 | 4 |
| US21 | E6 | En tant qu'administrateur, je veux que certaines pages soient protégées selon le rôle afin de sécuriser l'application. | Redirection vers la connexion si non autorisé | M | 5 | 4 |
| US22 | E6 | En tant qu'utilisateur, je veux me déconnecter afin de protéger mon compte. | Session détruite | M | 1 | 4 |
| US23 | E7 | En tant que visiteur, je veux voir les événements à venir sur l'accueil afin de les découvrir. | Cartes d'événements triées par date | M | 3 | 4 |
| US24 | E7 | En tant que visiteur, je veux filtrer les événements par secteur, ville et date afin de trouver rapidement. | Filtres combinables ; résultat vide géré | S | 5 | 4 |
| US25 | E7 | En tant que visiteur, je veux rechercher par mot-clé afin d'accéder directement à un événement. | Recherche sur titre et description | S | 3 | 4 |
| US26 | E7 | En tant que visiteur, je veux une pagination afin de naviguer dans de longues listes. | 9 événements par page | C | 3 | 5 |
| US27 | E8 | En tant que développeuse, je veux un jeu d'essai et des tests manuels afin de valider chaque module. | Fiche de tests par module | M | 3 | 5 |
| US28 | E8 | En tant que développeuse, je veux déployer l'application afin de la présenter. | Application accessible en ligne | S | 5 | 5 |
| US29 | E8 | En tant qu'organisateur, je veux un tableau de bord statistique (stands réservés, exposants par secteur) afin de piloter. | Chiffres clés + graphique simple | C | 8 | Hors MVP |
| US30 | E5 | En tant qu'exposant, je veux payer mon stand en ligne afin de finaliser ma réservation. | Paiement sécurisé | W | 13 | Hors MVP |
| US31 | E7 | En tant que visiteur, je veux un plan interactif des stands afin de m'orienter. | Plan cliquable | W | 13 | Hors MVP |

## Synthèse

| Priorité | Nombre de stories | Points |
|---|---|---|
| Must | 20 | 73 |
| Should | 6 | 21 |
| Could | 3 | 14 |
| Won't (MVP) | 2 | 26 |
| **Total** | **31** | **134** |

## Répartition prévisionnelle par sprint

| Sprint | Contenu | Points |
|---|---|---|
| 1 | US01 à US07 (socle + Secteurs) | 18 |
| 2 | US08 à US12 (Événements) | 17 |
| 3 | US14 à US19 (Exposants et Stands) | 29 |
| 4 | US20 à US25 (Authentification, recherche) | 22 |
| 5 | US13, US26, US27, US28 (finitions, tests, déploiement) | 14 |

## Definition of Ready (DoR)

- Story rédigée au format « En tant que… je veux… afin de… ».
- Critères d'acceptation définis.
- Estimation faite et dépendances identifiées.

## Definition of Done (DoD)

- Fonctionnalité développée et testée manuellement (jeu d'essai).
- Code conforme à l'architecture Laravel (logique dans contrôleurs et modèles, pas dans les vues) et au UI Kit.
- Au moins un test PHPUnit par fonctionnalité.
- Interface responsive vérifiée (320, 768, 1200 px).
- Code commité sur GitHub, documentation mise à jour.
- Validée par la Product Owner lors de la revue.
