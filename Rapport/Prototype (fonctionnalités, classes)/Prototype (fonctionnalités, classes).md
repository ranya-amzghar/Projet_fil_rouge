# Prototype (fonctionnalités, classes)

Le prototype disponible dans `Salons_Foires/` est une première réalisation partielle. Il ne couvre pas l'ensemble du MVP décrit dans le backlog.

## Fonctionnalités présentes dans l'interface

- Consultation, ajout, modification et suppression des événements.
- Recherche d'événements par titre, lieu et ville, et filtre par statut.
- Consultation, ajout, modification et suppression des secteurs.
- Recherche de secteurs par nom ou mot-clé.
- Affichage des détails, confirmations de suppression, notifications et états vides.

Ces fonctionnalités de l'interface d'administration communiquent avec les API Événements et Secteurs.

## Fonctionnalités disponibles côté API

Des endpoints PHP CRUD (`GET`, `POST`, `PUT`, `DELETE`) existent également pour les exposants et les stands. Les classes de requête valident les champs transmis. Dans l'état du dépôt inspecté, ces deux ressources ne sont pas intégrées à l'interface d'administration ; le parcours complet d'inscription ou de réservation n'est donc pas démontré.

## Classes présentes

| Classe | Responsabilité observée |
|---|---|
| `Evenement` | Représentation d'un événement : titre, type, description, dates, lieu, ville et statut |
| `Secteur` | Représentation d'un secteur : nom, icône, couleur et description |
| `Exposant` | Représentation d'un exposant et référence à un secteur |
| `Stand` | Représentation d'un stand et références à un événement et, éventuellement, un exposant |
| `EvenementManager`, `SecteurManager`, `ExposantManager`, `StandManager` | Lecture et opérations CRUD sur les données JSON |
| `EvenementRequest`, `SecteurRequest`, `ExposantRequest`, `StandRequest` | Validation des données reçues par les endpoints |
| `JsonStorage` | Lecture et écriture des fichiers de données JSON |
| `ApiResponse` | Format des réponses HTTP/JSON |

## Données et limites constatées

Les données de démonstration sont stockées dans quatre fichiers : `evenements.json`, `secteurs.json`, `exposants.json` et `stands.json`. Certaines relations sont représentées par des identifiants (`secteur_id`, `evenement_id`, `exposant_id`), mais elles ne reposent pas sur des clés étrangères. Les événements fournis ne contiennent pas de référence à un secteur. Les contraintes métier et l'intégrité relationnelle du modèle prévu restent donc à compléter.

L'authentification, les rôles, la réservation exposant de bout en bout, le paiement et le tableau de bord statistique ne sont pas établis comme fonctionnalités terminées dans le code examiné.
