# Cahier des charges

Les besoins et exigences ci-dessous décrivent le périmètre cible du MVP. Ils ne constituent pas une déclaration que toutes les fonctionnalités ou technologies sont déjà réalisées ; l'état constaté du prototype est détaillé dans la section Réalisation.

## Objectif général

Développer une application web permettant aux organisateurs de publier et piloter des salons ou foires, aux exposants de réserver des stands et aux visiteurs de rechercher des événements.

## Utilisateurs

| Utilisateur | Besoins | Droits |
|---|---|---|
| Visiteur | Consulter les événements et les filtrer | Lecture publique |
| Exposant | S'inscrire, consulter les stands et réserver | Création de réservation |
| Organisateur / administrateur | Gérer les événements, secteurs, exposants et stands | Gestion complète |

## Fonctionnalités du MVP

1. Gestion complète des secteurs d'activité.
2. Gestion complète des événements : liste, ajout, modification, suppression et détails.
3. Gestion des exposants : inscription, profil et liste.
4. Gestion des stands : création, affectation, statut libre/réservé et libération.
5. Authentification et séparation des rôles.
6. Recherche et filtres combinables par mot-clé, secteur, ville et date.
7. Interface responsive sur mobile et ordinateur.

## Exigences fonctionnelles

- Le titre d'un événement, ses dates, sa ville et son secteur sont obligatoires.
- La date de fin ne peut pas précéder la date de début.
- Le nom d'un secteur doit être unique.
- Le numéro d'un stand doit être unique dans un événement.
- Un stand réservé ne peut pas être attribué à deux exposants.
- Une suppression est confirmée avant exécution.
- Une action est accompagnée d'un message de succès ou d'erreur.

## Exigences techniques prévues

- Architecture Laravel MVC.
- Base de données MySQL.
- Interface Blade, Tailwind CSS, Preline UI et Alpine.js.
- Sécurisation avec CSRF, validation serveur, hachage des mots de passe et règles d'autorisation.
- API et authentification Laravel Sanctum prévues pour une évolution Android.
- Tests PHPUnit et validation manuelle responsive.

## Exigences non fonctionnelles prévues

- Interface responsive et utilisable sur téléphone à partir de 320 px.
- Code simple, structuré et maintenable.
- Sécurité des formulaires et des comptes : validation serveur, protection CSRF, mots de passe hachés et autorisations selon le rôle.
- Fiabilité des réservations : un stand ne doit pas être attribué à plusieurs exposants.
- Recherche d'un événement en trois clics maximum, selon les objectifs produit.

## Hors périmètre

Paiement en ligne, billetterie, QR code, plan interactif des stands, notifications SMS/e-mail et application Android native dans le MVP.