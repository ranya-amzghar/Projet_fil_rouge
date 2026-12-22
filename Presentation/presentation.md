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
    position: relative;
    background: linear-gradient(135deg, #FAFAF7 0%, #F1F3E9 100%);
    color: #20251F;
    text-align: center;
    justify-content: center;
    align-items: center;
    border: 14px solid #FFFFFF;
  }

  section.title-slide h1 {
    color: #20251F;
    border: none;
    font-size: 46px;
    line-height: 1.12;
    max-width: 760px;
    margin: 56px auto 20px;
  }

  section.title-slide .project-label {
    color: #A37700;
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin: 0 0 18px;
  }

  section.title-slide p {
    color: #4F554B;
    font-size: 20px;
    margin-bottom: 12px;
  }

  section.title-slide strong {
    color: #20251F;
    font-size: 24px;
  }

  section.title-slide .partner-logos {
    position: absolute;
    top: 34px;
    left: 48px;
    right: 48px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin: 0;
    pointer-events: none;
  }

  section.title-slide .partner-logos img {
    display: inline-block;
    width: auto;
    max-height: 54px;
    margin: 0;
    object-fit: contain;
  }

  section.title-slide .partner-logos img.ofppt-logo {
    max-height: 64px;
  }

  section.title-slide .title-accent {
    width: 84px;
    height: 5px;
    background: #F0B000;
    margin: 0 auto 28px;
  }

  section.title-slide .author-block {
    margin-top: 18px;
  }

  section.title-slide .author-block p {
    font-size: 18px;
    margin: 8px 0 0;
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
    max-height: 520px;
    margin: 8px auto 18px;
    border-radius: 6px;
  }

  section.image-only.light-method-slide {
    background: linear-gradient(135deg, #FAFAF7 0%, #F1F3E9 100%);
    color: #222222;
  }

  section.image-only.light-method-slide h2 {
    color: #222222;
    border-bottom-color: #F0B000;
  }

  section.image-only.light-method-slide strong {
    color: #A37700;
  }

  section.image-only.light-method-slide {
    font-size: 17px;
    line-height: 1.35;
  }

  section.image-only.light-method-slide h2 {
    margin-bottom: 14px;
  }

  section.image-only.light-method-slide img {
    max-height: 404px;
    margin: 4px auto 10px;
  }

  section.image-only.light-method-slide ul,
  section.image-only.light-method-slide ol {
    margin-bottom: 0;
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

<div class="project-label">Projet Fil Rouge · 2026-2027</div>

<div class="partner-logos">
  <img src="assets/solicode.png" alt="Logo SoliCode">
  <img class="ofppt-logo" src="assets/ofppt_logo.png" alt="Logo OFPPT">
</div>

# Application de gestion des Salons et Foires

<div class="title-accent"></div>

<div class="author-block">
  <strong>Réalisée par : Ranya Amzghar</strong>

  <p><strong>Encadrant : Fouad ES-SARAJ</strong></p>
</div>

---

## Plan de la présentation

1. **Cadre du projet**
   - Contexte, problématique et objectifs
   - Cahier des charges

2. **Méthodologie et analyse**
   - Scrum, 2TUP et Design Thinking
   - Empathie, personas et idéation

3. **Conception technique**
   - Stack technologique et architecture
   - Modèle de données, cas d'utilisation et maquettes

4. **Réalisation et démonstration**
   - Prototype développé
   - Fonctionnalités, interfaces et perspectives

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

<!-- _class: image-only light-method-slide -->

## Méthodologie : Scrum

![Méthode Scrum](../Rapport/M%C3%A9thodologie%20Scrum/Méthode-Scrum.png)

- Travail organisé en sprints.
- Priorisation du Product Backlog.
- Revue et rétrospective à la fin du sprint.

---

<!-- _class: image-only light-method-slide -->

## Processus 2TUP

![Processus 2TUP](../Rapport/Processus%202TUP/Méthode-2TUP.png)

- **Branche fonctionnelle** : analyse des besoins des utilisateurs.
- **Branche technique** : choix de l'architecture et des technologies.
- **Convergence** : conception et réalisation de la solution.

---

<!-- _class: design-slide -->

## Design Thinking

![Design-Thinking](../Rapport/Design%20Thinking/Design-Thinking.png)

---

## Planification

Le projet est organisé en **six sprints de deux semaines**, avec une priorisation MoSCoW du Product Backlog.

| Période | Sprint | Objectif | Livrables |
| --- | --- | --- | --- |
| Cadrage | Sprint 0 | Cadrage et conception UI/UX | Vision, backlog, personas, user flows, UI Kit, maquette |
| 2 semaines | Sprint 1 | Socle technique et secteurs | Laravel, MySQL, CRUD Secteurs — **18 pts** |
| 2 semaines | Sprint 2 | Gestion des événements | CRUD Événements — **17 pts** |
| 2 semaines | Sprint 3 | Exposants et stands | Inscription, réservation, disponibilité — **29 pts** |
| 2 semaines | Sprint 4 | Authentification et recherche | Rôles, filtres, recherche — **22 pts** |
| 2 semaines | Sprint 5 | Finitions et mise en production | Tests, corrections, déploiement — **14 pts** |

**134 points au total**, dont **31 user stories** : 20 *Must*, 6 *Should*, 3 *Could* et 2 *Won't* pour le MVP.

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

<!-- _class: image-only light-method-slide -->

## Maquette visiteur

![Maquette ExpoSphere](assets/maquette.png)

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

## Démonstration

**Présentation du prototype d'administration :**

1. Afficher la liste des événements.
2. Ajouter un événement.
3. Modifier un événement.
4. Rechercher et filtrer les événements.
5. Consulter les secteurs.
6. Ajouter ou modifier un secteur.

---

**Merci pour votre attention.**
