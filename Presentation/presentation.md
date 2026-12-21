---
marp: true
theme: default
size: 16:9
paginate: true
title: Application de gestion des Salons et Foires
author: Ranya Amzghar
style: |
  section {
    font-family: 'Aptos', 'Segoe UI', sans-serif;
    background: #F5F5F0;
    color: #222222;
    padding: 45px 60px;
    font-size: 21px;
    line-height: 1.45;
    justify-content: flex-start;
  }

  h1 {
    color: #000000;
    font-size: 40px;
    font-weight: 700;
    border-bottom: 4px solid #F0B000;
    padding-bottom: 12px;
    margin-bottom: 24px;
  }

  h2 {
    color: #000000;
    font-size: 32px;
    font-weight: 700;
    border-bottom: 4px solid #F0B000;
    padding-bottom: 10px;
    margin-top: 0;
    margin-bottom: 22px;
  }

  h3 {
    color: #000000;
    font-size: 24px;
    font-weight: 600;
    border: none;
  }

  strong {
    color: #B98500;
  }

  a {
    color: #B98500;
  }

  p {
    margin-top: 0;
    margin-bottom: 12px;
  }

  ul, ol {
    line-height: 1.5;
    margin-top: 0;
    margin-bottom: 14px;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 20px;
    margin-top: 12px;
  }

  th {
    background: #111111;
    color: #F0B000;
    padding: 10px 14px;
    text-align: left;
  }

  td {
    padding: 9px 14px;
    border-bottom: 1px solid #D8D8D0;
  }

  img {
    display: block;
    max-width: 100%;
    max-height: 360px;
    margin: 0 auto 14px;
    object-fit: contain;
  }

  section.title-slide {
    background: #111111;
    color: #F5F5F0;
    text-align: center;
    justify-content: center;
    align-items: center;
  }

  section.title-slide h1 {
    color: #F0B000;
    border: none;
    font-size: 48px;
    margin-bottom: 32px;
  }

  section.title-slide h2 {
    color: #F5F5F0;
    border: none;
    font-weight: 400;
  }

  section.title-slide p {
    color: #F5F5F0;
    font-size: 24px;
    margin-bottom: 12px;
  }

  section.title-slide strong {
    color: #F0B000;
  }

  section.image-only {
    background: #111111;
    color: #F5F5F0;
  }

  section.image-only h2 {
    color: #F5F5F0;
    border-bottom-color: #F0B000;
  }

  section.image-only strong {
    color: #F0B000;
  }

  section.image-only img {
    max-height: 340px;
    margin: 8px auto 18px;
    border-radius: 6px;
  }

  section.design-slide img {
    max-height: 500px;
    margin: 12px auto 0;
  }

  section.architecture p {
    text-align: center;
    margin: 4px 0;
  }

  section.architecture p:first-of-type {
    text-align: left;
    margin-bottom: 16px;
  }

  section.compact ul {
    column-count: 2;
    column-gap: 36px;
  }

  section.compact img {
    max-height: 270px;
    margin: 0 auto 14px;
  }

  footer,
  section::after {
    color: #777777;
    font-size: 13px;
  }

  section.title-slide::after,
  section.image-only::after {
    color: #AAAAAA;
  }
---

<!-- _class: title-slide -->

# Application de gestion des Salons et Foires

**Ranya Amzghar**

Encadrant : Fouad ES-SARAJ

---

## Remerciements

Je tiens à remercier :

- Mon encadrant pédagogique pour son accompagnement et ses conseils.
- Toute l'équipe pédagogique de SOLICODE.
- Mes camarades pour leur entraide et leurs échanges.
- Ma famille pour son soutien et ses encouragements.

---

## Introduction

- Projet réalisé dans le cadre du **Projet Fil Rouge** à SOLICODE.
- Développement d'une application web de gestion des salons et foires.
- Centralisation des informations sur les événements, les exposants et les stands.
- Objectif : faciliter l'organisation et la consultation des événements.

---

## Contexte du projet

**Situation actuelle :**

- Utilisation de fichiers Excel et de formulaires papier.
- Informations partagées sur WhatsApp et les réseaux sociaux.
- Difficulté à suivre les inscriptions et les réservations.
- Risque de réserver le même stand à plusieurs exposants.

**Solution proposée :**

Une application web qui centralise les informations et facilite la gestion des salons et foires.

---

<!-- _class: image-only -->

## Méthodologie : Scrum

![Méthode Scrum](../Rapport/M%C3%A9thodologie%20Scrum/scrum.png)

- Travail organisé en sprints.
- Priorisation du Product Backlog.
- Revue et rétrospective à la fin du sprint.

---

<!-- _class: image-only -->

## Processus 2TUP

![Processus 2TUP](../Rapport/Processus%202TUP/images.jpg)

- **Branche fonctionnelle** : analyse des besoins des utilisateurs.
- **Branche technique** : choix de l'architecture et des technologies.
- **Convergence** : conception et réalisation de la solution.

---

<!-- _class: design-slide -->

## Design Thinking

![Design Thinking](../Rapport/Design%20Thinking/design_thinking.jpg)

---

## Planification

Le projet est organisé en six sprints de deux semaines.

| Sprint | Objectif | État |
| --- | --- | --- |
| Sprint 0 | Cadrage et conception | Terminé |
| Sprint 1 | Socle technique et secteurs | À planifier |
| Sprint 2 | Gestion des événements | Prévu |
| Sprint 3 | Exposants et stands | Prévu |
| Sprint 4 | Authentification et recherche | Prévu |
| Sprint 5 | Tests et déploiement | Prévu |

---

## Branche fonctionnelle

Trois utilisateurs principaux :

- **Organisateur** : gérer les événements et les stands.
- **Exposant** : trouver un salon et réserver un stand.
- **Visiteur** : consulter et rechercher les événements.

L'analyse fonctionnelle permet de comprendre leurs besoins et de définir les fonctionnalités attendues.

---

## Carte d'empathie

**Organisateur**

- Difficulté à suivre les réservations.
- Besoin de connaître les stands disponibles.
- Peur des doubles attributions.

**Exposant**

- Informations parfois incomplètes.
- Difficulté à comparer les stands.
- Besoin d'une réservation simple.

**Visiteur**

- Informations dispersées.
- Difficulté à trouver les événements proches.
- Besoin de consulter rapidement les dates et les lieux.

---

## Définition du problème

**Problème :**

Les informations concernant les salons et les foires sont dispersées entre plusieurs outils.

Cela rend la gestion des événements et des réservations difficile.

**Question centrale :**

Comment centraliser la publication des événements, l'inscription des exposants et la réservation des stands dans une application web simple et accessible sur mobile ?

---

## Idéation

À partir des problèmes identifiés, plusieurs solutions ont été proposées :

- Une page centralisée pour consulter les événements.
- Des filtres par ville, secteur et date.
- Une gestion des stands avec les statuts disponible et réservé.
- Des formulaires simples pour les exposants.
- Une interface responsive.
- Une gestion centralisée pour les organisateurs.

---

## Diagramme de cas d'utilisation

![bg right:48% fit](../Rapport/Diagramme%20de%20cas%20d'utilisation/diagramme-de-cas-utilisation.png)

**Acteurs :**

- Administrateur
- Responsable d'événement
- Exposant
- Visiteur

**Principales actions :**

- Gérer les événements et les stands.
- Gérer les exposants.
- Rechercher et consulter les événements.
- Réserver un stand.

---

## Stack technologique

**Stack cible prévue :**

- **Backend** · PHP · Laravel
- **Frontend** · Blade · Tailwind CSS
- **Composants UI** · Preline UI
- **Interactions** · Alpine.js
- **Base de données** · MySQL
- **Authentification API** · Laravel Sanctum
- **Tests** · PHPUnit
- **Mobile futur** · Kotlin / Android

**Prototype actuel :**

PHP natif · HTML · Tailwind CSS · JavaScript natif · JSON

---

<!-- _class: architecture -->

## Architecture

**Architecture du prototype actuel :**

Interface web · HTML / Tailwind CSS

↓

JavaScript natif

↓

API HTTP / JSON · PHP natif

↓

Classes métier · Managers · Validations

↓

JsonStorage

↓

Fichiers JSON

---

## Prototype : événements et secteurs

**Gestion des événements :**

- Création d'un événement.
- Consultation de la liste.
- Modification et suppression.
- Recherche par titre, lieu et ville.
- Filtrage par statut.

**Gestion des secteurs :**

- Création et consultation.
- Modification et suppression.
- Recherche par nom ou mot-clé.

---

## Relations des données

- **Événement** → contient plusieurs stands.
- **Stand** → appartient à un seul événement.
- **Exposant** → appartient à un secteur d'activité.
- **Exposant** → peut réserver un ou plusieurs stands.
- **Stand** → peut être réservé par au plus un exposant à la fois.

Ces relations représentent le modèle métier prévu.

---

## Structure technique

**Frontend**

- HTML
- Tailwind CSS via CDN
- JavaScript natif

**Backend**

- PHP natif
- API HTTP / JSON
- Classes métier et Managers
- Classes de validation

**Stockage**

- JsonStorage
- Fichiers JSON : événements, secteurs, exposants et stands

---

<!-- _class: compact -->

## Diagramme de classes

![Diagramme de classes](../Rapport/Diagramme%20de%20classes/diagramme-de-classes.png)

**Classes principales :**

- `Evenement`
- `Secteur`
- `Exposant`
- `Stand`

**Classes de gestion et de support :**

- `EvenementManager`
- `SecteurManager`
- `ExposantManager`
- `StandManager`
- `JsonStorage`
- `ApiResponse`

---

## Maquettes

**Maquette visiteur : ExpoSphere**

- Page d'accueil responsive.
- Recherche et filtres des événements.
- Cartes des salons et des exposants.
- Programme des événements.
- Badge de démonstration et fenêtres modales.

La maquette est indépendante et n'est pas connectée au backend PHP.

---

## Réalisation

**État actuel du prototype :**

- Interface d'administration des événements et des secteurs.
- API CRUD pour les événements, secteurs, exposants et stands.
- Validation des données reçues.
- Stockage des données dans des fichiers JSON.

**À réaliser :**

- Intégration de Laravel et MySQL.
- Interface de gestion des exposants et des stands.
- Authentification et rôles.
- Parcours complet de réservation.
- Tests automatisés et déploiement.

---

## Tests et validation

Vérifications techniques effectuées :

- Syntaxe PHP : **18 fichiers vérifiés, aucune erreur**.
- Syntaxe JavaScript : vérification réussie.
- Requêtes HTTP vers l'interface et les quatre API : réponses HTTP 200.
- Données JSON : réponses lisibles.

Les tests automatisés métier avec PHPUnit restent à réaliser.

---

## Démonstration

**Présentation du prototype d'administration :**

1. Afficher la liste des événements.
2. Ajouter un événement.
3. Modifier un événement.
4. Rechercher et filtrer les événements.
5. Consulter les secteurs.
6. Ajouter ou modifier un secteur.

---

**Merci pour votre attention !**
